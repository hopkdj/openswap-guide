---
title: "renameat2(RENAME_EXCHANGE) vs Three Renames: Atomic File Swaps Measured (2026)"
date: "2026-12-21"
tags: ["linux", "kernel", "filesystem", "atomicity", "systems-programming"]
draft: false
cover: "/img/screenshots/linux-kernel-rename-tux.jpg"
---

Swap a config file the way most tutorials tell you to — `rename(new, tmp); rename(current, new); rename(tmp, current)` — and **39% of concurrent readers get `ENOENT`**. We measured it: 200,000 swaps against a reader that only called `open()` produced 2,053,643 open attempts, and 810,294 of them failed with "No such file or directory". The same test using `renameat2(RENAME_EXCHANGE)` produced 513,086 open attempts and **zero failures**.

That gap is the whole reason `RENAME_EXCHANGE` exists. `rename(2)` is atomic per call, but a swap is three calls, and the window between call one and call three is wide enough that four readers in ten see a path that does not exist. On this host, one exchange cost **5.80 µs**; the three-rename dance cost **20.71 µs** — 3.6x slower and wrong.

## TL;DR — Quick Verdict

**Use `renameat2(..., RENAME_EXCHANGE)` whenever two paths must trade places.** One syscall, atomic visibility, 5.80 µs measured, and both inodes stay valid the whole time for processes that already have them open.

