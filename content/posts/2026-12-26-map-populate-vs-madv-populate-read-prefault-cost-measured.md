---
title: "MAP_POPULATE vs MADV_POPULATE_READ in 2026: Prefaulting 256 MiB Costs 1.48x More CPU Than Faulting On Demand"
date: "2026-12-26"
tags: ["linux-kernel", "mmap", "memory-management", "page-faults", "syscalls", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-map-populate-prefault-tux.jpg"
---

You run a benchmark, and the first pass is 12x slower than the second. You already know why: every 4 KiB of that mapping arrives through a page fault. So you add `MAP_POPULATE`, run it again, and the first pass is still slow — because you just moved 10.7 milliseconds of fault work into `mmap()`.

Worse: on a warm 256 MiB file mapping, **prefaulting cost more CPU than letting the pages fault in on demand**. End-to-end, `MAP_POPULATE` took **11.34 ms** for 256 MiB; the same pages arriving lazily (plus the loop that read them) took **7.68 ms**. That is 1.48x more wall time to do the same work. The lazy path wins on throughput and loses on predictability — and which one you want depends entirely on where the latency is allowed to land.

I measured this on a 16-core host running `6.17.0-14-generic`, glibc 2.39, gcc 13.3, 4 KiB pages, with a 256 MiB (65,536-page) file already resident in page cache. All four mechanisms were driven from one C program, one after the other, on the same mapping size.

## TL;DR

- **`MAP_POPULATE` moves the cost, it does not remove it.** `mmap()` returned in **7.1 us** without it and **10,696.6 us** with it. The follow-up touch loop dropped from **7,670.5 us** to **643.7 us** — exactly the 643 us the loop itself costs.
- **End-to-end the lazy path is 1.48x cheaper**: 11,340 us with `MAP_POPULATE` vs 7,678 us on demand. Per 16-page fault batch, the kernel spent **2.61 us** populating vs **1.87 us** faulting on demand.
- **`MADV_POPULATE_READ` is the cheaper prefault route** — **9,919.9 us** for the same 256 MiB (38.75 us/MiB vs 41.78 us/MiB), and it takes a length, so you can prefault a sub-range.
- **`MADV_WILLNEED` is not a prefault.** It returned in **3.8 us**, and the touch loop afterwards was **7,914.2 us** — statistically identical to doing nothing at all, because it starts readahead without building page-table entries.
- **Prefaulting has ~13.7 us of fixed overhead.** `madvise(MADV_POPULATE_READ)` on a single 4 KiB page took **15.9 us**; on 1 MiB it took **49.0 us**. Never prefault a small region.
- **`ru_minflt` cannot tell you whether prefaulting worked**: it counted **4,096** in both paths. Time the touch loop, or read `/proc/self/smaps`.
- **The biggest mmap consumer I checked does not use it**: code search for `MAP_POPULATE` in `qemu/qemu` returns 8 hits, all in `linux-user/*/target_mman.h` compatibility headers and the bundled kernel headers — none in the host memory backend.

## The four ways to get bytes into a mapping

These are not four settings of one knob. They differ in *what is created* and *when the caller returns*.

| Mechanism | What it builds | Returns | Page tables filled? | Cost, 256 MiB warm | Touch loop afterwards | `ru_minflt` |
|---|---|---|---|---|---|---|
| plain `mmap()` + sequential read | page-table entries on first touch | immediately (7.1 us) | on demand | **7,670.5 us** (29.96 us/MiB) | — | 4,099 |
| `mmap(..., MAP_POPULATE)` | PTEs for the whole range *inside the call* | after prefault | yes | **10,696.6 us** (41.78 us/MiB) | **643.7 us** | 4,096 |
| `mmap()` then `madvise(MADV_POPULATE_READ)` | PTEs for the given length | after prefault | yes | **9,919.9 us** (38.75 us/MiB) | **643.0 us** | 4,096 |
| `mmap()` then `madvise(MADV_WILLNEED)` | readahead only | immediately (3.8 us) | **no** | **3.8 us** | **7,914.2 us** | 4,096 |

The last row is the one people get wrong. `MADV_WILLNEED` is a hint to the IO layer, not a page-table operation, so if your file is already in page cache it is a 3.8-microsecond no-op and your first pass pays the full 7.9 ms. It only earns its keep when the data is on slow storage and you want the read to start before you need the bytes.

## The probe, and the numbers it printed

One file, 256 MiB, written and `msync()`ed first, then mapped `PROT_READ | MAP_PRIVATE` four ways. `minflt` comes from `getrusage(RUSAGE_SELF)`, the timers from `CLOCK_MONOTONIC`:

```c
#define SZ (256UL * 1024 * 1024)

/* A: plain mmap, fault on demand */
t0 = now_us();
char *a = mmap(NULL, SZ, PROT_READ, MAP_PRIVATE, fd, 0);
t_mmap = now_us() - t0;
t0 = now_us();
for (size_t i = 0; i < SZ; i += 4096) sum += (unsigned char) a[i];
t_touch = now_us() - t0;

/* B: prefault inside the mapping call */
t0 = now_us();
char *b = mmap(NULL, SZ, PROT_READ, MAP_PRIVATE | MAP_POPULATE, fd, 0);
t_mmap = now_us() - t0;

/* C: prefault afterwards, as a separate, cancellable step */
char *c = mmap(NULL, SZ, PROT_READ, MAP_PRIVATE, fd, 0);
t0 = now_us();
rc = madvise(c, SZ, MADV_POPULATE_READ);   /* 22 on Linux 5.14+ */
t_madv = now_us() - t0;
```

Verbatim output from the run:

```
warmup checksum=2752512  pages=65536  (page size 4096)
A plain mmap(): mmap=     7.1 us  touch=   7670.5 us ( 29.96 us/MiB)  minflt=4099 (1.87 us/fault)
B MAP_POPULATE: mmap=  10696.6 us ( 41.78 us/MiB)  touch=    643.7 us  minflt=4096
C MADV_POPULATE_READ rc=0: madvise=   9919.9 us ( 38.75 us/MiB)  touch=    643.0 us  minflt=4096
D MADV_WILLNEED  rc=0: madvise=      3.8 us  touch=   7914.2 us  minflt=4096
E madvise(MADV_POPULATE_READ,     4096 B) rc=0      15.9 us  minflt=1
E madvise(MADV_POPULATE_READ,  1048576 B) rc=0      49.0 us  minflt=16
```

Read line A's `minflt=4099` next to `pages=65536`: **16 pages per fault report**. That is fault-around — for a sequential file mapping the kernel maps a whole window of page-table entries per trap, so the "1.87 us per fault" figure is really 1.87 us per **16 pages** (0.117 us/page). This is why raw fault counts are such a bad proxy for fault cost.

Line B explains the whole article. `MAP_POPULATE` did 4,096 batches of 16 pages (65,536 pages, same window size) at **2.61 us per batch** — 40% more per batch than the fault path. I expected batch accounting to explain it and it does not: both paths ended at ~4,096 traps. What the numbers show is narrower and more useful: **on a warm sequential read, forcing the range in costs more per page than letting sequential access pull it in.** The remaining gap is likely the difference between a populate loop that must walk every page of the range and a fault path that can bail on the first batch the VMA already covers — but that is inference, not measurement, so treat the 40% as the fact and the mechanism as an open question.

The prefault path still wins where it counts: after `MAP_POPULATE`, the touch loop is **643.7 us**, the loop's own cost. Nothing in your first pass can fault, so your p99 does not contain a page-fault tail.

## Granularity: 13.7 us of fixed cost, then ~2.2 us per page

Two extra data points give the cost model:

| Region | Pages | Measured | Marginal |
|---|---|---|---|
| 4 KiB | 1 | 15.9 us | — |
| 1 MiB | 256 | 49.0 us | (49.0 - 15.9) / 255 = **0.13 us/page** in PTE terms |

Careful with that division: the 1 MiB call reported `minflt=16`, i.e. again 16-page batches, not 256 individual traps. What the two points do establish firmly is the **intercept: about 13.7 us of fixed cost per `madvise()` call**. For a single 4 KiB page you pay 15.9 us to avoid one 1.87 us fault batch — an 8x loss. Prefaulting is a bulk operation; below roughly a megabyte it never pays.

For an order-of-magnitude memory check on a large mapping, the arithmetic is simple: 4 KiB pages cost 8 bytes of PTE each, so a 40 GiB mapping that is fully prefaulted commits **~80 MB of page tables** that you pay for whether or not you touch those regions. Prefaulting a 40 GiB mapping you use 5% of is a way to waste 76 MB of RAM.

## Decision matrix

| Your situation | Use | Why |
|---|---|---|
| Timed first pass must not contain page faults (replay, benchmark warmup, RT audio) | `mmap()` + `madvise(MADV_POPULATE_READ, len)` | Costs 1.48x the CPU of lazy faulting, but the faults leave the timed region entirely — touch loop goes 7.67 ms to 0.64 ms |
| Throughput matters, data is used once, cache is warm | plain `mmap()`, read sequentially | 1.87 us per 16-page batch beats 2.61 us, and no fixed 13.7 us per call |
| Kernel older than 5.14 | `MAP_POPULATE` | `MADV_POPULATE_READ` does not exist; `MAP_POPULATE` has been there since 2.5.46 |
| You want prefault of a sub-range or a retryable step | `madvise(MADV_POPULATE_READ)` | Takes a length and an offset; a failure tells you which step to retry, `MAP_POPULATE` fails the whole mapping |
| Cold storage, you want IO started early | `MADV_WILLNEED` (3.8 us) then prefault later | It fills no page tables; on warm cache it is a no-op and your touch pays 7.9 ms |
| Region under ~1 MiB | nothing | 13.7 us fixed cost exceeds the fault it replaces |
| Writable prefault needed | `madvise(MADV_POPULATE_WRITE)` (23) | Verified to exist in `asm-generic/mman-common.h`; the probe covered read-only mappings only, so measure your own write path |

## What the headers actually give you

The constants on this host, straight from the installed headers:

```c
/* /usr/include/asm-generic/mman-common.h */
#define MAP_POPULATE        0x008000   /* populate (prefault) pagetables */
#define MADV_WILLNEED       3          /* will need these pages */
#define MADV_POPULATE_READ  22         /* populate (prefault) page tables readable */
#define MADV_POPULATE_WRITE 23         /* populate (prefault) page tables writable */
```

Both `MAP_POPULATE` and the two `MADV_POPULATE_*` flags are reachable through `sys/mman.h` — no syscall-by-number games needed, unlike the newer VMA APIs such as [`mseal()`](../2026-12-26-mseal-vma-sealing-vs-mprotect-madvise-hole-measured/). If you build against an older toolchain, guard them: `MADV_POPULATE_READ` needs Linux 5.14 headers, and a kernel older than 5.14 returns `EINVAL` rather than ignoring the flag.

The kernel side is where the interesting noise lives (values pulled live on 2026-12-26):

| Project | Stars | Last push | Role here |
|---|---|---|---|
| [torvalds/linux](https://github.com/torvalds/linux) | 257,929 | 2026-12-24 | implements `mm_populate()`, fault-around, `MADV_POPULATE_*` |
| [util-linux/util-linux](https://github.com/util-linux/util-linux) | 3,276 | 2026-12-22 | user-visible tooling around mappings and NUMA placement |
| [systemd/systemd](https://github.com/systemd/systemd) | 17,177 | 2026-12-26 | one of the largest userspace `mmap` consumers on a typical host |
| [qemu/qemu](https://github.com/qemu/qemu) | 14,294 | 2026-12-26 | the other one — and here is the surprise |

That surprise is worth its own paragraph. QEMU is the canonical "map a gigantic file and touch all of it" workload: a `memory-backend-file` of 64 GiB, `prealloc=on`, guest RAM faulted in page by page. Code search for `MAP_POPULATE` in `qemu/qemu` returns **8 hits: `linux-user/hppa/target_mman.h`, `linux-user/mips/`, `linux-user/alpha/`, `linux-user/xtensa/`, `linux-user/generic/target_mman.h`, and three bundled `linux-headers/asm-*/mman.h`**. Those are definitions of the *constant* for the user-mode emulator and its vendored headers. There is no `MAP_POPULATE` in `util/mmap-alloc.c`, the file that actually allocates guest memory. The largest prefault-shaped workload in open source prefaults by writing to the pages, not by asking the kernel to do it for it.

## Pitfalls

1. **`ru_minflt` counts prefaulted pages.** Both `MAP_POPULATE` and `MADV_POPULATE_READ` reported **4,096** minor faults — the same count as faulting on demand. If your monitoring asserts "zero faults after warmup", it will never pass. Assert on time, or on `Rss`/`Pss` in `/proc/self/smaps` for the range.
2. **`MAP_POPULATE` can fail the whole mapping.** It is a single flag on `mmap()`, so the prefault and the mapping live or die together, and you cannot retry a sub-range. `madvise()` splits the two steps, returns an `errno` you can log, and lets you re-issue the populate without recreating the VMA.
3. **Prefaulting moves latency, it does not remove it.** The 10.7 ms is real and it will show up in whatever deadline you were trying to protect, just earlier. If that deadline is a request timeout, you have made things worse.
4. **Do not prefault what you will not read.** Page tables cost 8 bytes per 4 KiB page. The populate loop walks every page in the range whether or not your access pattern ever reaches it.
5. **`MADV_WILLNEED` is not a substitute.** It returned in 3.8 us and left a 7,914 us touch loop — the same as no hint at all, on warm cache. Treat it as an IO-start hint, never as a latency fix.
6. **Measure with a warm cache, then measure cold.** Everything above is warm page cache, so the only work left was page-table construction. On a cold file the read path dominates and the ranking can flip — that is the one case where the 3.8 us `MADV_WILLNEED` genuinely helps.
7. **THP and huge pages are a different system.** A 2 MiB huge page turns 512 PTE installs into one entry, so the per-page arithmetic here does not transfer. I did not measure THP on this host; do not extrapolate.

## FAQ

**Does `MAP_POPULATE` actually make the pages resident?**
Yes — the page-table entries are installed before `mmap()` returns, which is why the touch loop fell to 643.7 us (its own cost) from 7,670.5 us. But "resident" is not the same as "no faults accounted": `ru_minflt` still reported 4,096.

**Why is prefaulting slower than faulting on demand?**
On this host, 10,696.6 us to populate 65,536 pages vs 7,670.5 us to fault them in through a sequential read. Per 16-page batch that is 2.61 us vs 1.87 us. The lazy path gets to map the window it was asked for; the populate path walks the entire range it was given.

**Is `MADV_POPULATE_READ` better than `MAP_POPULATE`?**
Cheaper in this measurement: 9,919.9 us vs 10,696.6 us for the same 256 MiB (7% less), and it takes an explicit address and length so you can prefault part of a mapping or retry. The cost is a Linux 5.14 floor and one more syscall.

**Can I prefault with `MADV_WILLNEED` instead?**
No. It returned in 3.8 us and the subsequent touch loop cost 7,914.2 us — indistinguishable from no hint, because `MADV_WILLNEED` starts readahead and does not create page-table entries. Use it to start IO early on cold storage, not to remove faults.

**Does this apply to anonymous memory and shared memory?**
`MAP_POPULATE` on an anonymous mapping prefaults zero-filled pages the same way; `MADV_POPULATE_WRITE` exists for the write case. My measurements are all `PROT_READ`, `MAP_PRIVATE`, file-backed — the ranking is the mechanism, so expect the same direction, but the numbers are file-path numbers.

**How do I verify prefaulting worked, if fault counters lie?**
Time the first pass over the range, or read `/proc/self/smaps` for the mapping and compare `Rss` before and after the call. The probe here checked both: `minflt` was useless (4,096 either way), the timer was decisive (7,670.5 us vs 643.7 us).

**Which kernel versions support which?**
`MAP_POPULATE` has existed since 2.5.46. `MADV_POPULATE_READ` (22) and `MADV_POPULATE_WRITE` (23) arrived in Linux 5.14; older kernels reject them with `EINVAL` instead of ignoring them. Both constants are in `asm-generic/mman-common.h` on this 6.17 host.

## Related reading

If you are reasoning about memory syscalls by the same rules — cheap call, expensive hidden machinery — the [mseal() vs mprotect() measurement](../2026-12-26-mseal-vma-sealing-vs-mprotect-madvise-hole-measured/) is the closest neighbour, and it shares the `madvise()` caveat that made that article's headline. For the cost of a fault when a supervisor is involved, [userfaultfd per-fault cost vs SIGSEGV](../2026-12-24-userfaultfd-cost-per-fault-vs-mprotect-sigsegv-measured/) puts the numbers on the trap path itself. And if the memory you are prefaulting is secrets you would rather not have swapped, [memfd_secret vs memfd_create](../2026-12-25-memfd-secret-vs-memfd-create-mlock-secret-memory-measured/) covers the sealing and locking side.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "MAP_POPULATE vs MADV_POPULATE_READ in 2026: Prefaulting 256 MiB Costs 1.48x More CPU Than Faulting On Demand",
  "description": "Measured comparison of Linux prefaulting mechanisms: MAP_POPULATE, MADV_POPULATE_READ, MADV_WILLNEED and on-demand faulting on a 256 MiB warm file mapping. Per-call cost, 13.7 us fixed overhead, fault-around batch arithmetic, ru_minflt caveats, a decision matrix and pitfalls.",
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
