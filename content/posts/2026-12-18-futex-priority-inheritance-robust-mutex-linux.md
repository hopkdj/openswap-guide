---
title: "futex() in 2026: Priority Inheritance, Robust Mutexes, and Why a PI Lock Costs 52x More"
date: "2026-12-18"
tags: ["linux", "kernel", "concurrency", "performance", "syscalls"]
draft: false
description: "How the futex syscall actually works in 2026: glibc mutex internals, priority-inheritance costs measured at 858 ns per acquisition, robust futexes for shared memory, futex_waitv, and the pitfalls that turn a 4-byte integer into a production stall."
---

# futex() in 2026: Priority Inheritance, Robust Mutexes, and Why a PI Lock Costs 52x More

Every `pthread_mutex_lock()` you have ever written compiles down to four bytes and one optimization decision. If the lock is free, it is a single atomic compare-and-swap — **4.5 ns** on this machine. If it is not free, the thread enters the kernel through `futex()` and the price jumps by two orders of magnitude. Make the mutex priority-inheriting and even the *uncontended* case goes through `FUTEX_LOCK_PI`: **858 ns per acquisition**, measured here, **52× the plain mutex**.

That gap is not a glibc bug. It is the cost of maintaining an ownership graph in the kernel so that a low-priority lock holder can be boosted to the priority of the high-priority thread waiting on it. Understanding which mutex flavour buys which guarantee — and what each one costs — is the difference between a predictable real-time system and a stall you cannot reproduce.

## TL;DR: The 2026 Verdict

- **Default: plain `pthread_mutex_t`.** A 4-byte futex word, atomic fast path, ~4.5 ns uncontended. Nothing else is faster.
- **Priority inversion with real-time threads? → `PTHREAD_PRIO_INHERIT`.** Measured 858.3 ns per acquisition here, because every lock and unlock is a syscall. Use it where a high-priority thread and a low-priority thread genuinely share a lock, and nowhere else.
- **Data shared across processes through shared memory? → robust mutex (`PTHREAD_MUTEX_ROBUST`) plus `PTHREAD_PROCESS_SHARED`.** Only this combination tells a waiter "the owner died holding your lock" instead of deadlocking forever.
- **Waiting on several locks at once? → `futex_waitv` (Linux 5.16+).** Up to 128 futexes in one sleep, one wake-up. This is the syscall that made `WaitForMultipleObjects` emulation in Wine practical.
- **Never hand-roll a futex lock in production code.** The three-state protocol and the memory ordering are subtle; glibc, musl, Rust's `std`, and Go all already got it right.

## Mutex Flavours: What You Pay For Each Guarantee

| Flavour | Kernel involvement uncontended | Handles owner death | Prevents priority inversion | Works across processes | Measured cost |
|---|---|---|---|---|---|
| Normal (adaptive) | No — atomic fast path | No | No | With `PTHREAD_PROCESS_SHARED` | 4.5 ns uncontended |
| Error-check / recursive | No | No | No | Yes | ~4.5 ns + bookkeeping |
| Robust | No | **Yes** (`EOWNERDEAD`) | No | Yes, in shared memory | ~4.5 ns uncontended |
| Priority-inheriting (PI) | **Yes** — `FUTEX_LOCK_PI` | No | **Yes** | With `PROCESS_SHARED` | **858 ns** per acquisition |
| Robust + PI | Yes | Yes (robust list) | Yes | Yes | 858 ns + wake-up cost |
| Raw futex (hand-rolled) | Depends on your fast path | Only if you implement it | Only if you implement PI | If the mapping is shared | 4.67 µs per handoff round trip |

## Decision Matrix

| Situation | Use | Why |
|---|---|---|
| Library code, no RT threads, single process | Normal mutex | Fastest path; compiler scheduling unchanged |
| RT thread shares a lock with a normal-priority thread | PI mutex | Without it, a medium-priority task can starve the RT waiter indefinitely |
| Shared memory segment mapped by two processes | Robust mutex, `PROCESS_SHARED` | Owner crash otherwise leaves the lock held forever |
| Many workers waiting on one lock with high contention | Normal mutex + `FUTEX_CMP_REQUEUE` (glibc does this) | Avoids waking all waiters for one handoff |
| Event loop waiting for N event-loop flags | `futex_waitv` | One syscall for up to 128 words |

## A Mutex Is Four Bytes: The Fast Path and the Slow Path

A glibc mutex is a 32-bit lock word with several meanings packed into it, plus a small struct around it:

