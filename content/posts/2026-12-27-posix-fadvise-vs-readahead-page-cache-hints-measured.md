---
title: "posix_fadvise in 2026: WILLNEED Fetches Only 128 KiB Per Call — Measured on Linux 6.17"
date: "2026-12-27"
tags: ["linux-kernel", "posix-fadvise", "page-cache", "syscalls", "performance", "benchmarks", "storage"]
draft: false
cover: "/img/screenshots/linux-posix-fadvise-page-cache-tux.jpg"
---

You open a 64 MiB file, call `posix_fadvise(fd, 0, 0, POSIX_FADV_WILLNEED)` to warm it, wait a second, and then ask the kernel what is actually cached. On this host the answer is **0.2 %** — 128 KiB out of 64 MiB. Not a partial prefetch. Not a slow prefetch still in flight. Exactly one read-ahead window, and then silence.

That single number changed how I use page-cache hints in production. I ran a four-point sweep of `read_ahead_kb` (128 → 1024 → 4096 → 8192) and the amount `WILLNEED` pulled tracked it linearly: **0.1 MiB, 1.0 MiB, 4.0 MiB, 8.0 MiB**. The syscall does not prefetch "the range you asked for". It prefetches one window, starting at the offset you gave it.

The other half of the story is the call people *think* evicts page cache and doesn't: `madvise(MADV_DONTNEED)` on a file mapping leaves residency at **100 %**, while `posix_fadvise(POSIX_FADV_DONTNEED)` drops it to **0.0 %** in 11.4 ms for 256 MiB.

## TL;DR

- **`posix_fadvise(WILLNEED)` prefetches one `read_ahead_kb` window per call, not the range.** With the default 128 KiB window, warming a 64 MiB file needs **512 calls**, not one.
- **Chunked WILLNEED works.** 512 calls of 128 KiB warmed 100 % of 64 MiB in **23.6 ms** and the following read ran at **5535 MiB/s**; a single 4 MiB-chunk attempt cached just **3.1 %** and read at 1963 MiB/s.
- **`madvise(MADV_DONTNEED)` does not drop page cache for file-backed mappings** — neither `MAP_SHARED` nor `MAP_PRIVATE`. Residency stayed 100 % in both cases. `MADV_PAGEOUT` did nothing either.
- **`posix_fadvise(DONTNEED)` on dirty pages blocks on writeback**: 256 MiB dirty took **87.8 ms**, versus **11.4 ms** for the same range clean — 7.7× more expensive. Data is preserved, but the call is no longer cheap.
- **Warm `read()` is 3.5× faster than a warm `mmap()` walk** on the same file: 16.6–18.7 GiB/s versus 4.7 GiB/s for the fault-driven walk over 256 MiB.
- **`POSIX_FADV_NOREUSE` is a no-op.** A cold read after `NOREUSE` behaved exactly like a plain cold read and the pages were cached anyway.

## Test setup

| Item | Value |
|---|---|
| Kernel | `6.17.0-14-generic` |
| CPU | 16 cores |
| RAM | 28 GiB |
| Filesystem | ext4 on LVM (`/dev/mapper/ubuntu--vg-ubuntu--lv`), 1.8 TB |
| `read_ahead_kb` | 128 KiB (default, swept up to 8192 for the window test) |
| Files | 64 MiB, 256 MiB and 512 MiB files built from `/dev/urandom` |
| Compiler | gcc 13.3, `-O2` |

Residency is measured with `mincore(2)` on a fresh `MAP_SHARED` mapping: every page whose low bit is set is present in the page cache. This matters — `mincore` on a *new* mapping is the only honest way to tell whether the cache still holds the data, because a mapping you already touched will report residency for its own PTEs. Bandwidth numbers come from a 1 MiB-buffer `read()` loop, single-threaded, nothing else running on the box.

## What WILLNEED really fetches

Cold-evict a 64 MiB file with `POSIX_FADV_DONTNEED`, call the prefetch primitive, sleep one second, measure residence.

| `read_ahead_kb` | `posix_fadvise(WILLNEED)` | `readahead(2)` | % of 64 MiB |
|---|---|---|---|
| 128 KiB | 0.1 MiB cached | 0.1 MiB cached | 0.20 % |
| 1024 KiB | 1.0 MiB cached | 1.0 MiB cached | 1.56 % |
| 4096 KiB | 4.0 MiB cached | 4.0 MiB cached | 6.25 % |
| 8192 KiB | 8.0 MiB cached | 8.0 MiB cached | 12.50 % |

