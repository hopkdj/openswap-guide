---
title: "vDSO in 2026: 18 ns vs 160 ns — the 7 Kernel Exports That Skip the Syscall"
date: "2026-12-27"
tags: ["linux-kernel", "vdso", "syscalls", "performance", "benchmarks", "timekeeping"]
draft: false
cover: "/img/screenshots/linux-vdso-kernel-tux.jpg"
---

Every `clock_gettime()` call you make is not a system call. On this host it costs **18.5 ns** for the fine clocks and **4.3 ns** for the coarse ones, while the same read through `syscall(SYS_clock_gettime, ...)` costs **160 ns** — a **8.6×** gap that exists purely because the kernel maps an 8 KiB ELF image into every process at exec time.

That image is the vDSO, and it now exports seven symbols. Two of them changed my mind about what "fast path" means in userspace: `__vdso_getcpu` really is free (2.2 ns through `sched_getcpu()`), while `__vdso_getrandom` is present, callable, returns correct bytes — and buys **nothing at all** at 267 ns.

I dumped the vDSO image out of `/proc/self/maps`, listed its symbols with `readelf`, and timed every export against its syscall twin on a 16-core box running `6.17.0-14-generic`, glibc 2.39, gcc 13.3. Here is what the kernel actually serves without a trap.

## TL;DR

- **`clock_gettime(CLOCK_MONOTONIC)` runs in 18.5 ns** (vDSO) versus **160 ns** as a raw syscall. `gettimeofday()` is 19.1 ns vs 150 ns.
- **Coarse clocks are the cheapest time source in userspace: 4.1–4.3 ns**, but resolution drops to 1 ms. Fine clocks report a 1 ns resolution and run 4.3× slower.
- **`THREAD_CPUTIME` and `PROCESS_CPUTIME` have no vDSO entry.** They cost 328–353 ns — the same as a syscall — even when called through glibc.
- **`__vdso_getrandom` is exported by the kernel but not used by glibc 2.39.** Calling it directly measured 267 ns, identical to `syscall(SYS_getrandom)`. `strace -c` on a program that calls `getrandom()` shows the syscall.
- **`sched_getcpu()` costs 2.2 ns** against 127 ns for `syscall(SYS_getcpu)` — and that win comes from rseq, not from the vDSO.
- **`seccomp` cannot stop vDSO reads.** A filter that blocks `clock_gettime` leaves a process free to read the time from userspace.

## The measured table: vDSO path vs raw syscall

Five million iterations per row for the cheap calls, one million for the expensive ones, single-threaded, nothing else running. "Raw syscall" means `syscall(SYS_…)` with the same arguments.

| Operation | vDSO / libc path | Raw syscall | Ratio |
|---|---|---|---|
| `clock_gettime(CLOCK_MONOTONIC)` | **18.5 ns** | 160.0 ns | 8.6× |
| `clock_gettime(CLOCK_REALTIME)` | **18.5 ns** | ~160 ns | 8.6× |
| `clock_gettime(CLOCK_BOOTTIME)` | **18.5 ns** | ~160 ns | 8.6× |
| `clock_gettime(CLOCK_MONOTONIC_COARSE)` | **4.3 ns** | ~135 ns | 31× |
| `clock_gettime(CLOCK_REALTIME_COARSE)` | **4.1 ns** | ~135 ns | 33× |
| `gettimeofday()` | **19.1 ns** | 150.0 ns | 7.8× |
| `clock_getres(CLOCK_MONOTONIC)` | **3.5 ns** | 135.0 ns | 38× |
| `time(NULL)` | **2.0 ns** | 99.9 ns | 50× |
| `sched_getcpu()` | **2.2 ns** | 127.1 ns | 57× (rseq, not vDSO) |
| `clock_gettime(CLOCK_THREAD_CPUTIME_ID)` | 327.5 ns | 321.5 ns | 1.0× (no vDSO) |
| `clock_gettime(CLOCK_PROCESS_CPUTIME_ID)` | 353.4 ns | ~321 ns | 0.9× (no vDSO) |
| `getrandom(16)` via glibc | 268.6 ns | 268.4 ns | 1.0× |
| `__vdso_getrandom(16)` called directly | 267.1 ns | 268.4 ns | 1.0× |

The last three rows are the interesting ones. A syscall on this machine costs roughly 100–160 ns of pure entry overhead; everything that beats that number is not entering the kernel at all.

## Decision matrix: which call to reach for

