---
title: "process_madvise vs madvise in 2026: Memory Reclaim Throughput Measured (65 GiB/s vs 7.5 GiB/s)"
date: "2026-12-22"
tags: ["linux-kernel", "memory-management", "benchmarks", "process_madvise", "madvise"]
draft: false
cover: "/img/screenshots/linux-process-madvise-tux.jpg"
---

Reclaiming 128 MiB of anonymous memory takes **1.97 ms** with `MADV_FREE` and **17.01 ms** with `MADV_PAGEOUT` — a **9× spread for the same buffer, from the same process, on the same idle host** (kernel `6.17.0-14-generic`, 16 cores). And the syscall you would reach for to do that from a *supervisor* process, `process_madvise()`, rejects `MADV_FREE` and `MADV_DONTNEED` outright with `EINVAL`.

That combination — a 9× performance gap and a syscall that silently supports only half of the advice flags you expect — is why memory-reclaim tuning on Linux is usually wrong. Below are the measured numbers for all four advice modes, the exact errno table for `process_madvise()`, and the handful of rules you need before you ship either call in a daemon.

## TL;DR

- **Releasing your own memory lazily:** `MADV_FREE` — **65,129 MiB/s**, 8× faster than `MADV_PAGEOUT`, because the kernel defers the actual freeing.
- **Reclaiming another process's memory:** `process_madvise()` with `MADV_COLD` (**8.27 ms / 128 MiB**) or `MADV_PAGEOUT` (**18.13 ms / 128 MiB**). That is the complete list — `MADV_DONTNEED` and `MADV_FREE` return `EINVAL`.
- **Expecting `MADV_PAGEOUT` to be cheap?** It is the most expensive advice measured (7,524 MiB/s) because anonymous pages get swapped out and dirty file pages get written back.
- `process_madvise()` costs essentially the same as a local `madvise()` — **no per-syscall premium**. The wins are the only thing you get for free; the losses are all in the errno surface.

## The four advice modes, measured on 128 MiB

One anonymous 128 MiB mapping, touched page-by-page before each iteration, 10 iterations per advice mode. Both columns use the same buffer size on the same host.

| Advice | In-process `madvise()` (128 MiB) | Throughput | Valid for `process_madvise()` | Kernel semantics |
|---|---|---|---|---|
| `MADV_FREE` (4.5+) | **1.97 ms** (best 1.00 ms) | **65,129 MiB/s** | **no — `EINVAL`** | Frees lazily; "the freeing could be delayed until memory pressure occurs" |
| `MADV_COLD` (5.4+) | **7.96 ms** (best 6.81 ms) | **16,078 MiB/s** | **yes — 8.27 ms** | Deactivates the range; explicitly nondestructive |
| `MADV_DONTNEED` | **9.69 ms** (best 8.16 ms) | **13,208 MiB/s** | **no — `EINVAL`** | Kernel may free associated resources now |
| `MADV_PAGEOUT` (5.4+) | **17.01 ms** (best 16.13 ms) | **7,524 MiB/s** | **yes — 18.13 ms** | Reclaims: anonymous pages are swapped out, dirty file pages written back |

A second run on a 64 MiB buffer gave 4.583 ms for `MADV_DONTNEED` (13,966 MiB/s), which matches the 128 MiB figure within noise — the numbers scale linearly, so you can reason about your own buffer size directly.

Two readings matter. First, `MADV_FREE` is in a different class from everything else: it is a promise, not an action, and the kernel collects later. Second, `MADV_PAGEOUT` pays for I/O — the man page is blunt about it: "If a page is anonymous, it will be swapped out. If a page is file-backed and dirty, it will be written back to the backing storage." If you call it on a database's page cache you are scheduling writes.

## Decision matrix

| Your situation | Call | Why |
|---|---|---|
| Shrinking your own heap after a spike | `madvise(MADV_FREE)` | 65 GiB/s, deferred cost, no I/O |
| Telling the kernel "I'm done with this buffer, take it if you need it" | `madvise(MADV_DONTNEED)` | Immediate release, 13 GiB/s |
| A supervisor trimming another process's working set | `process_madvise(MADV_COLD)` | Cheapest supported remote advice, nondestructive |
| Reclaiming a misbehaving process's resident pages from outside | `process_madvise(MADV_PAGEOUT)` | The only remote advice that actually reclaims |
| Judging which cgroup/process to target | cgroup v2 `memory.pressure` | `process_madvise` tells you *how* to reclaim, not *whom* |
| Making a cold file hot before reading | `madvise(MADV_WILLNEED)` | Read-ahead, accepted by `process_madvise` too |

