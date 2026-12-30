---
title: "Linux Pipe Capacity in 2026: F_SETPIPE_SZ Measured (64 KiB Default, 1 MiB Ceiling, a 64 MiB Per-User Pool)"
date: "2026-12-30"
tags: ["linux-kernel", "syscalls", "pipes", "benchmarks", "fcntl"]
draft: false
cover: "/img/screenshots/linux-pipe-capacity-tux.jpg"
---

A pipe on this machine is created with **65,536 bytes** of buffer, and every pipeline you have ever written — `cat | grep | sort`, a log shipper, an image resizer — pushed its bytes through a window that is usually 64 KiB and never more than 1 MiB. Raising it takes one `fcntl(fd, F_SETPIPE_SZ, size)` call, which costs **302 ns**, and yet almost nobody does it. So I measured the whole boundary on a 16-core Ryzen 7 running `6.17.0-14-generic`: what the call returns, what it silently rounds, who is allowed to exceed the ceiling, and the per-user pool that turns your next `pipe()` into a 8 KiB straw.

The useful surprises are all in the edge behaviour. **The size you ask for is not the size you get** — 5000 becomes 8192, 1024 becomes 4096. **Root can allocate 2 MiB pipes while an unprivileged uid gets `EPERM` for the same request** on an identical sysctl value. And after **64 pipes of 1 MiB** the unprivileged user's `pipe()` starts returning an 8192-byte pipe while the *displayed* limit, `pipe-user-pages-hard`, is still 0 — the limit nobody set is the one that bites.

## TL;DR

- **Default capacity: 65,536 bytes.** `F_GETPIPE_SZ` reads that back in **150.8 ns**; `F_SETPIPE_SZ` costs **302.4 ns** to shrink (65536→8192) and **312.2 ns** to grow (8192→65536). A `pipe()`+`close()` pair is **3,332 ns**, so setting capacity once per pipe is noise.
- **Requests are rounded up, with a 4096-byte floor.** `F_SETPIPE_SZ(1024)` → **4096** (`rc=4096`), `F_SETPIPE_SZ(5000)` → **8192**, `F_SETPIPE_SZ(131072)` → 131072. The return value *is* the granted size — always use it instead of the number you passed.
- **`pipe-max-size` on this host is 1,048,576, and it is only enforced against non-root.** A uid 65534 child got `rc=1048576` and then `-1/EPERM` for 2 MiB; the root probe allocated **2,097,152** with `rc=2097152` because it holds `CAP_SYS_RESOURCE`.
- **Capacity is the exact byte count you can queue.** With `O_NONBLOCK`, a 4096-byte pipe accepted 4096 bytes in **one** `write()` of a 64 KiB buffer and then returned `EAGAIN`; the 1 MiB pipe took 1,048,576 bytes in 16 such writes.
- **Pipe writes are partial, not atomic, above `PIPE_BUF`.** The single 65,536-byte write into a 4096-byte pipe returned **4096**, not `EAGAIN` and not 65,536. Code that treats any successful `write()` as "all my bytes are in" is wrong at every capacity.
- **The per-user page pool is 16,384 pages (64 MiB) by default.** Measured: 64 × 1 MiB pipes succeeded, the 65th `F_SETPIPE_SZ(1048576)` returned `EPERM`, and a fresh `pipe()` afterwards reported **8192** instead of 65,536. `pipe-user-pages-hard` is **0** — that is "no hard limit", not "unlimited pipes".
- **1-byte writes cost 234 ns each** into a 1 MiB pipe (200k writes in 46.9 ms). Growing the buffer does not make small syscalls cheaper; it only removes `EAGAIN`.

## What the two fcntls cost, and where they sit

Same machine, same 32-byte-request rig style as the other probes in this series: `CLOCK_MONOTONIC` around a tight loop, one thread, 200,000 iterations for reads and 20,000 for the resizing calls that allocate memory.

| Call | ns per call | Notes |
|---|---|---|
| `F_GETPIPE_SZ` | **150.8** | cheaper than `ioctl(FIONREAD)` at 181.9 ns |
| `F_SETPIPE_SZ` 65536→8192 | **302.4** | shrink, frees the ring buffer |
| `F_SETPIPE_SZ` 8192→65536 | **312.2** | grow, reallocates and copies nothing (empty) |
| `pipe()` + `close()` | **3,332** | the fixed cost you pay before any capacity tuning |

Compare that with the measurement of the *other* way to ask a pipe how much is queued: [FIONREAD vs MSG_PEEK on the same host](../2026-12-30-fionread-vs-msg-peek-socket-readable-bytes-measured/) put `ioctl(FIONREAD)` at 181.9 ns and reported 8192 bytes queued in a pipe with 8192 written. That is the read side of this article's buffer. `F_GETPIPE_SZ` asks a cheaper question — "how big is the pipe", not "how full is it" — and it is the one that never lies about the fd type.

