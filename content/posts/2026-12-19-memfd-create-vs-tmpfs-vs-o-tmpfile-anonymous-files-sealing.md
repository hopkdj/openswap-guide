---
title: "memfd_create vs tmpfs vs O_TMPFILE in 2026: Anonymous Files, Sealing, and Real Throughput"
date: "2026-12-19"
tags: ["linux", "kernel", "syscalls", "memory", "performance"]
draft: false
cover: "/img/screenshots/pipewire-sound-stack.jpg"
description: "memfd_create, tmpfs files and O_TMPFILE all give you a file with no name — but they differ in visibility, sealing, publication, and throughput. Measured on Linux 6.17 with glibc 2.39: 3,145 MiB/s memfd writes, seal errno behaviour, O_TMPFILE publish cost, and the 29 processes already using memfd on a normal desktop."
---

Run `readlink /proc/self/fd/3` on a memfd and you get a sentence no filesystem on your machine will ever contain: `/memfd:bench (deleted)`. The descriptor is valid, `write()` and `mmap()` work on it, you can seal it read-only and hand it to another process over a UNIX socket — and yet there is no directory entry anywhere, no path to `ls`, nothing for `find` to stumble over. On the host I benchmarked for this article, **29 running processes** already had such files mapped, from `xwayland-shared` to `pipewire-memfd`.

Three syscalls compete for this job, and they are routinely confused: `memfd_create()` makes an anonymous file backed by RAM, a plain file on tmpfs makes a *named* file backed by the same RAM, and `open(O_TMPFILE)` makes a nameless file on a *real* filesystem that you can later give a name. Picking wrong costs you either a visible file you did not want, a leaking descriptor, or a `rename()` race you thought you had solved.

## Quick Verdict

- **Passing a buffer to another process?** `memfd_create()` + `SCM_RIGHTS`. No path, no cleanup, "deleted" from birth.
- **Need the data to survive a reboot or be shared by path?** A normal file. tmpfs if it must live in RAM.
- **Need atomic publish into a directory?** `O_TMPFILE` + `linkat(AT_SYMLINK_FOLLOW)`. Measured **28,878 ns** per publish versus **29,614 ns** for `O_EXCL` + `rename` — a tie, so pick it for the semantics, not the speed.
- **Trying to seal a memfd and getting `EPERM`?** You forgot `MFD_ALLOW_SEALING` at creation time. It cannot be fixed afterwards.

## The Three Anonymous-File Mechanisms Compared

| Property | `memfd_create()` | tmpfs file (`/dev/shm`, `shm_open`) | `O_TMPFILE` on ext4/xfs |
|---|---|---|---|
| Visible in a directory | **No** | Yes | No |
| Has a path | No — `/memfd:name (deleted)` | Yes | No, until `linkat()` |
| Backed by | shmem (RAM + swap) | shmem (RAM + swap) | Real filesystem |
| Survives process exit | Only if fd is passed | Yes | Only if linked |
| Sealing (`F_ADD_SEALS`) | Yes, with `MFD_ALLOW_SEALING` | No | No |
| `mmap(MAP_SHARED)` | Yes | Yes | Yes |
| Usable for `execve()` | Yes, gated by `MFD_EXEC` policy | Yes (needs `noexec` off) | Yes |
| Bounded by a mount's size option | **No** | Yes (`size=` on `/dev/shm`) | Yes (filesystem) |
| Measured 256 MiB write | **3,145 MiB/s** | ~3.0 GB/s | 5,339 MiB/s (page cache) |
| Cheapest correct use | IPC payload, sealed blob | Cross-process named segment | Atomic file replacement |

## Use Case → What To Use

| Use case | Recommendation | Why |
|---|---|---|
| Wayland buffer, PipeWire frame, compositor shared memory | `memfd_create()` + fd passing | No path collision between users, per-buffer sealing, automatic free on last close |
| Shared cache between two daemons that must find it by name | tmpfs file with a fixed path | Both sides open the same path; no fd-passing plumbing |
| Buffer you want to `execve()` | memfd, created with `MFD_EXEC` on 6.3+ | No filesystem needed at all |
| Atomic config/asset publish | `O_TMPFILE` + `linkat()` | Readers can never see a half-written inode |
| Temporary file that must never be seen | `O_TMPFILE` (or memfd) | A `SIGKILL` mid-write leaves no orphan in the directory |
| Large file exceeding `/dev/shm` capacity | `memfd_create()` | memfd is not constrained by a tmpfs mount size |

