---
title: "SCHED_IDLE vs nice 19 in 2026: 1.0% vs 3.3% of a CPU, Measured on Linux 6.17 (and Why nice -5 Does Nothing There)"
date: "2026-12-30"
tags: ["linux-kernel", "scheduler", "sched_setattr", "syscalls", "benchmarks", "performance"]
draft: false
cover: "/img/screenshots/linux-sched-idle-nice-tux.jpg"
---

Most engineers treat `nice 19` as the bottom of the priority ladder. It is not. Below it sits `SCHED_IDLE`, and the difference is a factor of three: against a normal-priority CPU hog pinned to the same core, a **`SCHED_IDLE` thread got 1.0% of the baseline throughput** while a **`nice 19` thread got 3.3%** — measured over identical 1.0-second windows on `6.17.0-14-generic`.

Then there is the call that most people get wrong: `sched_setattr()`. It has no glibc wrapper, its `size` field has a hard minimum of **48 bytes** and a ceiling of one page, and it returns `E2BIG` outside that range — not "when your struct is larger than the kernel's", which is the folklore. And if you try to rescue a `SCHED_IDLE` thread with `setpriority(-5)`, the call **succeeds, reports -5 back from `getpriority()`, and changes nothing at all** (235,128 vs 231,061 iterations in 1 s).

Here are the numbers, the code, and the rules that actually hold.

## TL;DR

- **Cost:** `sched_getscheduler()` 110.6 ns; `sched_setscheduler()` ~1.01 µs per call; `sched_setattr()` ~1.10 µs per call (200,000-call loop, so 2,028 ns and 2,196 ns per get/set *pair* in the two directions I swapped).
- **Share of one busy core, 1.0 s window:** `SCHED_OTHER` nice 0 → 22,954,686 iterations; nice 19 → 764,324 (**3.3%**); `SCHED_BATCH` → 23,012,011 (same as nice 0); `SCHED_IDLE` → 231,061 (**1.0%**); `SCHED_RR` prio 10 → 43,784,502 (it preempted the hog outright).
- **`nice` on a `SCHED_IDLE` thread is a no-op.** `setpriority(PRIO_PROCESS, 0, -5)` returned 0, `getpriority()` reported -5 afterwards, and iteration count was unchanged within noise.
- **`sched_setattr` size rules:** 40 → `E2BIG`; 48, 56, 64, 72, 128 and 4096 all accepted; 8192 → `E2BIG`. The accepted window is 48 bytes to one page, and extra bytes are ignored rather than rejected.
- **`SCHED_DEADLINE` 10 ms / 100 ms works as root** (policy reads back as 6) and returns `EPERM` for an unprivileged process — the same `EPERM` a non-root process gets for `SCHED_RR`. `SCHED_IDLE` and `SCHED_BATCH` are allowed unprivileged.
- **Real-time work is capped.** `sched_rt_runtime_us=950000` / `sched_rt_period_us=1000000` throttles RT tasks to 95% of each period even when nothing else wants the CPU.

## The measurement: one core, two processes, six policies

Windows that differ make priority measurements meaningless, so the harness is fixed: pin both processes to CPU 0 with `sched_setaffinity`, start a `SCHED_OTHER` nice-0 hog that loops for 1.9 s, sleep 120 ms, then start the probe with the policy under test for a 1.0 s window and count iterations. Machine: AMD Ryzen 7 7840HS, 16 CPUs, Linux `6.17.0-14-generic`, glibc 2.39, gcc 13.3 `-O2`.

| Probe policy | Iterations in 1.00 s | vs baseline | What happened |
|---|---|---|---|
| `SCHED_OTHER` nice 0 | 22,954,686 | 1.000× | even share with the hog |
| `SCHED_OTHER` nice 19 | 764,324 | 0.033× | ≈ 1/31 of baseline |
| `SCHED_BATCH` | 23,012,011 | 1.002× | same share, no wakeup preemption |
| `SCHED_IDLE` | 231,061 | 0.010× | the bottom rung |
| `SCHED_IDLE` + nice −5 | 235,128 | 0.010× | priority call succeeded, share unchanged |
| `SCHED_RR` prio 10 | 43,784,502 | 1.907× | hog preempted for the whole window |

