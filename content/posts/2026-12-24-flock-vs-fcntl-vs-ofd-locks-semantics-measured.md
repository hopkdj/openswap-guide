---
title: "flock vs fcntl vs OFD Locks in 2026: 700 ns Per Call and Three Locking Traps That Break Production"
date: "2026-12-24"
tags: ["linux-kernel", "file-locking", "flock", "ofd-locks", "benchmarks", "systemd"]
draft: false
cover: "/img/screenshots/linux-fcntl-ofd-lock-tux.jpg"
---

Two processes, one lock file, both convinced they hold the lock. That is the most common failure mode in backup scripts, cron jobs and HA failover agents, and it happens because Linux has **three** file locking APIs that look interchangeable from the man pages and are not: `flock(2)`, POSIX `fcntl(F_SETLK)`, and the open file description locks added in Linux 3.15, `fcntl(F_OFD_SETLK)`.

I measured all three on a 16-core box running `6.17.0-14-generic` (glibc 2.39, gcc 13.3, ext4, 4 KiB blocks) with a single C probe: 200,000 lock/unlock cycles each, plus four fork/close experiments that expose exactly where the semantics diverge. Three of the results will break any script that mixes locking APIs or opens the same file twice — and one of them **silently succeeds while providing zero mutual exclusion**.

## TL;DR

