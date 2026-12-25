---
title: "mseal() in 2026: 510 ns to Freeze a VMA — and the madvise() Hole That Still Wipes the Bytes"
date: "2026-12-26"
tags: ["linux-kernel", "mseal", "memory-management", "syscalls", "benchmarks", "hardening"]
draft: false
cover: "/img/screenshots/linux-mseal-vma-tux.jpg"
---

You sealed a mapping so nothing can move it, shrink it, or flip its permissions. Then someone calls `madvise(MADV_DONTNEED)` and your page comes back zeroed. That is the actual behaviour of `mseal(2)` on Linux 6.17 — measured, not inferred.

`mseal()` landed in Linux 6.10. It is one of the cheapest hardening primitives in the kernel: **510–511 ns per call**, and **3.2 µs to seal 80 MiB** because the cost is per VMA, not per page. But it protects VMA *metadata*, not the bytes behind it, and there is no glibc wrapper yet, so most people who try it conclude "syscall not supported" and give up.

I probed the syscall on a 16-core box running `6.17.0-14-generic`, glibc 2.39, gcc 13.3, ext4 with 4 KiB blocks, calling it directly via `syscall()` from a small C program. Here is what actually happens, where it silently does nothing, and where it permanently leaks address space.

## TL;DR

- **`mseal(addr, len, 0)` returns 0 in 510 ns** and then refuses `mprotect()`, `munmap()`, `mremap(MAYMOVE)` and `mmap(MAP_FIXED)` over the range with **EPERM** — measured, every one of them.
- **`madvise(MADV_DONTNEED)` is not blocked.** It returns 0 and the page contents go from `0x41` to `0x00`, while `mprotect()` on the same range is still refused afterwards. Sealing locks the mapping's shape, not its contents.
- **Sealed VMAs can never be unmapped.** Seal per request and your daemon's address space grows monotonically until it dies. Batch one call per region.
- **Unaligned lengths are rounded up silently** — sealing 100 bytes seals the whole 4 KiB page (return 0, no EINVAL). Unaligned *addresses* do return EINVAL. Two different rules for the two arguments.
- **There is no glibc wrapper.** `grep -rl mseal /usr/include/` returns 0 files on Ubuntu 24.04 with glibc 2.39, and the syscall number **462** is not defined anywhere in the headers. You call it with `syscall(462, …)` and your own `#define`.
- **Sealing is inherited across `fork()`** and there is no unseal call. The child gets EPERM from `mprotect()` too.

## mseal vs mprotect vs memfd seals: what each one actually protects

The three mechanisms are usually mentioned in the same breath and they protect completely different things.

| Mechanism | What becomes immutable | Reversible | Granularity | Measured cost |
|---|---|---|---|---|
| `mprotect(PROT_NONE)` | page permissions | Yes — any caller can flip it back | page | 933–1084 ns |
| `mseal()` | VMA metadata: permissions, bounds, mapping | **No** | whole VMA range | **510–511 ns** |
| memfd + `F_ADD_SEALS` (`F_SEAL_WRITE`, `F_SEAL_SHRINK`, `F_SEAL_SEAL`) | file contents and file size | **No** | whole file | see the [memfd_secret comparison](../2026-12-25-memfd-secret-vs-memfd-create-mlock-secret-memory-measured/) |
| seccomp filter | which syscalls the process may call at all | No | process | see [seccomp_unotify vs ptrace](../2026-12-22-seccomp-unotify-vs-ptrace-syscall-interception-measured/) |

Read that table as a decision tree. If you want to stop *code* from calling `mprotect`, you need seccomp. If you want to stop the *same process* from taking a mapping away after a handoff, you need `mseal`. If you want to stop the *contents of a file* from changing, you need memfd seals. `mseal()` sits alone in the middle: it constrains the mapping's geometry for the remaining lifetime of the process.

## The syscall, and why you have to call it by number

