---
title: "clock_nanosleep() vs timerfd in 2026: Default Timer Slack Turns a 1 ms Sleep Into 1.055 ms"
date: "2026-12-29"
tags: ["linux-kernel", "syscalls", "timers", "timerfd", "nanosleep", "latency", "performance", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-timerslack-nanosleep-tux.jpg"
---

Five thousand one-millisecond sleeps, timed against an absolute deadline. `clock_nanosleep()` woke up with a **median lateness of 55.1 µs** — a 5.5 % overshoot on every single tick, at the kernel's *default* settings, with no load on the box. The same loop on a `timerfd` woke **4.4 µs** late, and `clock_nanosleep()` itself dropped to **4.2 µs** after one `prctl(PR_SET_TIMERSLACK, 1)` call.

Nothing changed except a number the process inherited without asking: **50,000 ns of timer slack**, applied to `nanosleep()`, ignored by `timerfd`. In a loop that runs a thousand times a second, that inherited default silently shifts every deadline by 5 %.

![Linux timer slack and wakeup latency](/img/screenshots/linux-timerslack-nanosleep-tux.jpg "Timer slack applies to clock_nanosleep() but not to timerfd: measured wakeup lateness at a 1 ms target")

## Quick Verdict

- **Microsecond-precision timing in a service loop:** `prctl(PR_SET_TIMERSLACK, 1)` in every worker thread, then `clock_nanosleep()` with `TIMER_ABSTIME`. 4.2 µs median, and the cheapest CPU per wakeup of everything measured (4.9 µs).
- **You need a timer that integrates with an event loop:** `timerfd`. It was born at 4.4 µs median without any tuning, because it never applies slack.
- **You are using `epoll_wait(..., 1)` or `poll(NULL, 0, 1)` as a 1 ms sleep:** that is a 1.5 ms sleep. Median lateness was **527 µs**, p99 over 1 ms.
- **Setting slack to 1 ns does not make you real-time.** It removes the coalescing grace period. Scheduler wakeup still costs ~4 µs, and a 673 µs outlier appeared in the relative-sleep variant even at slack = 1.

## Where the Extra 50 µs Comes From

Timer slack is a power-management feature with a blunt implementation. When a process arms a timer, the kernel is allowed to round the expiry *later* by up to `current->timer_slack_ns`, so that neighbouring timers can be fired together in one wakeup instead of interrupting the CPU separately. Every task inherits 50 µs at `fork()`/`clone()` time unless something sets it.

The path matters: `clock_nanosleep()` calls into `schedule_hrtimeout_range()`, which is the slack-aware entry point. `timerfd_settime()` arms an `hrtimer` directly with an exact expiry and never consults the task's slack value. That is the whole 12x difference in the table below — one function uses a range, the other uses a point.

The temptation is to read this as "absolute timers are immune". They are not. Both `TIMER_ABSTIME` and relative `clock_nanosleep()` woke up ~55 µs late at default slack on this box: the slack is applied when the hrtimer is programmed, not when the deadline is expressed.

## The Test Rig

| Setting | Value |
|---|---|
| Kernel | 6.17.0-14-generic |
| Host | 16 vCPU, 28 GiB RAM |
| Target interval | 1,000,000 ns (1 ms) |
| Iterations | 5,000 measured + 200 warm-up, single pinned-to-nothing thread |
| Lateness definition | wake timestamp minus **absolute** deadline (`CLOCK_MONOTONIC`, vDSO) |
| Default slack | 50,000 ns (`prctl(PR_GET_TIMERSLACK)` returned 50,000) |
| Variants | `clock_nanosleep` ABS/REL, `timerfd` ABS/REL, `timerfd`+`epoll`, `epoll_wait(1)`, `poll(0,1)` |
| Each variant run at | default slack and `slack = 1 ns` |

Lateness is measured against a running absolute deadline that advances by exactly 1 ms per iteration, so a wakeup that overshoots does not shorten the next interval. That is what makes the relative-sleep variant comparable: the 55 µs overshoot shows up as lateness rather than being hidden by re-arming from "now".

## Measured Wakeup Lateness at a 1 ms Target

All values in microseconds. 5,000 iterations per row.

| API | Slack | p50 | p90 | p99 | p99.9 | max | mean |
|---|---|---|---|---|---|---|---|
| `clock_nanosleep` ABS | default (50 µs) | **55.1** | 62.4 | 94.8 | 159.8 | 248.0 | 57.0 |
| `clock_nanosleep` ABS | 1 ns | **4.2** | 10.4 | 45.0 | 75.3 | 146.8 | 6.6 |
| `clock_nanosleep` REL | default | **54.7** | 61.5 | 94.0 | 134.8 | 233.5 | 56.0 |
| `clock_nanosleep` REL | 1 ns | 4.7 | 11.6 | 41.6 | 82.0 | 673.8 | 7.3 |
| `timerfd` ABS + `read` | default | **4.4** | 11.1 | 44.0 | 86.2 | 139.6 | 6.7 |
| `timerfd` ABS + `read` | 1 ns | 4.5 | 11.0 | 46.6 | 85.4 | 98.0 | 6.9 |
| `timerfd` REL + `read` | default | 4.9 | 12.8 | 48.0 | 94.4 | 136.4 | 7.7 |
| `timerfd` REL + `read` | 1 ns | 4.9 | 12.6 | 46.6 | 89.0 | 144.9 | 7.7 |
| `timerfd` ABS + `epoll_wait` | default | 5.4 | 19.2 | 59.4 | 91.9 | 112.6 | 9.5 |
| `timerfd` ABS + `epoll_wait` | 1 ns | 5.5 | 13.9 | 53.9 | 100.0 | 105.3 | 8.4 |
| `epoll_wait(..., 1)` | n/a | **527.7** | 948.7 | 1044.8 | — | 1097.2 | 524.2 |
| `poll(NULL, 0, 1)` | n/a | 537.0 | 962.0 | 1040.2 | — | 1098.0 | 532.5 |

Read the first two rows together. Slack is not a tail-latency phenomenon — it is a **median shift**. The whole distribution moves right by 50 µs and the p99 moves from 45 µs to 95 µs. A service that budgets "1 ms tick, 100 µs of jitter" is already at 95 µs of jitter before any work happens, purely from inheritance.

Look at `timerfd` for the converse: the slack column makes no difference, because the value is not consulted. If you have been tuning slack to fix a `timerfd`-based loop, that knob was never connected.

The `epoll_wait` rows explain a class of bugs that get blamed on the scheduler. Both `epoll_wait` and `poll` take a timeout in **milliseconds**; the kernel rounds the deadline to a jiffy boundary and adds no sub-millisecond precision. Measured median lateness was 527 µs — a uniform smear between 0 and 1 ms, which is exactly what rounding a nanosecond deadline to a 1 ms grid looks like. `epoll_wait(..., 1)` is not a 1 ms sleep; it is a 1-to-2 ms sleep, median 1.53 ms.

## CPU Cost per Wakeup

Timing precision is not free, so here is the bill. CPU time per iteration measured with `getrusage(RUSAGE_SELF)` around the loop, 5,000 iterations:

| Mechanism | Slack | CPU per wakeup | Wall per iteration |
|---|---|---|---|
| `clock_nanosleep` ABS | default | **4.88 µs** | 1000.0 µs |
| `clock_nanosleep` ABS | 1 ns | 5.17 µs | 1000.0 µs |
| `timerfd` ABS + `read` | default | 6.33 µs | 1000.0 µs |
| `timerfd` ABS + `read` | 1 ns | 7.03 µs | 1000.0 µs |

Removing the slack costs **0.29 µs of CPU per wakeup** — 6 % of the per-wakeup CPU bill — and buys 51 µs of latency back. `timerfd` costs about 1.5-2.3 µs more per wakeup than `clock_nanosleep` because each tick is three syscalls (`timerfd_settime`, `read`, plus the wakeup) instead of one.

At 1,000 wakeups per second that is 4.9-7.0 ms of CPU per second, or 0.5-0.7 % of a core. The wall column is exactly 1000.0 µs, which is the point of absolute deadlines: the mean interval stayed on target even while every individual wakeup was 55 µs late, because lateness did not accumulate into the next deadline.

## The Two-Line Fix, and Where to Put It

```c
#include <sys/prctl.h>
#include <time.h>

/* inside EACH thread of your service, before arming anything */
prctl(PR_SET_TIMERSLACK, 1, 0, 0, 0);   /* 1 ns: disable coalescing grace */

/* absolute deadlines, never re-armed from "now" */
int64_t next = now_ns();
for (;;) {
    next += 1000000;                     /* fixed 1 ms cadence */
    struct timespec ts = { .tv_sec = next / 1000000000LL,
                          .tv_nsec = next % 1000000000LL };
    clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &ts, NULL);
    do_work();
}
```

Two details decide whether this works.

**`prctl` is per-thread.** Timer slack lives in `task_struct`, and a new thread inherits the value of the thread that called `clone()`. Setting it once in `main()` before spawning workers gets you slack-free wakeups only in the thread that already existed. Every worker must set it itself. A service that sets slack "at startup" and then runs its timers in pooled threads is back to 55 µs with no error and no log line.

**Absolute deadlines, or the error compounds.** With `TIMER_ABSTIME` and a deadline counter that advances by a fixed amount, a late wakeup is absorbed: the next deadline is still `start + k * 1 ms`. Re-arm from "now" (`nanosleep(&(struct timespec){0, 1000000}, NULL)`, or the same with `clock_nanosleep` relative) and every 55 µs overshoot is added to the period — 5,000 iterations of a "1 ms" timer become 5.28 seconds instead of 5.00. The measured wall column above stayed at 1000.0 µs per iteration precisely because the deadline was absolute.

## Pitfalls That Bite in Production

**Relaxing slack globally is a power decision, not a latency fix.** The default 50 µs exists so that dozens of idle timers can be serviced in one wakeup. Setting it to 1 ns for a whole process multiplies wakeups on an otherwise idle box. Scope it to the threads that need it; leave batch workers and keep-alive machinery at the default.

**`nanosleep` can return `EINTR`.** With a signal handler installed, an interrupted sleep returns early and the remaining time is in the `rem` argument. Ignoring the return value turns "sleep 1 ms" into "sleep 0 ms, occasionally". Always loop with `TIMER_ABSTIME` until the return value is 0, because the absolute deadline makes the retry idempotent.

**A `timerfd` that is never read becomes a busy loop.** `read()` must consume the 8-byte expiration count. If the read fails or is skipped, the fd stays readable and `epoll_wait` returns immediately forever — a 100 % CPU spin that looks like a scheduler bug. `timerfd_settime` re-arms for the next interval regardless, so the mistake is easy to make once and hard to see.

**`epoll_wait` timeout is milliseconds, and rounds up.** Any sub-millisecond cadence has to come from a `timerfd` registered in the epoll set, not from the timeout argument. See the [epoll vs poll vs select comparison](../2026-12-20-epoll-vs-poll-vs-select-io-multiplexing-kqueue-iocp/) for the syscall-level differences.

**`usleep(1000)` and `sleep(1)` are `clock_nanosleep` under the hood.** Both inherit the 50 µs slack. Code that "sleeps 1 ms between polls" in a shell loop or a script is running at 1.055 ms and will drift against any wall-clock budget it is supposed to respect.

**The `timerfd` + `epoll` path costs ~1 µs of extra lateness.** p90 went from 11.1 µs (`read` on the fd directly) to 19.2 µs through `epoll_wait`, because the event has to be queued to the epoll instance and the waiter woken through a second path. If you are chasing the last 8 µs of p90, poll the fd directly or use `clock_nanosleep` for the deadline and reserve epoll for I/O readiness.

**`CLOCK_MONOTONIC` versus `CLOCK_BOOTTIME` matters across suspend.** The measurements here use `CLOCK_MONOTONIC`, which stops during suspend, so a 1 ms timer armed before a laptop lid closes fires immediately on resume. If your service can be suspended, arm with `CLOCK_BOOTTIME` and re-check the deadline after wake. The [vDSO clock read costs](../2026-12-27-vdso-vs-raw-syscall-clock-gettime-getrandom-measured/) — 25.6 ns for `CLOCK_MONOTONIC` — are small enough that the timestamping around each tick is free.

## Decision Matrix

| Use case | Mechanism | Slack | Why |
|---|---|---|---|
| 1 ms cadence in a worker thread | `clock_nanosleep` ABS + `prctl` | 1 ns | 4.2 µs p50, 4.9 µs CPU per wakeup |
| Timer inside an epoll-driven service | `timerfd` ABS registered in the set | irrelevant | 5.4 µs p50, integrates with I/O readiness |
| Coarse 50-100 ms housekeeping timer | `clock_nanosleep` REL | default | 55 µs of slack is 0.05 % of the interval; keep the power saving |
| Sub-millisecond polling of a socket | `timerfd` + `epoll_wait(..., -1)` | irrelevant | The ms timeout path adds 527 µs median |
| Batch job sleeping 30 s between stages | `sleep()`/`nanosleep` | default | Nothing to gain from precision |
| Measuring any of the above | `clock_gettime(CLOCK_MONOTONIC)` via vDSO | — | 25.6 ns per read; never the bottleneck |

## FAQ

**How much does timer slack delay a 1 ms nanosleep?**
With the inherited default of 50,000 ns, `clock_nanosleep()` woke a median 55.1 µs late and a p99 94.8 µs late over 5,000 iterations on kernel 6.17. After `prctl(PR_SET_TIMERSLACK, 1)` the same loop measured 4.2 µs median and 45.0 µs p99.

**Does timerfd apply timer slack?**
No. `timerfd_settime()` arms an hrtimer with an exact expiry and never reads `current->timer_slack_ns`. Measured p50 was 4.4 µs whether slack was 50 µs or 1 ns.

**Why is my epoll_wait(..., 1) taking 1.5 ms?**
Because the timeout is in milliseconds and the deadline is rounded to a jiffy grid. Measured median lateness was 527.7 µs and p99 1044.8 µs, so a 1 ms timeout behaves like a uniform 1.0-1.5 ms sleep. Use a `timerfd` for sub-millisecond cadence.

**Is setting timer slack to 1 ns the same as SCHED_FIFO?**
No. It only removes the coalescing grace period, so the timer expires at the intended nanosecond. Wakeup latency then depends on the scheduler: ~4 µs here for a normal thread on an idle 16-core box, and much worse with contention or with a CPU that is in a deep idle state.

**Which threads does PR_SET_TIMERSLACK affect?**
Only the calling task. Threads inherit the slack value in effect at `clone()` time, so a value set in the main thread before spawning workers is inherited — but a value set after spawning, or in a different thread, is not propagated. Set it inside each thread that arms precise timers.

**Does removing slack increase CPU usage measurably?**
By about 0.29 µs per wakeup in this test (4.88 µs at default, 5.17 µs at 1 ns) — 6 % of the per-wakeup cost, against a 51 µs latency improvement on a 1 ms timer. Note that the CPU figures are `getrusage`-derived, the same interface exercised in [the process CPU accounting comparison](../2026-12-29-process-cpu-accounting-getrusage-proc-stat-measured/).

**Do absolute sleepers still drift?**
No, if the deadline comes from a counter that advances by a fixed interval. Measured mean interval was exactly 1000.0 µs per iteration even while individual wakeups were 55 µs late. Relative sleeps armed from "now" accumulate the overshoot into the period.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "clock_nanosleep() vs timerfd in 2026: Default Timer Slack Turns a 1 ms Sleep Into 1.055 ms",
  "description": "Measured wakeup lateness at a 1 ms target on Linux 6.17: clock_nanosleep wakes 55 us late at default timer slack, timerfd ignores slack and wakes in 4.4 us, and epoll_wait's millisecond timeout adds 527 us.",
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