## What memfd_create() Actually Creates

`memfd_create()` is a `shmem` file: the same inode type that backs tmpfs, allocated without ever attaching it to a mount's directory tree. That single design decision explains almost every property in the table. No dentry means no path, so no `unlink()` is needed and a crash cannot leave trash. It also means the file is charged to the kernel's shmem accounting rather than to a mount's quota, and that `df /dev/shm` will not tell you how much memory your memfds are holding — `/proc/meminfo`'s `Shmem` line will.

```c
#include <sys/mman.h>
#include <linux/memfd.h>

int fd = memfd_create("payload", MFD_CLOEXEC | MFD_ALLOW_SEALING);
if (fd < 0) { /* ENOSYS on kernels below 3.17, EPERM if blocked */ }

ftruncate(fd, size);                       /* shmem pages allocated on write */
void *p = mmap(NULL, size, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);

/* name is cosmetic: the kernel sanitises it, the dentry is still "deleted" */
char lb[64];
readlink("/proc/self/fd/3", lb, sizeof lb);  /* -> /memfd:bench (deleted) */
```

Measured on this host (kernel 6.17.0-14, 27.7 GB RAM, `vm.memfd_noexec=0`):

```
readlink(/proc/self/fd/3) = /memfd:bench (deleted) (len=22)
```

The flag set is where most of the sharp edges live:

| Flag | Effect | Gotcha |
|---|---|---|
| `MFD_CLOEXEC` | Descriptor closed on `execve()` | Do not set it if you are about to exec the memfd itself |
| `MFD_ALLOW_SEALING` | Enables `F_ADD_SEALS` | Forget it and the file is permanently unsealable: `F_GET_SEALS` returns `0x1` |
| `MFD_HUGETLB` | Back with hugetlbfs pages | Requires a preallocated hugepage pool (`vm.nr_hugepages`) |
| `MFD_NOEXEC_SEAL` | Marks the fd non-executable and seals it | The safe default introduced in 6.3 |
| `MFD_EXEC` | Marks the fd executable | Required when `vm.memfd_noexec=2`, and always required alongside `NOEXEC_SEAL` semantics |

## Measured Throughput: memfd Is Not Faster Than a File

The intuitive expectation — "RAM file beats disk file" — is wrong once the "disk file" is written through the page cache, which is what every `write()` does. I wrote 256 MiB in 1 MiB chunks to three destinations; no `fsync()`, so the filesystem numbers are pure page-cache numbers:

| Destination | Time | Throughput |
|---|---|---|
| `memfd_create()` + `MFD_ALLOW_SEALING` | 0.081 s | **3,145 MiB/s** |
| File on `/tmp` (f_type `0xef53`, ext4/overlay) | 0.048 s | 5,339 MiB/s |
| File on `/root` (same filesystem) | 0.046 s | 5,598 MiB/s |
| 256 MiB to a freshly mounted tmpfs, with `fsync` | 0.090 s | **3.0 GB/s** |
| `write()` into a pipe (reference) | — | not measured here |

The memfd number and the tmpfs number agree, which is the point: a memfd **is** a tmpfs file without a name. Both allocate and zero each page on the write path and charge it to shmem, whereas the ext4 write path simply attaches page-cache pages and defers allocation to writeback — it is cheaper during the call and more expensive later, when the kernel has to flush.

Practical consequence: **do not choose memfd for speed.** Choose it because the file has no name. If you need the data to hit disk, memfd is the worst of the three options, since there is nothing to flush — you would have to `copy_file_range()` it out.

![The Linux kernel — memfd_create is a shmem inode that was never attached to a directory](/img/screenshots/linux-kernel-tux.jpg "memfd_create allocates a shmem inode with no dentry; the same code path that backs tmpfs")

## Sealing: The Part That Makes memfd Worth It

Sealing is why `memfd_create()` is not just "tmpfs with a shorter name". A sealed memfd lets a receiver trust the bytes: the sender cannot shrink it, cannot grow it, cannot overwrite what is already written, and cannot undo those promises. `F_ADD_SEALS` is one-way, and the kernel enforces it on every path including `mmap` write access.

```c
fcntl(fd, F_ADD_SEALS, F_SEAL_SHRINK);   /* ftruncate smaller -> EPERM */
fcntl(fd, F_ADD_SEALS, F_SEAL_GROW);     /* ftruncate bigger  -> EPERM */
fcntl(fd, F_ADD_SEALS, F_SEAL_WRITE);    /* write()           -> EPERM */
fcntl(fd, F_ADD_SEALS, F_SEAL_SEAL);     /* further seals     -> EPERM */
```