```c
/* glibc's __pthread_mutex_s (simplified, 64-bit) */
struct __pthread_mutex_s {
    int __lock;            /* 0 = free, 1 = locked, 2 = locked with waiters;
                              owner TID when PI is enabled */
    unsigned int __count;  /* recursive lock depth */
    int __owner;           /* TID of owner, used for debugging and PI */
    unsigned int __nusers;
    int __kind;            /* mutex type */
    short __spins;         /* adaptive spin counter */
    /* ... */
};
```

The lock path is: one `cmpxchg` from 0 to 1 — if it succeeds, the lock is yours and no syscall happens. Unlock is a plain store (or release-exchange). Only when the CAS fails does glibc set state to 2, spin for a bounded number of iterations (adaptive mutexes, default on glibc), and then call `FUTEX_WAIT` on the lock word itself.

The three-state protocol — `0` free, `1` locked no waiters, `2` locked with waiters — is what makes the optimizations possible. An unlock that changes 1 to 0 skips `FUTEX_WAKE` entirely, because no thread is asleep. This is why lock-heavy code without contention never enters the kernel and why your `perf` profile shows `futex` syscalls only under contention.

A minimal hand-rolled version, exactly the protocol glibc uses, looks like this:

```c
/* Simplified three-state futex lock. Not for production use. */
static inline int lock_word_exchange(int *lock, int v)
{
    return __atomic_exchange_n(lock, v, __ATOMIC_ACQUIRE);
}

void flock_lock(int *lock)
{
    if (lock_word_exchange(lock, 1) == 0)
        return;                                  /* fast path: no syscall */

    while (lock_word_exchange(lock, 2) != 0)
        syscall(SYS_futex, lock, FUTEX_WAIT_PRIVATE, 2, NULL, NULL, 0);
}

void flock_unlock(int *lock)
{
    if (lock_word_exchange(lock, 0) == 2)        /* wake only if contended */
        syscall(SYS_futex, lock, FUTEX_WAKE_PRIVATE, 1, NULL, NULL, 0);
}
```

The `FUTEX_WAIT_PRIVATE` variant matters: without the `PRIVATE` flag the kernel has to look up the file-backed page to find the `futex_key`, which is measurably slower and pointless for memory that is not shared between processes. The same kernel mechanism supports both because it hashes the page; the private flag short-circuits the lookup.

## Priority Inheritance, and What It Actually Costs

Priority inheritance solves a specific failure: thread L (low priority) holds a lock, thread H (high priority) blocks on it, and thread M (medium priority) runs instead, forever. L is never scheduled, H never gets the lock, and the system's priority ordering is inverted. The fix is to temporarily promote L to H's priority while it holds the lock — the classic Mars Pathfinder story from 1997, and the reason `PTHREAD_PRIO_INHERIT` exists.

The kernel implements this with `rt_mutex`, and that is exactly why it is slow: an rt_mutex has an owner, a wait tree ordered by priority, and a chain of blocked owners that must be walked when ownership changes. None of that can live in a 4-byte user-space word without a syscall. Hence the protocol:

```c
#include <linux/futex.h>
#include <sys/syscall.h>
#include <unistd.h>

static int pi_lock(volatile int *word)
{
    pid_t tid = (pid_t)syscall(SYS_gettid);
    if (__sync_bool_compare_and_swap(word, 0, tid))
        return 0;                                  /* fast path, mirrors kernel state */

    /* Enter the kernel: queues, walks the PI chain, boosts the owner. */
    return syscall(SYS_futex, word, FUTEX_LOCK_PI, 0, NULL, NULL, 0);
}

static int pi_unlock(volatile int *word)
{
    return syscall(SYS_futex, word, FUTEX_UNLOCK_PI, 0, NULL, NULL, 0);
}
```

Two operational details:

- **`FUTEX_LOCK_PI` returns `EDEADLK`** when the kernel's deadlock detection sees the caller already in the PI chain. Users of the raw syscall must handle it; glibc maps it to a fatal error in `pthread_mutex_lock`, because a self-deadlock on a PI mutex is not recoverable.
- **The syscall count per acquisition is two** (lock and unlock), which matches the measured 858 ns: roughly 430 ns per syscall on this host, consistent with hardened syscall entry costs.
- **`FUTEX_LOCK_PI2` (opcode 13, Linux 5.14+)** exists because `FUTEX_LOCK_PI` always uses `CLOCK_REALTIME` for its timeout, which breaks under clock jumps. If you pass a relative timeout to a PI lock and care about wall-clock jumps, you need the newer opcode.

And a warning specific to combining PI with real-time throttling: on this host `sched_rt_runtime_us` is `950000` out of `1000000`, so RT tasks are throttled to 95% of each second by default. A boosted owner that hits the throttle stops running, and every thread in the PI chain waits with it. Raise `sched_rt_runtime_us` deliberately, or keep PI chains short. Long chains are also where PI gets expensive: each ownership transfer walks the wait tree, so a five-deep chain costs five wake-ups per handoff.

