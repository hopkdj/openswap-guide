---
title: "mincore() vs /proc/self/pagemap in 2026: 512 MB Checked in 0.73 ms, 1.7x Faster Than a Batched pread()"
date: "2026-12-29"
tags: ["linux-kernel", "syscalls", "memory-management", "pagemap", "mincore", "performance", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-mincore-pagemap-tux.jpg"
---

A 512 MB anonymous mapping, one in every eight pages touched: **16,384 pages resident, 114,688 holes**. `mincore()` answered for all 131,072 pages in **0.73 ms** and got the count exactly right. The same question asked through `/proc/self/pagemap` cost **1.22 ms** when batched into a single 1 MB read, and **83.6 ms** when asked one page at a time — a 114x difference that has nothing to do with the kernel and everything to do with how the tool was written.

Residency introspection is the backbone of cache-warming logic, hot-set eviction, checkpoint/RSS accounting, and the "should I read this file again?" branch inside a dozen daemons. It is also the syscall family people get wrong most often, because the two interfaces look interchangeable and behave nothing alike under load.

![Linux kernel page residency interfaces](/img/screenshots/linux-mincore-pagemap-tux.jpg "mincore() vector versus /proc/self/pagemap entries: cost, granularity and permission requirements")

## Quick Verdict

- **Checking whether a range is in page cache and you own the mapping:** `mincore()`. 5.6 ns per page on a mixed mapping, one syscall, no file descriptors, no privileges.
- **You need physical frame numbers, page flags, or per-page metadata:** `/proc/self/pagemap` — and read it in **bulk**. One `pread()` of `npages * 8` bytes, never a loop of 8-byte reads.
- **You want to force pages in rather than observe them:** neither. Use `MADV_WILLNEED`, and then expect a probe to lie to you afterwards because readahead has already pulled in more than you asked for.
- **Never** use a residency probe as a substitute for reading the data. A page can be resident at the instant you check and evicted before your `read()` lands.

## Three Ways to Ask Whether a Page Is in RAM

**`mincore(2)`** walks the page tables of a virtual range and writes one status byte per 4 KB page. Bit 0 of each byte is 1 when that page is resident. It reports residency for the *calling process's* mapping only — there is no way to ask about another process's address space — and it never faults anything in. It is a pure observation call.

**`/proc/self/pagemap`** is a binary file where entry `N` covers virtual page `N` of the process. Each entry is 8 bytes: bit 63 is "page present", bits 55-0 are the PFN — but the PFN field reads as zero unless the process has `CAP_SYS_ADMIN`, and even then it is only meaningful for pages that are present. The granularity matches `mincore()`, the privilege model does not.

**Touching the page** — the naive probe. Read one byte per 4 KB; if it was resident you pay a cache hit, if it was not you pay a minor fault. It measures what you want to know indirectly and destroys the thing you are measuring, since the probe itself makes the page resident.

The difference in syscall count is the entire performance story. `mincore()` is one syscall for an arbitrary range. `pagemap` is one file offset per page unless you deliberately batch, and the batching API is just `pread()` with a big buffer.

## The Test Rig

| Setting | Value |
|---|---|
| Kernel | 6.17.0-14-generic |
| Host | 16 vCPU, 28 GiB RAM |
| Mapping | 512 MB `MAP_PRIVATE｜MAP_ANONYMOUS｜MAP_NORESERVE` |
| Density variants | all pages touched / every 8th page / nothing touched |
| Vector | 131,072 bytes (`1 byte per 4 KB page`) |
| Timing | `CLOCK_MONOTONIC`, 15 repetitions, median reported |
| Transparent huge pages | `madvise` mode, `AnonHugePages: 0 kB` for the mapping |

The 1-in-8 pattern is the interesting one. It is not synthetic: it is what a sparse index, a partially warm JIT cache, or a mostly-cold mmap'd data file looks like after a sequential pass.

## Measured Cost per Page

| Probe | Range | Pages | Median call | ns per page | Correct answer |
|---|---|---|---|---|---|
| `mincore()`, all resident | 512 MB | 131,072 | **0.098 ms** | **0.75** | resident = 131,072 ✓ |
| `mincore()`, 1-in-8 resident | 512 MB | 131,072 | **0.730 ms** | **5.58** | resident = 16,384 ✓ |
| `mincore()`, nothing resident | 512 MB | 131,072 | 0.091 ms | 0.70 | resident = 0 ✓ |
| `mincore()`, 1 page (syscall floor) | 4 KB | 1 | 637 ns | — | ✓ |
| `pread()` pagemap, batched | 512 MB | 131,072 | **1.222 ms** | 9.32 | present = 16,384 ✓ |
| `pread()` pagemap, 8 bytes at a time | 512 MB | 131,072 | **83.6 ms** | 638 | present = 16,384 ✓ |
| `pread()` pagemap, batched, read cost only | — | — | 1 MB transferred | — | — |
| Minor fault (refault after `MADV_DONTNEED`) | 32 MB | 8,192 | 11.2 ms | 1,369 | — |

Two surprises worth stopping on.

**Sparse is 7.5x more expensive per page than dense.** All-resident scanning costs 0.75 ns/page; the 1-in-8 mapping costs 5.58 ns/page for the *same number of pages*. The kernel's `mincore()` walk batches consecutive present PTEs and fills the vector a chunk at a time; a missing PTE terminates the batch and forces a restart, so a mapping that alternates present/absent pays the setup cost over and over. Dense mappings are the fast path, sparse mappings are the slow path, and the untouched mapping is fast again because an entire unallocated PTE level is skipped at once.

**File-backed mappings are 45x slower than anonymous ones.** A cold 256 MB `MAP_SHARED` file mapping scanned at **34.7 ns/page** (2.28 ms for 65,536 pages) versus 0.75 ns/page for a dense anonymous range. For a file the kernel cannot merely read a PTE; it has to walk the inode's page cache to decide whether the page exists at all. If you are probing a huge file mapping, budget for the slow number.

## A Batched pagemap Read Is Only 1.7x Slower — a Loop Is 114x Slower

The per-page `pread()` loop is the version that shows up in shell scripts and quick tools, and it is catastrophic: 131,072 syscalls, 638 ns each, 83.6 ms total. The batched version collapses that into a single read of `npages * 8` bytes:

```c
/* batched: one pread for the whole range */
uint64_t *ents = malloc(npages * 8);
off_t off = (off_t)(((uintptr_t)p / 4096) * 8);
ssize_t got = pread(pagemap_fd, ents, npages * 8, off);
size_t present = 0;
for (size_t i = 0; i < npages; i++)
    if (ents[i] & (1ULL << 63)) present++;
```

That reads **1,024 KB** for a 512 MB range and lands at 9.32 ns/page. So the honest ranking is: `mincore()` 0.73 ms, batched pagemap 1.22 ms, naive pagemap 83.6 ms. The gap between the first two is real but modest — it is roughly the cost of materialising 8 bytes of metadata per page instead of 1, plus `mincore()`'s ability to stop at the PTE level.

The permission split is what actually decides between them. Running as root on this box, the PFN field came back populated for all **16,384** present pages. As an unprivileged user the present bit still works but the PFN is masked — so a monitoring daemon that wants "is this page resident" does not need privileges at all, and any design that demands them for that purpose is over-specified.

## Making the Answer Change: DONTNEED and Re-fault Cost

Residency observations are only useful if they move. Half of the 512 MB mapping was dropped with `madvise(MADV_DONTNEED)`, and the re-probe came back with **0 resident pages in the low half and 8,192 in the high half** — exact, no stale entries, no lag.

Re-populating the dropped half by touching every eighth page cost **11.2 ms** for 8,192 minor faults, or **1,369 ns per fault**: 245x the cost of the `mincore()` probe that would have told you the pages were gone. That ratio is the whole argument for probing before reading. A daemon that checks residency of a 512 MB hot set for 0.73 ms can skip a re-read that would cost 11 ms in faults alone, before any actual I/O.

The same check scales down: the syscall floor is **637 ns** for a single page, against 110 ns for a bare `getpid()` — the extra half-microsecond is the vector copy and VMA lookup. Probing one page in a tight loop is pointless; probe in batches or don't bother.

## Why "Warming the Cache" Breaks Your Probe

The most common real-world failure is not performance, it is a false positive that appears *after* you warm something. A 256 MB sparse file was mapped, `mincore()` reported **0 resident pages** — cold, as expected. Then one byte was read out of every eight pages: 8,192 pages touched, 12.5 % of the file. The re-probe reported **65,536 of 65,536 pages resident: 100 %**.

Nothing was wrong with `mincore()`. The kernel's readahead had pulled in 128 KB chunks around each touched page, and after the pass every chunk had been requested at least once. The probe answered the question it was asked — "are these pages in the page cache" — while the question the developer meant was "have I read these pages". Those diverge the moment readahead is in play, which is always for sequential access.

Practical consequences:

- After a sequential warm-up pass, treat `mincore()` results as "readahead has covered this file", not "my code has touched these pages".
- If you need to know what *your code* touched, track it yourself. The kernel's answer is about the page cache, not about your access pattern.
- Readahead is also why the dense and sparse numbers differ so much for files: the first touch of a chunk marks the whole chunk, so a "sparse" access pattern frequently becomes a dense mapping by the time you probe.

## Pitfalls That Cost Real Debugging Time

**The vector is one byte per 4 KB page, always.** For 512 MB that is 131,072 bytes — 128 KB of user memory to answer a question about 512 MB, or 0.024 %. People assume huge pages shrink the vector; they do not, because the ABI predates them and the kernel still reports at 4 KB granularity even when the page tables do not.

**`mincore()` writes to memory you allocated, and it can fault.** The vector is a normal user buffer: a 128 KB `malloc()` that has never been touched will take minor faults inside the syscall, and those faults land in your measurement. Pre-touch the vector once before timing anything, or the first call looks 20-30 % slower than the rest.

**Unmapped ranges return `ENOMEM`, partially.** If any part of the range is not mapped, `mincore()` fails and the vector content is undefined — you do not get residency for the mapped prefix. Servers that probe a range covering a lazy-mapped arena must clamp the length to the region they actually own.

**`pagemap` offsets are in bytes, and the math is easy to get wrong.** Entry `N` is at byte offset `N * 8`, where `N = (address - mapping_base) / 4096` plus the base's own page number. Using the raw address divided by 4096 gives an offset valid only for a mapping at address zero. The failure mode is silent: you read plausible entries for the wrong pages.

**`pread()` on pagemap can short-read.** Large batched reads return fewer bytes than requested more often than a regular file would; loop until you have the entry count you need, or check `got == npages * 8`.

**Do not mix the two interfaces in one accounting scheme.** `mincore()` counts pages present in the process's page tables; `pagemap` reports the same pages but also exposes PFNs, swap encoding and soft-dirty state. A monitor that uses `mincore()` for one metric and pagemap for another will report two different resident sizes for the same process, because anonymous pages present in the page tables and pages charged to the process's RSS are not the same set.

## Decision Matrix

| Use case | Use | Why |
|---|---|---|
| "Is this file's hot set still cached?" before a re-read pass | `mincore()`, one call, whole range | 0.73 ms for 512 MB; no fd, no privileges |
| Physical frame numbers, page flags, NUMA placement | batched `/proc/self/pagemap` | Only interface that exposes PFNs (needs `CAP_SYS_ADMIN`) |
| Per-request metric in a service | Neither — cache the answer | 637 ns floor per call is too expensive per request |
| Validating a memory-reclaim strategy | `mincore()` before and after `MADV_DONTNEED` | Exact, immediate, and shows which half moved |
| Force-loading a mapping | `MADV_WILLNEED` + workload read | A probe cannot populate; see the [fadvise and readahead experiments](../2026-12-27-posix-fadvise-vs-readahead-page-cache-hints-measured/) |
| Pre-faulting a freshly mapped region | `MAP_POPULATE` or `MADV_POPULATE_READ` | Measured in [the prefault cost comparison](../2026-12-26-map-populate-vs-madv-populate-read-prefault-cost-measured/) |

## Where This Fits in a Real Service

The number that matters is 0.73 ms for a 512 MB mapping. That is fast enough to run once per eviction decision on a 4-second cadence — 0.018 % of one core — which is roughly the loop a page-cache-aware proxy or a checkpointing worker runs. It is *not* fast enough per request.

Two patterns follow from the measurements:

1. **Probe cheaply, act on the aggregate.** Call `mincore()` for the whole hot set, count, and feed the count into a scalar. Do not build a per-page map from a 512 MB scan unless you are going to keep it for seconds — the vector costs you 128 KB and the fill costs 0.73 ms.
2. **Prefer dense ranges.** If your probe region has long unmapped stretches or a checkerboard of present/absent pages, split it: the mixed mapping costs 7.5x per page, and the syscall floor means splitting a 512 MB range into eight 64 MB ranges costs 8 x 637 ns of syscall overhead — nothing, compared with the batching penalty inside the kernel.

Memory-reclaim testing is the other natural fit. `MADV_DONTNEED` followed by a probe gives an exact answer in one syscall, which is why the [madvise-versus-reclaim measurements](../2026-12-22-process-madvise-vs-madvise-memory-reclaim-measured/) can be trusted page by page; without `mincore()` those experiments are guesswork built on `smaps` averages.

One more calibration point: `CLOCK_MONOTONIC` reads through the vDSO at 25.6 ns, `getpid()` costs 110 ns, and `mincore()` costs 637 ns even for a single page. If you are stacking timestamps around probes — as this benchmark does, see [the vDSO versus raw syscall comparison](../2026-12-27-vdso-vs-raw-syscall-clock-gettime-getrandom-measured/) — the clock is never the bottleneck and the syscall floor is.

## FAQ

**How fast is mincore() in 2026?**
On kernel 6.17 with 512 MB mapped: 98 µs (0.75 ns/page) when all 131,072 pages are resident, 730 µs (5.6 ns/page) when one in eight is resident, 2.3 ms for a cold file-backed mapping of 256 MB. A single-page call costs 637 ns — that is the syscall floor.

**Is /proc/self/pagemap faster than mincore()?**
No. Batched into one `pread()` of `npages * 8` bytes it measured 1.22 ms against 0.73 ms for `mincore()` on the same 1-in-8 mapping — 1.7x slower. A loop of 8-byte `pread()` calls is 83.6 ms, or 114x slower, and it is the most common way the file gets read in the wild.

**Do I need root to read /proc/self/pagemap?**
No for the present bit; yes for the PFN. Bit 63 of each entry is readable unprivileged (16,384 of 16,384 present pages reported correctly here). With `CAP_SYS_ADMIN` the PFN field is also populated.

**Why does mincore() report pages I never touched?**
Readahead. A 256 MB file mapping with one byte read out of every eight pages had 8,192 pages read by hand and 65,536 pages reported resident — a 128 KB readahead window around every touch covered the whole file. `mincore()` reports page-cache residency, not your access history.

**Can I use mincore() to measure RSS?**
Not directly. It reports whether pages are present in your page tables, including file-backed pages you have never referenced but which readahead pulled in, and it does not distinguish shared from private pages. Use it as a residency oracle for a controlled mapping, not as an RSS replacement.

**Does mincore() work on huge pages?**
Yes, but the vector is still one byte per 4 KB page — 131,072 bytes for 512 MB even if that range is backed by 2 MB huge pages. The reporting granularity is fixed by the ABI, not by the page table layout.

**What happens to mincore() when a page is being migrated or reclaimed?**
It reflects the page tables at the moment of the walk. On a ring-3 remapping you can get "resident" for a page that is on its way out, because the PTE is still present. Treat the result as a hint — the recurring theme in these measurements — rather than a guarantee.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "mincore() vs /proc/self/pagemap in 2026: 512 MB Checked in 0.73 ms, 1.7x Faster Than a Batched pread()",
  "description": "Measured page-residency probing on Linux 6.17: mincore() costs 0.75-5.6 ns per page, batched /proc/self/pagemap is 1.7x slower, per-page pread() loops are 114x slower.",
  "datePublished": "2026-12-29",
  "dateModified": "2026-12-29",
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