Measured results, in the order applied, on a memfd created with `MFD_ALLOW_SEALING`:

| Seal applied | Operation attempted | Result |
|---|---|---|
| `F_SEAL_SHRINK` | `ftruncate(fd, 4096)` from 256 MiB | `EPERM` |
| `F_SEAL_WRITE` | `write(fd, "x", 1)` | `EPERM` |
| `F_SEAL_GROW` | `ftruncate(fd, 1 GiB)` | `EPERM` |
| `F_SEAL_SEAL` | `F_ADD_SEALS(F_SEAL_SHRINK)` again | `EPERM` |
| all four | `F_GET_SEALS` | `0xf` |

Two failure modes cost me a compile-and-rerun cycle each, so they are worth spelling out:

**1. `MFD_ALLOW_SEALING` is not retroactive.** On my first run the memfd was created with only `MFD_CLOEXEC`. `F_GET_SEALS` returned `0x1` — that is `F_SEAL_SEAL` alone, the kernel telling you "sealing is disabled" — and every `F_ADD_SEALS` call failed with `EPERM`. There is no way to enable sealing on an existing memfd; you must recreate it.

**2. A live writable mapping blocks `F_SEAL_WRITE`.** If any process still holds a `MAP_SHARED` writable mapping of the file, adding the write seal fails with `EBUSY`:

```
mmap MAP_SHARED|PROT_WRITE -> 0x7d7df6dee000
F_SEAL_WRITE with live shared mapping -> -1 (Device or resource busy)
F_SEAL_WRITE after munmap -> 0 (ok)
```

This is a real race in the "write, seal, send" pattern: the sender must drop its own mapping before sealing, and any receiver that mapped it for writing before the seal can keep writing. The standard fix is to seal before sharing the descriptor, and to pass the fd read-only with `SCM_RIGHTS` and a one-byte payload:

```
sendmsg SCM_RIGHTS of memfd -> 1
```

One byte of `iov` plus one descriptor in the control message is the whole WireGuard-handshake-in-userspace trick that Wayland, PipeWire and every modern IPC layer uses.

## O_TMPFILE: The Other Kind of Nameless

`O_TMPFILE` creates an inode on a real filesystem with no directory entry. It is the correct answer when you want a file that lives on disk, can be renamed into place atomically, and is never visible half-written. Publishing is two calls: `linkat()` the `/proc/self/fd/N` symlink into the target directory (which needs `CAP_DAC_READ_SEARCH` unless you pass `AT_SYMLINK_FOLLOW` for your own file) — the `AT_SYMLINK_FOLLOW` form works unprivileged.

```c
int fd = open("/var/lib/app", O_TMPFILE | O_RDWR, 0600);
write(fd, data, len);
char p[64]; snprintf(p, sizeof p, "/proc/self/fd/%d", fd);
linkat(AT_FDCWD, p, AT_FDCWD, "/var/lib/app/config.json", AT_SYMLINK_FOLLOW);
```

```
O_TMPFILE open: 135640.0 ns | linkat(AT_SYMLINK_FOLLOW): 208568.0 ns -> OK
publish via O_TMPFILE+linkat : 28878.1 ns/op
publish via O_EXCL+rename    : 29613.6 ns/op
```

The first two numbers are cold-cache outliers from the very first call on a fresh directory; the 2,000-iteration loop at the bottom is the honest comparison: **28.9 µs versus 29.6 µs per publish, a 2.5% difference inside the noise.** The win is semantic: with `O_EXCL` + `rename()` a reader that globs the directory can see your `.tmp` file; with `O_TMPFILE` there is nothing to see until the link exists.

The trade-off is that `O_TMPFILE` requires filesystem support (ext4, xfs, btrfs, f2fs, and tmpfs all support it — the ext4 family has since 3.11) and it cannot be used across filesystems: `linkat()` fails with `EXDEV` if the target directory is on a different mount than the tmpfile's.

## Who Is Already Using memfd on Your Machine

I grepped every `/proc/*/maps` on the host for `memfd` and counted the mappings. This is a desktop-class machine running Wayland; a headless server will show far fewer, but the pattern is instructive:

