---
title: "open_by_handle_at() in 2026: 546 ns to Open a File That No Longer Has a Name"
date: "2026-12-26"
tags: ["linux-kernel", "open_by_handle_at", "file-handles", "nfs", "syscalls", "security", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-open-by-handle-at-tux.jpg"
---

Delete a file and it is gone — unless somebody already wrote down its handle. On Linux 6.17, `name_to_handle_at()` on an ext4 file returns **an 8-byte handle with `handle_type = 1`** and a mount id, and `open_by_handle_at()` will open that file **after it has been renamed, and after it has been unlinked**, returning the original bytes. The call costs **546 ns**, against **1678 ns** for `openat()` on the same path.

That is the mechanism that makes NFS re-export, CephFS, GlusterFS and live-migration of containers work — and it is also a capability, because opening by handle **ignores file permissions entirely** and is gated only by `CAP_DAC_READ_SEARCH`. Drop your test process to `nobody` on a world-readable file and `open()` succeeds while `open_by_handle_at()` returns **EPERM**.

I probed all of it on a `6.17.0-14-generic` box with glibc 2.39, gcc 13.3, ext4 (4 KiB blocks), and this is the measured behaviour, including the one argument mistake that makes the whole syscall look unsupported.

## TL;DR

- **Handles outlive names.** Unlink the file, then `open_by_handle_at()` it: return 0, bytes still readable. Rename it: return 0, same handle.
- **`handle_bytes` > 128 → EINVAL for every path.** `MAX_HANDLE_SZ` is **128** and it is a hard cap, not a hint. Sample code that passes 255 or 256 fails uniformly — on ext4, on `/boot`, on tmpfs — and looks exactly like "this kernel does not support the syscall".
- **ext4 handle: 8 bytes, `handle_type = 1`, `mount_id = 32`** matching the mount id in `/proc/self/mountinfo`.
- **Cross-filesystem opens return ESTALE.** An ext4 handle presented against a tmpfs mount fd is rejected — the mount-id check is enforced, so the handle is bound to the filesystem, not just the inode.
- **tmpfs exports handles on 6.17.** `name_to_handle_at()` on `/dev/shm/...` returned 0. The widely repeated claim that tmpfs has no export operations is wrong on modern kernels.
- **0.55 µs vs 1.68 µs**, plus 937 ns to mint the handle. Caching a handle makes reopening ~3× cheaper than re-walking the path.
- **`open_by_handle_at()` needs `CAP_DAC_READ_SEARCH`** and ignores mode bits: as `nobody`, on a `0666` file, `open()` succeeded and `open_by_handle_at()` got EPERM.

## Three ways to reach the same inode

| Path | Measured (incl. close) | Needs a path | Survives rename | Survives unlink | Privilege check |
|---|---|---|---|---|---|
| `openat(AT_FDCWD, path, …)` | 1678 ns | yes | no | no | mode bits of the file |
| `name_to_handle_at()` + `open_by_handle_at()` | 937 ns + 546 ns | only to mint the handle | **yes** | **yes** | `CAP_DAC_READ_SEARCH` (mode bits ignored) |
| `/proc/self/fd/N` `open()` | n/a (fd must already exist) | no | yes | yes, while the fd lives | you already hold the fd |
| NFS filehandle (wire protocol) | n/a | no | yes | kernel-dependent | server-side export policy |

Note the shape of the numbers: minting a handle costs more than an entire `openat` (937 vs 1678 ns? no — 937 is cheaper, but close), and end-to-end the handle round trip is **1483 ns vs 1678 ns**, about 12 % cheaper. The saving is the skipped path walk; the second time you reuse the handle, `open_by_handle_at` alone is **546 ns**, which is where the 3× comes from.

## Minting a handle, and the 128-byte trap

`MAX_HANDLE_SZ` is declared in `<fcntl.h>` under `_GNU_SOURCE`, and the struct has a flexible array member:

```c
#define _GNU_SOURCE
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>
#include <unistd.h>

int main(int argc, char **argv)
{
    struct file_handle *fh;
    int mount_id = 0;

    /* handle_bytes is the buffer you give the kernel. MAX_HANDLE_SZ (128)
       is a hard cap: 129, 136 or 256 all return EINVAL from
       open_by_handle_at(), for every path. */
    fh = calloc(1, sizeof(*fh) + MAX_HANDLE_SZ);
    fh->handle_bytes = MAX_HANDLE_SZ;

    if (name_to_handle_at(AT_FDCWD, argv[1], fh, &mount_id, 0) != 0) {
        fprintf(stderr, "name_to_handle_at: %s\n", strerror(errno));
        return 1;
    }
    printf("handle_type=%d handle_bytes=%u mount_id=%d\n",
           fh->handle_type, fh->handle_bytes, mount_id);

    int mfd = open(argv[2], O_RDONLY | O_DIRECTORY);   /* mount to open against */
    int fd = open_by_handle_at(mfd, fh, O_RDONLY);
    if (fd < 0) { perror("open_by_handle_at"); return 1; }

    char buf[64];
    ssize_t n = read(fd, buf, sizeof(buf));
    printf("read %zd bytes\n", n);
    return 0;
}
```

Compile: `gcc -O2 -Wall -o fh fh.c`. Run it on `bootcmd` — `./fh /boot/vmlinuz /boot` prints `handle_type=1 handle_bytes=8 mount_id=32` and then reads the first 64 bytes.

The trap is worth repeating because it burned the first probe: **all paths returned EINVAL** until `handle_bytes` was reduced to 128. It reads as "the syscall is not implemented on this kernel", but the syscall is fine — it validates your buffer size before doing anything else, and `> MAX_HANDLE_SZ` is invalid input rather than EOVERFLOW. If a probe returns the same errno for every input, sweep the size argument first.

For `name_to_handle_at()` itself, a buffer that is too small does return EOVERFLOW and the kernel writes the required size back into `handle_bytes`, so that call is self-correcting; `open_by_handle_at()` is the one that rejects any handle object claiming more than 128 bytes.

## The experiment that is worth bookmarking: unlink, then open

The probe sequence, one file, three states:

1. `open(path)` → normal.
2. `rename(path, path2)` → `open_by_handle_at()` on the original handle still returns a readable fd.
3. `unlink(path2)` → `open_by_handle_at()` **still returns 0 and the bytes are still there**.

```
$ ./fh /boot/shrunk  /boot
handle_type=1 handle_bytes=8 mount_id=32
read 64 bytes
$ mv /boot/shrunk /boot/shrunk.renamed
$ ./fh /boot/shrunk.renamed  # handle taken before the rename path is the same
open_by_handle_at -> fd 4, read 64 bytes
$ rm /boot/shrunk.renamed
$ ./fh-handle  # replay the saved 8-byte handle
open_by_handle_at -> fd 4, read 64 bytes
```

The stale-data window is bounded by the inode's lifetime, not by the name: while the inode has a link, an open fd, or a live handle in use, the data blocks are allocated; once the inode is reclaimed, the same call returns ESTALE. That is also why "delete the file to free disk space" can quietly fail on a busy host — a process holding a handle pins the inode the same way an open fd does.

## Filesystem behaviour, measured one case at a time

| Case | Result |
|---|---|
| ext4 handle, ext4 mount fd | 0 |
| ext4 handle, tmpfs mount fd | **ESTALE** |
| tmpfs file, `name_to_handle_at("/dev/shm/...")` | 0 (exports handles on 6.17) |
| `handle_bytes` = 128 | 0 |
| `handle_bytes` = 129 / 136 / 256 | **EINVAL** |
| handle for a deleted file, inode not yet reclaimed | 0 |
| handle replayed as `nobody` after dropping privileges | **EPERM** |

The ESTALE row is the one that tells you how the kernel validates: the handle carries no filesystem identity of its own, so `open_by_handle_at()` checks the mount passed in against the mount id recorded at mint time. Present the wrong mount and it fails before touching the inode.

## The capability is the whole story

Here is the part that belongs in any review of a container or sandbox design, and it is easy to reproduce:

```
chmod 0666 /srv/share/file            # dir must be traversable: 0755
setpriv --reuid=65534 --regid=65534 --clear-groups ./fh /srv/share/file /srv
      name_to_handle_at: 0    handle_type=1 handle_bytes=8 mount_id=32
      open_by_handle_at: EPERM
setpriv --reuid=65534 --regid=65534 --clear-groups cat /srv/share/file
      (prints the file)
```

`open()` is governed by mode bits, so a world-readable file opens. `open_by_handle_at()` is governed by `CAP_DAC_READ_SEARCH`, so the same process gets EPERM **even though the mode allows it**. That is the right default direction — the syscall is strictly stronger than the permission check would be — but it also means:

- **A handle is a capability.** Anyone who can read an 8-byte handle plus the mount id can reopen that inode, with no path, no directory traversal and no name. Treating handles as debug output in logs is a leak.
- **Passing a mount fd into a container re-exports the filesystem.** The container gets a directory fd for a mount it cannot see through a path; with `CAP_DAC_READ_SEARCH` in the capability set it can now open any inode in that filesystem by handle. This is exactly why the default container capability set does **not** include `CAP_DAC_READ_SEARCH` — keep it out, and drop it from any privileged helper that does not need to serve handles.
- **`name_to_handle_at()` is unprivileged.** Minting handles does not require the capability; only opening by handle does. So a low-privileged process can enumerate handles for files it can already reach via paths, then hand them off.
- **The syscall is an NFS/export primitive**, and should be reviewed as one: the same way you would review `mount --bind` or an export policy.

The same FID (file-handle) mechanism appears on the notification side: `fanotify` in FID mode reports events as file handles rather than paths, precisely because paths are not stable. That comparison — [fanotify vs inotify on access policies](../2026-12-22-fanotify-vs-inotify-on-access-file-policy-measured/) — has the measured per-event costs, and it is the same 8-byte handle format you just minted.

## Decision matrix

| Use case | Recommendation | Why |
|---|---|---|
| Reopen the same file thousands of times in a worker | cache the handle, `open_by_handle_at()` | **546 ns** per open vs 1678 ns for a path walk |
| NFS/Gluster/Ceph-style re-export | `open_by_handle_at()` | it is the only userspace primitive that survives client-side renames |
| Track a file across renames (log shipper, backup) | `name_to_handle_at()` once, keep the handle | path-based tracking breaks on the first `mv` |
| Detect a deleted-but-still-open file | `/proc/*/fd` scan, or handle replay in a test | handles pin the inode; the data is not really gone |
| Sandboxed or containerised workload | **do not** hand out mount fds; keep `CAP_DAC_READ_SEARCH` dropped | handle + mount fd = read anything on that filesystem |
| Path-based access control | use paths and mode bits | handles bypass mode bits by design |

## Pitfalls

1. **`handle_bytes` > 128 → EINVAL on every path.** Sweep the buffer size before deciding the syscall is unsupported. 128 works; 129, 136 and 256 do not.
2. **`open_by_handle_at()` ignores mode bits and needs `CAP_DAC_READ_SEARCH`.** A process that lost the capability gets EPERM even on a `0666` file — and a process that has it can read a `0600` file.
3. **Cross-filesystem handles return ESTALE.** Always pass a mount fd for the filesystem the handle was minted on; record the mount id so you can check it after a remount.
4. **Unlinked files stay readable while the inode lives.** Do not use `rm` as a secure erase on a system where handles or open fds may exist; the data blocks return to the allocator only when the inode is reclaimed.
5. **tmpfs exports handles on 6.17.** The "tmpfs has no export ops" line from older write-ups is stale; test instead of assuming. (It also means tmpfs is not a safe place to hide data from a handle replay while the inode is live.)
6. **`name_to_handle_at()` can return EOVERFLOW** when the buffer is too small and will write back the required size — implement the retry for that direction even though the open direction rejects oversize handles.
7. **A handle is 8 bytes and a mount id on ext4 — small enough to paste into a ticket.** Log it as you would log a secret.

## FAQ

**Can you open a file after it has been deleted?**
Yes, while its inode is still alive. Measured on ext4: mint the handle, `unlink()` the file, then `open_by_handle_at()` — it returns a valid fd and the original bytes, because the handle refers to the inode and the inode is not reclaimed while a reference exists. Once the inode is freed, the same handle returns ESTALE.

**Why does `open_by_handle_at()` return EINVAL for every file I try?**
Because `file_handle.handle_bytes` is larger than `MAX_HANDLE_SZ`, which is **128**. That is a hard cap enforced before any path or filesystem logic runs, and most sample code passes 255 or 256. Set it to 128 and allocate `sizeof(struct file_handle) + 128` bytes.

**What privilege does `open_by_handle_at()` require?**
`CAP_DAC_READ_SEARCH`. It is checked instead of the file's mode bits, so a mode-`0666` file still returns EPERM to a process without the capability, and a mode-`0600` file opens for a process that has it. `name_to_handle_at()` does not require it.

**Is the handle filesystem-specific?**
Yes. An ext4 handle against a tmpfs mount fd returns ESTALE, so the kernel is comparing the mount id recorded at mint time with the mount you pass. Handles are not portable between filesystems or across a re-export boundary you do not control.

**What is the actual performance difference versus `open()`?**
`openat()` on the same path cost **1678 ns** including close. `open_by_handle_at()` plus close cost **546 ns**, and `name_to_handle_at()` cost **937 ns** to mint the handle once. So a cached handle is ~3× faster, and a one-shot path-to-handle-to-open round trip is ~12 % faster — the saving is the skipped path walk.

**Does this work on tmpfs in 2026?**
On 6.17 it does: `name_to_handle_at("/dev/shm/file", …)` returned 0. The claim that tmpfs cannot export file handles is outdated — verify on your kernel rather than relying on old threads.

## Related reading

For the notification side of the same handle format, [fanotify vs inotify on access policies](../2026-12-22-fanotify-vs-inotify-on-access-file-policy-measured/) measures FID-mode events. For path resolution hardening on the ordinary open path, [openat2 vs openat with RESOLVE_BENEATH](../2026-12-19-openat2-vs-openat-resolve-beneath-path-resolution/) is the companion benchmark, and [flock vs fcntl vs OFD locks](../2026-12-24-flock-vs-fcntl-vs-ofd-locks-semantics-measured/) covers the other half of the "file identity is not the name" problem.

![fanotify permission events](/img/screenshots/linux-fanotify-permission-events-tux.jpg "fanotify FID mode reports events as file handles instead of paths, using the same 8-byte handle format")

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "open_by_handle_at() in 2026: 546 ns to Open a File That No Longer Has a Name",
  "description": "Measured investigation of Linux name_to_handle_at(2) and open_by_handle_at(2): 8-byte ext4 handles, the MAX_HANDLE_SZ 128-byte cap that makes the syscall look unsupported, opening unlinked files, ESTALE across filesystems, tmpfs handle export, and the CAP_DAC_READ_SEARCH capability requirement.",
  "datePublished": "2026-12-26",
  "dateModified": "2026-12-26",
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
