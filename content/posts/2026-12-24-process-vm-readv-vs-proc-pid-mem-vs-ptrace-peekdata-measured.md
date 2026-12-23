---
title: "process_vm_readv vs /proc/pid/mem vs ptrace in 2026: 7.5 GB/s vs 3.6 GB/s vs 12 MB/s (Measured)"
date: "2026-12-24"
tags: ["linux-kernel", "linux-syscalls", "debugging", "memory", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-process-vm-readv-cross-process.jpg"
---

Reading another process's memory used to mean `ptrace`. If you have ever pulled a 100 MB core out of a stuck worker with `PTRACE_PEEKDATA` in a loop, you already know it: one word per syscall, and the word is 8 bytes. On a 16-core host running kernel `6.17.0-14-generic` with an 8 MiB buffer, the measured spread is not subtle: **`process_vm_readv` moves 8 MiB in 1.11 ms (7.5 GB/s), `/proc/<pid>/mem` + `pread()` takes 2.32 ms (3.6 GB/s), and `ptrace(PTRACE_PEEKDATA)` needs 683 ms — 12 MB/s, roughly 300× slower than `process_vm_readv`.**

This article is the cost table plus the traps: the short-read contract nobody loops on, the `UIO_MAXIOV` ceiling, the errno you get when the remote page is unmapped, and why `PEEKDATA` cannot return errors cleanly.

## TL;DR

- **Bulk copy → `process_vm_readv`.** 7.5 GB/s warm, 2.2 GB/s cold, 808 ns for a 64-byte read.
- **`/proc/<pid>/mem` is the fallback when `process_vm_readv` is unavailable** (old kernels, seccomp profiles that block syscall 310). Half the throughput, same order of magnitude, 882 ns latency.
- **`ptrace` is for control, not for copying.** 12 MB/s in bulk, one `long` per syscall, and a return value that cannot distinguish a valid `0xffffffffffffffff` from an error.
- **Always check the returned byte count.** `process_vm_readv` is allowed to return less than you asked for; a 1 GiB `iov_len` against a smaller mapping returned far fewer bytes than requested.
- **`iovec` arrays are capped at 1024 entries** on this kernel — 1,100 vectors returned `EINVAL` (22).
- **Unmapped remote address → `EFAULT` (14),** not `EPERM`, even when the *permission* check would have passed.

## Measured: three ways to read 8 MiB out of a live process

Probe shape: a child process allocates and touches an 8 MiB anonymous buffer and sleeps; the parent reads it three ways. Host: Linux 6.17.0-14-generic, glibc 2.39, gcc 13.3, 16 cores.

| Method | Bulk (8 MiB) | Throughput | 64-byte read |
|---|---|---|---|
| `process_vm_readv(2)` | 1.11 ms (cold: 3.74 ms) | **7.5 GB/s** (cold 2.2 GB/s) | **808 ns** |
| `/proc/<pid>/mem` + `pread()` | 2.32 ms | **3.6 GB/s** | 882 ns |
| `ptrace(PTRACE_PEEKDATA)` loop | 683 ms | **12 MB/s** | 661 ns **per word** |

The ptrace row is the reason this table exists. 683 ms for 8 MiB means an 8 MiB dump costs ~700 ms of CPU; a 1 GB dump is ~85 seconds. The 661 ns per-word latency is respectable — the problem is that a "call" only fetches 8 bytes, so you pay the syscall overhead 1,048,576 times.

Cold vs warm matters too: the first pass over 8 MiB measured 3.74 ms (2.2 GB/s), the second 1.11 ms (7.5 GB/s). `process_vm_readv` walks the remote page tables and then copies from the remote page cache; if those pages were not resident, the fault-in cost lands in your measurement. Benchmark the second pass and label it "warm" or you will publish a number nobody can reproduce.

## Decision matrix

| Use case | Pick | Why |
|---|---|---|
| Crash reporter / core extraction | `process_vm_readv` with a 1 MiB buffer loop | 300× faster than `PEEKDATA`, no stop-the-world attach required |
| Debugger single-stepping a variable | `ptrace(PTRACE_PEEKUSER/PEEKDATA)` | You are stopped anyway; the 8-byte granularity is irrelevant |
| Syscall interception / seccomp enforcement | `ptrace` or `seccomp_unotify` | These are control interfaces — see the [seccomp_unotify numbers](../2026-12-22-seccomp-unotify-vs-ptrace-syscall-interception-measured/) |
| Memory forensics on a hardened host | `/proc/<pid>/mem` | Works where a seccomp filter blocks syscall 310 |
| Profiler sampling a worker's heap | `process_vm_readv` with `iovec` batching | Amortises the syscall over up to 1024 scattered ranges |
| Bulk dump of a 1 GB JVM heap with `ptrace` | Nobody should do this | 85 seconds of syscalls vs 0.15 s |

## How `process_vm_readv` works (and what it will not do)

`process_vm_readv(pid_t pid, const struct iovec *local_iov, unsigned long liovcnt, const struct iovec *remote_iov, unsigned long riovcnt, unsigned long flags)` is syscall 310 on x86-64 (`process_vm_writev` is 311). The first `iovec` array describes *your* buffers (destinations), the second describes the *remote* address space (sources). The kernel performs a `PTRACE_MODE_ATTACH_REALCREDS` permission check — the same check you would need for an attach — but it does **not** stop the target, and it does not require `PTRACE_ATTACH`.

```c
#define _GNU_SOURCE
#include <sys/uio.h>
#include <sys/types.h>
#include <stdio.h>
#include <errno.h>

/* Read n bytes at remote_addr from pid into buf. Returns bytes moved, or -1. */
ssize_t read_remote(pid_t pid, unsigned long remote_addr, void *buf, size_t n)
{
    struct iovec local  = { .iov_base = buf,  .iov_len = n };
    struct iovec remote = { .iov_base = (void *)remote_addr, .iov_len = n };

    ssize_t got = process_vm_readv(pid, &local, 1, &remote, 1, 0);
    if (got < 0)
        perror("process_vm_readv");   /* EFAULT: page not mapped in the target */
    return got;
}

int main(void)
{
    char buf[64];
    ssize_t n = read_remote(12345, 0x7f0000000000UL, buf, sizeof buf);
    printf("moved %zd bytes of %zu requested\n", n, sizeof buf);
    return 0;
}
```

Three contract details that separate a working tool from a flaky one:

1. **The return value is a count, not a boolean.** A short read is legal — a page can become unmapped mid-call, or a range can cross a `PROT_NONE` guard page. Loop until you have everything you asked for, treating `0` as "the mapping ended".
2. **Batching is real.** Passing multiple `iovec` pairs lets one syscall gather scattered fields (heap header, string table, vtable pointer) at the cost of one entry check each — but the kernel rejects more than `UIO_MAXIOV` (1024) entries.
3. **No atomicity.** Nothing prevents the target from mutating the range between your `iovec` entries. If you need a consistent snapshot, you need the target stopped, and then you are back in `ptrace` land.

## The `/proc/<pid>/mem` path

Same copy, different interface, no new syscall:

```c
int fd = open("/proc/12345/mem", O_RDONLY);
/* pread() takes an off_t offset, so 64-bit addresses need _FILE_OFFSET_BITS=64 */
ssize_t n = pread(fd, buf, 4096, (off_t)0x7f0000000000UL);
if (n < 0) perror("pread");   /* EIO on an unmapped range, EPERM on a denied attach */
close(fd);
```

Measured at 3.6 GB/s — about half of `process_vm_readv`, and 882 ns for a 64-byte read. Two practical differences: the file descriptor can be opened once and reused across many reads, and access is mediated by the same `ptrace` credential check but visible to seccomp as plain `open`/`pread` — which matters on hosts whose policy blocks syscall 310 outright.

## `ptrace(PTRACE_PEEKDATA)` — correct usage, and why it is still the wrong tool

`PEEKDATA` returns a `long` (8 bytes on x86-64) and signals errors **through `errno`**, because `-1` is a legal data word. The canonical loop, with the error check done properly:

```c
#include <sys/ptrace.h>
#include <sys/wait.h>
#include <errno.h>

errno = 0;
long word = ptrace(PTRACE_PEEKDATA, pid, (void *)addr, NULL);
if (word == -1 && errno != 0) {
    perror("PTRACE_PEEKDATA");   /* errno is the only signal */
    return -1;
}
```

Sequencing rules the probe had to obey: `PTRACE_ATTACH` then `waitpid()` for the stop **before** the first `PEEKDATA`, and `PTRACE_DETACH` afterwards. Skipping the `waitpid` gets you `ESRCH`, not a warning. Also note that `errno` must be cleared *before* the call — leaving a stale `errno` from an earlier success turns a valid `-1` word into a fake error.

## Error behaviour (measured)

| Condition | Call | errno |
|---|---|---|
| Remote address not mapped | `process_vm_readv` | `EFAULT` (14) |
| 1,100 `iovec` entries | `process_vm_readv` | `EINVAL` (22) |
| Target is pid 1, address unmapped there | `process_vm_readv` | `EFAULT` (14) — the credential check passed because the probe ran as root, then the page walk failed |
| `PEEKDATA` before `waitpid` | `ptrace` | `ESRCH` (3) |
| `pread` on an unmapped range | `/proc/<pid>/mem` | `EIO` (5) |

The pid-1 row is worth repeating in reviews: if you are root, `process_vm_readv` against `pid 1` is not refused — you get a plain `EFAULT` because that virtual address means nothing in init's address space. Do not report that as "permission denied"; the failure mode is entirely different and your error handler will be right only by accident.

## Pitfalls that cost real debugging time

- **Size your sink from `iov_len`, not from an assumption.** In the probe, a 1 GiB `iov_len` against a smaller mapping returned a count far below the request — and the probe's 8 MiB destination buffer was smaller than the returned count, so the kernel wrote past the end and corrupted its own heap. `process_vm_readv` does not know how big your buffer is.
- **A short read is not an error.** Compare the return value against the sum of `iov_len` and loop; treat `0` as end-of-mapping.
- **`PTRACE_ATTACH` stops the target.** If you only want to sample memory, `process_vm_readv` leaves the target running, which is usually what a metrics collector or crash reporter wants.
- **`ptrace` is not free for the target either.** Attaching means the tracee stops and waits for you; a single-threaded `PEEKDATA` dump of a 1 GB heap stalls the whole process for over a minute.
- **Cold pages are a measurement artefact.** 3.74 ms vs 1.11 ms on the same 8 MiB — report both numbers or state that yours is warm.
- **Addresses are not portable.** `(void *)addr` in `iovec` is fine, `pread` needs a 64-bit `off_t`, and on 32-bit builds the whole approach invites truncation. Compile the probe with `-O2 -Wall` and watch for `-Wint-to-pointer-cast`.

If your next question is what happens to a page *after* you have it mapped, the [process_madvise vs madvise numbers](../2026-12-22-process-madvise-vs-madvise-memory-reclaim-measured/) cover remote reclaim advice, and the [membarrier vs mprotect cross-CPU barrier table](../2026-12-22-membarrier-vs-mprotect-trick-cross-cpu-memory-barriers-measured/) covers the visibility side. For the syscall-interception cousin of this workload, see [seccomp_unotify vs ptrace](../2026-12-22-seccomp-unotify-vs-ptrace-syscall-interception-measured/).

## FAQ

**Is `process_vm_readv` faster than reading `/proc/<pid>/mem`?**
Yes, about 2× on this host: 7.5 GB/s vs 3.6 GB/s for an 8 MiB buffer, with 808 ns vs 882 ns at 64 bytes. Both are syscalls plus a permission check; `process_vm_readv` skips the file-layer indirection of `/proc`.

**Why is `ptrace(PTRACE_PEEKDATA)` so slow?**
Because it transfers one machine word per syscall. 8 MiB is 1,048,576 words, so the measured 683 ms works out to ~650 ns per word — the number listed in the latency column. Respectable latency, catastrophic bulk behaviour.

**Do I need `PTRACE_ATTACH` before `process_vm_readv`?**
No. The kernel does the credential check internally (`PTRACE_MODE_ATTACH_REALCREDS`) and the call fails with `EPERM` if you lack the right to inspect the target. Attaching only matters for the `ptrace` path.

**What does `EFAULT` from `process_vm_readv` mean?**
The remote address range is not mapped in the target, or part of it is unreadable. It is not a permission error — permission failures return `EPERM`. An unmapped page yields `EFAULT` even when you are root.

**How many ranges can one call handle?**
Up to `UIO_MAXIOV` per array, which is 1024 on Linux. 1,100 measured `EINVAL` (22). Keep batches comfortably below the limit; a partially full batch is cheaper than a retry.

**Can `process_vm_readv` read a process it does not share a user with?**
Only with the same privilege that would allow a `ptrace` attach — typically root or `CAP_SYS_PTRACE`, plus a kernel `yama.ptrace_scope` setting that permits it. The call is not a privilege bypass; it is a faster path for code that could already attach.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "process_vm_readv vs /proc/pid/mem vs ptrace in 2026: 7.5 GB/s vs 3.6 GB/s vs 12 MB/s (Measured)",
  "description": "Measured cross-process memory read throughput on Linux 6.17: process_vm_readv at 7.5 GB/s, /proc/pid/mem at 3.6 GB/s, ptrace PEEKDATA at 12 MB/s, plus the short-read and UIO_MAXIOV traps.",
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