## Doing it from a supervisor: the four-call sequence

`process_madvise()` needs a pidfd, an iovec array, a count, an advice and a flags word that must be zero. The probe used the raw syscall numbers (`SYS_process_madvise = 440`, `SYS_pidfd_open = 434` on x86-64; glibc exposes wrappers since 2.36).

```c
int pidfd = syscall(SYS_pidfd_open, child_pid, 0);

struct iovec iov = { .iov_base = (void *)child_addr, .iov_len = 128UL << 20 };
long rc = syscall(SYS_process_madvise, pidfd, &iov, 1, MADV_COLD, 0);
/* rc = 134217728 — bytes advised, not 0 */
```

Two things to notice in that snippet. The return value on success is the **number of bytes advised**, not zero: the probe printed `rc=134217728` for a 128 MiB range, and the man page warns the return "may be less than the total number of bytes" if a later iovec fails — so partial advice is a success, and you must check the count. And the address in `iov_base` is an address *in the target process*, which means the supervisor must learn it from the target (the probe had the child send its `mmap()` result over a pipe) or parse `/proc/<pid>/maps`.

The measured costs, same 128 MiB child mapping:

| Call | Result |
|---|---|
| `process_madvise(MADV_COLD)` | `rc=134,217,728` in **8.27 ms** (~16 GiB/s) |
| `process_madvise(MADV_PAGEOUT)` | `rc=134,217,728` in **18.13 ms** (~7 GiB/s) |
| local `madvise(MADV_COLD)` / `madvise(MADV_PAGEOUT)` | 7.96 ms / 17.01 ms |

Remote vs local is within a few percent — the page-walking work dominates, and an extra syscall boundary is noise. What you pay for in `process_madvise()` is not speed, it is restrictions.

## The errno table you will actually hit

Everything below was produced by the probe against a live child and printed verbatim. This is the part of the syscall that documentation understates.

| Call | Result |
|---|---|
| `process_madvise(MADV_DONTNEED)` | **-1, `EINVAL` (22)** |
| `process_madvise(MADV_FREE)` | **-1, `EINVAL` (22)** |
| `process_madvise(advice=9999)` | -1, `EINVAL` (22) |
| `process_madvise(pidfd=-1)` | -1, `EBADF` (9) |
| `process_madvise(flags=0xdead)` | -1, `EINVAL` (22) |
| `process_madvise(iov_len=0)` | **`rc=0` — success, silently nothing** |
| `process_madvise(base = addr+1, unaligned)` | -1, `EINVAL` (22) |
| `process_madvise(iovcnt=1100)` | -1, `EINVAL` (22), `IOV_MAX` is 1024 |
| `process_madvise(2 x 4 KiB iovecs)` | `rc=8192` — vector form works |

The man page's list of accepted advice for this call is exactly `MADV_COLD`, `MADV_COLLAPSE`, `MADV_PAGEOUT`, `MADV_WILLNEED`. Anything you learned from `madvise(2)` — `MADV_FREE`, `MADV_DONTNEED`, `MADV_HUGEPAGE` — is not in that set, and the kernel answers `EINVAL` rather than degrading gracefully. A supervisor written by analogy to in-process `madvise()` will fail at exactly the moment it tries to drop a buffer.

The other trap is subtler: `iov_len = 0` returns **0 with `errno` untouched**. A loop that computes lengths from a struct field and never validates it will happily "succeed" on every iteration while reclaiming nothing.

## Who is actually running this in 2026

`MADV_FREE` is not a niche flag — allocators use it as their decay mechanism:

