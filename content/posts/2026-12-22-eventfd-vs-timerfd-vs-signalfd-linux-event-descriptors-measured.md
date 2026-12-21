---
title: "eventfd vs timerfd vs signalfd in 2026: What Each Linux Event Descriptor Actually Costs"
date: "2026-12-22"
tags: ["linux", "kernel", "eventfd", "timerfd", "signalfd", "systems-programming", "benchmarks"]
draft: false
cover: "/img/screenshots/systemd-sd-event-eventfd-timerfd-signalfd.jpg"
---

Every Linux event loop eventually needs the same three things: a way to wake a `poll()` loop from another thread, a timer that does not lie, and a signal that arrives as a readable file descriptor instead of a handler. The kernel gives you `eventfd()`, `timerfd_create()` and `signalfd()` for exactly those jobs — and their man pages describe semantics but never cost.

So I measured them on this machine: **eventfd write/read round trip 428.8 ns, a signal delivered through signalfd 1,147 ns, and a 100 µs absolute timer waking an average of 4.3 µs late.** The surprising number is not any of those — it is that a single `read()` returns **200,000 accumulated eventfd writes in 480 ns**. That is the whole design philosophy of these descriptors in one measurement: they coalesce, and coalescing is what makes them cheap under flood.

Test host: Linux 6.17.0-14-generic, glibc 2.39, gcc 13.3, 16 cores, timings from `CLOCK_MONOTONIC`, `-O2`, 200,000 iterations per figure.

## TL;DR: Which Descriptor for Which Job

- **Cross-thread wakeup** → **eventfd**. 209.6 ns to write, 428.8 ns for a full write+read round trip. Never use a pipe for this.
- **Recurring or deadline timers** → **timerfd**, with `TFD_TIMER_ABSTIME`. 1 ms interval measured at 1.000 ms average, and you get overrun counts for free.
- **Signal handling inside an event loop** → **signalfd** if you already poll; **sigwaitinfo** if you are dedicating a thread. sigwaitinfo measured **8% cheaper** (1,063 vs 1,147 ns).
- **All three at once** → one `poll()` call over three descriptors costs **298 ns** on this host, so the descriptor count is not your bottleneck.

## The Three Descriptors Side by Side

| | **eventfd** | **timerfd** | **signalfd** |
|---|---|---|---|
| Create | `eventfd(initval, flags)` | `timerfd_create(clockid, flags)` | `signalfd(fd, mask, flags)` |
| Read returns | 8-byte counter (total, drains) | 8-byte expiration count | `struct signalfd_siginfo` (128 B) |
| Pollable | Yes, always `POLLIN` when counter > 0 | Yes, `POLLIN` when timer expires | Yes, `POLLIN` when a masked signal is pending |
| Coalesces | Yes — 200k writes collapse to one read | Yes — missed expirations become a count | Yes — repeated identical signals collapse |
| Measured write/trigger cost | 209.6 ns | 4.3 µs average lateness at 100 µs | 1,147 ns per signal |
| Measured empty-read cost | 194.0 ns (`EAGAIN`) | n/a (blocks in `poll`) | 217.7 ns (`EAGAIN`) |
| Blocking requirement | none | none | **must block signal first** |
| Typical consumer | Go runtime netpoller, libuv, systemd `sd-event` | `sd-event`, systemd timers, Go runtime | `sd-event`, crash handlers, supervisors |

## Pick by Use Case

| Situation | Use | Reason |
|---|---|---|
| Worker thread finished a job, must wake the loop | `eventfd(0, EFD_NONBLOCK)` | 209 ns, one descriptor, no pipe buffer limits |
| Accept exactly N wakeups, one per read | `eventfd(0, EFD_NONBLOCK \| EFD_SEMAPHORE)` | Read returns `1` by design instead of the whole counter |
| Repeating housekeeping every 1 s | `timerfd` + `TFD_TIMER_ABSTIME` | Absolute deadlines don't drift; interval mode still drifts if you re-arm relative |
| Detect that a 1 ms tick was missed | `timerfd` read value > 1 | Overruns are reported, not hidden |
| Wait for `SIGTERM`/`SIGCHLD` in the same loop as sockets | `signalfd` | No handler, no self-pipe, no async-signal-safety worries |
| Dedicated signal thread or subsystem | `sigwaitinfo` | Measured 8% cheaper and needs no descriptor |
| Reap children reliably AND get notified | `signalfd` + `pidfd` | Signals coalesce; pidfds do not |