A minimal, working usage — this is the pattern the probe used:

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <sys/mman.h>
#include <sys/syscall.h>
#include <errno.h>
#include <string.h>

/* glibc 2.39 has no wrapper and no __NR_mseal: define it yourself.
   462 on x86-64 (also 462 on arm64). */
#define __NR_mseal 462

static long mseal(void *addr, size_t len, unsigned long flags)
{
    return syscall(__NR_mseal, addr, len, flags);
}

int main(void)
{
    size_t len = 64 * 1024;
    char *p = mmap(NULL, len, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p == MAP_FAILED) { perror("mmap"); return 1; }

    memset(p, 0x41, len);

    if (mseal(p, len, 0) != 0) { perror("mseal"); return 1; }
    printf("sealed %zu bytes\n", len);

    /* every one of these now fails with EPERM */
    printf("mprotect(PROT_NONE) -> %d (%s)\n",
           mprotect(p, len, PROT_NONE), strerror(errno));
    printf("munmap               -> %d (%s)\n",
           munmap(p, len), strerror(errno));
    return 0;
}
```

Compile with `gcc -O2 -Wall -o mseal mseal.c`. Note that `mprotect()` and `munmap()` are declared as `int` functions — you can call them without a wrapper, but `mseal` needs the raw syscall. `_GNU_SOURCE` is only needed if you also pull in `<fcntl.h>` / `MAP_ANONYMOUS` variants.

If you are sealing memory inside a container, check the return value and treat `EPERM` from the seccomp layer as "not sealed" — a default container profile that does not list syscall 462 rejects it, and code that assumes success fails open.

## What sealing blocks, measured

One 64 KiB anonymous mapping, sealed once, then five attempts to get rid of it or change it:

| Operation after `mseal()` | Return | errno |
|---|---|---|
| `mprotect(p, len, PROT_NONE)` | -1 | EPERM |
| `mprotect(p, len, PROT_READ\|PROT_WRITE)` | -1 | EPERM |
| `munmap(p, len)` | -1 | EPERM |
| `mremap(p, len, len * 2, MREMAP_MAYMOVE)` | -1 | EPERM |
| `mmap(p, len, PROT_READ, MAP_FIXED\|MAP_ANONYMOUS\|MAP_PRIVATE, -1, 0)` | (void *)-1 | EPERM |
| `madvise(p, len, MADV_DONTNEED)` | **0** | — |

That last row is the whole finding. Everything that changes the *shape* of the mapping is refused. The one call that changes the *contents* is not.

## The hole: madvise() discards the bytes you sealed

`MADV_DONTNEED` is a "these pages are not needed right now" hint — for anonymous memory the kernel drops the pages instead of writing them anywhere. The probe fills the range with `0x41`, seals it, calls `madvise(p, len, MADV_DONTNEED)`, and re-reads:

```
before: 0x41 0x41 0x41 0x41
madvise(MADV_DONTNEED) -> 0
after:  0x00 0x00 0x00 0x00
mprotect(PROT_NONE) after madvise -> -1 (EPERM)   # still sealed
```

So the seal is real and durable for permissions, and useless for byte integrity. If your threat model is "an attacker inside the process must not be able to rewrite this page", `mseal()` alone does not get you there — you would combine it with a `PROT_READ` mapping (but remember `mprotect` is refused only *after* sealing, and a read-only anonymous mapping can still be discarded) or a memfd seal, which the earlier [memfd_secret probe](../2026-12-25-memfd-secret-vs-memfd-create-mlock-secret-memory-measured/) measured to be the only path that keeps bytes out of the reclaim path entirely.

The honest framing for the article that would have you believe otherwise: `mseal()` is **metadata immutability**. It is what stops a JIT's code region from being moved, what stops a handoff buffer from being unmapped after ownership transfer, and what stops a `MAP_FIXED` overwrite of the allocator's bookkeeping pages. It does not make pages immutable.

## The errno rules, measured one argument at a time

The first probe iteration returned a uniform EINVAL for everything and looked like "the syscall does not exist on this kernel". It exists. The trigger was argument handling that the man page compresses into one sentence:

| Call | Result | errno |
|---|---|---|
| `mseal(p, 4096, 1)` — non-zero flags | -1 | EINVAL |
| `mseal(p + 1, 4096, 0)` — unaligned address | -1 | EINVAL |
| `mseal(p, 100, 0)` — **unaligned length** | **0** | — (rounds up, seals the full page) |
| `mseal(p, 0, 0)` — zero length | 0 | — |
| `mseal(p, 4096 * 64, 0)` — `len` past the end of the mapping | -1 | ENOMEM |
| same range sealed twice | 0 | — (idempotent) |
| `MAP_SHARED` file mapping | 0 | — (seals) |
| `MAP_PRIVATE` file mapping | 0 | — (seals) |

Two rules survive: **address must be page-aligned, length need not be** (the kernel rounds it up), and a range that runs past the VMA returns ENOMEM rather than being silently truncated. That asymmetry is exactly the kind of thing that turns a hardening code path into a no-op, because a length computed as `struct_size` will often not be page-aligned and will still "succeed".

## What it costs, and why you should batch

20,000 iterations per variant, `CLOCK_MONOTONIC`:

| Operation | Measured |
|---|---|
| `mseal(addr, 64 KiB, 0)` | **510–511 ns** |
| `mprotect(addr, 64 KiB, PROT_READ\|PROT_WRITE)` | 933–1084 ns |
| `mmap()` + `munmap()` pair | 2678–3347 ns |
| **one `mseal()` over 20,000 pages (80 MiB)** | **3.1–3.3 µs total** |

Sealing a 64 KiB region costs the same as sealing an 80 MiB region, because both are one VMA. That single measurement tells you everything about how to deploy it: **one call per region, never per page, never per request**. A daemon that seals 64 KiB per incoming request and never unmaps it will exhaust its address space — `munmap` on a sealed VMA returns EPERM, so the only way to get the memory back is to exit the process. In a service that handles 1,000 requests per second and seals 64 KiB each, that is 64 MiB of permanently unusable address space per second, which is 5.5 GiB per day of RSS the kernel will not let you reclaim. Seal once at startup, at the granularity of a long-lived region.

## Verifying the seal from outside the process

You do not have to trust the return code — the seal is visible in `smaps`. `VmFlags` grows `sl`:

```bash
grep -E "^[0-9a-f]+-[0-9a-f]+|VmFlags" /proc/self/smaps | grep -B1 "VmFlags"
# unsealed:  VmFlags: rd wr mr mw me ac sd
# sealed:    VmFlags: rd wr mr mw me ac sd sl
```

Run the same program with and without the `mseal()` call and diff the two `VmFlags` lines. `sl` appears only in the sealed variant — that is how the probe confirmed the seal on a range whose `mprotect()` was independently refused.

## Where this fits in 2026

Adoption is genuinely early, and it is honest to say so. The syscall was merged for 6.10 and the userspace story has not caught up: glibc still ships no `mseal()` wrapper, no constant, no header. util-linux (3,276 ★, GPL-2.0, last push 2026-12-22) and systemd (17,175 ★, last push 2026-12-25) both run on kernels where the call works, and neither builds on it for general purpose userland code the way they build on `statx`. For self-hosted fleets this is a primitive you reach for in your own service code, not something that arrives through a package update.

The realistic places it earns its 510 ns:

- **Long-lived handoff buffers** — build a config blob once at startup, seal it, hand the pointer to the request handler. No future code path can `munmap` it or flip it to `PROT_NONE`.
- **JIT code regions** — after the executable mapping is finalised, seal it so a later write primitive cannot `mprotect` it back to writable. This is the use case that motivated the syscall.
- **Allocator bookkeeping** — the metadata pages that describe who owns what; sealing them removes a whole class of `MAP_FIXED` games.
- **Not** per-request buffers, for the address-space reason above.

## Pitfalls

1. **`madvise(MADV_DONTNEED)` still works.** Verified: contents go to zero, `mprotect` still EPERM. Do not sell `mseal` as content integrity.
2. **Unaligned `len` is silently rounded up.** 100 bytes seals 4096. If you rely on EINVAL to catch a bad length, you will never see it.
3. **Unmapping is gone forever.** Sealed VMA + `munmap` = EPERM. Batch to one call per region and plan for the region to live as long as the process.
4. **No glibc wrapper, syscall 462.** Not in `/usr/include` on glibc 2.39; you need your own `#define` and `syscall()`.
5. **`fork()` inherits the seal.** The child inherits a VMA it cannot `mprotect`, which surfaces later as a confusing EPERM in a helper process.
6. **Check the return value inside containers.** A seccomp profile that does not know syscall 462 rejects it; treat that as "unsealed", never as success.
7. **`MAP_FIXED` overwrite is blocked, but only inside the sealed range.** Adjacent VMAs are not protected — seal the exact range you care about.