Both entry points behave identically, and both track the queue's read-ahead setting exactly. That is the actionable finding: **the prefetch unit is a tunable, and on a default installation it is 128 KiB.** If you have ever wondered why a "prefetch this 2 GiB database file" call did nothing measurable, this is why.

The call itself returns instantly because the I/O is asynchronous — 0.059 ms for a 512 MiB range, 0.071 ms for `readahead()`. A fast return is not evidence that anything was read.

## Chunked warm-up is the fix, and it is cheap

The workaround is a loop whose chunk size is at most one window:

```c
int fd = open(path, O_RDONLY);
off_t chunk = 128 * 1024;            /* must be <= read_ahead_kb */
for (off_t off = 0; off < len; off += chunk)
    posix_fadvise(fd, off, chunk, POSIX_FADV_WILLNEED);
usleep(500000);                      /* the I/O is async */
close(fd);
```

Measured on a cold 64 MiB file:

| Chunk size | Calls | Time spent in calls | Cached after 0.5 s | Subsequent `read()` |
|---|---|---|---|---|
| 64 KiB | 1024 | 21.9 ms | **100.0 %** | 5604 MiB/s |
| 128 KiB | 512 | 23.6 ms | **100.0 %** | 5535 MiB/s |
| 4096 KiB | 16 | 0.9 ms | 3.1 % | 1963 MiB/s |

A 4 MiB chunk looks cheaper — 16 calls, under a millisecond — and it warms almost nothing: 3.1 % of the file, which is 16 calls × one 128 KiB window each. Per call the bookkeeping costs 21–55 µs, so 1024 calls to warm 64 MiB is a 22 ms investment that turns a 1.9 GiB/s read into a 5.5 GiB/s read. For a 10 GiB file that arithmetic still holds; the loop is O(size / window) syscalls, not O(size).

Note the post-warm read is 5.5 GiB/s, not the 16.6 GiB/s of a fully resident file. Half a second is not enough for the asynchronous reads to land for every page in a 64 MiB range on this box. If the next step is a throughput-sensitive read, give it a moment or verify with `mincore` instead of assuming.

## DONTNEED: what it costs, and what it does to dirty data

`POSIX_FADV_DONTNEED` is the eviction primitive. On clean, resident pages it is cheap and surgical:

| Operation | Time |
|---|---|
| 256 MiB clean + resident, one call | **11.4 ms** |
| 256 MiB dirty (written, never fsynced), one call | **87.8 ms** |
| 256 MiB written then `fsync()`ed, one call | 11.1 ms |
| Per-call cost, 4 KiB range (2000 calls) | 231–235 ns |
| Per-call cost, 64 KiB range | 327–329 ns |
| Per-call cost, 1 MiB range | 263–268 ns |
| Per-call cost, 16 MiB range | 314–320 ns |

The dirty case is the one that bites. `DONTNEED` on unwritten-back pages **forces the writeback first** — 256 MiB of dirty data made the call 7.7× slower than the clean case, and the call is synchronous. Your "cheap cache hint after a big write" is actually a 88 ms stall on a fast NVMe disk, and proportionally worse on anything slower. `fsync()` first and the same call drops to 11.1 ms.

Because `DONTNEED` is range-addressable, partial eviction works exactly as advertised. Evicting `[64 MiB, EOF)` from a fully-resident 512 MiB file left residency at 12.5 % — the first 64 MiB stayed warm. That is the trick for keeping a hot working set while discarding the tail of a streaming job.

## The `madvise` myth: which call actually drops page cache

This is the part that trips people up in code review. `MADV_DONTNEED` is documented as "the process's pages will be discarded", and it is widely assumed to be equivalent to `POSIX_FADV_DONTNEED` for mapped files. It is not.

| Call | Mapping | Page cache after | Residency |
|---|---|---|---|
| `posix_fadvise(DONTNEED)` | none (fd only) | dropped | **0.0 %** |
| `madvise(MADV_DONTNEED)` | `MAP_SHARED` file | intact | **100.0 %** |
| `madvise(MADV_DONTNEED)` | `MAP_PRIVATE` file | intact | **100.0 %** |
| `madvise(MADV_PAGEOUT)` | `MAP_PRIVATE` file | intact | **100.0 %** |