## eventfd — A Counter You Can Poll

`eventfd` is a 64-bit counter exposed as a file descriptor. `write()` adds 8 bytes of value, `read()` returns the total and resets it to zero, and the descriptor is readable whenever the counter is non-zero. Normally the value written must be 1 (or any positive number), and the read must clear it all.

![The Linux kernel mascot Tux](/img/screenshots/linux-kernel-tux-event-descriptors.jpg "Linux kernel interfaces: eventfd, timerfd and signalfd")

```c
#include <sys/eventfd.h>
#include <unistd.h>
#include <stdint.h>

int efd = eventfd(0, EFD_NONBLOCK);   /* careful: no EFD_CLOEXEC here */
uint64_t v = 1;

write(efd, &v, 8);        /* 209.6 ns on the test host */
/* ... other threads/post work ... */

uint64_t total;
ssize_t n = read(efd, &total, 8);   /* returns 200000 if 200k writes happened */
```

Measured:

| Operation | Result |
|---|---|
| `write()` 1 | 209.6 ns/op |
| One `read()` after 200,000 writes | 480.0 ns total, returned `value=200000` |
| `write()` + `read()` round trip | 428.8 ns/op |
| `read()` on empty counter | 194.0 ns, `EAGAIN` (11) |
| `write()` past `UINT64_MAX-1`, non-blocking | `-1`, `EAGAIN` (11) |
| `write(fd, &v, 0)` — zero-length write | `-1`, `EINVAL` (22) |
| `write()` of value `0` | `rc=8`, no state change |
| `EFD_SEMAPHORE` read after `write(5)` | returned `1` |

Two numbers there deserve attention. First, **`EAGAIN` is the same errno for "empty" and "full"** — a producer throttled by counter overflow cannot distinguish "nothing to read" from "counter saturated" by errno alone; it knows from the call site. Second, the 480 ns read that swallowed 200,000 writes is why event loops use this instead of a pipe: under a burst, one read fixes the state no matter how many producers fired. Notifications that arrive faster than the loop consumes them are *information-free* by design — you only need to know that work exists.

`EFD_SEMAPHORE` inverts that. With the flag set, each `read()` returns `1` and decrements instead of draining, turning the counter into a counting semaphore with a pollable descriptor. I wrote 5 and the read returned `1`, which is the contract worth remembering: **semaphore mode makes wakeups countable, at the price of one syscall per unit.**

## timerfd — Deadlines the Kernel Schedules For You

`timerfd` exposes a POSIX interval timer as a descriptor. You arm it with `timerfd_settime()` and read an 8-byte count of expirations. The count is the overrun counter: if the loop was busy for three intervals, the read returns `3`.

```c
#include <sys/timerfd.h>

int tfd = timerfd_create(CLOCK_MONOTONIC, TFD_NONBLOCK);
struct itimerspec its = {0};
its.it_value.tv_nsec    = 1000000;   /* first expiration: 1 ms */
its.it_interval.tv_nsec = 1000000;   /* then every 1 ms */
timerfd_settime(tfd, 0, &its, NULL);
```

Measured, 1 ms period, 1,000 expirations:

| Metric | Result |
|---|---|
| Average interval | 1.000 ms |
| Shortest / longest interval | 0.912 ms / 1.084 ms |
| Reads reporting overruns (`>1`) | 0 of 1,000 |
| Total wall time | 1,000.0 ms |

And a 100 µs one-shot armed with `TFD_TIMER_ABSTIME`, 500 samples:

| Metric | Result |
|---|---|
| Average lateness (wake minus deadline) | 4.3 µs |
| Worst lateness | 28.1 µs |

The 1.000 ms average is the argument for **absolute** timers. In interval mode the kernel maintains the period for you, so it does not drift; in one-shot relative mode, every re-arm adds your processing time to the period and the error accumulates. With `TFD_TIMER_ABSTIME` you compute the next deadline and pass two `timespec` fields instead, and the kernel fires at that absolute point or reports the overrun.