The interesting ratio is `pipe()`+`close()` at 3.3 µs against `F_SETPIPE_SZ` at 0.3 µs. If your code creates a pipe per request, resizing is 9% of the creation cost; if it creates one pipe at startup, the resize is invisible. There is no scenario in which the 300 ns matters, which is why the only real arguments against it are the quota ones below.

## The size you ask for is not the size you get

The kernel treats the argument as a request and returns the grant. On this host, with the pipe at its default 65536:

| Requested | `rc` from `F_SETPIPE_SZ` | Capacity afterwards |
|---|---|---|
| 1,024 | 4,096 | 4,096 |
| 4,096 | 4,096 | 4,096 |
| 5,000 | 8,192 | 8,192 |
| 8,192 | 8,192 | 8,192 |
| 65,536 | 65,536 | 65,536 |
| 131,072 | 131,072 | 131,072 |
| 1,048,576 | 1,048,576 | 1,048,576 |
| 2,097,152 (as root) | 2,097,152 | 2,097,152 |

Two behaviours in one table. The minimum is **one page**: asking for 1024 silently upgrades to 4096 and does not fail, so the `ENOMEM`/`EINVAL` branch you wrote for "too small" never runs. Above that, sizes round up to the next page multiple — 5000 → 8192 — because the buffer is allocated as a ring of pages.

This matters most in tests and in capacity arithmetic. A test that asserts `F_GETPIPE_SZ(fd) == requested` will pass for powers of two and fail for everything else — and the fix is to compare against the *return value*, or to only ever request multiples of `sysconf(_SC_PAGESIZE)`. A monitoring job that computes "queue capacity in bytes" from the number it configured will be 64% off for a 5000-byte request.

## pipe-max-size, and why root ignores it

`/proc/sys/fs/pipe-max-size` reads **1048576** here. That sysctl is enforced in `pipe_set_size()` only when the caller is *not* capable of `CAP_SYS_RESOURCE`:

```
root      F_SETPIPE_SZ(2097152) -> rc= 2097152  errno=0 ok
uid 65534 F_SETPIPE_SZ(1048576) -> rc= 1048576  errno=0 ok
uid 65534 F_SETPIPE_SZ(2097152) -> rc=-1        errno=1 (Operation not permitted)   now=1048576
```

Read the last line carefully: the failed call did not disturb the existing 1,048,576-byte capacity. `EPERM` here means *the request was refused*, not *the pipe was demoted*. And the third column — `now=1048576` — proves it on the same fd.

The practical consequence is a classic asymmetry in container and daemon debugging. A service that runs as root, allocates 2 MiB pipes, and then drops privileges works fine until someone reworks it into a non-root unit — at which point the same code silently gets 1 MiB because the `EPERM` branch is swallowed. If you are sizing pipes, clamp your request to `pipe-max-size` explicitly and treat `EPERM` as "clamped", or better, use the value `F_SETPIPE_SZ` returns and nowhere assume your constant.

The sysctl exists so one user cannot pin arbitrary kernel memory with pipes. Which brings us to the limit that actually bites at scale.

## The 64 MiB per-user pool nobody sets

Three sysctls on this host:

| sysctl | value | meaning |
|---|---|---|
| `fs.pipe-max-size` | 1,048,576 | ceiling for a single pipe, non-root |
| `fs.pipe-user-pages-soft` | **16,384** | soft pool, × 4096 = **64 MiB per uid** |
| `fs.pipe-user-pages-hard` | **0** | 0 means "no hard limit", not "unlimited" |

The probe forked a child, dropped it to uid 65534, and allocated 1 MiB pipes until the kernel said no:

```
[uid 65534] pipe #64 refused 1 MiB: errno=1 (Operation not permitted)
[uid 65534] new pipe after pool exhaustion: capacity=8192
[uid 65534] F_SETPIPE_SZ(1048576) after exhaustion -> rc=-1 errno=1 (Operation not permitted)
```

Sixty-four 1 MiB pipes is exactly 16,384 pages — the soft limit to the page. After that, three things happen, and only the first is documented in a way people read: further `F_SETPIPE_SZ` calls return `EPERM`, and **new pipes from `pipe()` come up at 8192 bytes** rather than the 65,536 default or the 4096 minimum. That in-between size is the surprise: your freshly created pipe is neither normal nor at the floor, so any code that assumes "default is 64 KiB" is now 8× off without an error anywhere.

Two real-world shapes of this failure:

