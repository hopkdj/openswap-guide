---
title: "kcmp() in 2026: 537 ns to Prove Two Processes Share the Same Open File (and Every Path Check Lies)"
date: "2026-12-31"
tags: ["linux-kernel", "syscalls", "filesystem", "benchmarks", "containers"]
draft: false
cover: "/img/screenshots/linux-kcmp-kernel-object-identity-tux.jpg"
---

Your process received a file descriptor over a unix socket. Another process claims it holds "the same file". You want proof. You do what everyone does: `readlink /proc/$PID/fd/$FD`, compare the paths, compare `st_dev` + `st_ino`. Both comparisons are wrong, and the second one is wrong in a way that silently breaks after an `unlink()` or a `rename()` — exactly the situations where you need the answer most.

The kernel has a syscall that answers the real question, and almost nobody uses it: **`kcmp()`**. It does not compare paths or inodes. It compares the **address of the kernel's `struct file`** behind each descriptor, i.e. whether the two descriptors refer to the *same open file description* — the same thing `dup()` and `SCM_RIGHTS` produce and `open()` twice does not.

Measured on this box (16 vCPU Ryzen 7 7840HS, Linux 6.17.0-14-generic, gcc 13.3): **`kcmp(KCMP_FILE)` costs 537 ns**, `kcmp(KCMP_VM)` 459 ns, against **2,019 ns** for a single `readlink(/proc/self/fd/N)` and **321 ns** for `fstat`. It is both the correct answer and roughly **4x cheaper** than the wrong one.

**TL;DR:** if you need to know whether two descriptors share the same *open file description* — after `SCM_RIGHTS`, after `fork()`, across containers being checkpointed — call `kcmp(pid1, pid2, KCMP_FILE, fd1, fd2)` and test `== 0`. Test **only** `== 0`: the non-zero result is a *pointer ordering*, so `1` and `2` both mean "different" and neither is stable across runs. If you need "same path", `kcmp` is the wrong tool — but so is `st_ino`, and `readlink` at least tells you why.

## kcmp vs /proc/PID/fd vs fstat: what each one actually compares

| Approach | What it compares | Measured cost | Survives unlink/rename | Needs privileges | Race-free |
|---|---|---|---|---|---|
| `kcmp(pid1, pt2, KCMP_FILE, fd1, fd2)` | Address of `struct file` (open file description) | **537 ns** | Yes — identity is a pointer | `PTRACE_MODE_READ` on both tasks | Yes, one syscall |
| `readlink /proc/PID/fd/N` | Path string the dentry points at | **2,019 ns** | No — returns `... (deleted)` | Own processes only, or root | No, path can be swapped |
| `fstat()` → `st_dev` + `st_ino` | Inode identity | **321 ns** | **Partially** — inode number survives unlink, but two hard links share it | None | No, inode can be reused after free |
| `KCMP_EPOLL_TFD` | Whether an fd is registered in another task's epoll set | syscall-bound | Yes | same as `kcmp` | Yes |
| `getpid()` (floor reference) | n/a — syscall cost baseline | **111 ns** | n/a | none | n/a |

The row that matters: **`st_dev` + `st_ino` equality is not "same open file"**. Two independent `open()` calls on the same path share the inode (same `st_ino`, same `st_dev`) but *not* the open file description — they have separate file offsets, separate `O_APPEND` state, separate status flags, separate flock owners. That distinction is the entire reason `kcmp` exists.

## Decision matrix

| Use case | Use | Why |
|---|---|---|
| Did the fd I got over `SCM_RIGHTS` duplicate a file the peer still holds open? | `kcmp(KCMP_FILE)` | It is the only check that answers "same open file description" |
| Are these two fds just dup'd copies of the same descriptor? | `kcmp(KCMP_FILE)` → 0 | `dup()` produces the same `struct file`, so the answer is exactly 0 |
| Do both processes have the same path open? | `readlink` both, then compare | `kcmp` deliberately ignores names; it cannot see paths |
| Is this inode still the one I recorded yesterday? | `statx()` + `st_ino`/`st_mtim` | `kcmp` needs a live second task to compare against |
| Is this fd registered in another task's `epoll` set? | `kcmp(KCMP_EPOLL_TFD, fd, &slot)` | No `/proc` view of another task's epoll registrations exists |
| Is the peer still alive and the same process? | `pidfd_open()` + `pidfd` | `kcmp` on a dead or recycled pid returns `ESRCH`, not a stale comparison |

## The type table, with results measured here

