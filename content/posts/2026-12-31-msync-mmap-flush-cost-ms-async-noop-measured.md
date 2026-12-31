---
title: "msync() in 2026: 584 µs Per Call to Flush a Page You Never Changed (MS_ASYNC Is a No-Op)"
date: "2026-12-31"
tags: ["linux-kernel", "syscalls", "filesystem", "mmap", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-msync-mmap-flush-tux.jpg"
---

You dirty one 4 KB page in an `mmap()`ed file and call `msync(addr, 4096, MS_SYNC)`. It takes **584 µs**. You call it again on a range you never touched: **584 µs**. You call it on `/dev/shm`: **217 ns**. The 584 µs is not the cost of writing your data — the data never mattered. It is the cost of a **device cache flush**, paid on every single call, identical to what `fsync()` charges.

The other half of the story is worse. `msync(addr, 64 MiB, MS_ASYNC)` on 64 MiB of freshly dirtied pages returns in **1.4 µs** and flushes **nothing** — a full `MS_SYNC` immediately afterwards still takes **17.13 ms**. `MS_ASYNC` on Linux is a syscall-shaped no-op, exactly as the manual page's BUGS section has said for years, and nobody reads the BUGS section.

Measured on this box: 16 vCPU Ryzen 7 7840HS, Linux 6.17.0-14-generic, gcc 13.3, ext4 over LVM (`/dev/mapper/ubuntu--vg-ubuntu--lv`), `/dev/shm` as the tmpfs control.

**TL;DR:** `msync(MS_SYNC)` is `fsync()` scoped to a page range — same price, same flush, but range-limited, which is the one thing it genuinely buys you (**4 KB of 64 MiB dirty: 0.77 ms vs 15.96 ms** for the whole mapping). `MS_ASYNC` does nothing at all. If you want durability, budget one flush per `msync` call, batch your ranges, and never put an `msync(MS_SYNC)` inside a per-page loop. If you do not need durability, drop the `MS_SYNC` — not the syscall, and not the flush.

## msync vs fsync vs fdatasync: measured on one file

| Call (4 KB page, 64 KiB file, 2,000 iterations) | ext4 | tmpfs `/dev/shm` | What it actually does |
|---|---|---|---|
| `msync(MS_SYNC)` clean page | **584,476 ns** | 217 ns | Full writeback of the range + device flush |
| `msync(MS_SYNC)` dirty page | **583,056 ns** | 224 ns | Same — dirty or not, you pay the flush |
| `msync(MS_ASYNC)` | **194 ns** | — | Nothing. Returns. |
| `fsync(fd)` clean fd | 583,236 ns | 134 ns | Full writeback + flush |
| `fdatasync(fd)` clean fd | 585,747 ns | — | Same cost; data-only savings do not show on a 1-byte file |
| `getpid()` (syscall floor) | 111 ns | — | Reference point for "a syscall costs this much" |

Read the clean-vs-dirty rows together: 584,476 vs 583,056. There is **no measurable difference**, which is the whole point — the price of `MS_SYNC` is the flush request to the block device, not the copying of your bytes. Confirm it two ways: the same call on tmpfs (no device behind it) is **217 ns**, and `fsync` of a **completely clean** fd on ext4 costs the same 583 µs. A 3,000x gap between "has a device to flush" and "does not" cannot be explained by page copying.

## Decision matrix

| Situation | Use | Why |
|---|---|---|
| You `mmap`ed a file and need the data durable before you tell a client "saved" | `msync(addr, len, MS_SYNC)` | Same guarantee as `fsync`, scoped to your pages |
| You want the write visible in the page cache but not durable | Do nothing | `MAP_SHARED` writes are already in the page cache; `MS_ASYNC` adds a 194 ns syscall and no behaviour |
| You dirty 64 MiB and want it on disk | One `msync(…, 64 MiB, MS_SYNC)` | 17.15 ms once, not 16,384 × 584 µs |
| You write through the syscall layer anyway | `fsync(fd)` / `fdatasync(fd)` | Equal cost, simpler mental model, no mapping to keep aligned |
| Latency matters more than durability | `MAP_SHARED` + no `msync`, or `write()` into page cache | Durability is the expensive part; drop it deliberately, not accidentally |
| You need to know which pages are actually resident | `mincore()`, not `msync` | `msync` tells you nothing about residency |

## The 64 MiB experiment: MS_ASYNC flushes nothing

One 64 MiB file, `MAP_SHARED` write mapping, every page dirtied in a `for` loop, timings around each call (`CLOCK_MONOTONIC`):

| Step | Call | Time |
|---|---|---|
| A | `msync(MS_SYNC)` over all 64 MiB, all pages dirty | **17.15 ms** |
| B | re-dirty all pages, `msync(MS_ASYNC)` over all 64 MiB | **0.0014 ms** |
| C | `msync(MS_SYNC)` immediately after B | **17.13 ms** |
| D | re-dirty all pages, `fsync(fd)` | **17.67 ms** |
| E | re-dirty all pages, `msync(MS_SYNC)` on the first **4 KB** only | **0.771 ms** |
| F | then `msync(MS_SYNC)` over all 64 MiB | **15.96 ms** |

Step C is the measurement that matters: if `MS_ASYNC` had queued anything useful, the follow-up `MS_SYNC` would have been cheaper than A. It was 17.13 ms — a rounding error from 17.15. **`MS_ASYNC` moved zero bytes.** The 1.4 µs it costs is the syscall entry, not a background start. There is no background thread you can accidentally rely on; the man page's ``BUGS`` entry ("`MS_ASYNC` … performs no action on Linux") is not pedantry.

Steps E and F are the useful half: syncing 4 KB out of 64 MiB of dirty pages cost 0.771 ms, and the remaining 63.9 MiB still cost 15.96 ms afterwards — so **`msync` really is range-limited**. That is the one genuine advantage over `fsync()`, and it is the reason `msync` exists on a shared mapping at all. Note that even the 4 KB case pays ~600 µs for the flush (see the clean-page number above) plus a small writeback charge.

Step A vs D: 17.15 ms against 17.67 ms. On this rig `msync(MS_SYNC)` over a full mapping and `fsync(fd)` are the same operation at the same price — 64 MiB in 17 ms is roughly **3.7 GiB/s** of writeback, which is the device, not the syscall.

The harness, reduced to its functional core:

```c
#define _GNU_SOURCE
#include <fcntl.h>
#include <sys/mman.h>
#include <unistd.h>

size_t sz = 64UL << 20;
int fd = open("/var/tmp/app.state", O_RDWR | O_CREAT | O_TRUNC, 0644);
ftruncate(fd, sz);
char *p = mmap(NULL, sz, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);

for (size_t i = 0; i < sz; i += 4096)      /* dirty every page */
    p[i] = (char)i;

int rc = msync(p, sz, MS_SYNC);           /* 17.15 ms on this box */
if (rc != 0)
    perror("msync");                       /* check it — errno table below */
```

Two things the snippet does that most real code does not: it checks `msync`'s return value, and it uses one range covering all dirty pages instead of a per-page loop. Sixteen thousand `msync(MS_SYNC)` calls over that same 64 MiB would have cost **9.6 seconds** of flush latency instead of 17 ms.

## The errno contract, measured

| Call | Result | Meaning |
|---|---|---|
| `msync(p + 1, 4096, MS_SYNC)` | **EINVAL (22)** | `addr` must be page-aligned — the check happens before the range is even validated |
| `msync(p, 0, MS_SYNC)` | **0** | A zero length is accepted and is a no-op, not an error |
| `msync(p, 4096, MS_SYNC \| MS_ASYNC)` | **EINVAL (22)** | The flags are mutually exclusive; combining them is rejected |
| `msync(p, 4096, 0x40)` | **EINVAL (22)** | Unknown flag bits are rejected, not ignored (there is no "future-proof" padding) |
| `msync((void *)0x10000, 4096, MS_SYNC)` | **ENOMEM (12)** | Address not covered by any mapping |
| `msync(p + 4096, huge_length, MS_SYNC)` | **ENOMEM (12)** | Range runs past the end of the mapping |
| `msync(p, 4096, MS_SYNC)` after `munmap(p, sz)` | **ENOMEM (12)** | Unmapped is unmapped, even though you still hold a pointer |
| `MAP_PRIVATE` writable mapping, `msync(…, MS_SYNC)` | **0** | Succeeds and does nothing useful — private pages were never going to be written back |
| `MAP_SHARED` + `PROT_READ` only, `msync(…, MS_SYNC)` | **0** | Allowed; there is nothing to flush |

The `MAP_PRIVATE` row is the trap that fails silently. A writable private mapping accepts `MS_SYNC`, returns success, and writes nothing — because private pages live in the process's own copy and the kernel has no reason to persist them. Code that "flushes the mmap" without noticing `MAP_PRIVATE` has a durability bug that no test will catch until the machine loses power.

## Pitfalls

1. **Never loop `msync(MS_SYNC)` per page.** Measured at 584 µs per call on ext4, a 64 MiB mapping turns 17 ms of work into 9.6 seconds of pure flush latency. Accumulate dirty ranges (or track the lowest and highest dirty offset) and issue one call.
2. **`MS_ASYNC` is not a cheaper durability path.** 1.4 µs, zero bytes flushed, no background I/O. If you were using it as "fire and forget", you have no persistence at all.
3. **`EINVAL` on the address means you passed an interior pointer.** `char *buf = base + offset;` fails unless `offset` is page-aligned — align it down with `base + (offset & ~(pagesize - 1))` and add the difference to the length.
4. **`msync` cannot extend a file and cannot fix a short mapping.** If your mapping is smaller than the data you want to persist, the write that goes past the mapping's end is a `SIGBUS`, not an `ENOMEM` — the file's size, not `msync`, bounds what you can touch.
5. **`msync` success does not mean the data is on stable storage on every stack.** The same caveat that applies to `fsync` applies here: the drive's own cache may still hold the data. The [fsync durability write-up](../2026-11-22-fsync-durability-lies-linux-storage-write-cache/) covers the layers above this syscall; this article is only the measurement of the syscall itself.

## Pairing msync with the right residency tools

`msync` is about writeback; it says nothing about which pages are resident. That is `mincore()`'s job, measured against `/proc/self/pagemap` in the [mincore vs pagemap comparison](../2026-12-29-mincore-vs-proc-pagemap-page-residency-measured/) — worth reading if you are trying to *predict* how much writeback a mapping will produce. If your real problem is that the kernel evicted your pages early, [process_madvise vs madvise](../2026-12-22-process-madvise-vs-madvise-memory-reclaim-measured/) is the reclaim side of the same machinery. And when the question shifts from "are my bytes on disk" to "are these two processes sharing this open file", the answer is a syscall, not a path comparison — [kcmp() vs /proc/PID/fd](../2026-12-31-kcmp-vs-proc-fd-vs-fstat-same-open-file-measured/). All four measure the same kernel's file and memory paths from different angles; the writeback number that surprises people is the one above: 584 µs to flush a page that was never dirty.

## FAQ

**Does `msync(MS_SYNC)` guarantee my data survives a power loss?**
It guarantees the kernel has issued writeback for the range and a flush to the device, the same guarantee `fsync()` gives. What the drive does with its own cache after that is a property of the device — see the layered discussion in the fsync durability article. `MS_ASYNC` guarantees nothing: it was measured flushing zero bytes.

**Why does `msync` cost 584 µs on a page I never modified?**
Because the cost is the flush request, not the data. Evidence from this rig: dirty and clean pages cost the same (583,056 vs 584,476 ns), `fsync` of a clean fd costs the same 583 µs, and the identical call on tmpfs — where no device exists to flush — costs 217 ns.

**Is `msync(MS_SYNC)` faster than `fsync()`?**
For a whole mapping, no: 17.15 ms vs 17.67 ms over 64 MiB. For a sub-range, yes by construction — that is the point of the syscall: 4 KB out of 64 MiB of dirty pages cost 0.771 ms, while the rest still needed 15.96 ms afterwards.

**What does `MS_ASYNC` actually do on Linux?**
Nothing measurable. 64 MiB of dirty pages "synced" in 1.4 µs, and a following `MS_SYNC` took 17.13 ms against 17.15 ms for a fresh flush. The man page's BUGS section documents that the call performs no action.

**Can I call `msync` on a `MAP_PRIVATE` mapping?**
Yes, and it returns 0. It also does nothing, because private pages are not shared with the file. That combination of "success" and "no persistence" is the most dangerous result in the table above.

**Does `msync` take flags other than `MS_SYNC`/`MS_ASYNC`?**
Passing both together, or an unknown bit such as `0x40`, returns `EINVAL` — flags are validated, not ignored. `MS_SYNC | MS_ASYNC` is rejected on Linux 6.17 rather than being treated as "the stronger of the two".

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "msync() in 2026: 584 µs Per Call to Flush a Page You Never Changed (MS_ASYNC Is a No-Op)",
  "description": "Measured msync() behaviour on Linux 6.17: 584 µs per MS_SYNC call on ext4 regardless of dirty state, MS_ASYNC flushing zero bytes, range-limited writeback of 4 KB out of 64 MiB, and the full errno table.",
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