- A log shipper that raises every pipe to 1 MiB and runs one process per tenant. At 64 concurrent pipes with buffers, the 65th tenant's pipes are 8 KiB and its throughput collapses for reasons no metric explains. The uid is fine on keyring quota, file descriptors, and memory — the pipe page pool is the only exhausted resource, and it has no counter in `/proc/self/status`.
- A test harness that leaks pipes (opens but never closes). Each leaked 1 MiB pipe is 256 pages of the pool; 64 of them and the whole rest of the test suite runs on 8 KiB pipes. `lsof` will not tell you about it; `F_GETPIPE_SZ` on the *new* pipes is the only symptom.

`pipe-user-pages-hard = 0` is the part people misread. Zero disables the hard cap, which means the *soft* cap is what governs behaviour — and the soft cap's fallback is a silent degradation, not an error.

## Filling a pipe: capacity is the byte count, and writes are partial

Set `O_NONBLOCK` on the writer and write a 65,536-byte buffer in a loop:

| Capacity | Bytes accepted before `EAGAIN` | Number of 64 KiB `write()` calls |
|---|---|---|
| 4,096 | **4,096** | 1 |
| 8,192 | **8,192** | 1 |
| 65,536 | **65,536** | 1 |
| 1,048,576 | **1,048,576** | 16 |

The 4,096 row is the important one. One `write()` of 65,536 bytes into a 4 KiB pipe returned **4096** and no error; the next call returned `EAGAIN` (errno 11). So a `write()` to a pipe can legitimately return fewer bytes than you handed it, at any capacity, whenever the free space is smaller than your buffer. The failure mode in real code is the log forwarder that does `if (write(fd, buf, len) == len) { /* done */ }` and treats the partial return as an error — or worse, as success, and drops the tail.

`PIPE_BUF` (4096 here) is the guarantee of **atomicity**, not of **completeness**: writes of `PIPE_BUF` bytes or fewer are indivisible, writes above it can interleave, and any write can be partial. Capacity changes how many syscalls it takes, never the contract.

Cost per byte for the pathological case: 200,000 single-byte writes into a 1 MiB pipe took **46.86 ms** = **234 ns per syscall**. Eighteen times cheaper per byte than a 4 KiB write? No — 4,096 bytes in one syscall is one 234 ns-and-some tax for 4096 bytes. Batching is the entire game; capacity only decides how long you can batch before blocking.

## Setting it from code, and from the shell

```c
#include <fcntl.h>
#include <unistd.h>
#include <stdio.h>

int make_pipe(int target_bytes) {
    int p[2];
    if (pipe(p) != 0) return -1;

    int granted = fcntl(p[1], F_SETPIPE_SZ, target_bytes); /* returns the grant */
    if (granted < 0) {
        /* target above fs.pipe-max-size returns EPERM; the pipe keeps its old size */
        granted = fcntl(p[0], F_GETPIPE_SZ);
        fprintf(stderr, "pipe clamped to %d bytes\n", granted);
    }
    /* ALSO set up the read side; capacity is per pipe, not per fd */
    (void)granted;
    return 0;
}
```

The capacity belongs to the **pipe**, not to the fd — writing it through `p[1]` and reading `F_GETPIPE_SZ` from `p[0]` returned the same number in every row of the sweep above. Both fds stay open, and the buffer is freed when the last one closes.

From a shell, on a running kernel, `pipe-max-size` is where most tuning stops:

```bash
# how big can a single pipe get, and what is the per-user pool
cat /proc/sys/fs/pipe-max-size        # 1048576 here
cat /proc/sys/fs/pipe-user-pages-soft # 16384 pages = 64 MiB per uid
cat /proc/sys/fs/pipe-user-pages-hard # 0 = no hard cap

# raise the single-pipe ceiling (only affects non-root callers; needs root to write)
sysctl -w fs.pipe-max-size=4194304
```

Raising `pipe-max-size` helps only if the *soft pool* also has room: a 4 MiB pipe is 1024 pages, so 16 such pipes exhaust the 16,384-page pool for that uid. If you are systematically pushing large payloads between processes and finding pipes tight, the alternative is an fd-backed buffer — see the [memfd vs tmpfs vs O_TMPFILE comparison](../2026-12-19-memfd-create-vs-tmpfs-vs-o-tmpfile-anonymous-files-sealing/), which moves the bytes into shmem with no per-syscall window at all, and the [eventfd/timerfd/signalfd measurements](../2026-12-22-eventfd-vs-timerfd-vs-signalfd-linux-event-descriptors-measured/) for the fd you use to *signal* around it.

## Decision matrix