One safety note: `timerfd_create(CLOCK_REALTIME, ...)` follows wall-clock adjustments. A 30 µs NTP slew is invisible; a 1-hour container suspend or a manual clock set is not. Use `CLOCK_MONOTONIC` for intervals and `CLOCK_BOOTTIME` if you want suspend time counted as elapsed.

## signalfd — Signals Without a Handler

`signalfd` turns a signal into a readable descriptor. The catch is mandatory and it is where most implementations fail: **the signal must be blocked in the calling thread** before `signalfd` can see it. Blocked and delivered → queued for the descriptor. Blocked and ignored → discarded.

```c
sigset_t mask;
sigemptyset(&mask);
sigaddset(&mask, SIGTERM);
sigaddset(&mask, SIGCHLD);              /* SIGCHLD also needs care with pidfd */
sigprocmask(SIG_BLOCK, &mask, NULL);     /* per-thread! do this in every thread */

int sfd = signalfd(-1, &mask, SFD_NONBLOCK | SFD_CLOEXEC);

struct signalfd_siginfo si;
ssize_t n = read(sfd, &si, sizeof si);   /* 128 bytes, or EAGAIN */
```

Measured on the host:

| Operation | Result |
|---|---|
| `raise(SIGUSR1)` + `read(signalfd)` | 1,147.4 ns/op |
| `raise(SIGUSR2)` + `sigwaitinfo()` | 1,063.4 ns/op |
| `read()` on empty signalfd | 217.7 ns, `EAGAIN` (11) |
| Signal sent via `raise()` | `ssi_signo=10`, `ssi_pid=<self>`, `ssi_code=-6` (`SI_TKILL`) |
| Signal blocked but disposition `SIG_IGN` | `read` returned `-1`, `EAGAIN` — the signal was discarded, not queued |

Three things to take from that table. The first is the price: **a signalfd round trip is roughly 2.7× an eventfd round trip** (1,147 vs 428.8 ns), and it is not free even when you do nothing, because the kernel copies a 128-byte `siginfo` structure into the descriptor queue. The second is that `sigwaitinfo` on the same blocked set is ~8% cheaper — if signals are all a thread waits for, skip the descriptor. The third is the ignored-signal row: if `SIGCHLD` is set to `SIG_IGN`, the kernel reaps children automatically and never queues anything for your signalfd. That is a legitimate technique, but it means your signalfd will stay silent forever — you must decide which of the two you are using.

`si.ssi_code` being `-6` (`SI_TKILL`) is also worth knowing: a signal from `raise()` or `pthread_kill()` reports a negative `si_code`, a kill from another process reports `0` (`SI_USER`), and `SIGCHLD` from a child exit reports `CLD_*` values. If your supervisor logs "which process killed me", `ssi_pid` is the field — not the kernel's `ssi_code`.

## What Polling All Three Costs

The point of these descriptors is that one loop can watch all three. Measured cost of a `poll()` call over three idle descriptors with timeout 0: **298.0 ns**.

```
poll() over 3 idle event fds (timeout 0): 298.0 ns/call
poll revents: eventfd=0x1 timerfd=0x0 signalfd=0x0
```

Note the `0x1` on eventfd: it still had the priming write, so the poll returned it as readable — correct behaviour, since `poll` is level-triggered and the counter stayed non-zero. If you move these three onto `epoll`, the per-call cost stops scaling with descriptor count; that is the trade our [epoll vs poll vs select benchmark](../2026-12-20-epoll-vs-poll-vs-select-io-multiplexing-kqueue-iocp/) measured (0.12 µs `epoll_wait` at 1,000 idle fds versus 64.50 µs for `poll`). The two articles use the same host, so the numbers are directly comparable.

This is also why systemd's `sd-event` library is built exactly on this trio: `timerfd` for timers, `signalfd` for signals, `pidfd` for child supervision, all polled from one `epoll` set. If you are rolling your own loop, the same composition is a reasonable template — and `sd-event` is worth reading before you write it.

## Operational Traps

**1. A read loop on eventfd dies on the second iteration.** My first probe did `for (i < 200000) read(efd, ...)` after 200,000 writes and aborted with `read: Resource temporarily unavailable` on iteration two, because the first read had drained everything. If you need per-unit accounting, set `EFD_SEMAPHORE`; if you need "some work exists", read once and accept coalescing.

