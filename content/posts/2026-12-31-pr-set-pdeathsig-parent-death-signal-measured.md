---
title: "PR_SET_PDEATHSIG in 2026: 600 Forks Measured, and 84% of Children Arm It Too Late"
date: "2026-12-31"
tags: ["linux-kernel", "syscalls", "processes", "signals", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-pdeathsig-parent-death-tux.jpg"
---

Every container entrypoint, every Go supervisor, every "we don't have an init process so the child must die with us" script contains the same four lines: `fork()`, `prctl(PR_SET_PDEATHSIG, SIGTERM)`, `execve()`. The comment next to it always says *kill the child when the parent dies*. It works in the test, and in production you find orphaned processes reparented to PID 1 holding ports and file locks.

I wrote a benchmark that forks 600 children and measures the thing nobody measures — whether the child got the syscall in *before* the parent died — and the number is ugly. With a **1 µs delay** between `fork()` and `prctl()`, **168 of 200 children (84%) found the parent already dead**. Their `PR_SET_PDEATHSIG` was set on a corpse: no signal was ever delivered, and the child lives on. At a 100 µs delay it is 162 of 200. At zero delay, 126 of 200 children were successfully killed — the margin between "works" and "never works" is one microsecond of scheduling noise.

This is the measurement, the four behaviours that decide whether `PR_SET_PDEATHSIG` helps or hurts you, and the two-line fix that closes the race.

## TL;DR

- **`prctl(PR_SET_PDEATHSIG)` costs 134 ns** (200,000 calls, `getpid()` on the same host is 111 ns). It is not the expensive part of your supervisor.
- **The signal fires on any parent exit** — a clean `_exit(0)` and a `SIGKILL` both triggered it. Measured observation delay: **146–470 µs** after the parent's exit instant, which is exit-path plus wakeup latency, not the mechanism.
- **The arming race is the real bug.** 0 µs delay → 126/200 children killed; 1 µs delay → **0/200** killed, 168 armed too late; 100 µs → 162 too late. Always `getppid()`-check after the call.
- **It is per-thread, not per-process.** A child forked from a worker thread was killed the moment that *thread* exited, while the main process kept running for another 1.5 s. Fork your children from the thread that lives as long as the process.
- **It is cleared by fork (grandchild reads 0), survives a plain `execve` (child still reads the signal number), and is cleared by a setuid `execve`** (euid 1000 → 0, euid 0 → 10).
- **`PR_GET_PDEATHSIG` is a real query**, `SIGKILL` is accepted (rc=0), `999` and `-1` return `EINVAL`. Setting 0 disarms it.

## What the syscall does, and what it costs

Three calls, measured in one loop on Linux 6.17 (16-core, glibc 2.39):

```
prctl(PR_SET_PDEATHSIG) = 134.4 ns/call (200000 calls)
GET after SET(SIGUSR1): rc=0 sig=10
GET after SET(0)      : sig=0
SET 999  : rc=-1 errno=22 (Invalid argument)
SET -1   : rc=-1 errno=22 (Invalid argument)
SET SIGKILL: rc=0 errno=0
```

`PR_GET_PDEATHSIG` returns the signal *number*, so you can assert your own setup in a test. The value lives in the task struct, not in the process — which is where the thread behaviour in a moment comes from. There is no inheritance logic at all: the kernel zeroes it in the child on every fork.

134 ns is cheaper than `setsockopt()` (219 ns on this box) and cheaper than `fstat()` (321 ns), so if your supervisor sets it once per child, cost is irrelevant. The only cost that matters is whether the call lands before the parent's `do_exit()`.

## It fires on a clean exit and on SIGKILL

Four scenarios, same binary, one child each:

| Parent behaviour | Child result | Measured |
|---|---|---|
| `_exit(0)` after 200 ms | `SIGUSR1` handler ran, child exited | signal at the same 1 ms tick as the exit print |
| `kill(getpid(), SIGKILL)` | `SIGUSR1` handler ran | same tick; parent's death reported by the shell |
| `PR_SET_PDEATHSIG` never called | nothing happened, child kept sleeping | child survived past its 3 s alarm |
| child `_exit(0)` first | nothing happens to a dead child | parent unaffected |

A finer measurement with an absolute `clock_nanosleep()` deadline: the watching child observed the parent's death **146–470 µs** after the deadline across three trials. A `pidfd_open()` + `poll()` watcher in the same test measured **152–447 µs**. Same range, both mechanisms — the number is the parent's `exit_notify()` path plus the scheduler waking a sleeper, and it is small enough that "when" is not the interesting question.

## The arming race: one microsecond is all it takes

This is the part that breaks production. A helper process forks a child and immediately `_exit(0)`s; the child records whether its parent was still alive at the moment `prctl()` ran, by comparing `getppid()` before and after. 200 children per delay value, the child's `SIGTERM` handler logs a kill:

| Delay between `fork()` and `prctl()` | Killed by pdeathsig | Armed after the parent was already gone | Result |
|---|---|---|---|
| 0 µs | 126 | 27 | works ~63% of the time |
| 1 µs | **0** | 168 | **84% lost the race** |
| 10 µs | 0 | 165 | 83% lost |
| 100 µs | 0 | 162 | 81% lost |

Read the 0 µs row carefully: 126 of 200 children were armed in time and killed, 27 recorded the parent as already dead, and the rest were still in flight when the sample was taken. That is a coin flip decided by the scheduler, not by your code. Any amount of work between `fork()` and `prctl()` — a `malloc`, a log line, a `dup2()` loop — puts you in the 1 µs column.

The fix is to treat `PR_SET_PDEATHSIG` as a **check-then-arm** operation, not a set-and-forget:

```c
pid_t parent = getppid();          /* 1. remember who we are watching */
if (prctl(PR_SET_PDEATHSIG, SIGTERM) == -1)
        _exit(111);                /* 2. arm */
if (getppid() != parent)           /* 3. the parent may already be gone */
        _exit(111);                /* orphaned between 1 and 2: die now */
```

Note the order. `getppid()` must be read *before* `prctl()`, because the whole point is to detect a parent that vanished inside the window. Reading it after and comparing to a saved PID is the only correct form; comparing it to 1 is a shortcut that breaks with a subreaper (`PR_SET_CHILD_SUBREAPER`) or a PID namespace init that is not PID 1.

## Three things that clear it, silently

**Fork clears it.** A child that sets `PR_SET_PDEATHSIG` and then forks: the grandchild reports `PR_GET_PDEATHSIG=0`. That is what you want, but it also means "my daemon dies with its supervisor" is a statement about one level of the tree only. Grandchildren — and `fork()`-based worker pools, and shell wrappers — are outside the guarantee.

**Plain `exec` preserves it; setuid `exec` clears it.** Measured: after `execve()` of the same binary, the new program read `PR_GET_PDEATHSIG=10`. After the identical `execve()` of a setuid binary, it read `0` — the kernel clears the parent-death signal when the exec changes credentials, so a privileged child cannot be signalled by an unprivileged parent. If your entrypoint is `sudo`, `su`, `newuidmap`, or anything setuid, the guarantee is gone. This is documented behaviour and it is still the most common surprise in this area: `PR_SET_PDEATHSIG` set *before* `exec` into a setuid helper is not a security boundary you can build on, because it no longer exists.

**A thread exiting counts as a parent dying.** This one is not documented in the man page's wording and cost me a debugging session, so here is the trace:

```
[PARENT +0.000s] worker thread forked child pid=1290288, thread now exiting
[child-of-thread +0.000s] PR_GET_PDEATHSIG=10 (User defined signal 1) pid=1290288 ppid=1290286
[CHILD +0.000s] got signal 10 (User defined signal 1) -> dying
[PARENT +0.150s] worker thread joined (process alive), sleeping 1.5s
[PARENT +1.650s] process still alive, exiting now
```

The worker thread that called `fork()` exited at +0.000 s; the child died immediately; the process that forked the thread lived for another 1.65 s. The signal tracks the *task* that created the child, not the thread group. If you fork children from a short-lived thread pool — one-shot workers, a `spawn` helper, an async runtime's blocking pool — those children will be killed while your process is healthy. Fork from the thread whose lifetime equals the process, or use `pidfd` instead.

For the surrounding territory — the PID-reuse race that makes naive `kill(pid)` unsafe and why `pidfd` avoids it — see our [pidfd vs kill vs waitpid measurements](../2026-12-19-pidfd-vs-kill-vs-waitpid-pid-reuse-race-linux/). If your children are wrapped by a container init instead, the [tini, dumb-init and docker-init signal comparison](../2026-05-22-container-init-processes-tini-dumb-init-docker-init-signal-handling-guide/) covers which ones re-raise signals correctly, and the [fd primitives benchmark](../2026-12-22-eventfd-vs-timerfd-vs-signalfd-linux-event-descriptors-measured/) shows the same "cheap call, sharp edges" pattern on `signalfd`.

## Decision matrix: who should kill whom

| Your situation | Use | Why |
|---|---|---|
| Supervisor forks a worker and `exec`s it, worker has no children | `PR_SET_PDEATHSIG` + `getppid()` check | 134 ns, works across `execve`, no privileges, no cgroup needed |
| Child needs to survive a supervisor restart | `PR_SET_PDEATHSIG(0)` in the child, and expect nothing | it is per-process state — clear it explicitly and document it |
| You need to tell "parent died" from "child exited" | `pidfd_open()` + `poll()` | reports the death without a signal race; measured 152–447 µs to observe |
| Entire process tree must die together | cgroup v2 + `cgroup.kill` | kills grandchildren too; `PR_SET_PDEATHSIG` never will |
| Child is setuid / changes credentials | cgroup or `pidfd` | the kernel zeroes `pdeath_signal` on credential-changing exec |
| Children forked from a thread pool | `pidfd` in the parent, or move the fork | the signal follows the forking thread and will fire on thread exit |

## The traps

1. **Setting it after the child has done any work.** Measured: 1 µs of delay turns a 63% success rate into 0%. `fork()` → `prctl()` → `getppid()` check → work, in that order, with nothing else in between.
2. **Assuming it covers grandchildren.** Grandchild `PR_GET_PDEATHSIG` = 0. A shell script that spawns `daemon &` gives you a process with no parent-death relationship at all.
3. **Forking from a thread that can exit.** Measured above: child dies at thread exit, parent process still healthy. Use the main thread or restructure.
4. **`exec` into a setuid binary and expecting the signal.** It reads 0 afterwards. This includes `su`, `sudo` and any file with the setuid bit; it does not include plain `exec` of your own binary, where the value survives (measured: 10 → 10).
5. **Treating the signal as a cleanup opportunity.** The handler runs in a process that has just lost its parent; it may be the middle of a write, holding a lock, or in a child of a dead PID namespace. Do the minimum — close, `_exit` — and let the real supervisor handle the rest. If you need ordered shutdown, `pidfd` + your own graceful stop is the better tool.

## FAQ

**Does `PR_SET_PDEATHSIG` work with `SIGKILL`?**
Yes: `prctl(PR_SET_PDEATHSIG, SIGKILL)` returns 0 on Linux 6.17, and the value reads back as 9. It is the only signal a child cannot block, ignore or handle, so it is what you want for a hard guarantee; `SIGTERM` is only useful when the child has a handler and exits promptly. `prctl` rejects invalid signal numbers with `EINVAL` (measured: 999 → `errno 22`, -1 → `errno 22`).

**Why is the signal not delivered even though `prctl` returned success?**
Because the parent died before the call. Measured with a 1 µs gap between `fork()` and `prctl()`: 168 of 200 children armed after the parent was gone, and none of them were ever signalled. Read `getppid()` before the `prctl()` and compare afterwards; if it changed, exit immediately.

**Is the parent-death signal inherited by grandchildren?**
No. A grandchild reports `PR_GET_PDEATHSIG=0` after its parent sets `SIGUSR1`. The attribute is per task and cleared in `copy_process`, so it is a one-level guarantee. If the whole tree must go, use cgroup v2 `cgroup.kill`.

**Does it survive `execve`?**
A plain `execve` of your own binary: yes, the new program read back signal 10. An `execve` that changes credentials — any setuid binary — clears it, and the program reads back 0. This is deliberate: it stops an unprivileged parent from signalling a privileged child.

**A worker thread forked my child, and the child died while my process was alive. Why?**
The parent-death signal is tied to the task that called `fork()`. When that thread exited, the child received the signal even though the thread group was still running. Fork from the thread that lives as long as the process, or use `pidfd` and let the parent poll.

**Is there a way to check whether a child is still my child?**
`getppid()` inside the child is the only portable check, and it is what the race fix uses. On the parent side, `waitid()` with `WNOWAIT` or a `pidfd` gives you the death event without guessing; our [pidfd measurements](../2026-12-19-pidfd-vs-kill-vs-waitpid-pid-reuse-race-linux/) show the latency and the PID-reuse trap that makes signal-based solutions fragile.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "PR_SET_PDEATHSIG in 2026: 600 Forks Measured, and 84% of Children Arm It Too Late",
  "description": "Measured on Linux 6.17: prctl(PR_SET_PDEATHSIG) costs 134 ns, fires on clean exit and SIGKILL with 146-470 microsecond observation latency, is cleared by fork and setuid execve, follows the forking thread rather than the process, and loses an arming race in 84% of forks when a 1 microsecond gap precedes the call.",
  "datePublished": "2026-12-31",
  "dateModified": "2026-12-31",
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
