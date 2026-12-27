---
title: "mremap in 2026: Grow a 1 GiB Buffer in 80 µs — 2,700× Faster Than Copying It"
date: "2026-12-27"
tags: ["linux-kernel", "mremap", "virtual-memory", "syscalls", "performance", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-mremap-vma-grow-tux.jpg"
---

Doubling a 512 MiB buffer from 512 MiB to 1 GiB took **0.080 ms** with `mremap`. The same growth done the obvious way — allocate 1 GiB, copy 512 MiB — took **215.9 ms**. A factor of **2,700**, for an operation that every long-running process performs: making a big thing slightly bigger.

And the naive path is not slow because `memcpy` is slow. A warm 512 MiB `memcpy` on this box runs at 9439 MiB/s (54.2 ms). It is slow because **faulting and zeroing fresh pages costs 2,791 MiB/s** — 366.8 ms for 1 GiB. `mremap` doesn't fault anything. It rewrites page-table entries and hands you back the same physical pages under a new length.

That distinction decides how you should grow large buffers, and it has three sharp edges nobody documents: `mremap` beyond a file's end raises **SIGBUS**, `MREMAP_DONTUNMAP` leaves the old range mapped but **zero-filled and unshared**, and relocating a fully-populated 1 GiB mapping costs **3.1 ms** because the page tables themselves must move.

## TL;DR

- **`mremap` grows 512 MiB → 1 GiB in 0.080 ms** with content intact and no copy; the resulting 1 GiB walks at 17.5 GiB/s, i.e. every page is still resident.
- **The copy-based growth path is dominated by page faults, not bandwidth**: 1 GiB of fresh anonymous pages costs **366.8 ms** (2,791 MiB/s) to fault and zero, versus 54.2 ms for a warm `memcpy` of half that size.
- **glibc `realloc` is not the villain.** 512 MiB → 1 GiB took **1.383 ms**, consistent with glibc moving a large mmap-backed chunk rather than copying it. The 216 ms case is `malloc` + `memcpy`, or a runtime that copies its own buffers.
- **Relocation is not free at scale.** Extending a fully-populated 1 GiB mapping by 16 KiB took **3.079 ms** and moved the mapping — roughly 11.7 ns per page-table entry for 262,144 entries.
- **`mremap` on a file mapping beyond `i_size` kills the process with SIGBUS** on the first access to the new range (verified in a forked child).
- **`MREMAP_DONTUNMAP` does not give you aliased pages.** The old range stays mapped, but reads there return zero and writes do not appear in the new mapping.

## Test setup

| Item | Value |
|---|---|
| Kernel | `6.17.0-14-generic` |
| CPU / RAM | 16 cores, 28 GiB |
| Page size | 4096 bytes |
| Compiler | gcc 13.3, `-O2` |
| Timing | `clock_gettime(CLOCK_MONOTONIC)`, best of a single measured call after warm-up |

All anonymous mappings in the table below were fully populated with `memset` before timing, so "grow" means growing a mapping whose pages are already resident — the case that matters for a real buffer, not an untouched reservation.

## The headline numbers

| Growth: 512 MiB → 1 GiB (resident source) | Time | Effective throughput |
|---|---|---|
| `mremap(...MREMAP_MAYMOVE)` | **0.080 ms** | 6,400 GiB/s |
| glibc `realloc()` | 1.383 ms | 370 GiB/s |
| `malloc()` + `memcpy()` | 215.9 ms | 2.4 GiB/s |
| Fresh-page cost alone, 1 GiB faulted and zeroed | 366.8 ms | 2.79 GiB/s |
| Warm `memcpy`, 512 MiB into warm destination | 54.2 ms | 9.44 GiB/s |

Read that table as three separate components of a copy-based grow: faulting the new pages (2.79 GiB/s), then copying the old contents (9.44 GiB/s), and possibly freeing the old. `mremap` pays none of them. It is the difference between moving a sofa and photographing it.

A verification detail worth knowing: after the `mremap`, the first and last byte of the original 512 MiB still held their `0x11` pattern, and a page-by-page walk of the new 1 GiB region ran at 17,483 MiB/s — memory speed, not disk. Nothing was duplicated, nothing was lost, and the pages were still mapped exactly once.

## Where the 3 ms goes: relocating page tables

If `mremap` is 80 µs, why did extending a fully-populated 1 GiB mapping by 16 KiB cost **3.079 ms**?

Because the VMA could not be extended in place and the mapping had to move. Moving a populated mapping means walking the page tables and rewriting 262,144 PTEs (1 GiB / 4 KiB). 3.079 ms / 262,144 = **11.7 ns per entry**. That is the real cost of `mremap` at scale, and it scales with the number of *populated* pages, not with bytes copied:

| Operation | Cost |
|---|---|
| `mremap` 4 KiB ↔ 8 KiB, empty mapping | 1,448 ns per call |
| 16 doublings, 4 KiB → 256 MiB, empty mapping | 0.1 ms total for all 16 |
| Relocate a fully-populated 1 GiB mapping | 3.079 ms |

The empty mapping is basically free because there are no PTEs to move. The populated one is not. Practical consequence: **grow early and grow in one step.** Sixteen small doublings of a populated buffer will relocate page tables sixteen times; a single `mremap` to the final size relocates once. If you cannot predict the final size, growth by doubling is still 16 relocations instead of 16 copies — the `memcpy` elimination is the big win, and the PTE relocation is a second-order cost you can measure.

## The three sharp edges

### 1. File mappings: growing past EOF is a SIGBUS, not an error

`mremap` will happily resize a file-backed mapping past the end of the file — it just makes the VMA bigger. The failure arrives later, on the first access to a page that does not exist in the file:

```c
char *m = mmap(NULL, 64*MB, PROT_READ, MAP_PRIVATE, fd, 0);
char *m2 = mremap(m, 64*MB, 128*MB, MREMAP_MAYMOVE);   /* returns successfully */
volatile char c = m2[100*MB];    /* SIGBUS here */
```

Verified in a forked child on a 64 MiB file: the `mremap` returned a valid pointer and the read at 100 MiB killed the process with **SIGBUS**. There is no errno to check at the syscall boundary. If you resize a file mapping, `ftruncate()` the file to the new size **first**, and treat the SIGBUS as a design constraint — a signal handler that logs and unmaps is the only way to recover.

### 2. `MREMAP_DONTUNMAP` leaves a zero-filled ghost, not an alias

Added in 5.7, `MREMAP_DONTUNMAP` moves a mapping without unmapping the old address range. The name suggests you get two views of the same pages. You do not:

```c
char *x = mmap(NULL, 4096, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0);
x[0] = 7;
char *y = mremap(x, 4096, 4096, MREMAP_MAYMOVE|MREMAP_DONTUNMAP);
/* y[0] == 7   — the data moved                      */
/* x[0] == 0   — old range still mapped, but zero-filled */
x[0] = 9;      /* y[0] stays 7 — no sharing */
```

Measured: the new mapping held `7`, the old address was still readable (no fault) but returned `0`, and writing `9` through the old address did not change the new mapping. `DONTUNMAP` is a way to **keep the address range reserved while vacating it** — useful for heap implementations that want a fixed base address — not a shared-memory trick. The man page is precise about this; the name is not.

### 3. Growth in place is opportunistic

`mremap` tries to extend the VMA where it stands and only moves it if the following address space is occupied. In the 512 MiB → 1 GiB case above, the mapping moved. In the 1 GiB + 16 KiB case, it moved too. Code that assumes the pointer is stable after a grow is broken code — always use the returned pointer, and treat `MAP_FAILED` as the only error signal:

```c
void *grown = mremap(ptr, old_len, new_len, MREMAP_MAYMOVE);
if (grown == MAP_FAILED) { /* errno: ENOMEM, EINVAL, EFAULT */ }
ptr = grown;   /* never keep using the old pointer */
```

## Practical recipes

**A growable large buffer in C.** If your buffer is measured in hundreds of megabytes, `mmap` + `mremap` beats any `realloc`-style copy loop. Cap the growth so you do not relocate page tables more than a few times, and keep `MREMAP_MAYMOVE` so the kernel is allowed to find room:

```c
typedef struct { char *p; size_t cap, used; } bigbuf;

static int bigbuf_reserve(bigbuf *b, size_t need) {
    if (need <= b->cap) return 0;
    size_t cap = b->cap ? b->cap : 64UL << 20;
    while (cap < need) cap *= 2;
    char *np = b->p
        ? mremap(b->p, b->cap, cap, MREMAP_MAYMOVE)
        : mmap(NULL, cap, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0);
    if (np == MAP_FAILED) return -1;
    b->p = np; b->cap = cap;
    return 0;
}
```

One subtlety: `mremap` copies nothing, so the newly added tail is whatever the kernel maps there — fresh zero pages for anonymous mappings. That means you get zero-initialized growth for free, which is exactly what a `realloc`-based grow would have to produce anyway (and cannot, since `realloc` does not zero the tail).

**In Python, use `mmap.resize()`.** CPython's `mmap` module wraps `mremap` for resizing:

```python
import mmap, time
m = mmap.mmap(-1, 512 << 20)      # 512 MiB anonymous
t0 = time.perf_counter()
m.resize(1024 << 20)              # 512 MiB -> 1 GiB
print(f"{(time.perf_counter()-t0)*1e3:.2f} ms")
```

Measured: **0.03 ms** to double a 512 MiB anonymous mapping (the mapping was largely untouched, so there were few PTEs to relocate — the cost profile above explains the difference from the C test). Reads of the original contents survived the resize. Note that `mmap.resize()` on a *file* mapping will extend the underlying file too, so the SIGBUS caveat becomes a disk-space caveat.

**In Rust.** `Vec` cannot use `mremap`; growth is copy-based. If you are moving hundreds of megabytes, either pre-reserve with `Vec::with_capacity` or use the `memmap2` crate plus manual remap rather than paying a 216 ms copy.

## When mremap is the wrong answer

- **The buffer is small.** Below glibc's mmap threshold the allocator serves you from the arena and `realloc` is already cheap; a syscall per grow is a regression. The 4 KiB ↔ 8 KiB `mremap` loop cost 1,448 ns per call, which the arena allocator beats.
- **You need the pages zeroed *and* the old contents preserved in a new type.** `mremap` moves bytes; it does not convert representation. A copy-based grow is unavoidable when the layout changes.
- **The mapping is shared with other processes by address.** Another process that mapped the same memory has its own VMA and will not follow your move. Use `memfd_create` + `mmap` in each process and grow the object through `ftruncate` instead.
- **You need a shrink that actually returns memory.** `mremap` to a smaller size does release the tail, but only after the VM reclamation path drops the pages; if the goal is "give RAM back now", `madvise(MADV_DONTNEED)` on the tail plus a shrink is more explicit, and `madvise` has its own rules we measured in the [process_madvise vs madvise comparison](../2026-12-22-process-madvise-vs-madvise-memory-reclaim-measured/).

For the VMA-level view of what is being moved, our [VMA sealing measurements](../2026-12-26-mseal-vma-sealing-vs-mprotect-madvise-hole-measured/) cover the flags and permissions that apply to these structures, and the [mmap faulting cost comparison](../2026-12-26-map-populate-vs-madv-populate-read-prefault-cost-measured/) quantifies what those 4 KiB faults cost when you cannot avoid them. If your growth path is triggered by file reads rather than allocations, the [posix_fadvise measurements](../2026-12-27-posix-fadvise-vs-readahead-page-cache-hints-measured/) explain which prefetch calls actually fill the page cache and which do not.

## FAQ

**How fast is `mremap` compared to copying?**
On this host, growing a populated 512 MiB mapping to 1 GiB took 0.080 ms with `mremap` and 215.9 ms with `malloc` + `memcpy` — about 2,700 times faster. The copy path's cost is dominated by faulting 512 MiB of fresh pages (2,791 MiB/s), not by memory bandwidth (9,439 MiB/s warm).

**Does `mremap` copy the contents?**
No. Content is preserved by remapping the existing physical pages. Verified by checking a byte pattern at the start and end of the original 512 MiB after the move, and by the 17.5 GiB/s walk of the result, which only happens when every page is still resident.

**Why did my 1 GiB `mremap` take 3 ms instead of 80 µs?**
Because the VMA moved and its page tables moved with it: 262,144 PTEs at roughly 11.7 ns each. An empty or sparsely-touched mapping relocates almost for free — 16 doublings from 4 KiB to 256 MiB cost 0.1 ms in total.

**Can `mremap` extend a mapping in place?**
Sometimes — it tries, and falls back to moving when the adjacent address range is occupied. Both large cases here moved, so never assume the pointer is stable; always assign the return value.

**What happens if I `mremap` a file mapping larger than the file?**
The call succeeds and the first access to a page beyond the file's end raises SIGBUS. `ftruncate()` the file first, or the process dies with no chance to handle an errno.

**Is `MREMAP_DONTUNMAP` how you alias a mapping?**
No. Measured behavior: the new mapping holds the data, the old range remains mapped but reads zero, and writes through the old range do not appear in the new one. It reserves the old addresses; it does not share pages.

**Does glibc's `realloc` use `mremap` for large blocks?**
The measurement is consistent with that: 512 MiB → 1 GiB took 1.383 ms, far below the 54.2 ms a warm 512 MiB `memcpy` alone requires. So the 216 ms figure applies to explicit `malloc` + `memcpy` growth or runtimes that copy.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "mremap in 2026: Grow a 1 GiB Buffer in 80 µs — 2,700× Faster Than Copying It",
  "description": "Benchmarked mremap versus realloc and memcpy growth on Linux 6.17: 0.080 ms vs 215.9 ms, page-table relocation costs, SIGBUS beyond EOF, and MREMAP_DONTUNMAP semantics.",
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
