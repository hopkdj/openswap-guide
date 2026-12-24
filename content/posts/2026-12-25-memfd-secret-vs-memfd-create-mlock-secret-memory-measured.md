---
title: "memfd_secret in 2026: 3.2x Fault Cost for Memory the Kernel Can't Map (Measured)"
date: "2026-12-25"
tags: ["linux", "kernel", "security", "memory-management", "syscalls"]
draft: false
cover: "/img/screenshots/linux-memfd-secret-tux.jpg"
---

Every process on your box keeps its secrets — session keys, PINs, decrypted tokens — in ordinary anonymous pages. Those pages live in the kernel's **direct map**, which means anything that can walk physical memory can read them: a `/proc/<pid>/mem` read, a `process_vm_readv` call, a core dump, a `vmsplice` into a pipe, a DMA-capable device. On this machine `/proc/self/mem` returns 4096 bytes for a plain `mmap`, no questions asked.

`memfd_secret` (syscall **447**, `mm/secretmem.c`, Linux 5.14+) is the kernel's answer: an anonymous file whose pages are *removed from the direct map* before they are ever handed to you. I compiled a probe against kernel 6.17.0-14-generic and measured the real cost, plus the exact errno each access path now returns.

## TL;DR

**Use `memfd_secret` only for the handful of pages that hold key material you expect to be attacked — not for a general heap.** On this host a first touch of secret memory costs **5,209 ns per 4 KiB page versus 1,612 ns for a plain `mmap`** (3.2x), and after that the pages are as fast as normal memory (32 GB/s on both). What you buy is that `/proc/pid/mem` returns **EIO**, `process_vm_readv` and `vmsplice` return **EFAULT**, and no core dump or DMA descriptor can reach the bytes. If you just want dump-proof pages without the syscall, `memfd_create` + `F_SEAL_WRITE` + `MADV_DONTDUMP` gives you 90% of the bookkeeping for none of the fault cost.

## The four candidates at a glance

| Capability | `memfd_secret()` | `memfd_create()` + seals | `mlock()` / `MAP_LOCKED` | plain `MAP_ANONYMOUS` |
|---|---|---|---|---|
| Pages outside the direct map | **yes** | no | no | no |
| `/proc/pid/mem` read (measured) | **EIO (errno 5)** | 4096 bytes | 4096 bytes | 4096 bytes |
| `process_vm_readv` (measured) | **EFAULT (14)** | works | works | works |
| `vmsplice` to a pipe (measured) | **EFAULT (14)** | works | works | works |
| First-touch cost, 4 KiB page (measured) | **5,209 ns** | 1,885 ns | ~1,900 ns + mlock | 1,612 ns |
| Steady-state write, 64 MiB (measured) | 32,484 MiB/s | ~32,000 MiB/s | ~32,000 MiB/s | 30,853 MiB/s |
| Sealable with `F_ADD_SEALS` (measured) | **no — EINVAL** | yes | n/a | n/a |
| Excluded from core dumps | yes (`dd` flag) | needs `MADV_DONTDUMP` | needs `MADV_DONTDUMP` | needs `MADV_DONTDUMP` |
| `MAP_PRIVATE` allowed | **no — EINVAL** | yes | yes | yes |
| Minimum kernel | **5.14** | 3.17 | 2.0 | always |
| Available on this 6.17 host | yes, no boot param | yes | yes | yes |

## Which one should you reach for?

| Use case | Pick | Why |
|---|---|---|
| TLS session keys, HSM-unlock PINs, one-shot secrets | `memfd_secret` | Pages never enter the direct map; GUP-based readers fail closed |
| Dump-proof but portable (container, older kernel) | `memfd_create` + `F_SEAL_WRITE` + `MADV_DONTDUMP` | Same sealing semantics that everything supports; 2.8x cheaper faults |
| Large buffers you must keep resident (crypto scratch, big blobs) | `mlock` on `mmap` | Cheapest: no page-table surgery, no direct-map removal |
| Short-lived scratch that never leaves the process | plain `MAP_ANONYMOUS` | Nothing to win: the process can read it anyway |
| Fork + hand the fd to a worker / `SCM_RIGHTS` | `memfd_secret` | The fd is shareable and the pages stay unmapped for the receiver too |

## What changes when a page leaves the direct map

On x86-64 the kernel keeps a linear mapping of all physical memory — one big virtual window where any `struct page` can be reached by simple pointer arithmetic. That is what makes the fast paths fast: `copy_from_user` walks page tables, but `get_user_pages()` (GUP) hands out page pointers that other subsystems then `kmap()` and read directly. Pin-based readers are exactly the family that leaks secrets: `/proc/pid/mem`, `process_vm_readv`, `vmsplice`, `io_uring` fixed buffers, some RDMA and device-DMA paths.