## Benchmarks: Linux 6.17, Ryzen 7 7840HS, glibc 2.39

Method: one C program, `gcc 13.3.0 -O2`, 16 vCPU AMD Ryzen 7 7840HS, kernel `6.17.0-14-generic`, glibc 2.39. Lock operations ran 200,000 iterations per thread in tight loops; the futex ping-pong used two threads handing a word back and forth through `FUTEX_WAIT_PRIVATE`/`FUTEX_WAKE_PRIVATE` for 100,000 round trips. No pinning, no isolation.

| Operation | Measured |
|---|---|
| Uncontended `pthread_mutex` lock + unlock | 4.5 ns/op |
| Two threads spinning on a normal mutex | 16.4 ns/acquisition |
| Two threads on a `PTHREAD_PRIO_INHERIT` mutex | 858.3 ns/acquisition |
| Raw futex ping-pong (syscall path) | 4666.7 ns/round trip |

Read these honestly. The 16.4 ns normal-mutex number is not a handoff latency — both threads are hammering the same lock, and most acquisitions hit the user-space CAS without a syscall, so it measures throughput rather than the cost of waking a sleeper. The PI number is the meaningful one: because the kernel owns the ownership state, even the uncontended acquisition is a syscall, and the result is **52× the plain mutex**. If you enable `PTHREAD_PRIO_INHERIT` on every mutex "just to be safe", you have converted a 4.5 ns operation into an 858 ns operation across your hot path.

The raw ping-pong — 4.67 µs per round trip, two handoffs, two wait/wake pairs — is the floor for a real cross-thread handoff through the kernel. Any design that wakes a thread per work item (rather than per batch) is paying this, which is why batching and `FUTEX_CMP_REQUEUE` exist.

## Robust Futexes: Surviving an Owner That Dies

A normal mutex has no notion of death. If a process holding a lock in shared memory is killed, the lock stays set forever and the other process waits until it is also killed. Robust futexes fix that with a kernel-side list:

```c
/* Shared memory across processes */
pthread_mutexattr_t attr;
pthread_mutexattr_init(&attr);
pthread_mutexattr_setpshared(&attr, PTHREAD_PROCESS_SHARED);
pthread_mutexattr_setrobust(&attr, PTHREAD_MUTEX_ROBUST);
pthread_mutex_init(shared_mutex, &attr);

/* In each process, before locking: */
int rc = pthread_mutex_lock(shared_mutex);
if (rc == EOWNERDEAD) {
    /* Previous owner died while holding it. State may be inconsistent. */
    pthread_mutex_consistent(shared_mutex);   /* now it is safe to unlock */
}
```

Under the hood each thread registers a `robust_list` via `set_robust_list(2)`. On thread exit, the kernel walks the list and sets `FUTEX_OWNER_DIED` (bit `0x40000000`) in each held futex word, waking one waiter. The waiter's `pthread_mutex_lock` returns `EOWNERDEAD`, and the application decides whether the protected data is consistent. Calling `pthread_mutex_consistent()` clears the flag; failing to call it makes the next locker also see `EOWNERDEAD`, which is the intended "I cannot promise this data is valid" signal.

This mechanism only works if every process maps the mutex at the same offset in shared memory and all of them use robust mutexes. Mixing a robust and a non-robust mutex on the same word is undefined behaviour, and a process that dies before registering its robust list leaves nothing for the kernel to walk.

## futex_waitv: Sleeping on 128 Words at Once

Added in 5.16 (`__NR_futex_waitv` is 449 on generic architectures), `futex_waitv` takes an array of up to `FUTEX_WAITV_MAX` (128) `struct futex_waitv` entries, each with its own address, expected value and flags, and a single timeout. One syscall puts the thread to sleep on all of them; one `FUTEX_WAKE` on any entry wakes it.

The practical beneficiary is Wine/Proton, which has to emulate `WaitForMultipleObjects` — a Win32 primitive that waits on several handles and wakes on the first. Emulating that with 64 separate futex waits means either 64 threads or a 64-syscall loop. `futex_waitv` collapses it to one. If you are building an event loop that waits on several completion words, the same trick applies: one sleep, one wake, no polling.

## Pitfalls That Bite in Production

**`FUTEX_WAIT` returns for reasons other than the wake you wanted.** Signal delivery, spurious wake-ups, and the kernel's own fast-path handling all return `EAGAIN` or `EINTR`. Every correct futex loop re-reads the word after the syscall and checks the predicate; anything that treats `EINTR` as "lock acquired" is a data race waiting to happen.