| Project | Stars | License | Last push | Relevance |
|---|---|---|---|---|
| [jemalloc](https://github.com/jemalloc/jemalloc) | 11,319 | Other | 2026-12-22 | Dirty/muzzy page decay documented around `MADV_FREE` (and `MADV_DONTNEED`) |
| [systemd](https://github.com/systemd/systemd) | 17,161 | GPL-2.0 | 2026-12-22 | Logind/oomd era memory management, pidfd-first process handling |
| [bubblewrap](https://github.com/containers/bubblewrap) | 9,983 | Other | 2026-11-25 | Namespace sandbox that cares about other processes' address spaces |

jemalloc's own documentation counts three references to `MADV_FREE` against one to `MADV_DONTNEED` — the allocator picks the lazy path when the platform offers it, and the measured 8× gap between those two modes is the reason. If your allocator or runtime exposes a "return memory to the OS" knob, this number is what it is trading against.

`process_madvise()` itself is newer and narrower (Linux 5.10, glibc 2.36, gated on `CONFIG_ADVISE_SYSCALLS`), and the permission story changed between 5.10 and 5.12. The man page is worth reading in full: 5.10 required `PTRACE_MODE_ATTACH_FSCREDS`, 5.12 relaxed it to `PTRACE_MODE_READ_FSCREDS`, and the caller still needs `CAP_SYS_NICE` "because of the performance implications of applying the advice". The probe ran as root, which is the environment a supervisor usually occupies; a non-root daemon gets `EPERM` on the call itself.

## Pitfalls that will bite you

1. **Assuming `DONTNEED` works remotely.** It does not. If your design is "supervisor drops the target's cache the way malloc would", it cannot be built on `process_madvise()` — you need `MADV_COLD`/`MADV_PAGEOUT`, or you need the target to call `madvise()` itself.
2. **Zero-filling the flags word.** `flags` must be exactly 0; `0xdead` returns `EINVAL`.
3. **Page alignment.** `iov_base` must be page-aligned — `addr+1` returns `EINVAL`, so never hand in a pointer that came out of an arithmetic expression without rounding.
4. **Skipping the return-value check.** Success is "bytes advised" and may be short. `iov_len=0` returns 0 and looks like success.
5. **Forgetting `IOV_MAX`.** More than 1024 iovecs is `EINVAL` before any advice is applied — the kernel validates the whole vector first.
6. **Assuming reclaim frees RSS.** `MADV_COLD` is explicitly nondestructive ("the advice might be ignored for some pages"); only `MADV_PAGEOUT` forces the work, and it does I/O to do it.
7. **Ignoring the target's lifetime.** Advice applies to addresses in the *target* process. If the target unmapped that region (or exited), the call fails or advises less than you asked; the man page's `ESRCH` and `EFAULT` cases exist for this.

For the data-movement side of the same memory story, see the [sendfile vs splice vs copy_file_range numbers](../2026-12-15-sendfile-splice-copy-file-range-zero-copy-measured/). If you need the target-handle APIs that make this call safe against PID reuse, the [pidfd benchmark](../2026-12-19-pidfd-vs-kill-vs-waitpid-pid-reuse-race-linux/) covers `pidfd_open()` vs `kill()` vs `waitpid()`, and the [membarrier vs mprotect](../2026-12-22-membarrier-vs-mprotect-trick-cross-cpu-memory-barriers-measured/) article measures the other half of cross-CPU memory control.

## FAQ

**Is process_madvise faster than madvise?**
No — measured within a few percent on the same 128 MiB range (`MADV_COLD`: 8.27 ms remote vs 7.96 ms local). The cost is the page walk, not the syscall boundary.

**Which advice flags does process_madvise accept?**
`MADV_COLD`, `MADV_COLLAPSE`, `MADV_PAGEOUT` and `MADV_WILLNEED`. `MADV_DONTNEED` and `MADV_FREE` returned `EINVAL` in testing, matching the man page.

**Why is MADV_PAGEOUT so much slower than MADV_FREE?**
`MADV_FREE` is a deferred promise (65,129 MiB/s measured), while `MADV_PAGEOUT` reclaims immediately: anonymous pages are swapped out and dirty file-backed pages are written back — 7,524 MiB/s measured.

**Does process_madvise need root?**
The man page requires `CAP_SYS_NICE` for the caller regardless of uid, after Linux 5.12 relaxed the older `PTRACE_MODE_ATTACH` check to `PTRACE_MODE_READ_FSCREDS`. Expect `EPERM` from an unprivileged daemon.

**What does process_madvise return on success?**
The number of bytes advised — `134217728` for a 128 MiB range. The value can be smaller if a later iovec element is invalid, so treat partial counts as valid progress.

**Can I use process_madvise to shrink another process's heap?**
You can mark its pages cold or page them out, but you cannot return them to an allocator's free list — that requires the process itself. `MADV_DONTNEED` on remote memory, the closest analogue, is rejected.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "process_madvise vs madvise in 2026: Memory Reclaim Throughput Measured (65 GiB/s vs 7.5 GiB/s)",
  "description": "Measured on kernel 6.17: MADV_FREE 65,129 MiB/s, MADV_COLD 16,078 MiB/s, MADV_DONTNEED 13,208 MiB/s, MADV_PAGEOUT 7,524 MiB/s on 128 MiB. process_madvise accepts only COLD/COLLAPSE/PAGEOUT/WILLNEED and returns EINVAL for DONTNEED and FREE.",
  "datePublished": "2026-12-22",
  "dateModified": "2026-12-22",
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