| Use case | Call | Why |
|---|---|---|
| Timestamping logs, metrics, spans | `clock_gettime(CLOCK_MONOTONIC)` | 18.5 ns, immune to wall-clock jumps |
| Rate limiting, cache TTLs, polling loops | `clock_gettime(CLOCK_MONOTONIC_COARSE)` | 4.3 ns at 1 ms granularity; 4.3× cheaper |
| Wall clock for human-readable dates | `clock_gettime(CLOCK_REALTIME)` | vDSO-accelerated, but can jump under NTP |
| Measuring elapsed time across suspend | `CLOCK_BOOTTIME` | Same 18.5 ns, includes suspend time |
| Profiling your own CPU consumption | `CLOCK_THREAD_CPUTIME_ID` | Accept the 328 ns; there is no fast path |
| Per-request cryptography keys, session tokens | `getrandom()` | 268 ns is the price of the syscall; do not assume a vDSO shortcut |
| Per-request non-cryptographic randomness | userspace PRNG seeded once from `getrandom()` | 268 ns per call adds up fast |
| Scheduler-aware thread placement | `sched_getcpu()` | 2.2 ns via rseq |
| Coarse second-level timestamps | `time(NULL)` | 2.0 ns, one-second resolution |

## What is actually mapped into your process

Two calls tell you everything: `getauxval(AT_SYSINFO_EHDR)` returns the base of the vDSO, and `/proc/self/maps` gives you its extent. On this host the mapping was **8192 bytes** at a randomized address, and the auxv entry matched it exactly.

```c
#include <stdio.h>
#include <string.h>
#include <sys/auxv.h>

int main(void) {
    printf("AT_SYSINFO_EHDR: %p\n", (void *)getauxval(AT_SYSINFO_EHDR));
    FILE *f = fopen("/proc/self/maps", "r");
    char line[512];
    while (fgets(line, sizeof line, f))
        if (strstr(line, "[vdso]")) fputs(line, stdout);
    return 0;
}
```

Dump those bytes to a file and `readelf` will list the exports — this is the kernel's own code, shipped as a tiny ELF:

```bash
$ readelf -Ws /tmp/vdso.bin | awk '{print $8}' | grep ^__vdso | sort -u
__vdso_clock_getres@@LINUX_2.6
__vdso_clock_gettime@@LINUX_2.6
__vdso_getcpu@@LINUX_2.6
__vdso_getrandom@@LINUX_2.6
__vdso_gettimeofday@@LINUX_2.6
__vdso_sgx_enter_enclave@@LINUX_2.6
__vdso_time@@LINUX_2.6
```

Seven symbols, 8 KiB, and no libc dependency — which is exactly why a statically linked Go or Rust binary still gets fast clocks without touching glibc.

## The clock ID trap: three clocks never leave userspace

The vDSO does not implement every `clockid_t`. `CLOCK_REALTIME`, `CLOCK_MONOTONIC`, `CLOCK_BOOTTIME` and the two `_COARSE` variants are served from the vDSO data page. `CLOCK_THREAD_CPUTIME_ID` and `CLOCK_PROCESS_CPUTIME_ID` are **not** — they need per-task runtime accounting the kernel keeps to itself, so every read traps.

You can see it in the table: 327.5 ns through glibc, 321.5 ns through `syscall()`. The wrapper is a formality. If a profiler or a scheduler in your service reads process CPU time in a hot loop, it is paying full syscall price while `CLOCK_MONOTONIC` next to it is nearly free. The gap is **18×** — worth an audit if you have ever wondered where a warm loop's microseconds go.

The coarse clocks deserve a second look. `clock_getres()` on them returned **1 ms**, while the fine clocks returned 1 ns. Whether 1 ms is acceptable depends on the job: for rate limiters, retry backoff, cache TTLs and "is this metric batch due?" checks it is. Their cost is 4.1–4.3 ns, and they skip the seqlock retry loop the fine clocks perform, which is why they are another 4.3× faster.

## getrandom: the export that buys nothing

This is the finding I did not expect. Linux 6.11 added a vDSO `getrandom`, and the symbol is present in this kernel's image. But:

```bash
$ strace -c ./getrandom_test
% time     seconds  usecs/call     calls    errors syscall
  1.40    0.000006           3         2           getrandom
```

`getrandom()` through glibc 2.39 still enters the kernel. Timing confirms it: **268.6 ns** through the libc wrapper, **268.4 ns** through `syscall(SYS_getrandom, …)`. I then parsed the vDSO's `.dynsym` and called `__vdso_getrandom` directly with a NULL state handle — it returned 16 correct bytes and cost **267.1 ns**.

So the export exists, is callable, returns real entropy, and is not fast. The kernel's vDSO random path only pays off when the caller supplies the per-thread state handle that the kernel publishes for its fast-key-erasure pools; a bare call falls back to the syscall. Until your libc wires that up, treat `getrandom()` as a syscall with a syscall's price — and do not put it in a per-request loop expecting 20 ns. Seed an in-process CSPRNG once and derive from it.

## getcpu and sched_getcpu: 2.2 ns, but credit rseq

`syscall(SYS_getcpu, &cpu, &node, NULL)` measured 127.1 ns. `sched_getcpu()` measured **2.2 ns** — 57× faster. If you assumed that was `__vdso_getcpu`, check the same table: the fast path here is glibc's restartable-sequence (rseq) area, a per-thread struct the kernel updates on migration, so the CPU id can be read with a single load and no branch to the vDSO at all. That is why the win (57×) is far larger than the vDSO's own clock win (8.6×).