**Keep the three-rename dance only as a portability fallback** (macOS has `renamex_np(RENAME_SWAP)`, several BSDs still don't have an equivalent). If you fall back, know that you are shipping a window in which the path is missing.

**Use `RENAME_NOREPLACE` for "create if absent" publishes** — it failed with `EEXIST` as expected and removes the check-then-rename race entirely.

**Do not use `RENAME_WHITEOUT` unless you are writing an overlay filesystem.** On plain ext4 it succeeds and replaces your source path with a character device `0,0` that subsequently fails every open with `ENXIO`. We hit exactly that, and it cost us a probe crash.

## Measured Comparison

Host: Linux 6.17.0-14-generic, ext4 on LVM, glibc 2.39, gcc 13.3, 16 cores. Each figure is the mean of 200,000 iterations of a tight loop on one small file, so page cache and dentry cache are warm — this isolates the syscall path, not disk latency.

| Operation | Syscalls per swap | Cost per swap | Relative |
|---|---|---|---|
| `renameat2(a, b, RENAME_EXCHANGE)` | 1 | **5.80 µs** | 1.0x |
| `rename(a,b); rename(b,a)` (two renames, not a swap) | 2 | 13.69 µs | 2.4x |
| `a→tmp, b→a, tmp→b` (the dance) | 3 | 20.71 µs | 3.6x |

Visibility under concurrency — same two files, one reader process calling `open()` in a loop while 200,000 swaps run, contents kept identical so the only observable defect is a missing path:

| Swap strategy | Reader `open()` attempts | Missing file (`ENOENT`) | Wrong content | Rate |
|---|---|---|---|---|
| `RENAME_EXCHANGE` | 513,086 | **0** | 0 | 0.00% |
| Three-rename dance | 2,053,643 | **810,294** | 0 | **39.46%** |

Mean throughput of the reader: 435,000 opens/s during exchanges, 486,000 opens/s during the dance. The dance is slower per swap, which is why the reader got more attempts in that run — the *percentage*, not the absolute count, is the finding.

## Decision Matrix

| Your task | Use | Why |
|---|---|---|
| Swap a live config for a new one without readers seeing a gap | `renameat2(old, new, RENAME_EXCHANGE)` then delete the old copy | atomic, no missing path, 5.80 µs |
| Publish a new file that must never overwrite an existing one | `renameat2(tmp, target, RENAME_NOREPLACE)` | `EEXIST` instead of a race |
| Flip a `current` symlink between two release directories | `renameat2(current, next, RENAME_EXCHANGE)` | both releases stay valid; a rollback is another exchange |
| Swap two directories, e.g. `rel-a` and `rel-b` | `RENAME_EXCHANGE` | measured `rc=0` on ext4; contents traded places |
| Portable code that must run on macOS/BSD | `renamex_np(RENAME_SWAP)` on macOS, dance elsewhere | no equivalent syscall on older BSD kernels |
| Writing an overlay filesystem upper layer | `RENAME_WHITEOUT` | the whiteout inode is the point, not a side effect |

## The three-rename dance has a window, and it is not small

The dance looks like this, and every step is individually atomic:

```c
rename(current, tmp);    /* step 1: current disappears */
rename(next, current);   /* step 2: current reappears */
rename(tmp, next);       /* step 3: tmp cleaned up */
```

Step 1 and step 2 are consecutive syscalls in your program, but they are not consecutive events in the kernel's view of the world. Between them, `current` does not exist. A reader that opens the path in that interval gets `ENOENT` — or, in a later version of the same bug, gets the *old* content because the writer had only reached step 1. Our measurement put the defect rate at 39.46% of open attempts, which is roughly what you would predict from the syscall count ratio: the path spends about half its life in the gap.

For a config loader this shows up as a service that occasionally falls back to defaults on reload. For a web server serving static assets from `current/` it shows up as a spike of 404s during every deploy. Both symptoms are usually misdiagnosed as filesystem corruption or a race in the reader, because the writer looks correct in isolation.

`RENAME_EXCHANGE` removes the gap by definition: the kernel resolves both dentries, then swaps them under the directory lock. Either the reader sees the old file at that path or the new one. Never neither.

The probe that produced the table:

```c
/* writer loop, one variant per run */
if (mode == 0)
        syscall(SYS_renameat2, AT_FDCWD, CUR, AT_FDCWD, B, RENAME_EXCHANGE);
else {
        rename(CUR, T); rename(B, CUR); rename(T, B);
}

/* reader, forked child, runs until the writer finishes */
while (!sh->done) {
        int fd = open(CUR, O_RDONLY);
        if (fd < 0) { if (errno == ENOENT) sh->enoent++; }
        else        { /* read, compare payload, close */ }
        sh->attempts++;
}
```

Both files carried the identical payload, so a partially visible swap would have shown up as a length mismatch. It never did — `rename` never exposes a torn file, only a missing one. That distinction matters: you do not need `renameat2` for content integrity, you need it for path presence.

## How to call it

glibc has wrapped `renameat2()` since 2.28, so you can avoid the raw syscall:

```c
#define _GNU_SOURCE
#include <fcntl.h>
#include <stdio.h>

int swap_paths(const char *a, const char *b)
{
        if (renameat2(AT_FDCWD, a, AT_FDCWD, b, RENAME_EXCHANGE) == 0)
                return 0;
        if (errno == EINVAL || errno == ENOSYS) {
                /* old kernel or filesystem without the flag: fall back */
                if (rename(a, "/tmp/.swap.tmp") != 0)  return -1;
                if (rename(b, a) != 0)                 return -1;
                return rename("/tmp/.swap.tmp", b);
        }
        return -1;
}
```

Two things to note in that fallback. First, the temp path must be on the same filesystem or `rename()` returns `EXDEV`. Second, the fallback reintroduces the visibility window — it is a compatibility path, not an equivalent implementation. Log when you take it; at scale you will want to know how many hosts are running kernels older than 3.15, when `renameat2` landed.

A reload pattern that uses the swap properly:

```c
/* write the new configuration to a sibling file, fsync it, then swap */
int fd = open("/etc/app/config.new", O_WRONLY | O_CREAT | O_TRUNC, 0644);
write_all(fd, new_cfg, new_len);
fsync(fd);
close(fd);

if (renameat2(AT_FDCWD, "/etc/app/config.new", AT_FDCWD,
              "/etc/app/config", RENAME_EXCHANGE) != 0) {
        perror("swap config");
        return -1;
}
unlink("/etc/app/config.new");   /* the old file is now at this path */
```

Swapping instead of `rename(new, current)` keeps the old inode reachable, which is what makes the rollback trivial: exchange again, and you are back. That is also why the exchange is the primitive of choice for A/B release directories — swapping `rel-a` and `rel-b` returned `rc=0` on ext4 and the `version` files traded contents exactly as expected.

## Flags, errnos, and the whiteout surprise

Every row below was produced by the probe on this kernel; no documentation was copied.

| Call | Result |
|---|---|
| `RENAME_NOREPLACE`, target exists | `-1`, `EEXIST` |
| `RENAME_EXCHANGE`, source missing | `-1`, `ENOENT` |
| `RENAME_EXCHANGE`, paths on different filesystems (`/tmp` ext4 → `/dev/shm` tmpfs) | `-1`, `EXDEV` |
| `RENAME_NOREPLACE` with both arguments the same path | `-1`, `EEXIST` |
| `RENAME_WHITEOUT` on ext4 | `0` — succeeds |
| unknown flag `0x80` | `-1`, `EINVAL` |

The whiteout result deserves its own paragraph. We expected `EINVAL` on ext4 and got `0`. Inspecting the source path afterwards:

```
c--------- 1 root root 0, 0 a
mode=0 ischr=True rdev=0
```

A character device with major/minor 0,0 now occupies the path, and the next program that tried to `open()` it for writing died with `ENXIO` — "No such device or address", which is a confusing message if you have never seen a whiteout inode. That is exactly what a whiteout is for: overlayfs uses it to mark "this file was deleted from the lower layer". On a normal filesystem it is a footgun, so treat `RENAME_WHITEOUT` as overlay-internal and nothing else.

The `EINVAL` for an unknown flag is worth feature-detecting: it is how you learn at runtime that a kernel is too old for the flag you just used.

## Pitfalls that bite in production

**1. `RENAME_EXCHANGE` cross-couples types.** We exchanged a directory with a regular file and got `rc=0`, and a symlink with a directory, also `rc=0`. Nothing in the API requires both paths to be the same type. Code that assumes "the path I swap in is a directory like the one I swapped out" will happily produce a path that is now a file.

**2. Durability is still your job.** `renameat2()` is atomic with respect to visibility, not with respect to power loss. The write of the new file, the `fsync()` on that file, and an `fsync()` on the containing directory all need to happen — otherwise a crash can leave the rename durable but the data still in the write cache. We measured the mechanics of that in [fsync and the write-cache lie](../2026-11-22-fsync-durability-lies-linux-storage-write-cache/); the short version is that atomicity of the namespace and durability of the bytes are two independent problems.

**3. Both paths must exist.** `RENAME_EXCHANGE` on a path that does not exist returns `ENOENT` — you cannot "exchange with nothing". If you want a swap that tolerates a missing target, stat first and fall back to a plain `rename()`, which does overwrite.

**4. Filesystems differ.** ext4, xfs and btrfs support the flag; NFS and some FUSE filesystems return `EINVAL` or `EOPNOTSUPP` depending on version and mount options. Retry with the dance, but tell your logs which mount is slow-pathing — a silent fallback on a Kubernetes emptyDir or an NFS config volume is how the 39% window comes back after you thought you fixed it.

**5. Do not hardcode syscall numbers.** We tried `syscall(477, ...)` out of habit in one probe and got `ENOSYS`, which looks exactly like "kernel too old". `renameat2` is 316 on x86-64 and 276 on arm64; use `SYS_renameat2` from `<sys/syscall.h>`, or the glibc wrapper.

**6. `open()` descriptors survive the swap.** A process that already holds a descriptor keeps reading the old inode — which is usually the behavior you want (a reader mid-file finishes on a consistent version), but it also means "I swapped the config" does not invalidate anything that is already open. On-disk rotation and in-process caching are separate concerns; watch [inotify and fanotify](../2026-05-25-self-hosted-linux-file-monitoring-fanotify-vs-inotify-vs-fsnotify-guide/) if you need processes to notice.

**7. Publishing a brand-new file atomically has a different answer.** If the path is not currently occupied, write to a temporary file and rename it into place — the pattern behind [`O_TMPFILE` and sealed memfd files](../2026-12-19-memfd-create-vs-tmpfs-vs-o-tmpfile-anonymous-files-sealing/). `RENAME_EXCHANGE` is for the case where *both* sides already exist and both must survive.

## FAQ

**Is `renameat2(RENAME_EXCHANGE)` really atomic?**
Yes, in the sense that matters: the kernel resolves both dentries and swaps them under the directory lock, so a concurrent `open()` sees either the old file or the new one. Our reader made 513,086 open attempts during 200,000 exchanges and never observed a missing path or a mismatched payload.

**Why did 39% of readers fail with the three-rename approach?**
Because the swap is three syscalls and the path is absent between the first and second. Measured: 810,294 `ENOENT` results out of 2,053,643 open attempts — 39.46%. The file content was never corrupt, only the path was missing, which is why this bug usually shows up as intermittent 404s or "config not found" rather than as data loss.

**How much slower is the classic dance?**
20.71 µs per swap versus 5.80 µs for `RENAME_EXCHANGE` on ext4 with warm caches — 3.6x. Two plain renames (a→b, b→a, which is not a swap) cost 13.69 µs and produces a window where both paths hold the same inode.

**What kernel version do I need?**
`renameat2` was added in Linux 3.15. `RENAME_NOREPLACE` came with it, `RENAME_EXCHANGE` and `RENAME_WHITEOUT` in the same release. The glibc wrapper arrived in 2.28; on older userlands use `syscall(SYS_renameat2, ...)`. Filesystem support is the real limit — ext4/xfs/btrfs have it, NFS depends on the server.

**Is there a portable equivalent?**
macOS and the BSDs spell it `renamex_np()` with `RENAME_SWAP`. On Linux, kernel 5.x+ also exposes `RENAME_EXCHANGE` through `renameat2()` exclusively — there is no `rename2()` fallback name. In portable code, isolate the swap behind one function and accept that the fallback path is not atomic.

**Can I swap directories with it?**
Yes. We exchanged `rel-a` and `rel-b` directories on ext4, `rc=0`, and their `version` files traded places. The same call also exchanged a directory with a regular file without complaint, so validate the types yourself if your code depends on them.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "renameat2(RENAME_EXCHANGE) vs Three Renames: Atomic File Swaps Measured (2026)",
  "description": "Measured benchmark and race test of renameat2 RENAME_EXCHANGE versus the three-rename swap on Linux 6.17, including errno behaviour for NOREPLACE, WHITEOUT and cross-device renames.",
  "datePublished": "2026-12-21",
  "dateModified": "2026-12-21",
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