| You need | Call | Measured |
|---|---|---|
| A pipe with a bigger window | `F_SETPIPE_SZ(fd, n)` then use the return | 302 ns; 5000 → 8192, 1024 → 4096 |
| To know the real capacity | `F_GETPIPE_SZ` | 150.8 ns, 256× cheaper than `pipe()` |
| To know how much is queued | `ioctl(FIONREAD)` | 181.9 ns; see the FIONREAD article |
| 1 MiB per pipe as non-root | request ≤ `fs.pipe-max-size` | `EPERM` above it, pipe unchanged |
| 2 MiB+ per pipe | root / `CAP_SYS_RESOURCE` | 2,097,152 granted, unprivileged refused |
| More than 64 MiB of pipe buffers per uid | several uids, or memfd/tmpfs | 64 × 1 MiB then `EPERM`, new pipes 8192 |
| Guaranteed-atomic message | writes ≤ `PIPE_BUF` (4096) | above it, partial returns are normal |
| Long-lived pipe per tenant | one per process, closed on exit | leaked 1 MiB pipe = 256 of 16,384 pages |

## Four traps that survive code review

1. **Believing the number you passed.** The only correct capacity is the return value of `F_SETPIPE_SZ` (or a follow-up `F_GETPIPE_SZ`). 5000 is 8192; 1024 is 4096; a 2 MiB request as a non-root user is 1 MiB with an `EPERM` you must handle.
2. **Treating a short `write()` as success or as fatal.** A 4096-byte write into a 4096-byte-capacity pipe returned 4096; the same buffer into a full pipe returns `EAGAIN`. Loop on the remainder, and never assume `PIPE_BUF` implies "the entire buffer went in".
3. **Assuming the default is always 64 KiB.** After the per-user pool is exhausted, `pipe()` returns an **8192-byte** pipe with no error on any call. If capacity matters, read it once at creation and log it; you cannot recover from a surprise you never recorded.
4. **Tuning `pipe-max-size` while ignoring `pipe-user-pages-soft`.** The single-pipe ceiling and the per-user pool are separate limits; the pool is the one that degrades silently, and `pipe-user-pages-hard=0` means "no hard cap", not "no cap".

## FAQ

**What is the default Linux pipe buffer size?**
65,536 bytes (16 pages of 4096) on this 6.17 kernel, and on most x86-64 distributions. Read it back with `fcntl(fd, F_GETPIPE_SZ)` rather than trusting it — after the per-user pipe page pool is exhausted, a new `pipe()` on this host came up at **8192** bytes.

**How much does resizing a pipe cost?**
`F_SETPIPE_SZ` measured **302.4 ns** to shrink 65536→8192 and **312.2 ns** to grow 8192→65536; `F_GETPIPE_SZ` is **150.8 ns**. For comparison, `pipe()`+`close()` is 3,332 ns. Resizing is never the bottleneck.

**Why did F_SETPIPE_SZ return a different number than I passed?**
It rounds the request up to a whole number of pages and enforces a one-page minimum: 1024 → 4096, 5000 → 8192, 131072 → 131072. The return value is the granted capacity, and a follow-up `F_GETPIPE_SZ` returns the same figure.

**Can I make a 2 MiB pipe?**
As root, yes: `F_SETPIPE_SZ(2097152)` returned 2,097,152 while `fs.pipe-max-size` is 1048576, because `CAP_SYS_RESOURCE` bypasses the sysctl check. An unprivileged uid 65534 got `-1/EPERM` for the same call, and its pipe stayed at 1,048,576. To give a non-root service larger pipes, raise `fs.pipe-max-size` as root — and keep an eye on `fs.pipe-user-pages-soft`.

**Why did my pipes suddenly get smaller?**
The per-user pool. `fs.pipe-user-pages-soft` is 16,384 pages (64 MiB) here; the probe's uid 65534 held 64 pipes of 1 MiB, the 65th allocation returned `EPERM`, and new pipes were created at 8192 bytes instead of 65,536. `fs.pipe-user-pages-hard` was 0, which means no hard cap — the soft cap is what binds, and it degrades silently.

**Does a bigger pipe make writes faster?**
No — it reduces the number of syscalls before you block. Single-byte writes cost **234 ns each** regardless of capacity (200,000 of them into a 1 MiB pipe took 46.86 ms); what capacity buys is 16 writes of 64 KiB instead of 1,048,576 writes of 1 byte.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Linux Pipe Capacity in 2026: F_SETPIPE_SZ Measured (64 KiB Default, 1 MiB Ceiling, a 64 MiB Per-User Pool)",
  "description": "Measured on Linux 6.17: F_SETPIPE_SZ costs 302 ns, rounds 5000 to 8192, root can allocate 2 MiB pipes while unprivileged gets EPERM, and a 16,384-page per-user pool degrades new pipes to 8192 bytes.",
  "datePublished": "2026-12-30",
  "dateModified": "2026-12-30",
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