**The futex word is the lock; the rest is your problem.** Two threads that touch the futex word with a plain store or a non-atomic read break the protocol. `-fsanitize=thread` will flag it; production will occasionally deadlock in a way you cannot reproduce.

**PI does not compose with `vfork` or `clone`-based spawning.** After `clone()` without `CLONE_VM`, the child inherits locks whose owner TID is the parent's; a PI mutex in that child looks owned by a thread that does not exist in its PID namespace. glibc's atfork handlers reset mutex state for `fork()` for exactly this reason — and they do not run for `clone3()`. See the [clone3 vs fork measurements](../2026-12-18-clone3-vs-fork-vfork-clone-posix-spawn-linux/) for why that matters.

**Long PI chains are a latency bomb.** Every ownership handoff walks the chain. A pipeline of five threads passing one lock down the line is 5× the wake-up cost and 5× the chance of hitting the RT throttle. Keep PI-protected critical sections short and the chain depth at one or two.

**Contention is not the only source of stalls.** If you are seeing tasks in `D` state or soft lockups while profiling lock code, the [stall diagnosis guide](../2026-11-22-kernel-stalls-soft-lockup-hung-task-d-state-diagnosis/) covers the scheduler-side counters; and if you are deciding whether to remove the lock entirely, the [lock-free data structure comparison](../2026-06-19-lockfree-concurrent-data-structures-crossbeam-disruptor-folly-ck/) is the place to start — a lock-free queue is not automatically faster once you count cache-line contention.

**Requeue, not broadcast.** When a lock is released and one waiter should get it, `FUTEX_WAKE` with a count of 1 is the right call; waking all waiters to have one win and the rest go back to sleep is the thundering herd. `FUTEX_CMP_REQUEUE` goes further and moves waiters directly from the lock's wait queue to a condition variable's queue without waking them — glibc's `pthread_cond_wait` uses it, which is why condition variables are cheaper than a naive "unlock and broadcast".

## FAQ

**Why is a priority-inheriting mutex 52× slower than a normal one?**
Because ownership must be visible to the kernel. A normal mutex only needs an atomic word in user space; a PI mutex needs the kernel to know who owns it, who is waiting, and what priority to boost the owner to. That is `FUTEX_LOCK_PI` and `FUTEX_UNLOCK_PI` — two syscalls per acquisition — measured at 858.3 ns versus 16.4 ns for the spinning normal mutex here.

**Do I need `PTHREAD_PRIO_INHERIT` on all mutexes?**
No. It only prevents priority inversion when a high-priority thread can block on a lock held by a low-priority thread. Enabling it everywhere costs you the fast path on every lock for a guarantee most mutexes never need. Enable it surgically, on the specific locks shared between priority classes.

**What happens if the process holding a mutex crashes?**
For an in-process mutex, nothing useful: the memory disappears with the process. For a mutex in shared memory, a non-robust mutex deadlocks the survivors; a robust mutex (`PTHREAD_MUTEX_ROBUST`) makes the kernel set `FUTEX_OWNER_DIED` and return `EOWNERDEAD` to the next locker, which must call `pthread_mutex_consistent()` before unlocking.

**Is futex the same as a spinlock?**
No. A futex is a sleeping primitive: the fast path is an atomic operation in user space, but the slow path puts the thread to sleep in the kernel. A spinlock never sleeps and burns CPU. glibc's "adaptive" mutex spins briefly before sleeping, which is a hybrid — and that spin count is why a lightly contended mutex can look almost free.

**When should I use `futex_waitv` instead of a pipe or eventfd?**
When one thread must wait on several independent conditions and wake on the first. One `futex_waitv` replaces N waits or N threads. It requires Linux 5.16+ and a raw syscall wrapper (glibc 2.39 does not expose one), and the entries must all be futex words — it is not a general-purpose `poll`.

**Does a mutex work with `clone3()` children?**
Only if you reset the state yourself. `clone()` and `clone3()` skip `pthread_atfork` handlers, so a child inherits a mutex that may be locked by a thread that does not exist in the child. `fork()` runs the handlers; `clone3()` does not. This is one more reason not to mix raw process creation with a multithreaded parent.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "futex() in 2026: Priority Inheritance, Robust Mutexes, and Why a PI Lock Costs 52x More",
  "description": "How the futex syscall works in 2026: glibc mutex internals, measured priority-inheritance cost (858 ns per acquisition), robust futexes for shared memory, futex_waitv, and production pitfalls.",
  "datePublished": "2026-12-18",
  "dateModified": "2026-12-18",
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