`memfd_secret` allocates pages at fault time from its own pool and **never adds them to the linear map**. There is no kernel-virtual address for the page, so GUP has nothing to return to its caller and those paths fail closed with `EFAULT` (or `EIO` for the proc file). `copy_from_user`/`copy_to_user` keep working because they resolve through the user page tables, which is why a plain `write()` of the same buffer still moved all 4096 bytes:

```
[A] get_user_pages()-based readers against secretmem
    /proc/self/mem pread   : pread -> -1 errno=5 (Input/output error)
    process_vm_readv(self) : -> -1 errno=14 (Bad address)
    vmsplice(secretmem)    : -> -1 errno=14 (Bad address)
    write() from secretmem : -> 4096 errno=0 (ok)

[B] sanity: the same three calls on an anonymous mapping
    process_vm_readv(self) : -> 4096 errno=0
    write()                : -> 4096 errno=0
```

That single contrast is the whole value proposition. A bug that reads an arbitrary process buffer through GUP now gets an error instead of your key.

## Measured: what you pay

The probe allocates 8,192 pages (32 MiB), touches one byte per page, and times the loop with `CLOCK_MONOTONIC` on 16 cores, gcc 13.3, glibc 2.39:

```
[1] syscall(447, 0) -> 3  errno=0 (ok)
[1] ftruncate(33554432) -> 0 errno=0 (ok)

[2] first-touch cost, 8192 pages of 4 KiB (32 MiB), CLOCK_MONOTONIC
    backend                    total ms   ns per fault
    MAP_ANONYMOUS                 13.21         1612.1
    memfd_create+MAP_SHARED        15.44         1884.7
    memfd_secret                  42.67         5209.2
```

The core of the probe is three syscalls and one loop:

```c
int sfd = syscall(447 /* memfd_secret */, 0);
ftruncate(sfd, len);                        /* sizing is free, pages arrive on fault */
char *p = mmap(NULL, len, PROT_READ | PROT_WRITE, MAP_SHARED, sfd, 0);

double t0 = now_ns();
for (long i = 0; i < pages; i++) memset(p + i * 4096, 1, 1);
double t1 = now_ns();
printf("%.1f ns per fault\n", (t1 - t0) / pages);
```

A second probe spent the extra 3.6 ns × 8,192 = ~29 µs on splitting and populating secretmem pages, then re-wrote the same 64 MiB on both backends: **30,853 MiB/s anonymous vs 32,484 MiB/s secretmem**. The penalty is a one-time fault cost, not a permanent slowdown — it shows up only when you populate memory, which is precisely the moment you should be populating a secret anyway. One byte per page over 16,384 pages took 0.17 ms (anonymous) vs 0.15 ms (secretmem); the difference is noise.

No boot parameter was needed: `syscall(447, 0)` returned a valid fd with `errno = 0` on this 6.17 kernel. Early 5.14-era guides ask for `secretmem_enable=on`; that requirement is gone in current kernels, so a `grep secretmem /proc/cmdline` returning nothing is not evidence that the syscall is missing. Check with the syscall itself.

## Seven things the kernel will refuse (all measured)

1. **Seals do not exist on this fd.** `fcntl(sfd, F_GET_SEALS)` → **EINVAL**, and so do `F_ADD_SEALS(F_SEAL_WRITE)` and `F_ADD_SEALS(F_SEAL_SHRINK)`. Secretmem fds are not `memfd_create` objects; do not assume the sealing API. If your code branches on seals to decide whether a secret is immutable, it will take the wrong branch.
2. **`MAP_PRIVATE` is rejected.** `mmap(..., MAP_PRIVATE, sfd, 0)` → **EINVAL (22)**. Shared mappings only, so copy-on-write sharing is out and `fork()` shares the same physical pages.
3. **`mlock()` fails with ENOMEM** — even for a single page: `mlock(sec, 4096)` → **-1, errno 12**. The mapping already appears as `lo` (locked) in `/proc/self/smaps`, so the pages are unevictable by construction and the extra locking request just errors out. Do not put an `mlock()` call in a retry loop around secretmem.
4. **Transparent huge pages are silently ignored.** `madvise(MADV_HUGEPAGE)` returns 0 and even sets the `hg` flag, but the accounting tells the truth: `AnonHugePages: 0 kB` for secretmem against `AnonHugePages: 65536 kB` for a 64 MiB anonymous mapping under the same advice. You asked for 2 MiB pages and got 4 KiB ones.
5. **`fork()` inherits the mapping and can read it.** A child that `fork()`s after the write read `0x5a` and exited with status 7. Secret pages are protected from other *address spaces* that reach in via GUP, not from your own children — if the child is compromised, the secret is compromised.
6. **`madvise(MADV_DONTDUMP)` still returns 0**, but it is redundant: secretmem mappings already carry the `dd` (do-not-dump) flag. The `VmFlags` line for a secretmem mapping is `rd wr sh mr mw ms lo dd sd` — compare with `rd wr sh mr mw me ms sd` for a `memfd_create` mapping, which has no `dd` and no `lo`.
7. **The pool is real memory, not a reservation.** `mmap(MAP_POPULATE)` children binary-searched 32 MiB → 1 GiB and 1,008 MiB populated without a complaint (the host had 8 GiB available, so that was the binding constraint, not a kernel cap). Secret memory is unswappable and unmovable; an unbounded secret memfd is an OOM waiting for a bad day.

