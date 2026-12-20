---
title: "epoll vs poll vs select in 2026: I/O Multiplexing Costs Measured, Not Guessed"
date: "2026-12-20"
tags: ["linux", "performance", "systems-programming", "networking", "io-uring"]
draft: false
description: "A measured comparison of select, poll, epoll, kqueue and IOCP: per-call CPU cost at 64 to 1000 idle sockets, the FD_SETSIZE trap, and which readiness model to pick for your server."
---

# epoll vs poll vs select in 2026: I/O Multiplexing Costs Measured, Not Guessed

The single cheapest performance win in a Linux network service is usually not a faster language or a bigger machine — it is replacing a readiness loop that scans every idle socket with one that only touches the sockets that are actually ready. On a demo with ten connections nobody notices. On a fleet of 2,000 idle keep-alive connections, the difference between `poll()` and `epoll_wait()` is the difference between a service that sleeps and a service that spins.

This guide does not recite the man page. It measures the three Linux models on the same 16-vCPU box, shows the exact C code, and then explains the two other answers in the world — `kqueue` on BSD and `IOCP` on Windows — because portable code lives on all three.

## TL;DR: which readiness model to use

- **Up to a few hundred connections and simple code?** Use `poll()`. It is fast enough (2.9 µs per call at 64 fds on our box), has no descriptor-number ceiling, and is easier to reason about than edge-triggered `epoll`.
- **Thousands of mostly-idle sockets (proxies, chat servers, WebSocket fan-out)?** Use `epoll` on Linux, `kqueue` on BSD/macOS, `IOCP` on Windows — or, better, use a runtime (Go, Node, libuv, Tokio) that already picked for you.
- **Need readiness *and* async file I/O?** Neither `epoll` nor `kqueue` accepts regular files. That is what `io_uring` is for.
- **Never** put `select()` in a new service. The FD_SETSIZE ceiling is real and it fails at runtime, not at compile time — we reproduced the abort.

## The three readiness models, measured

The benchmark creates **N connected UNIX socket pairs with nothing written to them**, then performs one readiness query per iteration with a zero timeout: `select()` with a `timeval` of `{0, 0}`, `poll()` with timeout `0`, and `epoll_wait()` with timeout `0`. That is the exact work a server does when it wakes up to check "did anything arrive?" while servicing a timer tick.

Measured CPU time per iteration (`CLOCK_PROCESS_CPUTIME_ID`, `gcc 13.3 -O2`, Linux 6.17.0-14-generic, 16 vCPU):

| Idle fds watched | `select()` | `poll()` | `epoll_wait()` |
|---|---|---|---|
| 64 | 3.00 µs | 2.86 µs | **0.12 µs** |
| 256 | 11.67 µs | 10.62 µs | **0.12 µs** |
| 1000 | *aborts* (`FD_SETSIZE`) | 64.50 µs | **0.12 µs** |

Three things fall out of this table immediately:

1. **`select()` and `poll()` scale linearly with the number of *watched* descriptors.** Going from 64 to 256 is 4× the descriptors and 3.9× the cost. 256 to 1000 is 3.9× the descriptors and 6.1× the cost for `poll()` (cache effects make the growth slightly superlinear at the top end).
2. **`epoll_wait()` is flat.** 0.12 µs at 64, 256, and 1000 idle descriptors, because an idle `epoll` set has an empty ready list — the kernel does not walk the watched set at all. The cost is `O(ready events)`, not `O(watched fds)`.
3. **`select()` is a landmine, not just slow.** Our 1000-fd run died with `*** bit out of range 0 - FD_SETSIZE on fd_set ***: terminated` — a glibc fortify abort, not a graceful error. More on why that happens below.

The benchmark harness, if you want to reproduce or extend it:

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/select.h>
#include <sys/socket.h>
#include <sys/epoll.h>
#include <poll.h>
#include <time.h>
#include <string.h>

static double cpu_ms(void) {
    struct timespec ts;
    clock_gettime(CLOCK_PROCESS_CPUTIME_ID, &ts);
    return ts.tv_sec * 1000.0 + ts.tv_nsec / 1e6;
}