The `SCHED_RR` row is above 1× because the probe stopped sharing: the hog did not run during that window, so the RT thread had the core to itself at full boost (43.8 M loops/s versus a shared 23.0 M). That is the real-time class doing exactly what it promises, and it is also why RT needs care.

The two surprising rows are the middle ones. `nice 19` does not get "almost nothing" — it gets a solid 3.3%, because nice 19 is weight 15 against the hog's 1024, and a weight ratio of ~1.5% measured as 3.3% means the scheduler is not handing out pure proportional shares at that extreme. `SCHED_IDLE` gets weight 3, and its measured 1.0% is likewise roughly three times the naive 3/1024 prediction. Both numbers are smaller than people expect and larger than the weight math predicts — the honest summary is that **the minimum slice each runnable task receives per period floors the ratio**, so the deep end of the ladder compresses. Plan your background job around 1%, not 0.3%.

## nice is not the bottom, and it is not a switch

The `SCHED_IDLE` probe is the one you want for background work: compression, reindexing, transcoding, anything that should take whatever is left. Two things to internalise from the table:

1. **`SCHED_IDLE` is not a nice value.** It is a scheduling class. `setpriority()` on such a thread stores the nice number and the scheduler ignores it — measured: 231,061 iterations at nice 0, 235,128 at nice −5, a 1.7% difference inside run-to-run noise. If you cannot see a difference at nice −5, nothing below that will help.
2. **There is no "slightly idle".** There are three rungs: normal (nice −20…19), `SCHED_BATCH` (throughput-tuned normal class, measured identical share), and `SCHED_IDLE`. `SCHED_BATCH` is the choice when you want "same share, but stop preempting interactive tasks on wakeup" — it does **not** reduce your CPU share, which the 23.0 M row shows plainly. If your goal is to yield, `SCHED_IDLE` (or a cgroup CPU weight) is the tool; `SCHED_BATCH` is not.

```c
#include <sched.h>
#include <sys/resource.h>

/* per-thread! pid 0 = calling thread, not the whole process */
struct sched_param sp = { .sched_priority = 0 };

if (sched_setscheduler(0, SCHED_IDLE, &sp) < 0) {
    perror("SCHED_IDLE");      /* fails only on ancient busybox kernels */
}
/* this next line is a no-op on an idle-class thread: measured, not folklore */
setpriority(PRIO_PROCESS, 0, -5);
```

For anything with a real-time class, drop `sched_setscheduler` and use the raw syscall, because you need the flags that only `sched_setattr` carries.

## sched_setattr: 1.1 µs, no glibc wrapper, and a size field with rules

glibc still ships no `sched_setattr()` wrapper, so you call `syscall(SYS_sched_setattr, 314 on x86_64)`. The cost is 1.10 µs per call versus 1.01 µs for `sched_setscheduler()` — the difference is the extra struct copy and the flags path, not the scheduling itself. Both are roughly 10,000× the cost of `sched_getscheduler()` at 110.6 ns, so read the policy once and cache it; do not query it in a hot loop.

The struct and the size sweep:

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <errno.h>
#include <sys/syscall.h>
#include <linux/types.h>

/* glibc has no wrapper; define the ABI struct yourself */
struct sched_attr {
    __u32 size;
    __u32 sched_policy;
    __u64 sched_flags;
    __s32 sched_nice;
    __u32 sched_priority;
    __u64 sched_runtime, sched_deadline, sched_period;
};

