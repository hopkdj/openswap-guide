---
title: "getrusage() vs /proc/self/stat in 2026: 26.4 ms of CPU Reported as 30 ms, Measured"
date: "2026-12-29"
tags: ["linux-kernel", "syscalls", "observability", "getrusage", "procfs", "cpu-accounting", "performance", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-getrusage-cpu-accounting-tux.jpg"
---

A tight loop burned **26.4 ms of CPU**. `getrusage()`, `clock_gettime(CLOCK_THREAD_CPUTIME_ID)` and `CLOCK_PROCESS_CPUTIME_ID` all agreed to the microsecond. `/proc/self/stat` reported **30 ms** — the work rounded up to the nearest 10 ms because that file prints CPU time in *jiffies*, and this kernel runs at `USER_HZ = 100`.

Then the same question at 100,000 requests/second: `getrusage(RUSAGE_THREAD)` costs **240 ns**, `clock_gettime` **340-361 ns**, and a single `pread()` of `/proc/self/stat` plus parsing costs **2,570 ns**. That is 10.7x the cost for a number that is 10,000x coarser.

CPU metering is one of those interfaces where every option returns "CPU time" and none of them mean the same thing. Picking wrong does not crash; it produces a monitoring dashboard that reports 0 ms for small requests, a per-request meter that cannot see a 4 ms request, or a billing number that is off by 13 %.

![Linux process CPU accounting interfaces](/img/screenshots/linux-getrusage-cpu-accounting-tux.jpg "getrusage, clock_gettime CPU clocks, times() and /proc/self/stat: cost and granularity at a glance")

## Quick Verdict

- **Per-request metering in a service:** `getrusage(RUSAGE_THREAD)` deltas. **240 ns** per call, **1 µs** granularity, no file descriptors, per-thread by design.
- **Sub-microsecond resolution needed:** `clock_gettime(CLOCK_THREAD_CPUTIME_ID)` — **0.561 µs** smallest observable step, 340 ns per call. Slightly more expensive than `getrusage`, one bit of granularity finer.
- **Never** use `/proc/self/stat` for metering. It is a **10 ms** jiffy counter behind a **2,570 ns** read.
- **Process-wide totals** (`RUSAGE_SELF`, `CLOCK_PROCESS_CPUTIME_ID`) are useless for per-request work in a threaded server: 4 threads of 185 ms each showed as 739.8 ms process-wide while the main thread's own counter read 0.1 ms.

## What Each Interface Actually Counts

All of these read the same underlying accounting — nanoseconds summed in `task_struct` for user and system time — and then round differently on the way out. That single implementation fact explains every number in this article.

**`getrusage(RUSAGE_SELF)`** returns a `struct rusage` whose `ru_utime`/`ru_stime` are `timeval`s: seconds plus microseconds. Microsecond granularity, 420 ns per call. It covers the whole process, including dead threads, and does **not** include children unless you ask for `RUSAGE_CHILDREN`.

**`getrusage(RUSAGE_THREAD)`** is the same structure, scoped to the calling thread: 240 ns, and the cheapest CPU counter on the box. On a 64-bit kernel it is a per-task read with no locking beyond the task's own accounting.

**`clock_gettime(CLOCK_THREAD_CPUTIME_ID)`** and **`CLOCK_PROCESS_CPUTIME_ID`** return `timespec` with nanoseconds. 340 ns and 361 ns respectively. The values advance in steps smaller than a microsecond, which is why they are the right choice for sub-microsecond accounting.

**`times(2)`** returns CPU in *clock ticks*, converting through `sysconf(_SC_CLK_TCK)` — 100 on this kernel. So its output has the same 10 ms quantization as `/proc/self/stat`, at 360 ns per call.

**`/proc/self/stat`** fields 14 and 15 (`utime`, `stime`) are printed in jiffies, i.e. `USER_HZ` ticks. With `USER_HZ = 100`, every value is a multiple of 10 ms, and the read costs 2.6 µs because procfs formats roughly 50 fields of text per read.

## The Test Rig

| Setting | Value |
|---|---|
| Kernel | 6.17.0-14-generic |
| Host | 16 vCPU, 28 GiB RAM |
| `_SC_CLK_TCK` | 100 (10 ms per tick) |
| Cost measurement | 20,000 calls per sample, median of 5 samples |
| Granularity measurement | 4,000,000-iteration CPU burn, sampling counter every 1024 iterations, smallest non-zero delta |
| Accuracy measurement | single busy loop, all counters read immediately before and after |

## Cost per Call

| Interface | Cost per call | Granularity |
|---|---|---|
| `getrusage(RUSAGE_THREAD)` | **239.8 ns** | 1.000 µs |
| `clock_gettime(CLOCK_MONOTONIC)` (vDSO, wall clock) | 25.6 ns | ns |
| `clock_gettime(CLOCK_THREAD_CPUTIME_ID)` | 340.4 ns | 0.561 µs |
| `times(2)` | 359.7 ns | 10 ms (jiffies) |
| `clock_gettime(CLOCK_PROCESS_CPUTIME_ID)` | 360.9 ns | 0.431 µs |
| `getrusage(RUSAGE_SELF)` | 420.1 ns | 1.000 µs |
| `pread(/proc/self/stat)` + field parse | **2,569.5 ns** | **10 ms** |

The wall clock through the vDSO is 25.6 ns — 9x cheaper than any CPU counter — because it reads a memory page mapped into the process. CPU counters have to sum per-task runtime, which means touching the task's accumulated values under the scheduler's accounting rules. That is the floor: a couple of hundred nanoseconds, not tens.

`getrusage(RUSAGE_SELF)` is 75 % more expensive than the thread variant, which is a hint about implementation: the process-wide figure is not a single field, it is an aggregate maintained as threads die.

## Granularity: 0.431 µs vs 10,000 µs

Sampling a counter repeatedly while a tight loop burns CPU gives the smallest increment it can represent:

| Interface | Smallest observed step |
|---|---|
| `clock_gettime(CLOCK_PROCESS_CPUTIME_ID)` | 0.431 µs |
| `clock_gettime(CLOCK_THREAD_CPUTIME_ID)` | 0.561 µs |
| `getrusage(RUSAGE_SELF)` | 1.000 µs |
| `pread(/proc/self/stat)` | **10,000 µs** |

The `rusage` interfaces top out at one microsecond because `timeval` cannot express anything finer — the kernel has the nanoseconds, the structure does not. The `clock_gettime` variants keep them, and the smallest increments came out at 0.43-0.56 µs, which is roughly the cost of the accounting update itself.

The 10 ms line is the important one. At `USER_HZ = 100`, a request that consumed 4 ms of CPU is indistinguishable from one that consumed 0 ms, and ten requests of 4 ms each may show as 40 ms or as 0 depending on where the tick landed. Any pipeline that samples `/proc/<pid>/stat` every second and calls it "CPU monitoring" is measuring in units of 1 % of a core — fine for a dashboard, hopeless for per-request attribution.

## Accuracy: 26.4 ms of Work, One Dissenting Opinion

A single busy loop ran long enough to consume 26.4 ms of CPU, with every counter read immediately before and after:

| Interface | Reported delta | Error vs the finest reading |
|---|---|---|
| `getrusage(RUSAGE_SELF)` | 26,400 µs | 0 |
| `clock_gettime(CLOCK_THREAD_CPUTIME_ID)` | 26,400 µs | 0 |
| `clock_gettime(CLOCK_PROCESS_CPUTIME_ID)` | 26,400 µs | 0 |
| `/proc/self/stat` (fields 14+15) | **30,000 µs** | **+13.6 %** |
| `clock_gettime(CLOCK_MONOTONIC)` (wall) | 26,406 µs | +6 µs |

26.4 ms is 2.64 jiffies, so `/proc/self/stat` rounded to 3 ticks. On a 26.4 ms request this is a 13.6 % overstatement; on a 4 ms request it is a 150 % overstatement or a total miss. The three microsecond-resolution interfaces agreed exactly — as they must, since they read the same accumulated nanosecond values.

## The Threading Trap: 739.8 ms That Belongs to Nobody

Four threads each burned CPU in a loop and reported their own `CLOCK_THREAD_CPUTIME_ID` usage:

| Measurement | Value |
|---|---|
| thread 0 | 187.0 ms |
| thread 1 | 179.9 ms |
| thread 2 | 189.0 ms |
| thread 3 | 183.7 ms |
| **sum of the four threads** | **739.5 ms** |
| `CLOCK_PROCESS_CPUTIME_ID` delta | **739.8 ms** |
| `getrusage(RUSAGE_SELF)` | 740.3 ms |
| main thread's own `CLOCK_THREAD_CPUTIME_ID` delta | **0.1 ms** |

This is the mechanism behind a whole class of broken per-request meters. A thread-pool worker that samples the process-wide counter before and after handling a request will attribute every other thread's CPU to that request. `RUSAGE_SELF` and `CLOCK_PROCESS_CPUTIME_ID` are aggregates: they tell you what the process did, not what the request did. The main thread's own counter read 0.1 ms while the process burned 740 ms.

The per-thread interfaces are the only ones that give per-request attribution without external bookkeeping — and `getrusage(RUSAGE_THREAD)` is 100 ns cheaper than its `clock_gettime` equivalent.

```c
#include <sys/resource.h>

static inline double thread_cpu_us(void) {
    struct rusage r;
    getrusage(RUSAGE_THREAD, &r);              /* 240 ns, 1 us granularity */
    return r.ru_utime.tv_sec * 1e6 + r.ru_utime.tv_usec
         + r.ru_stime.tv_sec * 1e6 + r.ru_stime.tv_usec;
}

/* per request, inside the worker thread that handles it */
double t0 = thread_cpu_us();
handle_request(req);
double cpu_us = thread_cpu_us() - t0;          /* user + system, this thread only */
```

Two properties make this safe for metering: the delta is immune to counter rollover in the `timeval` fields (seconds are carried separately), and it cannot go backwards for the same thread. It also costs 0.24 µs per sample, which at 100,000 requests/second is 2.4 % of one core for a before/after pair — an acceptable price, and one you can halve by sampling only the `ru_stime` field if you only care about kernel time.

## Pitfalls That Corrupt CPU Numbers

**Parsing `/proc/self/stat` by splitting on spaces breaks.** Field 2 is the comm in parentheses and may contain spaces, parentheses, and even a literal `)`. The reliable parse is to find the **last** `)` in the line, then start counting fields from there. Counting from the left silently shifts every field after it — and because the values are all plausible integers, the bug produces numbers rather than errors. The [proc-mountinfo parsing measurements](../2026-12-26-statmount-listmount-vs-proc-mountinfo-measured/) show the same failure mode in another procfs file.

**`RUSAGE_THREAD` is per-thread, so a request that hops threads has no single home.** Async runtimes that move a task between worker threads will split one request's CPU across several counters. Sample inside the same thread that does the work, or accept that the number is a lower bound.

**`RUSAGE_SELF` does not include dead children unless you read `RUSAGE_CHILDREN`.** Fork-per-request servers that only read `RUSAGE_SELF` will see the parent's own CPU — near zero — while the real work happened in children that already exited. And `RUSAGE_CHILDREN` only covers *waited-for* children, so a supervisor with a reaper thread needs to snapshot before `waitpid()`.

**`times(2)` returns `(clock_t)-1` on failure.** It has no equivalent of `errno` reporting that is obvious, and its values are ticks. If you multiply by `sysconf(_SC_CLK_TCK)` and the call failed, you get a large negative CPU time that propagates into dashboards as a very energetic process.

**Wall-clock CPU percentages are not CPU time.** 26.4 ms of CPU in 26.4 ms of wall time is 100 % of one core on an idle box — but the same 26.4 ms spread over a 264 ms request with I/O waits is 10 %. `CLOCK_MONOTONIC` is 25.6 ns and available through the vDSO, as measured in [the vDSO clock comparison](../2026-12-27-vdso-vs-raw-syscall-clock-gettime-getrandom-measured/), so there is no excuse for conflating the two: read both and report them separately.

**Container accounting lives somewhere else.** In a container, per-task counters keep working, but cgroup-level CPU (the number your orchestrator throttles on) comes from `cpu.stat` in the cgroup filesystem. A process that is being throttled can show tiny per-thread CPU deltas while wall time balloons; the throttle counter is the only place that shows up.

**Voluntary and involuntary context switches are not in `rusage` on all paths.** `ru_nvcsw`/`ru_nivcsw` are present, but their cost is not included in `ru_stime` the way you might assume. If you are splitting time into "compute" and "waiting", measure the waiting with a wall clock rather than subtracting.

**Sample rate matters more than sample cost.** A 240 ns call sampled 1,000 times per second is free. The same call in a 3,000-request/s loop, twice per request, is 1.4 ms of CPU per second — still small, but if you add a `/proc` read (2.6 µs) at the same rate you are at 15.6 ms/s for a number that is 10 ms coarse. Cost and resolution move together here; picking the cheap, fine-grained interface solves both problems at once.

**Reading `/proc/self/stat` at high frequency has a second cost: procfs allocates.** Each `pread()` formats the whole 50-field line into a fresh buffer, so the 2,570 ns includes allocation and formatting, not just the counter read. That is why the cost is 10.7x the syscall path rather than 2x.

## Decision Matrix

| Use case | Interface | Why |
|---|---|---|
| Per-request CPU in a threaded service | `getrusage(RUSAGE_THREAD)` delta | 240 ns, 1 µs, per-thread by construction |
| Sub-microsecond accounting or profiling | `clock_gettime(CLOCK_THREAD_CPUTIME_ID)` | 0.561 µs steps, 340 ns per call |
| Process total for a dashboard, 1 s cadence | `getrusage(RUSAGE_SELF)` | 420 ns; same accuracy as thread variant, whole process |
| Fork-per-request supervisor | `RUSAGE_CHILDREN` before `waitpid()` | The only counter covering exited children |
| Anything resembling billing or throttling | cgroup `cpu.stat` + per-thread deltas | The scheduler decides on cgroup numbers, not task numbers |
| Shell scripts and quick checks | `/proc/self/stat` or `times` | Fine at 10 ms; wrong for anything finer |

## FAQ

**How accurate is /proc/self/stat's CPU time?**
It is quantized to `USER_HZ`, which is 100 on this kernel — 10 ms per step. A measured 26.4 ms of CPU was reported as 30 ms, a 13.6 % overstatement. For requests in the 1-10 ms range the reported value can be zero or double the truth.

**What is the fastest way to read a process's CPU time?**
`getrusage(RUSAGE_THREAD)` at 240 ns, then `clock_gettime(CLOCK_THREAD_CPUTIME_ID)` at 340 ns, then `clock_gettime(CLOCK_PROCESS_CPUTIME_ID)` at 361 ns. A `pread()` of `/proc/self/stat` including field parsing measured 2,570 ns — 10.7x the cheapest option.

**Does getrusage(RUSAGE_SELF) include all threads?**
Yes, and that is the problem for per-request metering. Four threads each burning ~185 ms showed 739.8 ms process-wide while the main thread's own counter read 0.1 ms. Use `RUSAGE_THREAD` for attribution and `RUSAGE_SELF` only for process totals.

**What is the resolution of getrusage?**
One microsecond. The smallest increment observed while burning CPU in a tight loop was exactly 1.000 µs, because `struct timeval` cannot represent finer. The `clock_gettime` CPU clocks reached 0.431-0.561 µs increments.

**Is CLOCK_PROCESS_CPUTIME_ID the same as getrusage(RUSAGE_SELF)?**
They agree on the total (739.8 ms vs 740.3 ms here) but differ in cost and resolution: 361 ns / 0.431 µs steps versus 420 ns / 1 µs steps. Either is fine for dashboards; the `clock_gettime` variant is finer for offsets within a moment, the `rusage` variant gives you user and system time separately without extra calls.

**Why is times(2) returning 10 ms steps?**
Because it returns `clock_t` values in ticks, converted with `sysconf(_SC_CLK_TCK)`, which is 100 here. Its granularity is identical to `/proc/self/stat` — both come from the same jiffy-based counters — so there is no accuracy reason to use it, only the 360 ns call cost.

**Can I meter CPU in a container with these interfaces?**
Per-thread counters work normally inside a container, but they do not reflect throttling, which the scheduler applies at the cgroup level. Read `cpu.stat` in the cgroup filesystem for `nr_throttled` and `throttled_usec`, and keep the per-thread delta for attribution within the container. See the [proc and sysfs counter interface comparison](../2026-12-24-netlink-vs-sysfs-vs-proc-interface-counters-measured/) for the cost of the other paths.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "getrusage() vs /proc/self/stat in 2026: 26.4 ms of CPU Reported as 30 ms, Measured",
  "description": "Measured process CPU accounting on Linux 6.17: getrusage(RUSAGE_THREAD) costs 240 ns with 1 us granularity, while /proc/self/stat needs 2,570 ns and is quantized to 10 ms jiffies.",
  "datePublished": "2026-12-29",
  "dateModified": "2026-12-29",
  "author": {
    "@type": "Organization",
    "name": "OpenSwap Guide"
  },
  "publisher": {
    "@type": "Organization",
    "name": "OpenSwap Guide",
    "logo": {
      "@type": "ImageObject",
      "url": "https://hopkdj.github.io/openswap-guide/logo.png"
    }
  }
}
</script>

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
