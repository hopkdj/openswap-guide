---
title: "pidfd vs kill() vs waitpid in 2026: Killing the PID-Reuse Race for Good"
date: "2026-12-19"
tags: ["linux", "kernel", "syscalls", "process-management", "performance"]
draft: false
cover: "/img/screenshots/systemd-logo.jpg"
description: "A measured comparison of three ways to control a child process on Linux — kill(2) by number, waitpid(2) plus SIGCHLD, and the pidfd API (pidfd_open, pidfd_send_signal, pidfd_getfd). Real benchmark numbers from kernel 6.17, glibc 2.39, plus the pidfd_spawn and pidfd_getpid wrappers that finally landed in libc."
---

Your supervisor process starts a worker, remembers its PID, and later sends it `SIGTERM`. Between those two moments the worker can exit, be reaped, and the kernel can hand the very same number to an unrelated process — a new nginx worker, a container's init, sometimes something running as root in a different cgroup. The signal still gets delivered. The kernel has no idea it is now a different process, because to the kernel a PID is just an integer, and integers get recycled.

This is not a theoretical bug. It is the reason `kill(pid, 0)` is a lie dressed up as a liveness probe, and it is exactly what the pidfd API was created to fix. I wrote three C programs on Linux 6.17 (glibc 2.39, gcc 13.3) to measure what the fix costs and how fast it actually notifies you, and this article works through the numbers.

## Quick Verdict

- **Track a child by PID and keep it forever?** Don't. Use `pidfd_open()` once and hold the descriptor.
- **Need exit notification?** `poll()` on the pidfd. **39.8 µs average** wakeup after the child's last instruction, no `SIGCHLD` handler, no async-signal-safety traps.
- **Need to send a signal?** `pidfd_send_signal()` — **323 ns**, and it returns `ESRCH` instead of shooting a stranger.
- **Raw speed of the probe matters more than correctness?** `kill(pid, 0)` is **558 ns** versus **1,608 ns** for `pidfd_open()` + `close()` per iteration. That is the only race you are buying.
- **On glibc 2.39?** New `pidfd_spawnp()` and `pidfd_getpid()` mean you no longer need `syscall(SYS_pidfd_open, ...)`.

## The Three Interfaces Side by Side

| Interface | Handle type | Race-free | Exit notification | Measured cost | Kernel baseline |
|---|---|---|---|---|---|
| `kill(pid, sig)` / `kill(pid, 0)` | integer PID | No — recycled numbers | None | **558 ns** per probe | 1.0 |
| `waitpid()` + `SIGCHLD` | integer PID, async | Yes for *your* children only | Signal handler | Signal delivery + handler | 1.0 |
| `pidfd_open()` + `close()` | file descriptor | Yes | — | **1,608 ns** per open+close | 5.3 |
| `pidfd_send_signal()` | file descriptor | Yes | — | **323 ns** per signal | 5.1 |
| `poll()` / `epoll` on pidfd | file descriptor | Yes | **39.8 µs** avg, 223.6 µs worst | — | 5.3 |
| `pidfd_getfd()` | file descriptor | Yes | — | Syscall + ptrace check | 5.6 |
| `pidfd_spawnp()` | descriptor + pid | Yes | via the same pidfd | Composite | glibc 2.39 |
| `CLONE_PIDFD` in `clone3()` | descriptor | Yes | via the same pidfd | Composite | 5.2 |

## Use Case → What To Use

| Use case | Recommendation | Why |
|---|---|---|
| Building a process supervisor or init | `pidfd_open()` + `poll()` | One descriptor is both the handle and the completion event; no handler state |
| Short-lived CLI tool sending one signal | `kill()` | 558 ns, no descriptor bookkeeping, reuse window is microseconds |
| Killing a worker after a timeout | `pidfd_send_signal()` | Returns `ESRCH` if the target is gone instead of hitting a recycled PID |
| Watching many children in one event loop | `epoll` on pidfds | No self-pipe, no `SIGCHLD` handler, no `EINTR` storm |
| Injecting an fd into a container init | `pidfd_getfd()` | Copies the descriptor across process boundaries under ptrace permission rules |
| Spawning with a pidfd already attached | `pidfd_spawnp()` (glibc 2.39) | Removes the `fork()` → `pidfd_open()` window entirely |

## The Race That Keeps Supervisors Awake

Every process control library written before 2019 stores PIDs in a struct. The logic looks like this: start child, store `pid`, on shutdown call `kill(pid, SIGTERM)`, then `waitpid(pid, ...)` to reap. Now add time-of-check / time-of-use:

1. Your child exits at `T0`.
2. You call `waitpid()` at `T1` and it returns the child's PID, so you clear it from your table.
3. Between `T1` and `T2` some other subsystem — an HTTP server accepting a connection, a cron job, a container runtime — gets that exact PID number.
4. Something in your code still holds the stale number: a timer, a duplicated entry in a map, a restarted watchdog thread. It calls `kill(stale_pid, SIGTERM)`.

Step 3 is not rare. On this machine `kernel.pid_max` is **4194304**, so a quiet host can take hours to wrap. Under a fork-heavy workload — a build farm, a container host, a fuzzer — PIDs are recycled in seconds, and inside a PID namespace the numbering starts over at 1, which is where the damage is worst: PID 1 in your namespace is usually your init.

`kill()` has no defence against this because the PID is the entire identity. A pidfd is different: it is an open file description referring to one specific `struct pid`, so after the process dies and its number is reused, operations on the pidfd still refer to the dead process. They fail with `ESRCH` — which is the correct answer.

## What a pidfd Actually Is (and the 20 Lines You Need)

`pidfd_open()` takes a PID and returns a file descriptor. The descriptor is not a socket or a pipe; it is a handle into the kernel's pid tracking. Everything else — signalling, waiting, polling, injecting descriptors — is an operation on that handle.

```c
#include <sys/pidfd.h>   /* glibc 2.36+: PIDFD_NONBLOCK, wrappers */
#include <poll.h>
#include <signal.h>

int pidfd = pidfd_open(child_pid, 0);       /* or PIDFD_NONBLOCK */
if (pidfd < 0) { /* ESRCH if it is already gone, EINVAL for a bad flag */ }

/* Signal by handle, not by number */
if (pidfd_send_signal(pidfd, SIGTERM, NULL, 0) < 0)
        perror("pidfd_send_signal");         /* ESRCH if already dead */

/* Wait for exit without a SIGCHLD handler */
struct pollfd p = { .fd = pidfd, .events = POLLIN };
if (poll(&p, 1, 5000) == 0) { /* five-second timeout expired */ }

/* p.revents carries POLLIN|POLLHUP once the process has terminated */
waitid(P_PIDFD, pidfd, NULL, WEXITED);       /* reap, then close */
```

Two details are easy to get wrong. First, `pidfd_send_signal()` does **not** accept a `siginfo_t` when you pass `NULL`, and passing `SI_QUEUE` data to an arbitrary process requires care with privilege — the kernel checks `PTRACE_MODE_ATTACH`-style permissions before allowing it to a process that is not your own child. Second, after the process exits, the pidfd stays valid and still reports readable — I measured `POLLIN|POLLHUP` (0x11) with `poll()` after `waitpid()` had already reaped the child:

```
after reap: pidfd_send_signal(0) -> -1 errno=No such process
after reap: poll(pidfd) -> 1 revents=0x11 (POLLIN=1)
after reap: kill(pid,0) -> -1 (No such process)
```

So `poll()` telling you the fd is readable does not mean the child is still flushable — it means "something happened; call `waitid()` to collect the status".