`MADV_DONTNEED` on a file mapping tears down *your* page tables. The pages stay in the page cache, and the next access refaults them at full speed — which is fine if that is what you wanted, and useless as an eviction strategy. `MADV_PAGEOUT` is a reclaim hint that works on anonymous and dirty pages; it did nothing measurable here for a clean file mapping. **Only the `fadvise` DONTNEED actually removes file pages from cache.**

If what you need is a prefault (fault all pages in now, avoid per-page faults later), that is `MAP_POPULATE` or `MADV_POPULATE_READ`, covered separately in our [prefault cost measurements](../2026-12-26-map-populate-vs-madv-populate-read-prefault-cost-measured/). And if you want to shrink the *process's* memory footprint rather than the host's cache, the reclaim path is `process_madvise`, which we measured in [process_madvise vs madvise](../2026-12-22-process-madvise-vs-madvise-memory-reclaim-measured/).

## Warm cache is fast, but `read()` beats `mmap()` for streaming

Same 256 MiB file, fully resident, three ways of consuming it:

| Path | Bandwidth |
|---|---|
| `read()` into a 1 MiB buffer, warm | **16.6–18.7 GiB/s** |
| `mmap()` + sequential touch of every page, warm | 4.7 GiB/s (54 ms) |
| `read()` with `O_DIRECT`, cold | 4.5 GiB/s |
| `read()` after `DONTNEED`, cold | 3.9–4.4 GiB/s |

The `mmap`walk is 3.5× slower than a warm `read()` because it pays a minor fault and a page-table installation per 4 KiB page — 65 536 faults for 256 MiB. That cost is invisible in microbenchmarks that touch the mapping repeatedly, and very visible in real code that maps a file once and streams through it. This is the concrete reason to prefer `read()` for a streaming scan and `mmap()` only when you need random access with locality. The `O_DIRECT` number is here as a sanity check: it is roughly the disk's honest ceiling on this box, so a cold `read()` at 3.9–4.4 GiB/s is already at the device limit — no amount of hinting will fix a cold read, only prefetching earlier than the consumer.

## Three production recipes that survived contact

**1. Backups and archival copies should not evict your working set.** Stream the file, then tell the kernel to forget it:

```bash
dd if=/var/backups/db-nightly.tar of=/dev/null bs=1M iflag=nocache
```

`dd`'s `iflag=nocache` calls `posix_fadvise(DONTNEED)` as it reads. Verified on this host: after `dd ... iflag=nocache` over a 64 MiB file, residency was **0.0 %**, while the same file read with `cat` left **100.0 %** resident. For writes, `oflag=nocache` is the equivalent. Without this, every nightly scan of a 40 GiB archive flushes the rest of your cache and the next hour's queries come from disk.

**2. Drop a specific file's pages from Python** without shelling out:

```python
import ctypes, os

libc = ctypes.CDLL("libc.so.6", use_errno=True)
libc.posix_fadvise.argtypes = [ctypes.c_int, ctypes.c_long, ctypes.c_long, ctypes.c_int]

POSIX_FADV_WILLNEED, POSIX_FADV_DONTNEED = 3, 4

def evict(path: str, offset: int = 0, length: int = 0) -> int:
    fd = os.open(path, os.O_RDONLY)
    try:
        return libc.posix_fadvise(fd, offset, length, POSIX_FADV_DONTNEED)
    finally:
        os.close(fd)
```

Set `argtypes` or the 64-bit `off_t` arguments get truncated to `int` and offsets beyond 2 GiB silently wrap — a bug that only shows up on large files, which is exactly where you need this call.

**3. Verify before you trust.** Always measure residency instead of assuming:

```c
unsigned char vec[NPAGES];
mincore(mapping, len, vec);
size_t resident = 0;
for (size_t i = 0; i < NPAGES; i++)
    if (vec[i] & 1) resident++;
printf("%zu of %d pages cached\n", resident, NPAGES);
```

## Pitfalls