`kcmp()` takes a type in `[0, 7]`. Not every type is meaningful on every task — and one of them lies in a way worth knowing about.

| Constant | Value | Compared | Measured result (fork child vs parent) |
|---|---|---|---|
| `KCMP_FILE` | 0 | Open file description | inherited fd → **0**, parent's `dup` → **0**, parent's separate `open()` → **1** |
| `KCMP_VM` | 1 | `mm_struct` (address space) | **2** — child has its own after `fork()` |
| `KCMP_FILES` | 2 | `files_struct` (fd table) | **2** |
| `KCMP_FS` | 3 | `fs_struct` (cwd, umask, root) | **1** — still shared unless `unshare(CLONE_FS)` |
| `KCMP_SIGHAND` | 4 | `sighand_struct` | **2** |
| `KCMP_IO` | 5 | `io_context` (I/O priority + accounting) | **0** — see the trap below |
| `KCMP_SYSVSEM` | 6 | `sysv_sem_undo_list` | not exercised here |
| `KCMP_EPOLL_TFD` | 7 | fd registration in an epoll set | registered → **0**, not registered → **−1/ENOENT (2)** |

Self-comparison results in the same rig: `kcmp(p, p, KCMP_FILE, fd, dup(fd))` = **0**; two separate `open()`s of the same path = **1**; two unrelated files = **2**. Two threads of one process: `VM=0 FILES=0 SIGHAND=0` — because they share every one of those structures by definition.

**`KCMP_IO = 0` after `fork()` is the both-NULL trap.** `io_context` is allocated lazily; a task that never did I/O has `current->io_context == NULL`. Two NULL pointers compare equal, so "the child inherited the parent's I/O context" and "neither process has one" are indistinguishable through this syscall. A `0` here is not evidence of sharing.

## The return value is a pointer comparison, so never test `== 1`

`kcmp()` returns 0 when the two objects are identical, and otherwise returns a small positive number that is the *ordering* of the two pointers: 1 if the first is "less than" the second, 2 if greater. So the correct predicate is:

```c
/* Correct */
if (syscall(SYS_kcmp, pid_a, pid_b, KCMP_FILE, fd_a, fd_b) == 0) {
    /* same open file description */
}

/* Wrong — 1 vs 2 is pointer ordering, and it can flip between runs */
if (syscall(SYS_kcmp, pid_a, pid_b, KCMP_FILE, fd_a, fd_b) == 1) {
    /* "different in the first direction" — meaningless as a test */
}
```

Anyone writing `ret == 1` for "different" has written a test that passes or fails at random. And note there is **no glibc wrapper**: you call it with `syscall(SYS_kcmp, ...)` (312 on x86_64), and the kernel must be built with `CONFIG_CHECKPOINT_RESTORE`, otherwise the syscall does not exist at all and you get `ENOSYS`.

## A working comparator, and how the numbers were taken

The whole check is five lines. What follows is the shape of the probe used for the numbers above: two `open()`s of the same path, then a `dup()` of the first, then compare all pairs from inside the same process — and the same check from a forked child.

```c
#define _GNU_SOURCE
#include <fcntl.h>
#include <linux/kcmp.h>
#include <sys/syscall.h>
#include <unistd.h>
#include <stdio.h>

static long kcmp(pid_t a, pid_t b, int type, unsigned long i1, unsigned long i2)
{
    return syscall(SYS_kcmp, a, b, type, i1, i2);
}

int main(void)
{
    int fd_a = open("/etc/hostname", O_RDONLY);
    int fd_b = open("/etc/hostname", O_RDONLY);
    int fd_dup = dup(fd_a);
    pid_t self = getpid();

    printf("self vs dup      : %ld\n", kcmp(self, self, KCMP_FILE, fd_a, fd_dup)); /* 0 */
    printf("two opens, same path: %ld\n", kcmp(self, self, KCMP_FILE, fd_a, fd_b)); /* 1 */
    return 0;
}
```

The benchmark loop is the same six arguments called 200,000 times around a `clock_gettime(CLOCK_MONOTONIC)` pair, subtracting an empty-loop baseline — the same harness that produced the `getpid()` 111 ns and `fstat()` 321 ns reference points. Cache-cold behaviour will differ; the ratio between `kcmp` and `readlink` held across repeats.

Worth knowing while you benchmark it: `kcmp()` does not just read two pointers. An accepted call **takes `exec_update_lock` on both tasks**, which is why the cost is closer to `fstat` than to `getpid` even though the operation is a comparison. In a hot path hammering the same pair, do not expect 111 ns.