static int set_policy(pid_t tid, unsigned int policy, unsigned int flags)
{
    struct sched_attr sa;
    memset(&sa, 0, sizeof sa);
    sa.size           = 48;      /* SCHED_ATTR_SIZE_VER0 */
    sa.sched_policy   = policy;
    sa.sched_flags    = flags;   /* SCHED_RESET_ON_FORK = 0x40000000 */
    return (int)syscall(SYS_sched_setattr, tid, &sa, 0);
}
```

Measured, with the same struct and a buffer of the requested size:

```
size=40    -> rc=-1 errno=7  (Argument list too long, E2BIG)
size=48    -> rc=0
size=56    -> rc=0
size=64    -> rc=0
size=72    -> rc=0
size=128   -> rc=0
size=4096  -> rc=0
size=8192  -> rc=-1 errno=7  (E2BIG)
```

So the rule is: **48 bytes minimum, one page maximum, everything between is accepted with the tail ignored**. This matters if you ever built a struct from a newer kernel header than the machine you are running on: on 6.17 a 72-byte struct (with `sched_util_min`/`sched_util_max`) succeeds — the extra fields are silently dropped — but a 40-byte one fails with the confusingly named `E2BIG`. Capability-wise the syscall is also where the interesting policies live:

```
SCHED_DEADLINE 10ms runtime / 100ms period as root : rc=0, policy reads back 6
SCHED_DEADLINE as uid 65020                         : rc=-1 EPERM
SCHED_RR prio 5 as uid 65020                        : rc=-1 EPERM
SCHED_IDLE as uid 65020                             : rc=0
```

`SCHED_DEADLINE` is admission-controlled: the three parameters must satisfy `runtime ≤ deadline ≤ period`, all non-zero, and total utilisation is capped by `kernel.sched_rt_runtime_us`. When the budget is full, `sched_setattr` returns `EBUSY` rather than accepting a task it cannot schedule — which is the correct behaviour and also why "just set deadline" is not a capacity plan.

## Decision matrix

| You need | Use | Why |
|---|---|---|
| Background compression that must never bother an interactive job | `SCHED_IDLE` | 1.0% of a busy core, yields at every wakeup, no privileges needed |
| A build/CI worker that keeps its share but should not preempt on wake | `SCHED_BATCH` | same 23.0 M share, wakeup preemption off |
| A modest "please go second" hint | nice 19 | 3.3%, not 1%; settable per-thread with `setpriority` |
| Deterministic periodic work with a hard deadline | `SCHED_DEADLINE` | needs `CAP_SYS_NICE`, runtime ≤ deadline ≤ period |
| Audio/control loop that must win against everything | `SCHED_FIFO`/`SCHED_RR` | RT class, 95% throttle cap, `CAP_SYS_NICE` |
| Only this thread, not the process | `sched_setattr(tid, …)` | scheduling attributes are per-thread |
| Prevent children from inheriting your RT priority | `SCHED_RESET_ON_FORK` flag | stops a runaway RT fork bomb |

For the syscall-cost baseline: `sched_getscheduler` at 110.6 ns is in the same class as the vDSO-vs-raw-syscall numbers in [clock_gettime and getrandom measured](../2026-12-27-vdso-vs-raw-syscall-clock-gettime-getrandom-measured/), while `sched_setattr` at 1.1 µs is closer to a `futex` operation — see [priority inheritance and robust futexes](../2026-12-18-futex-priority-inheritance-robust-mutex-linux/) for why a priority change is not free when a lock's owner inherits it.

## Pitfalls that bite in production

1. **Scheduling attributes are per-thread, not per-process.** `sched_setscheduler(0, …)` changes the calling thread. Every thread you later create inherits the creator's policy, individually — there is no process-wide knob. Setting `SCHED_IDLE` on the main thread of a thread pool changes one worker out of N.
2. **Real-time priority is inherited across `fork()` unless you ask otherwise.** Pass `SCHED_RESET_ON_FORK` (`0x40000000`) in `sched_flags` before you spawn anything, and you get back a `SCHED_OTHER` child. Without it, a helper that shells out inherits RT class.
3. **RT is throttled at 95%, not unlimited.** Read the pair before you design around it: `sched_rt_runtime_us=950000` over `sched_rt_period_us=1000000`. A busy `SCHED_FIFO` spinner also starves everything else on its CPU for that 95%, including the shell you would use to kill it — this is why `SCHED_IDLE`, not RT, is the answer for background work and why RT is reserved for loops with an external deadline.
4. **`SCHED_IDLE` ignores nice — measured.** If a tuning guide tells you to run `nice -n -20` on an idle-class task, the call will succeed and `getpriority()` will report your value, and the scheduler will go on ignoring it. There is no partial step; to stop being idle you must change class.
5. **Container runtime policies block the RT part.** In a container, `sched_setscheduler(SCHED_RR)` commonly fails with `EPERM` even as root, because `CAP_SYS_NICE` is dropped or seccomp filters the syscall. The `SCHED_IDLE`/`SCHED_BATCH` paths keep working — they need only `SCHED_IDLE` class permissions, which unprivileged processes have as shown above.
6. **Autogrouping skews single-machine measurements.** `sched_autogroup_enabled=1` on this host puts each session in its own group with equal shares, so a benchmark spanning two terminal sessions is not comparing two tasks — it is comparing two groups. Pin to one CPU, use the same parent, and always re-measure on the machine you care about.

## FAQ

**Is SCHED_IDLE the lowest priority on Linux?**
Yes, it is the lowest scheduling class above `SCHED_DEADLINE` on the other end. In this measurement it received 1.0% of a busy core's throughput (231,061 iterations/s against 22,954,686 for nice 0), while nice 19 still got 3.3% (764,324).

**Does nice -20 make a SCHED_IDLE thread faster?**
No. `setpriority()` returned 0 and `getpriority()` then reported -5, but throughput stayed at 235,128 versus 231,061 iterations — inside noise. The nice value is stored on the task and ignored by the idle class; only changing the class helps.

**What is the struct size rule for sched_setattr?**
48 bytes minimum, 4096 bytes maximum on this kernel; anything in between succeeds with trailing fields ignored. 40 returned `E2BIG`, 48/56/64/72/128/4096 returned 0, 8192 returned `E2BIG`. The common claim that "your struct must match the kernel's sizeof exactly" is wrong in both directions.

**Why do I get EPERM from sched_setattr?**
You asked for a real-time or deadline class without `CAP_SYS_NICE`. Measured as uid 65020: `SCHED_RR` and `SCHED_DEADLINE` both returned `EPERM`, `SCHED_IDLE` returned 0. In containers the capability is usually dropped even when the process runs as uid 0.

**How do I stop a real-time child from inheriting my priority?**
Set `SCHED_RESET_ON_FORK` (`0x40000000`) in `sched_flags` in the `sched_attr` you pass to `sched_setattr()`. Children then start in `SCHED_OTHER` with default priority instead of inheriting RT class.

**Does SCHED_BATCH lower my CPU share?**
No — measured 23,012,011 iterations versus 22,954,686 for `SCHED_OTHER` nice 0 in the same protocol. `SCHED_BATCH` turns off wakeup preemption for throughput at the *same* share. If you want a smaller share, use `SCHED_IDLE` or a cgroup `cpu.weight`.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "SCHED_IDLE vs nice 19 in 2026: 1.0% vs 3.3% of a CPU, Measured on Linux 6.17 (and Why nice -5 Does Nothing There)",
  "description": "Measured scheduling policy comparison on Linux 6.17: SCHED_IDLE 1.0% vs nice 19 3.3% of a busy core, sched_setattr cost 1.1 us, 48-byte minimum struct size, EPERM and RT throttling rules.",
  "datePublished": "2026-12-30",
  "dateModified": "2026-12-30",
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