- **`flock()` is the cheapest:** 563 ns per lock+unlock pair versus 746 ns for POSIX `fcntl` and 741 ns for OFD locks.
- **Any `close()` on any fd pointing at that file drops your POSIX `fcntl` lock.** Measured: parent held the lock, opened and closed an unrelated second fd, and a forked child's `F_SETLK` **succeeded** immediately.
- **`fcntl` locks and `flock` locks do not exclude each other.** Measured: with a POSIX write lock held on fd1, `flock(fd2, LOCK_EX|LOCK_NB)` returned **0**. Two programs using different APIs think they are serialised and are not.
- **OFD locks are the fix for both problems** — the lock belongs to the open file description, survives an unrelated `close()`, and a forked child shares it (the child's `F_OFD_SETLK` on the inherited fd returned 0 while a fresh `open()` from the same child was blocked).
- **`fcntl` locks require an open mode that matches the lock**, `flock` does not: on an `O_RDONLY` fd, `F_SETLK(F_WRLCK)` and `F_OFD_SETLK(F_WRLCK)` both failed with **EBADF (9)**, while `flock(LOCK_EX)` succeeded.
- **Cross-process handoff costs ~6–7 µs** per real unlock/lock round trip (POSIX 7,073 ns, OFD 6,911 ns, `flock` 5,969 ns) — the syscall pair, not the lock, is the expensive part.

## The three families, side by side

| Property | `flock(2)` | POSIX `fcntl(F_SETLK)` | OFD `fcntl(F_OFD_SETLK)` |
|---|---|---|---|
| Owner of the lock | open file description | **process** | open file description |
| Lock + unlock, same process | **563 ns** | 746 ns | 741 ns |
| Unrelated `close()` on same file | survives | **drops the lock** | survives |
| Forked child re-locks inherited fd | shared (succeeds) | **blocked** (per-process) | shared (succeeds) |
| Child `open()` + lock in same process | blocked | blocked | blocked |
| Conflicts with POSIX locks | **no** | yes | yes |
| Byte-range support | no (whole file) | yes | yes |
| Needs matching open mode | no | yes (EBADF) | yes (EBADF) |
| Since | ancient | ancient | Linux 3.15 (2014) |
| Works over NFS | emulated since 2.6.37 | yes | NFSv4 |

## Why the owner matters more than the API

A POSIX `fcntl` lock is keyed by `(inode, process)`. The kernel keeps no pointer back to the fd that took it, so it has no way to know which `close()` ended it. The classic POSIX rule — "locks are released when a process closes any file descriptor referring to the file" — is a literal implementation detail, not a design choice. It is the rule that turns a harmless `fopen()`/`fclose()` of a log file into a lost lock.

`flock()` and OFD locks are keyed by `(inode, open file description)`. A second `open()` creates a second description, so it can be treated as a different locker; the fd you locked is the fd that owns the lock, and only closing *that* fd releases it. After `fork()`, both parent and child point at the same description, so the lock is genuinely shared — the child does not have to re-acquire it and cannot accidentally release it while the parent is using it.

That difference produced this measured matrix from the probe:

```
== B. any close() on the same file drops the lock? ==
POSIX fcntl   child ACQUIRED -> lock was DROPPED after close(fd2)
OFD fcntl     child BLOCKED  -> lock survived after close(fd2)
flock         child BLOCKED  -> lock survived after close(fd2)

== C. does a forked child see the lock as its own? ==
POSIX fcntl   child: inherited fd BLOCKED (per-process) | fresh open() BLOCKED
OFD fcntl     child: inherited fd ACQUIRED (shared) | fresh open() BLOCKED
flock         child: inherited fd ACQUIRED (shared) | fresh open() BLOCKED

== D. mixing lock families in one process (fd1 POSIX, fd2 OFD/flock) ==
fd1 POSIX held, fd2 OFD fcntl    -> BLOCKED (errno 11)
fd1 POSIX held, fd2 flock        -> ACQUIRED (errno 0)
```

Row D is the one to tape to your monitor. `fcntl` locks and `flock` locks live in *separate kernel tables* on Linux. A `cron` job guarded with `flock` and an application that guards the same path with `fcntl` will both believe they own it. There is no warning, no errno, no log line — just two writers.

## What each call actually costs

Same process, one fd, 200,000 lock+unlock pairs, `CLOCK_MONOTONIC`:

```
POSIX fcntl      746.5 ns/pair
OFD fcntl        740.6 ns/pair
flock            563.1 ns/pair
```

`flock` wins by ~180 ns because it does not parse a `struct flock` or validate a byte range — it is one bit per description. The gap is irrelevant for a backup job that locks once and runs for an hour, and irrelevant for the POSIX-vs-OFD decision (they are within 6 ns of each other, i.e. noise). Real contention costs far more: a ping-pong between two processes over two pipes, 12,000 rounds, measured **7,073 ns (POSIX)**, **6,911 ns (OFD)** and **5,969 ns (`flock`)** per handoff. That number is dominated by the two `read`/`write` wakeups plus the two lock syscalls, which is why the right advice for hot paths is to batch work under one lock rather than to micro-optimise the locking call.

One more errno worth memorising, because it hits anyone who locks a file they only intend to read:

```
O_RDONLY fd, POSIX  F_SETLK(F_WRLCK)     -> rc=-1 errno=9 (Bad file descriptor)
O_RDONLY fd, OFD    F_OFD_SETLK(F_WRLCK) -> rc=-1 errno=9 (Bad file descriptor)
O_RDONLY fd, flock  LOCK_EX|LOCK_NB      -> rc=0 errno=0 (Success)
O_WRONLY fd, OFD    F_OFD_SETLK(F_RDLCK) -> rc=-1 errno=9 (Bad file descriptor)
```

`fcntl` locks need the fd opened for the operation you are locking (`F_WRLCK` → writable, `F_RDLCK` → readable). `flock` does not care. util-linux's `flock` implementation encodes exactly this, in `sys-utils/flock.c`:

```c
/* For fcntl(F_OFD_SETLK), an exclusive lock requires that the
 * file is open for write. */
if (api != API_FLOCK && type == LOCK_EX)
    open_flags = O_WRONLY;
```

## Using OFD locks from C, correctly

```c
int fd = open("/var/lock/job.lock", O_RDWR | O_CREAT | O_CLOEXEC, 0644);
if (fd < 0) { perror("open"); exit(1); }

struct flock fl = {
    .l_type   = F_WRLCK,
    .l_whence = SEEK_SET,
    .l_start  = 0,
    .l_len    = 0,           /* 0 = to EOF */
};

if (fcntl(fd, F_OFD_SETLK, &fl) == -1) {     /* non-blocking */
    if (errno == EAGAIN || errno == EACCES)
        fprintf(stderr, "another instance is running\n");
    exit(1);
}
/* ... do the work ... */
close(fd);   /* the lock is released here, and only here */
```

Three habits make this safe in a daemon: open the lock file with `O_CLOEXEC` so an `exec()` of a child does not keep the description alive; never share the fd with threads that might `close()` it; and use `F_OFD_SETLKW` (blocking) for a lock you genuinely want to wait on instead of spinning on `F_OFD_SETLK`. Note `F_OFD_GETLK` too — it reports the *conflicting* lock, which is how you print "held by pid 1234" in an error message.

## The util-linux `flock` CLI now speaks OFD

Most people's only locking tool is the shell command, and it quietly grew the option that fixes the whole class of bugs above. From the shipped usage text:

```
     --fcntl              use fcntl(F_OFD_SETLK) rather than flock()
     --start <offset>     starting offset for lock (implies --fcntl)
     --length <number>    number of bytes to lock (implies --fcntl)
```

So a cron guard that must interoperate with a program using `fcntl` locks should be written:

```bash
# Guard a backup with an OFD lock that a fcntl-based daemon also respects
exec 9>/var/lock/backup.lock
flock --fcntl --start 0 --length 1 -n 9 || exit 0
rsync -a --delete /srv/data/ /mnt/backup/data/
```

and the byte range must match whatever the other program locks, because `--start`/`--length` create a *range* lock, not a whole-file lock. A one-byte lock at offset 0 does not conflict with a whole-file lock taken by `flock` (different table) but does conflict with a whole-file `fcntl` lock (ranges overlap).

To see who holds what right now, `/proc/locks` lists both families with their type column — real output from the host this article was measured on:

```
1: POSIX  ADVISORY  READ  1190224 fc:00:2359610 128 128
2: POSIX  ADVISORY  READ  1190224 fc:00:2359504 1073741826 1073742335
```

and `lslocks` (also util-linux) decodes it into names:

```
COMMAND      PID  TYPE   SIZE MODE  M      START        END PATH
pipewire    2361  FLOCK       WRITE 0          0          0 /run/user/1000/pipewire-0.lock
gnome-shell 1189573 FLOCK     WRITE 0          0          0 /run/user/1000/wayland-0.lock
opencode-cli 1357286 POSIX 46.2M READ  0 1073741826 1073742335 /home/genesis/.local/share/opencode/opencode.db
```

Two things jump out: the desktop stack uses `FLOCK` for its single-instance and manager locks, and the same machine has a 46 MB POSIX read lock on a SQLite database. Both are correct for their use case — which is the point. `FLOCK` for single-instance guards, POSIX/OFD locks for databases that need byte ranges (SQLite's own locking uses POSIX `fcntl` ranges, which is exactly why mixing your own `flock` guard with SQLite's locking will not do what you think).

## Migration checklist: POSIX → OFD

Moving an existing service from `F_SETLK` to `F_OFD_SETLK` is a two-line change that is easy to get wrong:

1. **Grep for any other `close()` on the same inode.** A `logrotate`-style reopen, a `fopen()` for a status file, a `dup2()` in a reload handler — every one of them was silently dropping your POSIX lock. They become harmless after the switch.
2. **Check the fork behaviour you depend on.** If the child currently re-acquires the lock after `fork()` because it expects a per-process lock, that call will now return 0 on the inherited fd immediately. That is the desired outcome, but remove the "we just took it, log a line" assumption.
3. **Keep byte ranges identical across processes.** An OFD range lock conflicts with a POSIX range lock, which is a feature: a rolling upgrade can run old and new instances side by side without both proceeding.
4. **Handle `EAGAIN` and `EACCES`.** Non-blocking `fcntl` returns `EAGAIN` (errno 11, seen in row D above) when another process holds a conflicting lock; both `EAGAIN` and `EACCES` mean "held by someone else" and both must be treated as contention, not as a hard error.
5. **Do not mix with `flock`.** If some component uses `flock()`, migrate it to `--fcntl` (util-linux) or `F_OFD_SETLK` first. Until then, you have no exclusion at all, not partial exclusion.

For the fd lifecycle side of this — what `close()` costs when you have thousands of open descriptors — the [close_range vs close() loop benchmark](../2026-12-21-close-range-vs-close-loop-file-descriptor-benchmark/) measured it at 21× for 65,536 fds, and the [zero-copy file copy comparison](../2026-12-15-sendfile-splice-copy-file-range-zero-copy-measured/) covers the fd-to-fd data path. If your lock file is being watched for changes, the [file-watching tool comparison](../2026-05-22-self-hosted-file-watch-tools-watchexec-vs-entr-vs-inotify-tools-guide/) explains why `inotify` cannot replace a lock (it is notification, not exclusion) — a distinction that costs people whole afternoons.

## FAQ

**Is `flock` faster than `fcntl` for a lock held for hours?**
No measurable difference in wall clock. The ~180 ns saving per call only matters in tight loops; what matters at scale is the number of lock/unlock round trips, each of which costs roughly 6–7 µs across processes because it includes two syscalls and two scheduler wakeups.

**Why did my lock disappear after I opened and closed the same file?**
Because POSIX `fcntl` locks are released when the process closes *any* descriptor for that inode. This is documented in `fcntl(2)` but rarely read. Switch to `F_OFD_SETLK`, or hold exactly one fd per inode and never open it again.

**Can I use `flock` and `fcntl` in the same program to be extra safe?**
No — you get two independent locks, not one stronger lock. Measured above: a POSIX write lock held on fd1 does not stop `flock(fd2, LOCK_EX)` from succeeding. Take both if you like, but understand you are guarding against two different sets of peers.

**Do OFD locks work over NFS?**
Yes on NFSv4, which implements them natively. Older setups relying on `flock` over NFS get the emulation introduced in Linux 2.6.37, which works between local processes but has known quirks. If your lock file lives on a network filesystem, check the mount's lock behaviour before assuming either API is safe.

**What does `F_OFD_SETLK` return when the lock is held by another process?**
`-1` with `errno` set to `EAGAIN` (11) for a non-blocking call, or `EACCES` when the conflicting holder took a shared lock you want exclusively. Row D of the probe above shows the `EAGAIN` case.

**Is `flock` still fine for shell scripts?**
Yes, and it is the right default: one syscall, no struct, works on a read-only fd, and the `flock(1)` command wraps it. Just add `--fcntl` when the other side of the lock is a program using `fcntl`.

**Why is `lslocks` showing a `FLOCK` entry for a Wayland socket?**
Wayland compositors and PipeWire use `flock` on their runtime sockets as a single-instance guard, not as data locking. Different purpose, same API — which is why auditing `/proc/locks` on a real machine is more instructive than any man page.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "flock vs fcntl vs OFD Locks in 2026: 700 ns Per Call and Three Locking Traps That Break Production",
  "description": "Measured comparison of Linux flock(), POSIX fcntl(F_SETLK) and OFD fcntl(F_OFD_SETLK) locks: per-call cost, close() and fork() semantics, and the fact that fcntl and flock locks do not exclude each other.",
  "datePublished": "2026-12-24",
  "dateModified": "2026-12-24",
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