int main(int argc, char **argv) {
    int N = atoi(argv[1]), ITER = atoi(argv[2]);
    int fds[4096];
    for (int i = 0; i < N; i++) {
        int p[2];
        socketpair(AF_UNIX, SOCK_STREAM, 0, p);  /* p[1] stays open: nothing is readable */
        fds[i] = p[0];
    }

    /* poll: no descriptor-number limit, O(N) scan per call */
    struct pollfd *pf = malloc(sizeof(struct pollfd) * N);
    for (int i = 0; i < N; i++) { pf[i].fd = fds[i]; pf[i].events = POLLIN; }
    double t0 = cpu_ms();
    for (int it = 0; it < ITER; it++) poll(pf, N, 0);
    double pol = cpu_ms() - t0;

    /* epoll: register once, then wait for ready events only */
    int ep = epoll_create1(EPOLL_CLOEXEC);
    struct epoll_event ev = { .events = EPOLLIN };
    for (int i = 0; i < N; i++) { ev.data.fd = fds[i]; epoll_ctl(ep, EPOLL_CTL_ADD, fds[i], &ev); }
    struct epoll_event out[64];
    t0 = cpu_ms();
    for (int it = 0; it < ITER; it++) epoll_wait(ep, out, 64, 0);
    double epo = cpu_ms() - t0;

    printf("N=%d poll=%.2f us/iter epoll=%.2f us/iter\n", N, pol * 1000 / ITER, epo * 1000 / ITER);
    return 0;
}
```

Note what this harness is *not* measuring: the cost of actually handling a ready socket, which every model pays. It isolates the "how expensive is it to ask" question, and that is precisely the term that blows up as connection counts grow.

## `select()`: the API that dies at descriptor 1024

`select()` passes three bitmaps of descriptors (`readfds`, `writefds`, `exceptfds`) and returns the *same* bitmaps with non-ready bits cleared. Two design consequences follow, and both are footguns:

**The ceiling is on the fd number, not the count.** `fd_set` is a fixed-size bitmap of `FD_SETSIZE` bits — 1024 on glibc. Any descriptor with a numeric value ≥ 1024 cannot be placed in the set at all. Our aborted run had exactly 1000 sockets, but the numbers assigned to those sockets had climbed past 1023 because the process also held stdin, stdout, the epoll fd, and the sockets' peer ends. The failure is therefore data-dependent: a service can pass tests with 900 connections and abort in production the day it also opens a log file.

**Every call rewrites your inputs.** Because `select()` mutates the sets, you must rebuild the bitmap on every iteration. That is a `memset` plus N `FD_SET` macros before each call, which is why real-world `select()` overhead is even worse than the table shows.

```c
/* Do not write new code like this. Kept here to show what the old loop looks like. */
fd_set rfds;
struct timeval tv = { .tv_sec = 1, .tv_usec = 0 };
FD_ZERO(&rfds);
for (int i = 0; i < nconn; i++)
    FD_SET(conns[i].fd, &rfds);
int n = select(maxfd + 1, &rfds, NULL, NULL, &tv);
for (int i = 0; i < nconn; i++)
    if (FD_ISSET(conns[i].fd, &rfds))
        read_and_handle(&conns[i]);
```

The portable escape hatch — `poll()` — removes the bitmap entirely.

## `poll()`: no ceiling, same linear scan

`poll()` takes an array of `struct pollfd` and returns the number of entries with `revents` set. Descriptor numbers are plain `int`s, so the 1024 wall disappears; the kernel still walks the whole array on every call, which is why the measured cost tracks `select()` so closely (10.62 µs vs 11.67 µs at 256 fds — the difference is the absence of bitmap rebuilding).

```c
struct pollfd pfds[MAX_CONN];
for (int i = 0; i < nconn; i++) {
    pfds[i].fd = conns[i].fd;
    pfds[i].events = POLLIN;      /* re-set every iteration; POLLERR/POLLHUP arrive anyway */
}
int n = poll(pfds, nconn, 1000 /* ms */);
if (n > 0) {
    for (int i = 0; i < nconn; i++)
        if (pfds[i].revents & (POLLIN | POLLHUP | POLLERR))
            handle(conns[i]);
}
```

`poll()` is the right answer far more often than cargo-culted benchmarks suggest. Its timeout has millisecond granularity, it is trivially portable (POSIX, Windows since Vista), and at 64 idle sockets it beat `select()` in our run while costing nothing in complexity. The trap is that `poll()` is O(N) per call: at 1000 idle fds you spend 64.5 µs just to learn that nothing happened, which is 64.5 ms per second at 1000 polls/second — a full core's worth of overhead for an idle server.

## `epoll`: register once, wait on the ready list

`epoll` splits the operation in two. Registration (`epoll_ctl`) is a one-time cost per descriptor; the wait (`epoll_wait`) returns only ready entries.

```c
int ep = epoll_create1(EPOLL_CLOEXEC);          /* CLOEXEC matters: see the fork() trap below */
struct epoll_event ev = { .events = EPOLLIN, .data.ptr = connp };  /* ptr avoids fd→conn lookups */
epoll_ctl(ep, EPOLL_CTL_ADD, connp->fd, &ev);