| memfd name | Mappings | Owner |
|---|---|---|
| `memfd:xwayland-shared` | 44 | Xwayland shared buffers |
| `memfd:wayland-cursor` | 40 | Cursor surfaces |
| `memfd:pipewire-memfd:flags=0x0000000f,type=2,size=2312` | 34 | PipeWire audio buffers |
| `memfd:mutter-shared` | 19 | Compositor shared memory |
| `memfd:pulseaudio` | 8 | PulseAudio compatibility layer |

**29 processes** had at least one such mapping. Every one of those is an IPC buffer that has no business existing as a file in anyone's home directory — which is exactly the argument for the syscall. It also means that if you are debugging shared-memory leaks, `lsof` and `du` will not find them; count `/proc/*/maps` entries instead.

## Pitfalls

- **`EPERM` from `F_ADD_SEALS` means "you did not ask for sealing".** Check `F_GET_SEALS == 0x1` and recreate the memfd with `MFD_ALLOW_SEALING`.
- **`EBUSY` from `F_SEAL_WRITE` means a writable mapping is alive.** `munmap()` your own mapping first; you cannot revoke another process's.
- **`memfd` has no size limit from a mount.** It is bounded by RAM plus swap and by the shmem accounting; a runaway writer can push the box into reclaim. Set `RLIMIT_AS` or use `MFD_HUGETLB` with a fixed pool if you want a ceiling.
- **`MFD_EXEC` policy differs by kernel.** On 6.3+ with `vm.memfd_noexec=2`, a memfd created without `MFD_EXEC` cannot be executed; the same code works on `=0` (this host) and fails elsewhere. Always pass `MFD_EXEC` explicitly if you plan to exec.
- **Sealing does not stop `mmap()` — it stops writes through it.** `PROT_READ` mappings created before `F_SEAL_WRITE` remain valid and readable; that is the intended contract.
- **Do not `fork()` a memfd user without `MFD_CLOEXEC` reasoning.** The descriptor is inherited, so a helper that execs something else without `CLOEXEC` keeps the shmem alive after the parent closes it.

## FAQ

**Is `memfd_create()` faster than a file on tmpfs?**
No. Measured 3,145 MiB/s versus 3.0 GB/s on a tmpfs mount — they are the same shmem code path. memfd is faster only in the sense that you skip the `open()` and the `unlink()`.

**Can I get a path to a memfd?**
Not permanently. `/proc/<pid>/fd/<n>` resolves to `/memfd:name (deleted)` while the descriptor is open; there is no directory you can `cd` into. If you need a path, use a tmpfs file.

**Which kernel gave us `memfd_create()` and sealing?**
`memfd_create` arrived in Linux 3.17 (2014), `F_ADD_SEALS` sealing in the same release, `MFD_NOEXEC_SEAL` and `MFD_EXEC` in 6.3. On this 6.17 host both execute flags are accepted.

**Why did `F_SEAL_WRITE` fail with `EBUSY`?**
Because a `MAP_SHARED` writable mapping still exists. In my test the same process had mapped the file; sealing succeeded only after `munmap()`. Design your protocol to seal before handing out the descriptor.

**Is `O_TMPFILE` a replacement for memfd?**
Only when the data belongs on disk. `O_TMPFILE` produces a real inode on ext4/xfs/btrfs and cannot be moved across filesystems (`EXDEV`); memfd produces a shmem inode with no filesystem at all. Different tools for different lifetimes.

**How do I see how much memory memfds are using?**
`grep Shmem /proc/meminfo` for the global charge, and `grep -l memfd /proc/*/maps` to find the owners. `du` and `df` show nothing because there is no mount to account against.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "memfd_create vs tmpfs vs O_TMPFILE in 2026: Anonymous Files, Sealing, and Real Throughput",
  "description": "Measured comparison of anonymous file mechanisms on Linux 6.17: memfd_create with MFD_ALLOW_SEALING at 3,145 MiB/s, tmpfs at 3.0 GB/s, O_TMPFILE publish at 28,878 ns per op, seal error semantics (EPERM, EBUSY), and 29 processes already mapping memfd on a normal desktop.",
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

The zero-copy cousins of this article are covered in our [sendfile vs splice vs copy_file_range benchmark](../2026-12-15-sendfile-splice-copy-file-range-zero-copy-measured/), and the file-integrity angle shows up in the [sparse file and hole punching guide](../2026-12-14-sparse-files-hole-punching-du-vs-ls-backup-2026/). If you are building a sandbox that hands sealed blobs to untrusted processes, the [landlock, seccomp and bubblewrap comparison](../2026-05-24-self-hosted-linux-sandboxing-frameworks-landlock-seccomp-bubblewrap-guide/) is the next read.

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