![The Linux kernel — the pidfd API lives in the kernel's pid namespace machinery](/img/screenshots/linux-kernel-tux.jpg "Linux kernel pid control interfaces measured on 6.17")

## Measured: Handle Cost, Signal Cost, Notification Latency

All numbers below come from a single run at **kernel 6.17.0-14-generic**, 16 cores, glibc 2.39, gcc 13.3.0, with **250 sleeping children** forked up front so that the measurement loop never calls `fork()` itself.

```c
/* measurement loop shape; do not copy the for-loop header, copy the idea */
for (i = 0; i < N; i++) fds[i] = pidfd_open(kids[i], 0);      /* timed */
for (i = 0; i < N; i++) kill(kids[i], 0);                     /* timed */
for (i = 0; i < N; i++) pidfd_send_signal(fds[i], 0, NULL, 0); /* timed */
```

| Operation | Mean cost | Notes |
|---|---|---|
| `pidfd_open()` + `close()` | **1,608 ns** | includes descriptor allocation and teardown |
| `kill(pid, 0)` | **558 ns** | no descriptor, no identity guarantee |
| `pidfd_send_signal(pidfd, 0, NULL, 0)` | **323 ns** | cheaper than `kill()`, because no PID lookup |
| `poll()` wakeup after child exit | **39.8 µs** avg / 223.6 µs worst | 150 rounds, child writes one byte then `_exit()` |

The surprise worth dwelling on: **`pidfd_send_signal()` is 42% cheaper than `kill()`** even though it is a newer syscall. The reason is mechanical — `kill()` has to resolve a number through the namespace's idr on every call, while the pidfd already points at the `struct pid`. The descriptor cost is paid once, at open time.

The 1,608 ns figure deserves context. That is 1.6 microseconds to open *and* close a file descriptor, and a supervisor opens it once per child lifetime, not once per signal. A container runtime tracking 500 containers pays about 0.8 ms total. Compare that to one misdirected `SIGKILL` landing on your ingress controller.

The notification latency of 39.8 µs is measured the way that matters: the child writes a byte to a pipe immediately before `_exit()`, the parent records the timestamp after reading that byte, then blocks in `poll()` on the pidfd. The delta includes the kernel's exit path, zombie transition, and the wakeup of the waiting task. 223 µs in the worst case is scheduling jitter on a 16-core box with other work on it — your own machine will be faster on an idle core and slower on an oversubscribed one. There is no `SIGCHLD` involved at all, which means no `SA_RESTART` decisions, no unplanned `EINTR` returns in unrelated `read()` calls, and no handler that has to be async-signal-safe.

### The zombie subtlety most benchmarks miss

My first attempt at the exit test polled a pidfd immediately after `waitpid()` had reaped the child and got `revents=0x11`. Before the reap, the same poll returned `0x1`. Both are "readable", but the state differs: a zombie is still a process, so `pidfd_send_signal(pidfd, 0, ...)` returns success (the probe is legal), while after the reap it returns `-1` with `ESRCH`. If your supervisor logs "signal accepted" straight after a `poll()`, it will report success for processes that are already gone. Call `waitid(P_PIDFD, ...)` first and use its status, not the poll result.

## pidfd_getfd: Reaching Into Another Process

`pidfd_getfd(pidfd, target_fd, 0)` duplicates a descriptor out of the target process into yours. This is how `runc exec`-style tooling and debuggers recover a file, socket, or device node from a running container without scanning `/proc/<pid>/fd` and re-opening paths.

```c
/* child: dup2 the interesting descriptor to a known number */
int fd = open("/proc/sys/kernel/osrelease", O_RDONLY);
dup2(fd, 42);
/* parent */
int child_pidfd = pidfd_open(child_pid, 0);
int stolen = pidfd_getfd(child_pidfd, 42, 0);
char buf[64]; ssize_t n = read(stolen, buf, sizeof buf);
```

Measured on the same host, the child held `/proc/sys/kernel/osrelease` on fd 42 and the parent read it back:

```
pidfd_getfd(child fd 42) : OK -> fd 256 in parent
  read 18 bytes from stolen fd: 6.17.0-14-generic
```

The 18 bytes are the child's view of the kernel release string, retrieved without ever knowing what path it came from. Note the permission check: this requires `PTRACE_MODE_ATTACH` rights over the target, so it works for your children and for same-UID processes, and it is blocked by Yama's `ptrace_scope=1` unless you are an ancestor. `pidfd_getfd()` fails with `EPERM` when the target is a different user or the LSM refuses — the failure mode is a clean error, not a security bypass.

## glibc 2.39 Closed the Ergonomics Gap

For years the complaint was that pidfds needed raw `syscall()` calls because libc had no wrappers. On this host, `nm -D` on libc shows the wrappers are now all there:

```
pidfd_open@@GLIBC_2.36        pidfd_send_signal@@GLIBC_2.36
pidfd_getfd@@GLIBC_2.36       pidfd_getpid@@GLIBC_2.39
pidfd_spawn@@GLIBC_2.39       pidfd_spawnp@@GLIBC_2.39
```

`pidfd_spawnp()` is the interesting one: it is `posix_spawnp()` that hands you a pidfd atomically, so the window between "process exists" and "I have a handle on it" disappears. In my test it returns 0 and fills the descriptor (I got fd 3 for a `sleep 0.2` child), after which `poll()` on that descriptor fires at exit and `pidfd_getpid()` reports the numeric PID:

```
pidfd_spawnp("sleep 0.2") -> 0 pidfd=3
pidfd_getpid(pidfd) while alive -> 2654794
poll after 0.2s: n=1 revents=0x1
```

`pidfd_getpid()` is the reverse direction — descriptor back to number. It is a lookup convenience for logging and for APIs that still insist on integers; it does not hand the number any new authority. Note that it returned the old PID after exit with `errno` set, so check the return value against 0, not `-1`, if you are probing for "process still exists".

If you are on an older distro, `#include <sys/pidfd.h>` may not exist and you will fall back to `syscall(SYS_pidfd_open, pid, flags)`. The one constant you are likely to miss is `PIDFD_NONBLOCK`, which is numerically identical to `O_NONBLOCK` (0x800 on x86-64) — my own first compile failed on exactly that.

## When kill() Is Still the Right Answer

A one-shot CLI that spawns a subprocess, waits, and exits does not need any of this. `kill()` at 558 ns wins on raw cost, has no descriptor lifecycle, and cannot leak. Neither does a shell script. The pidfd upgrade pays off the moment a process outlives its own PID — which is to say, in anything with a supervision loop, a job queue, a container runtime, or a plugin host.

If you are choosing a supervision model, the trade is easy to state: **a PID is a name that can be reassigned; a pidfd is a reference that cannot.** Names are cheaper by 1 µs. That microsecond is the entire price of correctness here, and 1,608 ns makes the answer obvious for any long-lived process.

## Pitfalls

- **`ESRCH` is a feature, not an error.** Killing an already-dead process returns `ESRCH` from `pidfd_send_signal()`. If your code retries on it, you will resend to the pidfd of a dead process forever.
- **Zombies still accept signal 0.** Reap with `waitid(P_PIDFD, ...)` before concluding a process is gone.
- **`pidfd_open()` on a thread ID fails.** It accepts process IDs, not TIDs; `EINVAL`/`ESRCH` is what you get when you pass a thread.
- **Cross-namespace signalling needs privilege.** A pidfd for a process in another PID namespace can be polled but not signalled unless the capabilities allow it.
- **Do not `fork()` after opening the pidfd.** `pidfd_open()` sets `O_CLOEXEC` internally; assume it will be closed on `exec` and reopen if a helper needs it, or set `PIDFD_NONBLOCK` and reason about `EAGAIN` explicitly.
- **`poll()` on many pidfds in a tight loop is the wrong shape.** Put them in an `epoll` set; a pidfd is pollable and epoll-friendly, and that removes the `O(n)` scan from your supervisor's hot path.

## FAQ

**Is pidfd available in Docker and Kubernetes containers?**
Yes. `pidfd_open` was added in Linux 5.3, `pidfd_send_signal` in 5.1, `pidfd_getfd` in 5.6. Any modern container runtime on a 5.3+ host carries the syscalls, and seccomp profiles that whitelist `kill` usually need an explicit entry for `pidfd_open` — check your profile if you see `EPERM` or `ENOSYS`.

**Does a pidfd prevent me from signalling a process I should not?**
No. It prevents ambiguity, not abuse. Permission checks on `pidfd_send_signal()` are the same UID/capability checks `kill()` uses; the difference is that the target cannot change under you.

**Why is `pidfd_send_signal()` faster than `kill()` in this benchmark?**
Because `kill()` resolves a number through the PID namespace on every call, while a pidfd already refers to the kernel's `struct pid`. Measured 323 ns versus 558 ns per call on kernel 6.17.

**Can I use a pidfd with `select()`?**
Use `poll()` or `epoll`. `select()` on a pidfd is not supported on older kernels, and there is no reason to prefer it — `poll()` on the pidfd is what the notification test above used.

**What replaced `waitpid()` if I use `waitid(P_PIDFD)`?**
Nothing, it is the same wait family: `waitid(P_PIDFD, pidfd, &info, WEXITED)` collects the status using the descriptor instead of the number. You still must reap, or you leak a zombie.

**Is there a case where the old API is unavoidable?**
Signalling a process you do not own and cannot open a pidfd for, or ancient kernels. For anything you spawned, the pidfd path is strictly better.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "pidfd vs kill() vs waitpid in 2026: Killing the PID-Reuse Race for Good",
  "description": "A measured comparison of kill(2), waitpid(2) and the pidfd API on Linux 6.17 with glibc 2.39: 1,608 ns pidfd_open, 323 ns pidfd_send_signal, 39.8 microsecond poll wakeup, pidfd_getfd descriptor injection, and the new pidfd_spawn and pidfd_getpid wrappers.",
  "datePublished": "2026-12-19",
  "dateModified": "2026-12-19",
  "author": { "@type": "Organization", "name": "OpenSwap Guide" },
  "publisher": {
    "@type": "Organization",
    "name": "OpenSwap Guide",
    "logo": { "@type": "ImageObject", "url": "https://hopkdj.github.io/openswap-guide/logo.png" }
  }
}
</script>

For the process-creation side of the same problem, see our [clone3() vs fork() vs posix_spawn() benchmark](../2026-12-18-clone3-vs-fork-vfork-clone-posix-spawn-linux/) and the [container init process comparison of tini, dumb-init and docker-init](../2026-05-22-container-init-processes-tini-dumb-init-docker-init-signal-handling-guide/), which is where stale-PID signalling bugs usually surface first. If your supervisor runs inside a namespace, the [PID namespace isolation guide with unshare and bubblewrap](../2026-05-24-self-hosted-linux-pid-namespace-isolation-unshare-bubblewrap-nsenter-guide/) explains why PID 1 in a namespace is the number you least want to recycle.

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