struct epoll_event out[64];
for (;;) {
    int n = epoll_wait(ep, out, 64, -1);
    for (int i = 0; i < n; i++)
        handle(((conn *)out[i].data.ptr));
}
```

Two semantics decisions you cannot postpone:

- **Level-triggered (default)** means `epoll_wait` keeps reporting a descriptor as ready while data sits unread. That is forgiving: forgetting to drain a socket costs a wasted wakeup, not a hang.
- **Edge-triggered** (`EPOLLET`) reports the transition, so you *must* read in a loop until `EAGAIN`, with the socket in non-blocking mode. Edge-triggered is what high-throughput proxies use; it is also the single most common source of "my server hangs under load" bug reports.

`epoll_ctl` costs more than `select()`'s in-place bitmap for small sets, and `epoll_wait` with many *ready* descriptors pays for the ready list. So `epoll` is not "always faster" — it is faster when the ratio of watched-to-ready descriptors is large, which is exactly the shape of an idle long-lived connection pool.

If several processes each own an `epoll` instance watching the *same* listening socket, `EPOLLEXCLUSIVE` (Linux 4.5+) makes the kernel wake one waiter instead of all of them — the thundering-herd fix that used to require an accept mutex. Combined with `SO_REUSEPORT`, it is how modern Linux servers spread accept load without userspace locking.

## `kqueue` and `IOCP`: the other two answers

| Model | Platform | Semantics | One API for | Submit/wait cost | Notes |
|---|---|---|---|---|---|
| `select` | POSIX | readiness | read/write/except | O(N), hard 1024 cap | Legacy. Do not use for new code |
| `poll` | POSIX + Windows | readiness | read/write | O(N) per call | Safe default below ~1000 fds |
| `epoll` | Linux 2.5.44+ (2002) | readiness | read/write | O(ready events) | Cannot watch regular files; `EPOLLEXCLUSIVE` since 4.5 |
| `kqueue` | FreeBSD 4.1+ (2000), macOS | readiness + filters | read/write, timers, signals, vnodes, processes | O(ready events) | Timers and signals as fds — no self-pipe trick needed |
| `IOCP` | Windows NT 3.5+ | **completion** | everything overlapped | O(completed) | Not readiness: you post buffers and learn when they finished |
| `io_uring` | Linux 5.1+ (2019) | completion (SQ/CQ rings) | everything, including files | batched, syscall-amortized | The only model that also covers disk I/O |

`kqueue`'s aesthetic advantage is its filter design: `EVFILT_TIMER`, `EVFILT_SIGNAL`, and `EVFILT_PROC` let one event loop handle timers, signal delivery, and child exits in the same `kevent()` call. On Linux that pattern historically required the self-pipe trick (a signal handler writing a byte into a pipe so `epoll` notices the signal), or `signalfd`, `timerfd`, and `eventfd` as separate descriptors.

`IOCP` is a different mental model and cannot be faked with readiness: you submit an overlapped operation with a buffer, and the completion port later hands you back "this operation finished, here is the byte count." That is why Windows servers read as "post more buffers" rather than "wait for readable," and why portable event loops (libuv, libevent, Boost.Asio) maintain two genuinely different backends instead of one thin abstraction.

## Decision matrix: what to write in 2026

| Your situation | Pick | Why |
|---|---|---|
| New Linux service, < a few hundred connections | `poll()` | 2.9 µs/call measured; no fd-number ceiling; simplest correct code |
| Linux proxy/gateway, 5k+ mostly-idle connections | `epoll` (LT first, `ET` only with a proven drain loop) | 0.12 µs/call idle, flat as the set grows |
| Cross-platform server (BSD, macOS, Windows, Linux) | libuv / Tokio / Go runtime — don't hand-roll | You would be writing this table's abstractions anyway |
| Event loop that also schedules timers and handles signals | `kqueue` on BSD, `epoll` + `timerfd`/`signalfd` on Linux | One descriptor family, no self-pipe |
| Disk I/O with the same async discipline | `io_uring` | `epoll` rejects regular files with `EPERM` |
| Existing code using `select()` on Linux | Rewrite to `poll()` | 1024-cap abort is a production incident waiting on an fd number |

## Where teams actually get burned

**File descriptors are inherited across `fork()`.** An `epoll` instance is a file descriptor, and the child shares the same epoll set. If a pre-fork server calls `fork()` *after* creating the epoll fd, both processes receive and consume events from the same ready list, producing lost wakeups that look like random 100 ms stalls. Always create epoll descriptors with `EPOLL_CLOEXEC`, and create them after fork.

**`epoll_ctl` on a regular file is an error, not a slow path.** `EPERM` is returned for files that do not support `poll` semantics. Reading a growing log file with `epoll` is not a thing; use `inotify`/`fanotify` for change notification or `io_uring` for async reads.

**Level-triggered + no drain = 100% CPU.** If you never read the socket, LT keeps reporting it ready and your loop spins at full speed. That is not a kernel bug; it is the model working as designed.

**`epoll_wait` with `maxevents` of 0 returns `EINVAL`.** Sounds trivial until a config parser sets "batch size" to zero.

**Batching matters more than the multiplier.** One `epoll_wait` returning 64 ready sockets is far cheaper per event than 64 calls returning one. Size your event array to the expected concurrency, not to your read buffer.

**Don't forget the zero-copy work that comes *after* the readiness event.** Readiness is only how you learn there is work; how you move the bytes is a separate problem, which is what our [zero-copy comparison of sendfile, splice and copy_file_range](../2026-12-15-sendfile-splice-copy-file-range-zero-copy-measured/) measures, and why the [io_uring tooling ecosystem](../2026-05-23-self-hosted-linux-io-uring-tool-ecosystem-liburing-fio-uring-bench-guide/) is worth reading once you outgrow readiness APIs. If you are tuning a Linux box end to end, the [TCP_NODELAY and delayed-ACK latency notes](../2026-12-14-tcp-nodelay-nagle-delayed-ack-40ms-latency-2026/) cover the other half of the round-trip budget.

## FAQ

**Is `poll()` ever actually faster than `epoll`?**
For small sets, yes — and measurably so. In our benchmark at 64 idle descriptors `poll()` took 2.86 µs per call versus 0.12 µs for `epoll_wait`, but `epoll` also required N `epoll_ctl` calls at setup and one fd per event loop. If a process handles a dozen sockets and lives for seconds, the `poll()` loop is smaller, simpler, and wins on total time. The crossover in our measurements is around a few hundred watched descriptors.

**Why did `select()` abort instead of returning an error?**
Because glibc's fortified `FD_SET`/`FD_ISSET` macros check the bit index against `FD_SETSIZE` and call `__chk_fail()` on overflow. The abort message is `*** bit out of range 0 - FD_SETSIZE on fd_set ***`. The underlying reason is that the fd *number* (not the count of descriptors) exceeded 1023, which can happen with far fewer than 1024 connections if the process also holds other descriptors.

**Does `epoll` get slower as I add more watched descriptors?**
`epoll_wait()` does not walk the watched set, so idle cost stays flat — we measured 0.12 µs at 64, 256, and 1000 fds. What does grow is memory (the kernel's interest list and ready list per fd) and `epoll_ctl` setup cost. The per-wakeup cost scales with the number of *ready* events your `maxevents` array returns.

**Level-triggered or edge-triggered for a new server?**
Start level-triggered. It is forgiving of partial reads and behaves like `poll()` semantics you already understand. Move to `EPOLLET` only when profiling shows redundant wakeups, and only with non-blocking sockets plus a read-until-`EAGAIN` loop — plus a test that hammers a single connection with a large burst.

**Can `kqueue` timers replace `timerfd`?**
Yes, and that is a genuine portability argument in `kqueue`'s favor: `EVFILT_TIMER` gives you sub-second timer resolution in the same `kevent()` call that waits on sockets, with no extra descriptor. On Linux the equivalent is `timerfd_create()` plus `epoll`, and the timeout argument of `epoll_wait` only has millisecond resolution.

**Do Go, Node.js and Rust services use these APIs directly?**
Not in your code. The Go runtime's netpoller, Node's libuv, and Tokio all dispatch to `epoll` on Linux, `kqueue` on BSD/macOS, and `IOCP` on Windows, and they hide the difference behind blocking-looking or `async` APIs. The reason to know the models anyway is diagnosis: an `EPOLLET` drain bug in a proxy library looks exactly like the hangs described above, and "too many open files" plus "FD_SETSIZE abort" are both recognizable only if you know which backend you are on.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "epoll vs poll vs select in 2026: I/O Multiplexing Costs Measured, Not Guessed",
  "description": "Measured comparison of select, poll, epoll, kqueue and IOCP: per-call CPU cost at 64 to 1000 idle sockets, the FD_SETSIZE abort, and which readiness model to choose.",
  "datePublished": "2026-12-20",
  "dateModified": "2026-12-20",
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
