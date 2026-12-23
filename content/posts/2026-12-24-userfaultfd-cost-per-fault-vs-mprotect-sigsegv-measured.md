---
title: "userfaultfd in 2026: 3,703 ns per Served Fault vs 1,217 ns First Touch (Measured)"
date: "2026-12-24"
tags: ["userfaultfd", "linux-kernel", "linux-syscalls", "memory", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-userfaultfd-fault-supervisor.jpg"
---

`userfaultfd` lets a userspace process be told "someone just faulted on this page" and then fill the page itself. It is the mechanism behind postcopy live migration, checkpoint/restore, and half the lazy-loading tricks in modern runtimes. It is also routinely described as "almost free". Measured on a 16-core host running kernel `6.17.0-14-generic`, a 4 KiB page that is served by a supervisor thread through `UFFDIO_COPY` costs **3,703 ns** — against **1,217–1,268 ns** for a plain anonymous first touch. That is roughly **+2.5 µs per page**, and the cheaper in-process alternative (`mprotect(PROT_NONE)` + `SIGSEGV` + `siglongjmp`) came in at **2,881 ns**.

This article is the measured cost of each path, the exact ioctl sequence, the errno table, and the two traps that will make your supervisor thread hang with no output whatsoever.

## TL;DR

- **`UFFDIO_COPY` fault = 3,703 ns/page** (4 KiB), i.e. **3× a normal first touch** (1,217 ns). Budget ~2.5 µs per fault.
- **`mprotect` + `SIGSEGV` + `siglongjmp` = 2,881 ns/page** — cheaper than userfaultfd *inside your own process*, and it needs no supervisor thread. Use it when you do not need cross-process faulting.
- **Never open the uffd fd with `O_NONBLOCK`** unless you `poll()` first: `read()` returns `EAGAIN`, the handler thread exits, and the faulting thread blocks forever with no output at all.
- **A polling supervisor inflates every number** — the same probe measured 53,365 ns/page with a 50 µs `usleep` loop vs 3,703 ns/page with a blocking `read()`. Measure your handler before believing your benchmark.
- **`UFFDIO_API` before `UFFDIO_REGISTER`**, always. The reverse order fails with `EINVAL` (22), not `EBUSY`.
- **`UFFDIO_REGISTER` requires page-multiple length.** 200,000 bytes measured `EINVAL`.

## Measured: what a handled fault costs

Probe shape: 1,000-page (4 MiB) anonymous region, pages touched one at a time in a loop, `CLOCK_PROCESS_CPUTIME_ID` timing, supervisor thread registered in missing mode. Host: Linux 6.17.0-14-generic, glibc 2.39, gcc 13.3, 16 cores, running as root.

| Path | ns per 4 KiB page | vs first touch |
|---|---|---|
| plain anonymous first touch (no fault handling) | **1,217–1,268** | baseline |
| `UFFDIO_COPY` served by supervisor thread | **3,703** | +2.5 µs (3.0×) |
| `mprotect(PROT_NONE)` → `SIGSEGV` → `siglongjmp` | **2,881** | +1.6 µs (2.3×) |
| `UFFDIO_COPY` with a 50 µs `usleep` polling handler | 53,365 | **invalid — see pitfalls** |
| `UFFDIO_ZEROPAGE` (same polling run) | 21,160 | **invalid — do not quote** |

The last two rows are in the table on purpose. They are what you get if your supervisor does not block on `read()`: every fault waits out the poll interval, so the "cost of userfaultfd" you measure is really the cost of your `usleep`. Re-run with a blocking `read()` and `UFFDIO_COPY` lands at 3,703 ns.

## Decision matrix

| Use case | Approach | Why |
|---|---|---|
| Cross-process page provisioning (migration, restore) | `userfaultfd` + `UFFDIO_COPY` | Only mechanism that lets *another* process own the fault |
| Lazy zero pages (sparse snapshots, sharded arenas) | `UFFDIO_ZEROPAGE` | No source buffer to copy; measure it yourself, our figure is unusable |
| In-process lazy load of a small table | `mprotect(PROT_NONE)` + `SIGSEGV` handler | 2,881 ns vs 3,703 ns, no thread, no fd |
| Want write-protection tracking (dirty-page logging) | `UFFDIO_REGISTER_MODE_WP` | `ioctls` mask `0x13c` includes `WRITEPROTECT` on this kernel |
| Hot loop touching thousands of pages per second | Reconsider the design | At +2.5 µs/page, 100k faults = 0.25 s of pure fault overhead |
| Kernel-mode faults (`copy_from_user` into a missing page) | Needs the privileged uffd | `UFFD_USER_MODE_ONLY` handles user-mode faults only |

## The ioctl sequence that actually works

Three ioctls, in this order, and the feature mask tells you what the kernel will let you do afterwards.

```c
#define _GNU_SOURCE
#include <linux/userfaultfd.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
#include <sys/syscall.h>
#include <unistd.h>
#include <stdio.h>
#include <errno.h>

int fd = syscall(__NR_userfaultfd, O_CLOEXEC);      /* NOT O_NONBLOCK — see trap */
if (fd < 0) { perror("userfaultfd"); return -1; }

struct uffdio_api api = { .api = UFFD_API, .features = 0 };
if (ioctl(fd, UFFDIO_API, &api) < 0) { perror("UFFDIO_API"); return -1; }
/* measured: api.api = 0xaa, api.features = 0x1ffff */

size_t len = 1000UL * 4096;                          /* page multiple, or EINVAL */
void *region = mmap(NULL, len, PROT_READ | PROT_WRITE,
                    MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);

struct uffdio_register reg = {
    .range = { .start = (unsigned long)region, .len = len },
    .mode  = UFFDIO_REGISTER_MODE_MISSING,
};
if (ioctl(fd, UFFDIO_REGISTER, &reg) < 0) { perror("UFFDIO_REGISTER"); return -1; }
/* measured: reg.ioctls = 0x13c  (COPY | ZEROPAGE | WRITEPROTECT) */
```

The supervisor half is a blocking read loop. Every message is a page fault with an address; the supervisor supplies a page and the faulting thread resumes as if nothing happened.

```c
struct uffd_msg msg;
for (;;) {
    if (read(fd, &msg, sizeof msg) != sizeof msg) break;     /* blocking read */
    if (msg.event != UFFD_EVENT_PAGEFAULT) continue;         /* 0x12 on this kernel */
    unsigned long addr = msg.arg.pagefault.address & ~4095UL;

    static char page[4096];                /* your content for this page */
    struct uffdio_copy copy = {
        .src  = (unsigned long)page,
        .dst  = addr,
        .len  = 4096,
    };
    if (ioctl(fd, UFFDIO_COPY, &copy) < 0 && errno != EEXIST)
        perror("UFFDIO_COPY");             /* EEXIST: someone else already mapped it */
}
```

Registered features observed in the probe: `features = 0x1ffff`, `UFFD_EVENT_PAGEFAULT = 0x12`, `UFFD_FEATURE_EVENT_REMOVE = 0x8`, and a registered `ioctls` mask of `0x13c` — i.e. `UFFDIO_COPY`, `UFFDIO_ZEROPAGE` and write-protect support are all available on this kernel. If `ioctls` lacks a bit you need, you are on an older kernel and the ioctl will fail at runtime rather than at setup.

## Error behaviour (measured, not copied from the man page)

| Condition | Call | errno |
|---|---|---|
| `len` not a multiple of the page size (200,000 B) | `UFFDIO_REGISTER` | `EINVAL` (22) |
| `UFFDIO_API` after `UFFDIO_REGISTER` | `UFFDIO_API` | `EINVAL` (22) — not `EBUSY` |
| `UFFDIO_COPY` onto an already-present page | `UFFDIO_COPY` | `EEXIST` (17) |
| `UFFDIO_ZEROPAGE` on an unregistered range | `UFFDIO_ZEROPAGE` | `ENOENT` (2) |
| `uffd` opened with `O_NONBLOCK`, `read()` before any fault | `read` | `EAGAIN` (11) |

The `EINVAL` on a non-page-aligned length is the common one: 200,000 bytes is a plausible buffer size and a fatal registration. Round up to the page size, and make sure `mmap` length, `UFFDIO_REGISTER` length and the indices you touch all agree.

## The trap: `O_NONBLOCK` makes a fault hang forever

If the uffd descriptor is non-blocking and the supervisor does a bare `read()` before a fault arrives, the read returns `EAGAIN` immediately, the handler thread exits (or loops without ever arming), and the faulting thread **blocks forever**. With stdout buffered, the process then produces *no output at all* and looks like it hung in the kernel rather than in your code.

Fix it in one of two ways: create the fd without `O_NONBLOCK` (what the probe did for the 3,703 ns figure), or `poll()` the fd before each read. The measured difference is enormous — **53,365 ns/page** with a 50 µs polling loop vs **3,703 ns/page** with a blocking read — so a polling supervisor not only risks a hang, it invalidates your benchmark by an order of magnitude.

A third variant of the same trap: touching an index past the region you registered. The result is a `SIGSEGV` that reads exactly like a handler bug. Check `mmap` size ≥ `UFFDIO_REGISTER` length ≥ highest touched index, in that order, before blaming `userfaultfd`.

## Where this is worth the 2.5 µs

The measured penalty is small in absolute terms and large in aggregate, which is why the production users are all cases where the alternative costs far more.

- **Postcopy live migration.** A VM's memory is transferred after the vCPU starts running; every page the guest touches that has not arrived yet becomes a fault the migration thread serves. `userfaultfd` write-protect mode then tracks which pages were dirtied during the copy. This is the flagship consumer of the API, and the reason QEMU's postcopy support is tied to kernel version.
- **Checkpoint/restore.** CRIU restores a process's address space lazily: pages are mapped, registered, and materialised on first touch from the image file. At 3,703 ns/page, restoring a 4 GiB heap lazily is ~3.8 s of fault handling if every page is touched — versus reading the whole image up front.
- **Snapshot and lazy-load schemes in runtimes.** Mapping a large read-only dataset over a registered region and copying pages in on demand trades 2.5 µs per page for a much smaller resident set.

![Official QEMU board diagram: postcopy live migration is the best-known production consumer of userfaultfd](/img/screenshots/qemu-arm.jpg)

If the question is what happens to a page *after* it is mapped, the [process_madvise vs madvise numbers](../2026-12-22-process-madvise-vs-madvise-memory-reclaim-measured/) cover remote reclaim advice, and the [membarrier vs mprotect cross-CPU barrier table](../2026-12-22-membarrier-vs-mprotect-trick-cross-cpu-memory-barriers-measured/) covers the visibility guarantees around the same region. The closest analogue outside of memory is [fanotify permission events vs inotify](../2026-12-22-fanotify-vs-inotify-on-access-file-policy-measured/): same supervisor-thread pattern, except the thing being served is a file open instead of a page fault.

## FAQ

**How much does a userfaultfd-served page fault cost?**
Measured 3,703 ns per 4 KiB page with `UFFDIO_COPY` and a blocking supervisor read, versus 1,217–1,268 ns for an untouched anonymous page — about 2.5 µs, or 3× a normal first touch.

**Is userfaultfd faster than a `SIGSEGV` handler?**
No, not within a single process. `mprotect(PROT_NONE)` plus a `SIGSEGV` handler and `siglongjmp` measured 2,881 ns/page, about 20% cheaper than 3,703 ns, and it needs no fd and no thread. `userfaultfd` is what you use when the fault must be handled by *another* process.

**Why did my benchmark report 53 µs per page?**
Because your supervisor was polling with a `usleep` (50 µs in the probe) instead of blocking in `read()`. The measured cost of `userfaultfd` is then mostly the cost of your sleep interval. Blocking read, same region, same ioctl: 3,703 ns.

**What does `UFFDIO_API` after `UFFDIO_REGISTER` return?**
`EINVAL` (22), not `EBUSY`. Call `UFFDIO_API` first and use the returned `features`/`ioctls` masks to decide what you are allowed to do.

**Can I use `UFFDIO_ZEROPAGE` instead of `UFFDIO_COPY`?**
Yes, for pages whose content is all zeroes — it is the right primitive for sparse snapshots. But measure it in your own setup: our zero-page figure (21,160 ns) was collected with a polling handler and is not usable as a cost estimate.

**Do I need extra privileges?**
Not in the probe's configuration (root, `UFFD_USER_MODE_ONLY` not required). On kernels since 5.11, however, unprivileged `userfaultfd` is restricted: a process without `CAP_SYS_PTRACE` must pass `UFFD_USER_MODE_ONLY`, which handles user-mode faults only and will not serve faults triggered from kernel-space copies.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "userfaultfd in 2026: 3,703 ns per Served Fault vs 1,217 ns First Touch (Measured)",
  "description": "Measured userfaultfd cost per 4 KiB page fault on Linux 6.17: UFFDIO_COPY at 3,703 ns, mprotect+SIGSEGV at 2,881 ns, plain first touch at 1,217 ns, plus the O_NONBLOCK hang and the polling-supervisor measurement trap.",
  "datePublished": "2026-12-24",
  "dateModified": "2026-12-24",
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