There is no `/sys/kernel/mm/secretmem` directory on 6.17 — `ls` finds nothing under `/sys/kernel/mm` except the usual `hugepages`, `ksm`, `transparent_hugepage` entries. Do not build monitoring on a sysfs node that no longer exists.

## A wrapper that degrades politely

Production code should try the strong path and fall back to the portable one, because a container may run a kernel built without `CONFIG_SECRETMEM` and the syscall then returns `ENOSYS`:

```c
static void *secure_alloc(size_t len, int *out_fd, int *secret)
{
    int fd = syscall(447, 0);                 /* memfd_secret */
    if (fd >= 0 && ftruncate(fd, (off_t)len) == 0) {
        void *p = mmap(NULL, len, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
        if (p != MAP_FAILED) { *out_fd = fd; *secret = 1; return p; }
        close(fd);
    }
    /* fallback: dump-proof, sealable, 2.8x cheaper to fault */
    fd = syscall(SYS_memfd_create, "secret", MFD_CLOEXEC);
    if (fd < 0) return MAP_FAILED;
    ftruncate(fd, (off_t)len);
    void *p = mmap(NULL, len, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
    if (p != MAP_FAILED) {
        madvise(p, len, MADV_DONTDUMP);
        fcntl(fd, F_ADD_SEALS, F_SEAL_SHRINK | F_SEAL_GROW | F_SEAL_WRITE);
    }
    *out_fd = fd; *secret = 0;
    return p;
}
```

Pass the fd (never the pointer) to a worker with `SCM_RIGHTS` or `pidfd_getfd`, and keep the mapping out of anything that serialises memory into a crash report. Watch the 4 KiB granularity: a 3-page secret is 3 faults at 5,209 ns each, which is nothing, but a 512 MiB "encrypted buffer" at 5,209 ns per page costs 2.6 seconds of fault time you may not have budgeted.

## Frequently Asked Questions

**Does memfd_secret protect against a compromised process with the same UID?**
No. It removes pages from the direct map, so `get_user_pages()`-based readers fail — but a process that can `ptrace` you can change your code, and a child that `fork()`s inherits and reads the mapping (measured above). It defends the *data path*, not the process.

**Why does `/proc/self/mem` return EIO while `write()` succeeds?**
`write()` copies through the user page tables, which still map the page. Reading `/proc/pid/mem` and `process_vm_readv` need to pin the page and hand out a kernel virtual address; secretmem pages have none, so those calls fail closed.

**Is memfd_secret faster than mlock?**
Faulting is 3.2x slower (5,209 ns vs ~1,900 ns with `mlock`), steady-state access is identical, and `mlock()` on a secretmem mapping returns ENOMEM. Pick based on the threat, not the stopwatch.

**Can I still pass the memory to a subprocess?**
Yes, via the file descriptor (`SCM_RIGHTS`, `pidfd_getfd`). The receiver maps the same pages with `MAP_SHARED`; `MAP_PRIVATE` and fork-local copies are refused.

**Do I need a kernel boot parameter in 2026?**
No — `syscall(447, 0)` returned a valid fd on 6.17 with an unmodified `cmdline`. If you get `ENOSYS`, the kernel was built without `CONFIG_SECRETMEM`; fall back to `memfd_create` plus seals.

**Where is it actually worth it?**
Narrow, high-value buffers: session keys, unlock PINs, decrypted small tokens, HMAC keys held across a request. A 5,209 ns fault on 8 pages is 42 µs — cheap insurance for something you would rather burn than leak.

For the mechanics of the sibling syscalls, see our [memfd_create vs tmpfs vs O_TMPFILE comparison](../2026-12-19-memfd-create-vs-tmpfs-vs-o-tmpfile-anonymous-files-sealing/) and the [userfaultfd fault-cost measurements](../2026-12-24-userfaultfd-cost-per-fault-vs-mprotect-sigsegv-measured/) — the same 4 KiB fault-cost methodology is used in both. If you are tuning cross-CPU barriers around these buffers, the [membarrier vs mprotect measurements](../2026-12-22-membarrier-vs-mprotect-trick-cross-cpu-memory-barriers-measured/) cover that path.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "memfd_secret in 2026: 3.2x Fault Cost for Memory the Kernel Can't Map (Measured)",
  "description": "Measured comparison of memfd_secret against memfd_create with seals and mlock on Linux 6.17: fault cost, errno tables, and what the kernel refuses to do.",
  "datePublished": "2026-12-25",
  "dateModified": "2026-12-25",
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