## FAQ

**Does `mseal()` work on file-backed mappings, or only anonymous memory?**
Both. Measured on ext4: a `MAP_SHARED` file mapping returned 0, and a `MAP_PRIVATE` file mapping returned 0. The seal applies to the VMA regardless of what backs it.

**Can a seal be undone, by root or by anyone else?**
No. There is no unseal syscall. The VMA keeps the `sl` flag and refuses `mprotect`, `munmap`, `mremap` and `MAP_FIXED` for the rest of the process's life. Process teardown releases the memory.

**Is `mseal()` a replacement for `mprotect(PROT_NONE)` or for seccomp?**
No, and this is the most common misunderstanding. `mprotect(PROT_NONE)` is reversible by anyone in the process — it just sets a page permission. Seccomp gates which syscalls the process can issue at all. `mseal()` makes a specific mapping's geometry immutable from the moment of the call; it neither blocks syscalls nor hides data.

**Why did my `mseal()` call return EINVAL for every address?**
Either the flags argument was non-zero (only 0 is accepted) or the address was not page-aligned. Length does not need alignment. If you are writing a probe, sweep the arguments before concluding that the syscall is missing — a first-iteration probe here reported EINVAL for ext4, `/boot` and tmpfs alike, and the syscall was fine.

**Does the seal apply per page or per VMA?**
Per VMA. One call over 20,000 pages (80 MiB) took 3.1–3.3 µs in total, which is the same order as the 510 ns cost for a 64 KiB region. Batch aggressively.

