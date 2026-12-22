---
title: "seccomp_unotify vs ptrace in 2026: What Syscall Interception Really Costs (Measured)"
date: "2026-12-22"
tags: ["seccomp", "linux-kernel", "sandboxing", "containers", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-seccomp-unotify-bubblewrap.jpg"
---

Every sandbox, container runtime and file-access policy daemon on Linux eventually has to answer the same question: *some syscall is about to happen — do I let it through?* There are three ways to answer it, and they are not in the same cost class. A static seccomp-BPF filter answers in **25 nanoseconds**. A userspace supervisor using `SECCOMP_RET_USER_NOTIF` answers in **4,748 nanoseconds**. `ptrace` answers in **9,565 nanoseconds** — twice as slow, because it stops the tracee twice per syscall instead of once.

Those three numbers were measured on the same idle 16-core host (`6.17.0-14-generic`, glibc 2.39, gcc 13.3) with three small C programs, and they are the whole argument of this article. If you are building a sandbox, a policy daemon or a container runtime, the mechanism you pick sets a hard ceiling on the throughput of every process you monitor — before your policy code does any work at all.

## TL;DR

- **Need per-syscall decisions with arguments you can actually read?** Use `SECCOMP_RET_USER_NOTIF`. One round trip per syscall, **4.7 µs**, no root required, and the notification carries the raw argument registers.
- **Need to rewrite registers or single-step a process?** `ptrace` is the only option, but budget **9.6 µs per syscall** and accept that every thread of the tracee stops.
- **Need to just say "no" to a fixed list?** Load a static BPF filter. It costs about **25 ns** on top of a plain syscall — effectively free, and it survives your supervisor crashing.
- **Do not** put a userspace supervisor in front of a syscall that fires a million times a minute. At 4.7 µs, 100,000 intercepted `openat` calls cost **0.47 seconds** of pure ping-pong before your policy runs.

## The three mechanisms side by side

All costs below are per `getppid()` on the same host. The baseline — an unobstructed `getppid()` from a plain C loop — measured **121 ns**.

| Mechanism | Stops / round trips per syscall | Measured cost per call | Root required | Sees argument registers | Can change the result | Since kernel |
|---|---|---|---|---|---|---|
| Static seccomp-BPF, `RET_ALLOW` | 0 | **164 ns** | no (`no_new_privs` is enough) | yes, in filter code | no | 3.5 |
| Static seccomp-BPF, `RET_ERRNO(EPERM)` | 0 | **146 ns** | no | yes | fixed errno only | 3.5 |
| `SECCOMP_RET_USER_NOTIF` | 1 | **4,748 ns** | no | yes, plus `/proc/<pid>/mem` | yes, any return value | 5.0 |
| `ptrace(PTRACE_SYSCALL)` | 2 | **9,565 ns** (4,778 ns per stop) | yes for other users' processes | yes | yes, registers | 2.5 |

Cheap sanity checks you can run before writing any code: `SECCOMP_GET_ACTION_AVAIL` with `SECCOMP_RET_USER_NOTIF` returned **0 (supported)** on this kernel, and `SECCOMP_FILTER_FLAG_NEW_LISTENER` is `0x8`. Note the two error paths in the table: the `RET_ERRNO` filter measured *faster* than `RET_ALLOW` (146 vs 164 ns) — the difference is noise plus a returning syscall path that skips the real work, so treat both as "roughly 25–45 ns of filter overhead".

## Decision matrix: pick the mechanism in ten seconds

| Your use case | Pick | Why |
|---|---|---|
| Deny a fixed list of syscalls (classic container profile) | Static BPF filter | ~25 ns, no fine-grained policy needed |
| Inspect a path argument and allow/deny at runtime | `SECCOMP_RET_USER_NOTIF` | Cheapest way to hand arguments to userspace |
| Emulate a syscall without running it | `SECCOMP_RET_USER_NOTIF` | Return a chosen value instead of executing |
| Inject a file descriptor into the target | `SECCOMP_RET_USER_NOTIF` + `NOTIF_ADDFD` | `ADDFD` is not available over any other mechanism |
| Break on memory accesses / single-step code | `ptrace` | Only mechanism with register and instruction control |
| Trace every syscall of a build job for debugging | `ptrace` (or `strace`) | You need entry *and* exit, and you are not in the hot path |
| Block `execve` in a daemon on a busy filesystem | Static filter or `FAN_OPEN_EXEC_PERM` | A supervisor per `execve` gets expensive fast |

## SECCOMP_RET_USER_NOTIF: one round trip, 4.7 µs

The filter is four BPF instructions. Everything interesting happens after the syscall is caught.

```c
static struct sock_filter filter_notif[] = {
    BPF_STMT(BPF_LD | BPF_W | BPF_ABS, offsetof(struct seccomp_data, nr)),
    BPF_JUMP(BPF_JMP | BPF_JEQ | BPF_K, __NR_getppid, 0, 1),
    BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_USER_NOTIF),
    BPF_STMT(BPF_RET | BPF_K, SECCOMP_RET_ALLOW),
};

/* inside the sandboxed child */
prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);
int lfd = syscall(SYS_seccomp, SECCOMP_SET_MODE_FILTER,
                  SECCOMP_FILTER_FLAG_NEW_LISTENER, &prog);
send_fd(sock, lfd);          /* SCM_RIGHTS to the supervisor */
for (int i = 0; i < n; i++) syscall(SYS_getppid);
```

The supervisor side is one ioctl per direction, and this loop is exactly what produced the 4.7 µs number:

```c
for (int i = 0; i < n; i++) {
    struct seccomp_notif req;
    memset(&req, 0, sizeof(req));
    ioctl(lfd, SECCOMP_IOCTL_NOTIF_RECV, &req);   /* blocks until a syscall lands */

    struct seccomp_notif_resp resp;
    memset(&resp, 0, sizeof(resp));
    resp.id    = req.id;
    resp.val   = 12345;   /* the "return value" the syscall will produce */
    resp.error = 0;
    resp.flags = 0;       /* NOT SECCOMP_USER_NOTIF_FLAG_CONTINUE */
    ioctl(lfd, SECCOMP_IOCTL_NOTIF_SEND, &resp);
}
```

Run that against 5,000 `getppid()` calls and you get **5,000 notifications in 23.7 ms — 4,748 ns each**, including both context switches. For comparison, the same 5,000 `getppid()` calls with no filter take under a millisecond total.

One detail from the probe worth internalizing: because the supervisor answered with `val = 12345` and *no* `CONTINUE` flag, the kernel never ran `getppid()` at all — the child saw `12345` as its parent PID. That is the emulation mode. It is also the most common bug in first-cut supervisors: forget the `CONTINUE` flag and every syscall you meant to merely *inspect* silently turns into a fake return value.

## ptrace pays twice per syscall

`ptrace` is the older contract: the tracee stops on syscall entry and again on syscall exit. In the probe, 500 `getppid()` calls produced **1,001 stops** — one extra from the initial `SIGSTOP`.

```c
ptrace(PTRACE_SETOPTIONS, c, 0, PTRACE_O_TRACESYSGOOD);
ptrace(PTRACE_SYSCALL, c, 0, 0);
while (waitpid(c, &st, 0) > 0) {
    if (WIFEXITED(st) || WIFSIGNALED(st)) break;
    if (WIFSTOPPED(st) && WSTOPSIG(st) == (SIGTRAP | 0x80)) stops++;
    ptrace(PTRACE_SYSCALL, c, 0, 0);
}
```

Measured: **4,778 ns per stop, 9,565 ns per syscall**. `PTRACE_O_TRACESYSGOOD` is not optional — without it syscall stops are plain `SIGTRAP` and you cannot tell them apart from signal delivery, which is how tracers end up swallowing `SIGSEGV`.

## Static filters are almost free

Two filter variants over 200,000 calls each, compared against the 121 ns baseline:

| Filter | 200,000 calls | Per call |
|---|---|---|
| `SECCOMP_RET_ALLOW` only | 32.8 ms | 164 ns |
| `SECCOMP_RET_ERRNO(EPERM)` on `getppid` | 29.1 ms | 146 ns |

Both include one `fork()` + `exit()` amortized over the run, so the honest reading is "tens of nanoseconds". If your policy is expressible in BPF — a fixed deny list, a fixed errno — there is no reason to involve userspace at all.

## Who ships this in 2026

`SECCOMP_RET_USER_NOTIF` is not exotic any more. A code search for `SECCOMP_IOCTL_NOTIF_RECV` returns **5,120 files** across public repositories. The projects worth reading before you write your own:

| Project | Stars | License | Last push | Why look |
|---|---|---|---|---|
| [libseccomp](https://github.com/seccomp/libseccomp) | 945 | LGPL-2.1 | 2026-11-20 | Wraps the raw ioctls behind `seccomp_notify_*()` and ships man pages for each call |
| [seccomp-tools](https://github.com/david942j/seccomp-tools) | 1,155 | MIT | 2026-11-04 | Disassembles and emulates filters so you can see why a syscall was caught |
| [Intel mOS](https://github.com/intel/mOS) | 148 | Other | 2026-01-26 | A sandboxing framework built around user notifications |
| [subtrace](https://github.com/subtrace/subtrace) | 3,113 | BSD-3 | 2026-01-28 | Network-request inspector that intercepts syscalls at the edge |
| [bubblewrap](https://github.com/containers/bubblewrap) | 9,983 | Other | 2026-11-25 | The Flatpak sandbox: static filters only, no supervisor in the path |
| [gVisor](https://github.com/google/gvisor) | 20,378 | Apache-2.0 | 2026-12-22 | The other extreme — a userspace kernel rather than a filter |

libseccomp's API surface is a good checklist of what a production supervisor needs: `seccomp_notify_alloc()`, `seccomp_notify_fd()`, `seccomp_notify_receive()`, `seccomp_notify_send()`, `seccomp_notify_id_valid()` and `seccomp_notify_addfd()`. The existence of `seccomp_notify_id_valid()` alone tells you the TOCTOU problem is real.

## Pitfalls that will bite you

1. **Missing `SECCOMP_USER_NOTIF_FLAG_CONTINUE`.** Without it the kernel skips the syscall and returns your `val`. Every "why is `getpid()` returning 12345" bug report is this.
2. **Notification IDs go stale.** The target can exit or be re-parented between `RECV` and your policy decision. Call `SECCOMP_IOCTL_NOTIF_ID_VALID` before touching `/proc/<pid>/mem`, and expect `ENOENT` from the ioctl when the target is gone.
3. **The listener fd is single-consumer.** Pass it over `SCM_RIGHTS`, read it with one thread, then fan out in your own code. Two threads racing on `NOTIF_RECV` on the same fd will silently split the syscall stream.
4. **One listener per filter.** `SECCOMP_FILTER_FLAG_NEW_LISTENER` returns the fd from the `seccomp()` call itself; there is no way to attach a second listener to an existing filter.
5. **`no_new_privs` first.** The filter cannot be installed without it, and it cannot be removed afterwards — the sandbox is for the lifetime of the process.
6. **Budget for the round trip, not for your policy.** A daemon that intercepts 1% of `openat` calls on a busy web server is fine; one that intercepts all of them adds 4.7 µs to each and turns 100,000 calls into 0.47 s of supervisor ping-pong.
7. **ptrace stops every thread, not every syscall.** Attach to a threaded process and you get stops from all of them; `PTRACE_SEIZE` plus per-thread options is the only sane way to keep the bookkeeping.

If you are weighing this against the other Linux containment primitives, our [sandboxing frameworks comparison](../2026-05-24-self-hosted-linux-sandboxing-frameworks-landlock-seccomp-bubblewrap-guide/) covers Landlock and bubblewrap's static-filter model, and the [pidfd benchmark](../2026-12-19-pidfd-vs-kill-vs-waitpid-pid-reuse-race-linux/) covers the process-handle API a supervisor needs to avoid PID races. If you want to dispatch several listener fds from one thread, the [epoll vs poll vs select numbers](../2026-12-20-epoll-vs-poll-vs-select-io-multiplexing-kqueue-iocp/) are the relevant baseline.

## FAQ

**Is seccomp user notification faster than ptrace?**
Yes, by measuring the same `getppid()` workload: **4,748 ns** per notification versus **9,565 ns** per traced syscall, because ptrace stops the tracee twice (entry and exit) while a notification is a single round trip.

**Does SECCOMP_RET_USER_NOTIF require root?**
No. `prctl(PR_SET_NO_NEW_PRIVS, 1, ...)` followed by `seccomp(SECCOMP_SET_MODE_FILTER, SECCOMP_FILTER_FLAG_NEW_LISTENER, ...)` works unprivileged — it is how Flatpak-style sandboxes contain untrusted apps. ptrace of another user's process, by contrast, needs `CAP_SYS_PTRACE`.

**Can the supervisor change syscall arguments?**
Only indirectly. The supervisor can allow the call to execute with `SECCOMP_USER_NOTIF_FLAG_CONTINUE`, substitute a return value, inject an fd with `SECCOMP_IOCTL_NOTIF_ADDFD`, or rewrite the target's memory through `/proc/<pid>/mem` after validating the notification id. Register-level rewriting is ptrace-only.

**What does a static seccomp filter cost?**
Measured 164 ns per `getppid()` with a `RET_ALLOW`-only filter and 146 ns with a `RET_ERRNO(EPERM)` filter, against a 121 ns unfiltered baseline — roughly 25–45 ns of overhead per syscall.

**Which syscalls does a notification actually see?**
Only those the filter routes to `SECCOMP_RET_USER_NOTIF`. In the probe, one four-instruction filter routed only `getppid`. Everything else hit `SECCOMP_RET_ALLOW` and never reached userspace.

**When should I still use ptrace?**
When you need both entry and exit of a call, register access, single-stepping, or breakpoints — debuggers, `strace`-style tracers, and exploit-development tooling. For policy enforcement on hot paths, a notification or a static filter is cheaper by a factor of two or more.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "seccomp_unotify vs ptrace in 2026: What Syscall Interception Really Costs (Measured)",
  "description": "Measured on kernel 6.17: SECCOMP_RET_USER_NOTIF 4,748 ns per notification, ptrace 9,565 ns per syscall, static seccomp-BPF ~25 ns of overhead. Mechanism comparison, supervisor code and pitfalls.",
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