## The errno contract, measured

| Call | Result | What it means |
|---|---|---|
| `kcmp(p, p, KCMP_FILE, 900, 1)` | **EBADF (9)** | `idx1`/`idx2` are **fd numbers**, not pointers — an invalid fd is an error, not "different" |
| `kcmp(p, p, 99, 0, 1)` | **EINVAL (22)** | Type out of range — rejected before any comparison |
| `kcmp(-1, p, KCMP_FILE, 0, 1)` | **ESRCH (3)** | No such task. This is also what you get for a task that exited; there is **no** "pid recycling" detection |
| uid 1000 task vs root task | **EPERM (1)** | Refused because *either* side fails `ptrace_may_access` — the check is symmetric |
| `KCMP_EPOLL_TFD`, fd in the set | **0** | Registered |
| `KCMP_EPOLL_TFD`, fd number not in the set | **−1 / ENOENT (2)** | Not a boolean! An error return, not `1` or `2` |
| `KCMP_EPOLL_TFD`, `idx2 == NULL` | **EFAULT (14)** | The slot pointer is dereferenced |

`EPERM` has an escape hatch that surprises people: as **root with `CAP_SYS_PTRACE`**, a target that has called `prctl(PR_SET_DUMPABLE, 0)` is still comparable and returns **0** — the dumpable flag does not build a wall that capability-holding callers cannot pass. Verified both directions: `kcmp(rootA, rootB)` and `kcmp(self, rootA)` both succeeded against a non-dumpable root child, while a uid-1000 task against a root task returned `EPERM` even for the same path.

That asymmetry is the second-most-common probe bug: **fork first, then `setuid()`**. Running the entire probe binary under `setpriv --reuid=1000` makes the "root child" also uid 1000, so the permission test succeeds and looks like the kernel quietly let you through. If your `EPERM` test returns 0, check whether the *target* is still the uid you think it is.

## KCMP_EPOLL_TFD: the one call `/proc` cannot do

`/proc/$PID/fdinfo/N` shows what *this* fd is; nothing in `/proc` shows another task's epoll registrations. `kcmp` with `KCMP_EPOLL_TFD` does:

```c
struct kcmp_epoll_slot slot = {
    .efd  = epfd,        /* epoll fd in the target process */
    .tfd  = -1,          /* the fd number you are asking about */
    .toff = 0,           /* offset for EPOLLEXCLUSIVE edge cases */
};
long r = syscall(SYS_kcmp, self, target, KCMP_EPOLL_TFD, watched_fd, &slot);
```

Two traps here cost real time in this probe:

- **`epoll_ctl(EPOLL_CTL_ADD)` fails with `EPERM` on a regular file.** A file object without `poll` support cannot be registered — `epoll_ctl` returns `EPERM` and, since the add silently did not happen, the subsequent `kcmp` returns `ENOENT` for *both* the "registered" and "unregistered" cases. The result looks exactly like "this syscall is unsupported on this kernel". Register a pipe end or a socket instead, and print the `epoll_ctl` return value, always.
- **`ENOENT` is an error, not a `2`.** Code that treats any non-zero return as "not in the set" is correct by accident here, and wrong for every other type. Print `errno` explicitly.

## Where this actually matters: `SCM_RIGHTS`, `fork()`, checkpoint/restore

The reason `kcmp` exists at all is CRIU. A checkpoint/restore engine has to rebuild a process tree and know which descriptors were *shared* before the dump, so the restored tree reproduces the same sharing rather than a plausible-looking set of independent opens. Two independent opens of the same path look identical from `/proc` and behave completely differently after a `write()`: the shared one moves the file offset for both processes, the independent one does not. That behavioural difference is what `kcmp` is a proxy for, and it is why the syscall was added in Linux 3.5 and kept gated behind `CONFIG_CHECKPOINT_RESTORE`.

The daily-life version is the same question in miniature: a supervisor passes a listening socket to a worker over `SCM_RIGHTS`; the worker claims "I'm serving the socket you gave me". You can compare the path in `/proc` — but a listening socket's `readlink` is `socket:[12345]` — an *inode number that is recycled*. Worse, the supervisor's copy and the worker's copy print that same string in both cases, whether they share one open file description or hold two independent ones. The string proves nothing about the open file description. `kcmp(KCMP_FILE)` distinguishes "same description" from "two descriptions that happen to name the same inode in one line of `/proc`".