**How do I know the seal actually took effect?**
Read `/proc/self/smaps` for the range: `VmFlags` gains `sl` only on sealed mappings. That is independent of the syscall's return value.

## Related reading

If you are choosing between metadata syscalls, the [statx vs stat benchmark](../2026-12-24-statx-vs-stat-metadata-syscall-measured/) covers the same "cheap syscall, expensive hidden rules" pattern for file metadata. For path resolution hardening, [openat2 vs openat](../2026-12-19-openat2-vs-openat-resolve-beneath-path-resolution/) measures `RESOLVE_BENEATH` and `RESOLVE_IN_ROOT` the same way. And if your goal is process-level restriction rather than mapping-level immutability, [seccomp_unotify vs ptrace](../2026-12-22-seccomp-unotify-vs-ptrace-syscall-interception-measured/) has the per-call numbers.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "mseal() in 2026: 510 ns to Freeze a VMA — and the madvise() Hole That Still Wipes the Bytes",
  "description": "Measured deep dive into the Linux mseal(2) syscall: per-call cost, what it blocks (mprotect, munmap, mremap, MAP_FIXED), the madvise(MADV_DONTNEED) hole that still zeroes sealed pages, errno rules, address-space leak behaviour, and how to verify the seal via /proc/self/smaps.",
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