- **A single `WILLNEED` on a huge range is close to a no-op.** It fetches one window. Budget `size / read_ahead_kb` calls, or raise `read_ahead_kb` (`echo 4096 > /sys/block/dm-0/queue/read_ahead_kb`) — but that changes read-ahead for every file on the device, not just yours.
- **`readahead(2)` is capped by the same window.** Identical numbers in the sweep above. There is no "prefetch everything" syscall.
- **Both prefetch calls return in microseconds because the I/O is asynchronous.** Do not read the latency as a success signal; check `mincore` a moment later.
- **`POSIX_FADV_NOREUSE` did nothing.** Man pages have long documented it as a no-op on Linux, and the measurement agrees: a cold read after `NOREUSE` was 4317 MiB/s (cold) and the pages were cached 100 % anyway. It will not stop a streaming pass from polluting cache — use `DONTNEED` afterward.
- **`DONTNEED` on dirty pages forces writeback and blocks.** 87.8 ms for 256 MiB versus 11.4 ms clean. Call `fsync()` first if you care about latency; call `DONTNEED` at all if you care about cache pollution and can absorb the write.
- **`madvise(MADV_DONTNEED)` does not evict file pages.** Residency stayed at 100 % for both `MAP_SHARED` and `MAP_PRIVATE`. Only `fadvise(DONTNEED)` moves the number.
- **Dropping cache does not speed up the *next* cold read.** All it buys is memory for something else; a cold `read()` at 3.9–4.4 GiB/s is already at this device's limit.

## FAQ

**Why did `posix_fadvise(WILLNEED)` on a 64 MiB file cache only 128 KiB?**
Because the syscall prefetches a single read-ahead window — the device's `read_ahead_kb`, 128 KiB on a default installation — starting at the offset you passed. Raising `read_ahead_kb` to 8192 KiB made the same call cache 8.0 MiB, so the window is the unit, not the range.

**So how do I actually warm a large file?**
Loop `posix_fadvise(fd, off, chunk, POSIX_FADV_WILLNEED)` with `chunk <= read_ahead_kb` and give the asynchronous I/O a moment. 512 calls of 128 KiB warmed 100 % of a 64 MiB file in 23.6 ms and lifted the subsequent read from 1963 MiB/s to 5535 MiB/s.

**Does `madvise(MADV_DONTNEED)` drop page cache?**
No — for file-backed mappings it only tears down the calling process's page tables; `mincore` on a fresh mapping still reported 100 % residency after the call, for both `MAP_SHARED` and `MAP_PRIVATE`. Use `posix_fadvise(POSIX_FADV_DONTNEED)` when the goal is eviction.

**Is `POSIX_FADV_DONTNEED` on dirty pages safe?**
Safe, but not free: the kernel writes the dirty pages back before dropping them, so the call blocked for 87.8 ms per 256 MiB compared with 11.4 ms for clean pages. No data was lost in the measurement — the file read back correctly.

**Does any of this matter on a machine with plenty of RAM?**
Only when cache is contended, which is the normal state for a busy database or build host. The 7.7× dirty-eviction penalty and the 3.5× `mmap` versus `read()` gap show up long before the machine is out of memory.

**Is `dd iflag=nocache` really the same syscall?**
Yes — GNU `dd` implements it with `posix_fadvise(DONTNEED)` on the range it just consumed. Measured here: 0.0 % residual residency after `dd ... iflag=nocache`, 100 % after the same read with `cat`.

## Related reading

For the metadata side of the same file I/O path, our [statx vs stat measurements](../2026-12-24-statx-vs-stat-metadata-syscall-measured/) show which fields cost a trip to the inode, and the [sendfile, splice and copy_file_range benchmarks](../2026-12-15-sendfile-splice-copy-file-range-zero-copy-measured/) cover the zero-copy primitives that bypass the page cache entirely. If you are sizing caches for a container host, the [I/O priority and cgroup io.weight guide](../2026-05-23-self-hosted-linux-io-priority-management-ionice-cgroup-iopriority-guide/) is the control-plane counterpart to these hints.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "posix_fadvise in 2026: WILLNEED Fetches Only 128 KiB Per Call — Measured on Linux 6.17",
  "description": "Measured behavior of posix_fadvise and readahead on Linux 6.17: the one-window prefetch cap, chunked warm-up loops, DONTNEED cost on dirty pages, and why madvise(MADV_DONTNEED) never evicts file cache.",
  "datePublished": "2026-12-27",
  "dateModified": "2026-12-27",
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