If you go the `/proc` route instead, the companion problems are the same ones covered in the [lsof / fuser / /proc/PID/fd inspection guide](../2026-05-23-linux-open-file-inspection-lsof-fuser-proc-pid-fd-guide/) — path strings that end in `(deleted)`, fds that vanish between the `readdir` and the `readlink`, and the inode-recycling window. For the descriptor-numbering side of the same territory, see [close_range vs a close() loop](../2026-12-21-close-range-vs-close-loop-file-descriptor-benchmark/), and for the metadata the kernel returns per path, [statx vs stat](../2026-12-24-statx-vs-stat-metadata-syscall-measured/). The credential side — how `SO_PEERCRED` verifies *who* sent you the descriptor, which is the question you should ask before you ask *what* — is in the [unix socket authentication write-up](../2026-12-14-unix-socket-authentication-so-peercred-scm-rights-permissions-2026/). None of those mechanisms answers "same open file" for you; only `kcmp` does.

## Pitfalls that will silently produce "working" garbage

1. **`printf("%ld errno=%d", kcmp(...), errno)` prints `errno=0` on failures.** Argument evaluation order is unspecified: `errno` can be read *before* the syscall runs. Call it, store `long r = kcmp(...)`, `int e = errno`, then print both. This single mistake turned every `EPERM` and `ENOENT` in the first version of this probe into a clean-looking success.
2. **`KCMP_IO = 0` does not mean "shared".** `io_context` is lazily allocated; two `NULL`s compare equal.
3. **`kcmp` on `getppid()`-derived pids.** A dead parent's pid is reusable. `kcmp` returns `ESRCH` for a task that is gone, so check the return value before you trust the comparison — with a recycled pid you may be comparing against a completely different process and get a legitimate-looking `1` or `2`.
4. **`<linux/kcmp.h>` may not be installed** on minimal container images even when the kernel supports the syscall. Define the seven constants yourself if the header is missing; the numbers are stable ABI.
5. **Don't benchmark `kcmp` against `/proc` averages that include the `open()`.** Opening `/proc/PID/fd/N` to `readlink` it is a path walk; the 2,019 ns figure above is a `readlink` on an already-resolved `/proc/self/fd/N`, i.e. the cheapest version of the wrong approach.

## FAQ

**Is `kcmp()` the same as comparing inodes?**
No. `fstat()`'s `st_dev` + `st_ino` identifies an *inode*; two separate `open()` calls on one path share those and do not share the open file description. `kcmp(KCMP_FILE)` compares the address of the kernel's `struct file`, so `dup()` and `SCM_RIGHTS` produce `0` while a second `open()` of the same path produces a non-zero value.

**Why does `kcmp()` return 1 or 2 instead of a boolean?**
It returns the ordering of the two pointers (0 = identical). It is an implementation detail exposed by the ABI: treat any non-zero as "different", and never branch on `== 1`, since the ordering can flip between runs and builds.

**Does `kcmp()` work across users or containers?**
Across users it fails with `EPERM`, because the check is `ptrace_may_access` on *both* tasks and it is symmetric — a uid-1000 process cannot compare against a root process even when it owns one of the two fds. For a task that already calls `prctl(PR_SET_DUMPABLE, 0)`, a caller with `CAP_SYS_PTRACE` can still compare it successfully.

**Is it cheaper than reading `/proc/PID/fd`?**
Yes, substantially: 537 ns for `KCMP_FILE` against 2,019 ns for one `readlink` of an already-resolved `/proc/self/fd/N` path, and `/proc` walking costs more than that. The catch is that `kcmp` needs two live tasks and gives you identity only — no path, no name, no mode.

**What is `KCMP_EPOLL_TFD` for?**
Answering "is this fd registered in that task's epoll set?" — a question no `/proc` file exposes. `idx1` is the watched fd; `idx2` is a `struct kcmp_epoll_slot`. A registered fd returns `0`; an fd not in the set returns `-1` with `ENOENT`, which is an error, not a boolean.

**Which kernel configuration is required?**
`CONFIG_CHECKPOINT_RESTORE`. Without it the syscall is absent and calls fail with `ENOSYS` — check that first when a probe looks like it "returns nothing".

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "kcmp() in 2026: 537 ns to Prove Two Processes Share the Same Open File (and Every Path Check Lies)",
  "description": "Measured comparison of kcmp(), /proc/PID/fd readlink and fstat for proving two processes share an open file description, with errno tables, permission semantics and KCMP_EPOLL_TFD pitfalls on Linux 6.17.",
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
