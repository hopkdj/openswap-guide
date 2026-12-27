---
title: "getdents64 in 2026: 232 ns Per Entry and the 512-Byte Buffer Trap"
date: "2026-12-28"
tags: ["linux-kernel", "syscalls", "getdents64", "filesystem", "performance", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-getdents64-dirwalk-tux.jpg"
---

Every "list the directory" call you write ends up in exactly one place: `getdents64()`. It costs **275 ns** even when it returns nothing at all, and **232 ns per entry** when it does — which means walking a 20,000-file directory costs **4.6 ms** no matter what buffer you hand it.

That last part surprised me. I ran the same 20,000-entry directory through buffer sizes from 512 bytes to 256 KiB, expecting the classic "bigger buffer, fewer syscalls, faster scan" curve. Per-entry cost came out **flat between 219 and 261 ns** across all ten buffer sizes. The syscall count dropped from **1,251 to 3** — and total time moved by less than 6 %.

Here is what the kernel actually charges for, measured on a 16-core host running `6.17.0-14-generic`, gcc 13.3, glibc 2.39, with both an ext4 volume and a tmpfs mount for comparison.

## TL;DR

- **`getdents64()` returns 275 ns/call when it has nothing to return** (vs 112 ns for `getpid()`). That is the pure syscall-plus-position-check floor.
- **Per-entry cost is ~232 ns, and buffer size does not change it.** 512 B → 1,251 syscalls for 20,000 entries; 256 KiB → 3 syscalls. Both land at 4.8–5.1 ms.
- **`readdir()` is not a syscall.** glibc's `opendir()` allocates a **32 KiB** buffer and refills it with `getdents64`; my measured `readdir()` loop (4.63 ms) matches a hand-rolled 32 KiB `getdents64` loop (4.6 ms).
- **The real cost multiplier is `stat`, not `getdents`.** Adding one `fstatat()` per entry takes the same walk from **4.63 ms to 34.75 ms** — a **7.5×** jump, at ~1.5 µs per file.
- **tmpfs is not faster.** 20,000 entries on tmpfs: 219–268 ns/entry, `readdir` 4.86 ms vs 4.72 ms on ext4.
- **A 16-byte buffer fails with `EINVAL`.** 32 bytes is the smallest that works, because the kernel must fit at least one `linux_dirent64` record.
- **Legacy `getdents` saves nothing** — 231.7 µs vs 232.2 µs for the same 20,000-entry scan at 32 KiB — and it throws away `d_type`.

## The measured table: buffer size vs syscall count

Same directory, 20,000 small files, 5 repetitions each, `lseek(fd, 0, SEEK_SET)` between scans so the page cache stays hot. "Syscalls" counts only calls that returned entries.

| Buffer | Syscalls per scan | ns per syscall | ns per entry |
|---|---|---|---|
| 512 B | **1,251** | 4,047 | 234 |
| 1 KiB | 626 | 8,331 | 261 |
| 2 KiB | 313 | 15,112 | 237 |
| 4 KiB | 157 | 28,553 | 224 |
| 8 KiB | 79 | 55,868 | 221 |
| 16 KiB | 40 | 126,539 | 253 |
| **32 KiB** | 20 | 226,066 | **226** |
| 64 KiB | 10 | 452,031 | 226 |
| 128 KiB | 5 | 877,496 | 219 |
| 256 KiB | **3** | 1,693,285 | 254 |
| `readdir()` (glibc) | ~20 hidden | — | 230 |
| `scandir()` (sorted) | ~20 hidden | — | 256 |

The arithmetic fits a two-parameter model almost exactly:

```
scan_time ≈ 275 ns × syscall_count + 232 ns × entry_count
```

For 20,000 entries that is 5.06 ms at a 512 B buffer (measured: 5.06 ms) and 4.79 ms at 256 KiB (measured: 4.80 ms). The syscall overhead is **6.5 % of the walk** at the pathological buffer size and **0.2 %** at the sane one.

## Decision matrix: what to actually use

| Situation | Use | Why |
|---|---|---|
| Need names only, any language | `readdir()` / `os.scandir()` | glibc already gives you the 32 KiB buffer and `d_type` |
| Need names + types, no `stat` | `getdents64` or `scandir()` with no sort | `d_type` is free; `stat` is 1.5 µs |
| Need file sizes / mtimes | batch `fstatat` in the same loop | there is no bulk-stat syscall; `statx` costs the same |
| Need a sorted listing | collect, then `qsort` | sorting 20,000 entries cost 0.5 ms — cheaper than re-scanning |
| Directory > 100k entries | 64–256 KiB buffer | cuts syscalls to single digits, per-entry cost unchanged |
| Recursive tree walk | one `openat()` + `fstatat` per dir, reuse a `dirfd` | avoids re-walking full paths |

## What `getdents64` is really returning

The struct is 19 bytes of header plus the name, padded to an 8-byte boundary:

```c
struct linux_dirent64 {
    unsigned long long d_ino;    /* 8  inode number                */
    long long          d_off;    /* 8  opaque "cookie" for the next record */
    unsigned short     d_reclen; /* 2  size of this record, incl. padding  */
    unsigned char      d_type;   /* 1  DT_REG / DT_DIR / DT_LNK ...        */
    char               d_name[];  /* NUL-terminated name                   */
};
```

You parse it by walking the buffer yourself — there is no libc wrapper, which is why most code goes through `readdir()` instead:

```c
int fd = open("/var/log", O_RDONLY | O_DIRECTORY);
char buf[65536];
long n;
while ((n = syscall(SYS_getdents64, fd, buf, sizeof(buf))) > 0) {
    for (long off = 0; off < n; ) {
        struct linux_dirent64 *d = (void *)(buf + off);
        handle(d->d_name, d->d_type);
        off += d->d_reclen;   /* never off += 1 */
    }
}
close(fd);
```

Two things fall out of the real records on this host: a 12-character filename produces `d_reclen = 32`, and `d_type` is populated (`8` = regular file), so `readdir()`-style type checks cost nothing. On filesystems that cannot supply the type, `d_type` is `DT_UNKNOWN` and you are forced back to a `stat` — which is the 1.5 µs line item above.

The order is raw directory order, not sorted. Dumping the first records of a directory with 200 sequential names returned `f000188.txt`, `f000119.txt`, `f000060.txt`, `f000152.txt`. If your output looks unsorted, that is the filesystem's hash order leaking through, not a bug in your loop.

## Why `readdir()` is not 20,000 syscalls

glibc's `opendir()` allocates a 32 KiB buffer; `readdir()` hands you a pointer into it, and only calls `getdents64` again when the cursor runs off the end. That is exactly the 32 KiB row of the table — 20 syscalls for 20,000 entries, 226 ns each.

This means the popular advice "switch from `readdir` to raw `getdents64` for speed" is worth **nothing** on glibc. It is worth something on musl, whose buffer is a page (4 KiB), and it is worth a lot if you are (a) reading `d_type` where glibc was doing a `stat` for you anyway, or (b) processing millions of directories where the per-`opendir` allocation shows up.

What did move the needle in my tests was `stat`. On the same 20,000 files:

| Loop | ms per scan | ns per entry |
|---|---|---|
| `readdir()` only | **4.63** | 230 |
| `readdir()` + `fstatat()` | **34.75** | 1,737 |
| `fstatat()` on one hot path, 1M times | — | 931 |

`readdir + stat` is the `ls -l` workload, and it is **7.5×** the cost of listing names. A 20,000-file directory scanned for sizes takes 35 ms per pass; cron jobs that do this every minute are spending 2 seconds of CPU per hour on metadata alone. Nothing about `getdents64` tuning can fix that — you need to *not* stat, or to cache.

## tmpfs vs ext4: the surprise is how little differs

I created both directories fresh and ran the identical scan. At 32 KiB, ext4 measured 232.2 µs per syscall and tmpfs 219.3 µs; `readdir` came out 4.72 ms vs 4.86 ms. Per-entry cost was **232 ns on ext4, 243 ns on tmpfs** — tmpfs was marginally *slower*.

The reason is that `getdents64` is not doing I/O in either case. It is walking the in-memory dentry tree and copying records to your buffer; the page-cache and filesystem-specific work already happened when the directory was created. This is why the numbers are so stable across buffer sizes, machines, and filesystems: you are measuring `copy_to_user` plus dentry traversal, not disk.

For a cold directory (after a drop-caches or on a fresh container), the readdir path does trigger readahead — but the syscall you are timing still returns from memory, and the cost shows up as latency on the *first* pass only. Directory listings are cache-bound, so the practical advice is: scan once per process, not once per request.

## Pitfalls that bite production code

**Buffer too small returns `EINVAL`, not a short read.** I swept buffer sizes: 16 bytes → `ret=-1 EINVAL`; 32 bytes → `ret=32`. Allocate at least a few KiB — there is no reason to go below `PAGE_SIZE`, and there is no benefit above 256 KiB.

**`d_off` is a cookie, not a byte offset.** On ext4 it is a hash position, on NFS it is a server-supplied cookie, and on some filesystems it can be reused after concurrent modification. Never do `lseek(fd, d_off, SEEK_SET)` to resume; store the cookie and pass it back via `seekdir`-style logic only if the documentation for your filesystem promises it is stable.

**`lseek(fd, 0, SEEK_SET)` is the only safe rewind.** My benchmark relies on it: for directory file descriptors, offset 0 means "start over". Reading twice without the rewind silently returns zero entries and looks like an empty directory.

**A directory that changes during the walk may repeat or skip entries.** `getdents64` gives no snapshot semantics. If you are deleting while listing, collect first, then unlink.

**Recursion exhausts file descriptors long before it exhausts memory.** Each level of a depth-first walk holds an open `dirfd`; deep trees hit `EMFILE` at ulimit, not at RAM. Keep one `dirfd` per level and `close()` in the same scope, or convert paths with `openat()` relative to the parent fd.

**`d_type` is `DT_UNKNOWN` on some mounts** (notably older NFS, XFS with `ftype=0`, some FUSE). Code that branches on `d_type == DT_DIR` must fall back to `fstatat`, or it will silently treat directories as files.

**The legacy `getdents` syscall is not a shortcut.** At 32 KiB both syscalls measured within 0.2 % of each other on the same directory, and legacy `getdents` omits `d_type` entirely — you pay extra stats for nothing. It exists for 32-bit compatibility, not for speed.

## FAQ

**Is `readdir()` a system call?**
No. glibc implements it as a userspace cursor over a 32 KiB buffer that `getdents64` fills. `strace -c -e trace=getdents64` on a program that calls `readdir()` a million times shows roughly one syscall per 1,000 names, not one per name.

**Does a bigger buffer make `getdents64` faster?**
Barely. Per-entry cost was flat at 219–261 ns from 512 B to 256 KiB. The syscall count falls from 1,251 to 3 for 20,000 entries, but each syscall is only 275 ns of overhead, so the total saving is about 300 µs on a 4.7 ms scan.

**Why is `readdir()` + `stat()` 7.5× slower than `readdir()` alone?**
Because `stat` on a path is a full name lookup plus an inode fetch: 931 ns on a hot single path, ~1.5 µs per file when interleaved with a directory walk. 20,000 of those is 30 ms on top of a 4.6 ms listing. This is the cost of `ls -l`, not the cost of listing.

**Should I use `getdents64` directly in Go, Rust or Python?**
Almost never. The standard libraries already use a large buffer and expose `d_type` (Go's `os.ReadDir` returns `DirEntry.Type()` without a `stat`; Python's `os.scandir()` does the same). Reach for the raw syscall only when you need to avoid the per-`opendir` allocation, or when you are auditing what the library actually does.

**Does `getdents64` scale with the number of files in the directory?**
Linearly: 200 entries took 0.047 ms, 2,000 took 0.44 ms, 20,000 took 4.63 ms. The 100× growth in entries produced a 98× growth in time, so there is no superlinear cliff to design around — but it also means there is no fixed cost you can amortize away.

**Can I trust the buffer contents after the next call?**
No. Every `getdents64` call overwrites the buffer from the start. Duplicate the names (`strdup`, `memcpy` into your own arena) if you need them after the loop advances.

## Related reading

For the metadata side of the same walk, our [statx vs stat measurements](../2026-12-24-statx-vs-stat-metadata-syscall-measured/) break down which fields cost what, and the [sendfile, splice and copy_file_range benchmarks](../2026-12-15-sendfile-splice-copy-file-range-zero-copy-measured/) cover the data-movement syscalls that usually follow a directory scan. If your walker also watches for changes, the [eventfd, timerfd and signalfd comparison](../2026-12-22-eventfd-vs-timerfd-vs-signalfd-linux-event-descriptors-measured/) has the same methodology applied to notification descriptors.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "getdents64 in 2026: 232 ns Per Entry and the 512-Byte Buffer Trap",
  "description": "Measured cost of getdents64 on Linux 6.17 across buffer sizes from 512 B to 256 KiB, versus glibc readdir, scandir, legacy getdents and per-entry fstatat.",
  "datePublished": "2026-12-28",
  "dateModified": "2026-12-28",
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