**2. `write()` must be exactly 8 bytes.** A zero-length write returns `EINVAL` (22), not `EAGAIN`. Passing a `uint32_t` on the stack with `sizeof(v)` where `v` is 4 bytes is the classic form of this bug — it compiles cleanly.

**3. Counter overflow and empty read share one errno.** Both return `EAGAIN` in non-blocking mode. A blocking `eventfd` will instead block forever once the counter is at `UINT64_MAX-1`, which looks like a deadlock with no error path.

**4. signalfd requires blocking the signal in *every* thread.** `sigprocmask` in the main thread does nothing for a signal delivered to a worker thread that has the signal unblocked. `pthread_sigmask` before creating threads, or block in the thread's start routine, or you will see intermittent signal delivery to the wrong place — plus a default-disposition kill.

**5. A signalfd you never read stays readable.** Signals queue, `poll` keeps reporting `POLLIN`, and `SIGCHLD` in particular coalesces so several child exits can collapse into one queue entry. That is why `pidfd` exists; see the [pidfd and fork-storm measurements](../2026-11-23-pid-thread-exhaustion-fork-storm-diagnosis/) for what an uncollected `SIGCHLD` flood costs.

**6. `timerfd` requires a `read()` to re-arm the level.** If you poll a timerfd and skip the read, the descriptor stays readable and your loop spins at 100% CPU. `EPOLLET` changes the symptom, not the fix.

**7. Cheap descriptors do not fix an expensive lock.** The wakeup path is 209 ns, but a `mutex` that 200 threads contend for is a scheduler problem, not a descriptor problem — see the [futex priority inheritance measurements](../2026-12-18-futex-priority-inheritance-robust-mutex-linux/) for where the real time goes under contention.

## FAQ

**Is eventfd faster than a pipe for wakeups?**
For the write path, yes: 209.6 ns for a write and 428.8 ns for write+read, with no 64 KB buffer to fill and no second descriptor to close. The bigger advantage is semantic — a pipe can fill up and block or return `EAGAIN`, while eventfd coalesces to a counter.

**When should I use EFD_SEMAPHORE?**
When each notification must be counted individually, e.g. a producer/consumer queue where each read must release exactly one unit of work. With the flag, a read returns `1`; without it, the read returns the whole accumulated total.

**Does timerfd with a 1 ms interval actually fire every 1 ms?**
On this host, yes — 1.000 ms average over 1,000 expirations, with a 0.912–1.084 ms spread and zero overrun reads. Under load you will see reads returning values greater than 1; that count is your signal that the loop fell behind.

**Why doesn't my signalfd receive anything?**
Three usual reasons: the signal is not blocked in the thread that receives it, the signal's disposition is `SIG_IGN` (measured: read returns `EAGAIN`), or you are polling a descriptor created from an old mask. `signalfd` reads the mask at creation; changing the mask needs `signalfd(fd, newmask, 0)`.

**Is signalfd mandatory for signal handling in an event loop?**
No. If signals are the only thing a thread waits on, `sigwaitinfo` measured 8% faster (1,063 vs 1,147 ns) and uses no descriptor. Use signalfd when signals must share a loop with sockets and timers; use sigwaitinfo for a dedicated thread.

**Can I use these three together with epoll?**
Yes — all three are pollable descriptors and work as normal epoll members. `sd-event` in systemd is built on that composition, and it is the reference to read if you want to see a production-grade loop using exactly this set.

**Do these work inside containers?**
Yes. They are ordinary syscalls and are not gated by any capability; container runtimes use them internally. Note that `seccomp` filters can block them like any other syscall, so a restrictive profile can turn `eventfd2` into `EPERM` — check the runtime's default profile if a wakeup pattern works on the host but not in the container.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "eventfd vs timerfd vs signalfd in 2026: What Each Linux Event Descriptor Actually Costs",
  "description": "Measured comparison of Linux eventfd, timerfd and signalfd on kernel 6.17: latency in nanoseconds, coalescing behaviour, errno tables and the traps that break event loops.",
  "datePublished": "2026-12-22",
  "dateModified": "2026-12-22",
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