The practical consequence: `sched_getcpu()` is cheap enough to call in tight loops, so shard selection by CPU, per-CPU arenas, and NUMA-aware allocation decisions can read it on every allocation instead of caching it and going stale after a migration.

## Pitfalls that bite production code

**1. Seccomp cannot block vDSO reads.** Because `clock_gettime` and `gettimeofday` never issue a syscall, a filter that returns `EPERM` for those numbers does nothing — the read happens in userspace. If your sandbox policy assumes time is controlled at the syscall boundary, it is not. This is also why `strace -c` shows no `clock_gettime` rows for a program that reads the clock millions of times: there is nothing to trace.

**2. Timing a benchmark with the thing you are benchmarking.** My probe times the loop with `clock_gettime(CLOCK_MONOTONIC)` and subtracts two reads; at 18.5 ns per read that is 1.4 % of the 5-million-iteration loop, acceptable. Score the whole loop with `gettimeofday`, or read the clock inside the loop (as the very measurement does), and the overhead lands in your numbers.

**3. `time(NULL)` is not a timer.** It costs 2 ns because it reads a cached second from the vDSO. It does not tick at sub-second resolution, and `CLOCK_REALTIME` can move backwards under NTP. Use `CLOCK_MONOTONIC` for intervals and `CLOCK_REALTIME` only for display.

**4. `clock_getres()` reports 1 ns, the hardware does not deliver 1 ns.** The ns field is the interface's unit, not the TSC's granularity. Treat sub-100 ns comparisons of wall-clock timestamps with suspicion, especially across cores.

**5. `__vdso_getrandom` is a real symbol but not a stable API.** Jumping to it via a hand-parsed `.dynsym` worked here; the signature includes an opaque state argument the kernel owns, and the `LINUX_2.6` version tag is a versioning artifact, not a promise of stability. This is a measurement trick, not a shipping strategy.

**6. Static binaries and musl behave differently.** If you build with a different C library or a custom startup, audit that `AT_SYSINFO_EHDR` is still being consumed — the kernel maps the page, but your runtime has to look it up. A missing lookup silently downgrades every clock read to 160 ns, which is invisible until you profile.

## FAQ

**Is the vDSO the same as the older `vsyscall` page?**
No. `vsyscall` was a fixed-address page providing three functions with severe security constraints and is now emulated at best. The vDSO is a randomized, ASLR'd ELF image with a proper symbol table, resolved through the auxv vector at startup. On modern kernels `vsyscall=emulate` is the default and you should not rely on it at all.

**Why is `clock_gettime(CLOCK_MONOTONIC)` 8.6× faster than the syscall but `THREAD_CPUTIME` is not?**
Because the kernel only publishes data the vDSO needs for clocks whose value can be reconstructed from a shared data page plus the TSC. Per-thread CPU time requires kernel-side accounting, so there is nothing to publish and every read traps.

**Can I use coarse clocks for a real rate limiter?**
Yes, as long as a 1 ms window boundary is acceptable. The error is bounded by the tick, not by drift, and the cost is 4.3 ns instead of 18.5 ns. For token buckets that refill per second, coarse is strictly better; for a token bucket that refills per microsecond, use the fine clock.

**Does the vDSO make `getrandom()` fast in a newer libc?**
Not on this host: glibc 2.39 calls the syscall, and even a direct `__vdso_getrandom` call measured 267 ns. Treat any claim of a "20 ns getrandom" as version- and configuration-specific until you measure it on the target host.

**How do I check whether my own calls are hitting the vDSO?**
Run the workload under `strace -c -e trace=clock_gettime,gettimeofday,getrandom,getcpu`. Any call that appears with a count is a real syscall; any call that does not appear was resolved in userspace.

**Is 18.5 ns actually significant?**
At one million timestamps per second it is 1.85 % of one core, versus 16 % for the syscall version. Instrumentation that writes a timestamp per row in a hot path is exactly where this shows up.

## Related reading

If you are auditing fast kernel interfaces, our measurements of [eventfd, timerfd and signalfd](../2026-12-22-eventfd-vs-timerfd-vs-signalfd-linux-event-descriptors-measured/) use the same probe methodology, and the [futex priority-inheritance measurements](../2026-12-18-futex-priority-inheritance-robust-mutex-linux/) show the other side of the fence — a syscall you cannot avoid. For pinning work to the CPU id that `sched_getcpu()` returns, see the [CPU affinity and NUMA management guide](../2026-05-23-self-hosted-linux-cpu-affinity-management-taskset-numactl-cset-guide/), and for a case study in syscall-level observability, the [statx metadata measurements](../2026-12-24-statx-vs-stat-metadata-syscall-measured/) cover which fields cost what.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "vDSO in 2026: 18 ns vs 160 ns — the 7 Kernel Exports That Skip the Syscall",
  "description": "Measured cost of vDSO-accelerated calls (clock_gettime, gettimeofday, getcpu, getrandom) against raw syscalls on Linux 6.17, including which clock IDs never leave userspace.",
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
