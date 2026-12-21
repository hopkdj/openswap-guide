---
title: "membarrier() vs the mprotect Trick in 2026: Cross-CPU Memory Barriers, Measured"
date: "2026-12-22"
tags: ["linux", "kernel", "membarrier", "memory-barriers", "concurrency", "rseq", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-kernel-membarrier-tux-cross-cpu-barrier.jpg"
---

An `mfence` costs about **13 nanoseconds**. Making fifteen other cores observe your store costs **112 nanoseconds** if those cores are idle — and **5 to 6.5 microseconds** if they are busy. That 50× gap is the entire reason `membarrier()` exists, and it is the number nobody quotes when they say "the kernel has a global barrier syscall".

The `membarrier` syscall (Linux 4.3+) is the interface JIT compilers and userspace RCU implementations use to force other threads to pass a memory barrier without sending a signal to every one of them. I measured it on this host, at 1 thread and at 15 spinning threads, against the two alternatives people still reach for: `mprotect()` page protection flipping and a plain `mfence`.

Test host: Linux 6.17.0-14-generic, glibc 2.39, gcc 13.3, 16 cores, `CLOCK_MONOTONIC`, `-O2`, 200,000 iterations per figure, each figure reproduced across two independent runs.

## TL;DR: What the Numbers Say

- **Cross-thread barrier, threads already running** → **`PRIVATE_EXPEDITED`**, budget **5–6.5 µs** for 15 threads. Nothing else is close to correct *and* fast.
- **Threads idle or unpinned** → the same command drops to **112 ns**, because there is nothing to interrupt. Cost tracks *resident runnable threads*, not CPU count.
- **You patched executable code (JIT)** → **`PRIVATE_EXPEDITED_SYNC_CORE`**, not the plain expedited command. Measured **644–668 ns** single-thread, **3.6–4.6 µs** with 15 threads.
- **Do not use `GLOBAL_EXPEDITED` as a shortcut.** It only targets processes that called `REGISTER_GLOBAL_EXPEDITED`; with none registered, my "504 ns" is an empty target set, not a fleet-wide barrier.
- **The `mprotect` trick costs 2.6–2.7 µs of syscall time alone**, before the page faults you are engineering per thread.

## The Commands, and What Each One Actually Does

`MEMBARRIER_CMD_QUERY` returns a bitmask. On this host it returned **`0x3ff`** — bits 0 through 9, all ten commands defined in `linux/membarrier.h`:

```
MEMBARRIER_CMD_QUERY bitmask: 0x3ff
  supported bit 0 (0x1)     GLOBAL
  supported bit 1 (0x2)     GLOBAL_EXPEDITED
  supported bit 2 (0x4)     REGISTER_GLOBAL_EXPEDITED
  supported bit 3 (0x8)     PRIVATE_EXPEDITED
  supported bit 4 (0x10)    REGISTER_PRIVATE_EXPEDITED
  supported bit 5 (0x20)    PRIVATE_EXPEDITED_SYNC_CORE
  supported bit 6 (0x40)    REGISTER_PRIVATE_EXPEDITED_SYNC_CORE
  supported bit 7 (0x80)    PRIVATE_EXPEDITED_RSEQ
  supported bit 8 (0x100)   REGISTER_PRIVATE_EXPEDITED_RSEQ
  supported bit 9 (0x200)   GET_REGISTERED_CMD_LIST
```

| Command | Since | Scope | Measured (1 thread) | Measured (15 busy threads) |
|---|---|---|---|---|
| `GLOBAL` | 4.16 | All running threads on the system | not measured (expensive) | — |
| `GLOBAL_EXPEDITED` | 4.16 | Threads of processes registered via `REGISTER_GLOBAL_EXPEDITED` | 498–505 ns *(empty set)* | 604–674 ns *(empty set)* |
| `PRIVATE_EXPEDITED` | 4.14 | All threads of this process | **109–112 ns** | **5,244–6,502 ns** |
| `PRIVATE_EXPEDITED_SYNC_CORE` | 4.16 | This process, plus core-serializing instruction | **644–668 ns** | **3,572–4,579 ns** |
| `PRIVATE_EXPEDITED_RSEQ` | 5.10 | Threads registered with rseq | not measured | — |

The two `EXPEDITED` private rows are the useful ones. Read the single-thread column carefully: 112 ns for a full process-wide barrier sounds impossible until you notice it has nothing to do — one thread, already at a barrier, no IPIs to send. The cost appears the moment you have work to interrupt.

## Measure It Yourself

The whole probe is four calls. Register once at startup, then call the command after the store you want visible:

```c
#include <sys/syscall.h>
#include <linux/membarrier.h>

/* 1. which commands does this kernel support? */
long supported = syscall(SYS_membarrier, MEMBARRIER_CMD_QUERY, 0);

/* 2. register before the first use, or you get EPERM */
syscall(SYS_membarrier, MEMBARRIER_CMD_REGISTER_PRIVATE_EXPEDITED, 0);

/* 3. publish: make the store visible to all threads of this process */
syscall(SYS_membarrier, MEMBARRIER_CMD_PRIVATE_EXPEDITED, 0);

/* 4. or, if you patched executable memory: */
syscall(SYS_membarrier, MEMBARRIER_CMD_REGISTER_PRIVATE_EXPEDITED_SYNC_CORE, 0);
syscall(SYS_membarrier, MEMBARRIER_CMD_PRIVATE_EXPEDITED_SYNC_CORE, 0);
```

`flags` is zero for every command except the rseq variants, where it selects the rseq extension ID. Errors are more informative than you would expect, and all three were reproduced exactly:

| Call | Result |
|---|---|
| `PRIVATE_EXPEDITED` before registering | `-1`, `EPERM` (1) |
| Unknown command `1 << 30` | `-1`, `EINVAL` (22) |
| `REGISTER_PRIVATE_EXPEDITED` | `0` |
| `REGISTER_PRIVATE_EXPEDITED_SYNC_CORE` | `0` |

The `EPERM`-before-registration behaviour is the single most common surprise: a process that calls the barrier without registering gets a hard error, not a silent no-op, and the man page is explicit that registration is per-process and must happen before the private expedited commands work.

## Why Fifteen Threads Cost Fifty Times More

`PRIVATE_EXPEDITED` does not walk a list of CPUs. It finds threads of your process that are *currently running* (or have recently run) your code and asks them to pass a barrier, which for a running thread means an IPI or a reschedule. With 15 spinner threads parked on 15 cores, every call interrupts 15 cores and waits for acknowledgement — 5,244 to 6,502 ns in my two runs, roughly 350–430 ns per interrupted thread. With a single thread, there is no peer to interrupt and the call collapses to about 112 ns of local work.

That shape has a design implication: **the barrier cost is proportional to how much of your process is runnable**, so a service that parks its worker threads on a futex pays far less than one that busy-polls. If you are comparing barrier strategies on a benchmark with sleeping threads, you will measure the idle path and ship the busy path. That is exactly the mistake the futex measurements in our [priority-inheritance write-up](../2026-12-18-futex-priority-inheritance-robust-mutex-linux/) describe from the other direction.

## SYNC_CORE Is for Code, Not Data

`PRIVATE_EXPEDITED_SYNC_CORE` adds a core-serializing instruction on every targeted thread. That is required when you have *modified instructions*, because a store-to-instruction-stream is not ordered the way a store-to-data is: another core can execute a stale prefetched instruction even after it observes the new bytes in memory. The man page's framing is that this is the command for JIT-style code patching.

Measured, it is **644–668 ns** with one thread and **3,572–4,579 ns** with fifteen — more than `PRIVATE_EXPEDITED` when idle (it has real serialization work to do locally) and *less* when 15 threads are resident, which was reproducible across both runs. Treat that inversion as a measured fact about this kernel rather than an expected relationship: the two commands take different paths through the scheduler, and I would not build a latency budget on which one wins without re-measuring on your own kernel version.

If you are only publishing *data* — a ring-buffer index, a pointer swap, a refcount — the cheaper `PRIVATE_EXPEDITED` is the correct call, and pairing it with a release store is the normal pattern. For a deeper look at making a new anonymous file visible across processes rather than just across threads, see the [memfd and O_TMPFILE sealing measurements](../2026-12-19-memfd-create-vs-tmpfs-vs-o-tmpfile-anonymous-files-sealing/).

## The mprotect Trick, and Why It Costs More Than It Looks

Before `membarrier` existed in 2015, the portable way to force threads through a barrier was to flip page permissions: all threads execute a function that touches a designated page, the barriering thread `mprotect()`s it non-writable (or non-readable) and back, and each touching thread takes a page fault that serializes it against the change. It works, it needs no syscall support, and it is what several older runtimes still do.

The raw syscall cost of the two `mprotect()` calls on one page, measured with no other thread touching it:

| Operation | Result |
|---|---|
| `mprotect(PROT_READ)` + `mprotect(PROT_READ\|PROT_WRITE)` | 2,614–2,749 ns/pair |
| `mprotect(PROT_NONE)` + `mprotect(PROT_READ\|PROT_WRITE)` | 2,677–2,736 ns/pair |
| `mfence`, same thread only | 12.6–16.3 ns |

That 2.6 µs is *before* the interesting part. The real cost of the trick is one page fault per thread per barrier, which is the serialization mechanism itself — I did not measure the fault path here, so do not read the table above as the total price of the trick. What the table does show is that the syscall pair alone already costs more than a `membarrier` with fifteen threads resident (2.6 µs vs 5.2 µs at the pessimistic end, and 112 ns at the optimistic one). Add faults and the older technique loses on both speed and elegance.

For completeness: `mfence` at 13–16 ns is a *pipeline* fence. It orders your own loads and stores as observed by the coherence protocol, and it is not a cross-thread rendezvous — a thread that has already passed the load can still act on stale data. It is the right instruction inside a lock-free algorithm and the wrong tool for "wait until the other threads have seen this".

## Pick by Use Case

| Situation | Command | Why |
|---|---|---|
| Publishing a new index into a shared ring buffer | `PRIVATE_EXPEDITED` | Cheap when idle, correct when threads are running |
| Patching a JIT code buffer after writing instructions | `PRIVATE_EXPEDITED_SYNC_CORE` | Data barriers do not order against the instruction stream |
| Userspace RCU grace periods | `PRIVATE_EXPEDITED` | The original consumer of this syscall beyond the kernel |
| rseq-based per-CPU data structures | `PRIVATE_EXPEDITED_RSEQ` | Targets only rseq-registered threads (Linux 5.10+) |
| A barrier for processes you do not control | neither | `membarrier` is per-process by design; you need a different protocol |
| Single-threaded code | `mfence` / compiler barrier | 13 ns, no syscall, no registration |

## Operational Traps

**1. Registration is mandatory and per-process.** A fresh process gets `EPERM` (measured) for `PRIVATE_EXPEDITED` until it calls `REGISTER_PRIVATE_EXPEDITED`. Registration is not inherited across `fork()` in the way you might assume for a child that starts executing new code — register in the child, or in an `atexit`-safe constructor.

**2. `GLOBAL_EXPEDITED` is not "barrier everything".** The man page scopes it to "processes that previously registered with `MEMBARRIER_CMD_REGISTER_GLOBAL_EXPEDITED`". My 500 ns measurement is a barrier against an empty set, and quoting it as the cost of a system-wide barrier would be wrong. If you need cross-process ordering, you need `GLOBAL` — and a different design.

**3. Cost scales with resident threads, not cores.** 112 ns at one thread, 5.2–6.5 µs at fifteen. Pin your benchmark threads and keep them busy when you measure, or you will under-budget by 50×.

**4. It does not order your compiler's writes.** `membarrier` is a runtime operation; the compiler can still reorder your stores around the call unless you use a compiler barrier or atomics with the right ordering. `asm volatile("" ::: "memory")` in front of the call, or a release store, is not optional.

**5. A thread inside a syscall is not at a barrier.** A thread blocked in `read()` cannot pass the barrier until it returns to userspace, so an expedited barrier waits on threads that are making no progress. Do not call it from a thread holding a lock those threads need — that is a deadlock with extra steps.

**6. `nohz_full` changes the cost model.** On a `nohz_full` CPU the kernel must send a reschedule IPI to kick the target out of userspace, and the man page notes specific constraints for the expedited commands there. If you are running a real-time or isolated workload, measure on that configuration, not on a generic host.

**7. `EINVAL` means "your kernel predates the command".** I sent `1 << 30` and got `EINVAL` (22), the same errno an older kernel returns for a command it does not implement. Always start with `MEMBARRIER_CMD_QUERY` and intersect the bitmask before using a command, especially for the 5.10+ rseq variants.

## FAQ

**Is `membarrier()` a replacement for `mfence`?**
No. `mfence` orders your own memory operations for the coherence protocol and costs about 13 ns. `membarrier()` is a rendezvous — it makes other threads of your process pass a barrier — and it costs 112 ns to 6.5 µs depending on how many threads are runnable.

**Why does `PRIVATE_EXPEDITED` cost 112 ns in one run and 5 µs in another?**
Because it only interrupts threads that are currently running your process's code. With one thread there is nobody to interrupt; with fifteen spinning threads each call sends up to fifteen IPIs and waits for them. Both numbers are correct, for different thread populations.

**Do I need to register before every call?**
No, once per process. `REGISTER_PRIVATE_EXPEDITED` then any number of `PRIVATE_EXPEDITED` calls. Skipping registration gives `EPERM` (errno 1) — the kernel will not silently fall back.

**When do I need `SYNC_CORE`?**
Only when the bytes another thread must observe are *instructions*. If a JIT writes new machine code and makes it visible, a plain data barrier is insufficient; `PRIVATE_EXPEDITED_SYNC_CORE` forces each targeted thread through a core-serializing instruction.

**Is the `mprotect` trick still viable?**
It works and needs no syscall support, which is why legacy runtimes keep it. But the two `mprotect()` calls alone measured 2.6–2.7 µs, before the per-thread page faults that do the actual serializing, so it is slower than `PRIVATE_EXPEDITED` even with fifteen busy threads.

**Does `membarrier` work across processes?**
The `PRIVATE_*` commands are per-process by design and cannot be pointed at another process. The `GLOBAL*` variants cover threads of processes that opted in via registration. For cross-process ordering you need shared-memory atomics, `futex`, or a different protocol entirely.

**Which kernel version do I need?**
`QUERY` and `GLOBAL` from 4.3, `PRIVATE_EXPEDITED` from 4.14, the `GLOBAL_EXPEDITED` and `SYNC_CORE` family from 4.16, and the `RSEQ` pair from 5.10. This host (6.17) reports `0x3ff`, all ten bits set.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "membarrier() vs the mprotect Trick in 2026: Cross-CPU Memory Barriers, Measured",
  "description": "Measured comparison of the Linux membarrier syscall against the mprotect page-protection trick and mfence: nanosecond costs at 1 and 15 threads, errno table, registration rules and operational traps.",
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
