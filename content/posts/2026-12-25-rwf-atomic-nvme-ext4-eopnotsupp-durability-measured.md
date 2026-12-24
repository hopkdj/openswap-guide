---
title: "RWF_ATOMIC in 2026: Your NVMe Advertises 512-Byte Atomic Writes, ext4 Says EOPNOTSUPP (Measured)"
date: "2026-12-25"
tags: ["linux", "kernel", "storage", "filesystems", "performance"]
draft: false
cover: "/img/screenshots/linux-rwf-atomic-tux.jpg"
---

A 512-byte record that survives power loss needs either a journal replay or a guaranteed-atomic device write. `RWF_ATOMIC` (Linux 6.11) was supposed to give you the second option from userspace: one `pwritev2()` call, no `fdatasync()`, no torn sector. On this host the NVMe device advertises exactly that capability — `atomic_write_unit_min_bytes=512`, `atomic_write_unit_max_bytes=512` — and ext4 rejects every single `RWF_ATOMIC` write with **EOPNOTSUPP (95)**.

I probed the whole ladder on kernel 6.17.0-14-generic: the flag itself, `statx()` capability reporting, and what the six fallbacks actually cost per record.

## TL;DR

**Do not build a 2026 feature flag on `RWF_ATOMIC` — probe `statx()` at startup and keep the `fdatasync` path.** On ext4 (this host, 6.17) every atomic write returned `EOPNOTSUPP`, on tmpfs too, and XFS — the one filesystem that wires it up upstream — is not even present in this kernel. The measured cost of the fallbacks is what matters: an `fdatasync()` per 512-byte record costs **2,012 µs** (497 records/s) while batching one `fdatasync()` every 128 records costs **16.4 µs** (60,851 records/s) — a 123x difference for the same on-disk format. If you must have single-record durability, pay the 2 ms; if you can batch, the flush stops being the bottleneck.

## Capability matrix (verified on this host)

| Layer | What it reports | Verdict |
|---|---|---|
| `nvme0n1` queue | `atomic_write_unit_min_bytes=512`, `unit_max_bytes=512`, `max_bytes=512`, `boundary_bytes=0` | **device says yes** |
| `dm-0` (root LV) | same four values, 512/512/512/0 | **passes through** |
| `sda` (comparison) | all four attributes `0` | no atomic writes at all |
| ext4 `statx()` mask | `stx_mask=0x000117ff` — `STATX_WRITE_ATOMIC` bit **set** | fields valid, values zero |
| ext4 `stx_atomic_write_unit_min` | **0** | not supported |
| tmpfs `statx()` mask | `stx_mask=0x000017ff` — bit **clear** | not supported |
| `pwritev2(..., RWF_ATOMIC)` on ext4, O_DIRECT | **errno 95 EOPNOTSUPP** at 512, 1024, 4096 and 384 bytes | rejected |
| `pwritev2(..., RWF_ATOMIC)` on ext4, buffered | errno 95 EOPNOTSUPP | rejected |
| `pwritev2(..., RWF_ATOMIC)` on tmpfs | errno 95 EOPNOTSUPP | rejected |
| `pwritev2(..., RWF_ATOMIC)` on O_DIRECT + O_DSYNC fd | errno 95 EOPNOTSUPP | rejected |

## How do you want to survive 2026?

| Use case | Pick | Why |
|---|---|---|
| Single 512-byte record must be durable before you answer a client | `pwrite` + `fdatasync` (or `RWF_DSYNC`) | Both measured at ~2,005 µs; pick the simpler call |
| Batch of records, latency budget in the tens of µs | `pwrite` × 128 then one `fdatasync` | 16.4 µs per record, 60,851 records/s |
| Maximum throughput, crash consistency at the end only | `pwrite` × N then one `fdatasync` | 4.9 µs per record, 205,405 records/s |
| You need sector-level atomicity per record *and* speed | `RWF_ATOMIC` on XFS + atomic-capable NVMe | Only combination that can serve it; not available here |
| You control neither the FS nor the device | double-write + rename | 4,003.9 µs per record, but survives everything |

## What "atomic write" actually guarantees

The block layer definition is narrow on purpose. A write is atomic if the device guarantees that after a power cut, either all bytes of the request are visible or none are — **no mixture**. That is not the same as concurrency safety (two writers still race), and not the same as a filesystem journal (which gives you ordering and metadata consistency, not per-record indivisibility).

To make it usable from a `pwritev2()` call, four things have to line up:

1. **The device must advertise a write unit.** `atomic_write_unit_min_bytes` / `atomic_write_unit_max_bytes` in `/sys/block/<dev>/queue/` are the negotiated window. This NVMe reports 512/512, `atomic_write_boundary_bytes=0` (no boundary the write may not straddle).
2. **The filesystem must implement it.** Upstream, that means XFS: it has to allocate the extent so the write cannot be split across allocation units, which is why atomic writes arrive together with the "atomic write unit" mount feature rather than as a flag on the generic path.
3. **The file must be opened `O_DIRECT`.** Buffered writes are page-cache operations; there is nothing to be atomic about until the pages are flushed, which is why the buffered attempt returned the same `EOPNOTSUPP`.
4. **The `iov` must respect the unit.** Multi-segment writes (`segments_max`) exist so a caller can build one logical record out of pieces; that value is reported by `statx()` too.

The VFS plumbing is real — `RWF_ATOMIC` is bit `0x40` in the `pwritev2()` flags, and `statx()` gained `STATX_WRITE_ATOMIC` plus three `stx_atomic_write_*` fields in the same cycle. Applications just cannot assume a filesystem below them answered "yes".

Which is exactly what happened here. ext4 returns the mask bit and zeros:

```
statx(file) stx_mask=0x000117ff WRITE_ATOMIC=yes unit_min=0 unit_max=0 segs_max=0
```

**The mask bit means "I filled in these fields", not "atomic writes work".** A feature probe that tests `stx_mask & STATX_WRITE_ATOMIC` will enable the fast path on ext4 and then fail every write at runtime with an errno nobody logs. Check `stx_atomic_write_unit_min > 0` instead, and still wrap the first write in a `try` — a filesystem can report support and still refuse a specific offset or length.

## The probe

The write path under test is three lines, because `pwritev2` takes the flag directly:

```c
struct iovec iov = { buf, 512 };
errno = 0;
ssize_t r = syscall(SYS_pwritev2, fd, &iov, 1, offset, 0, RWF_ATOMIC /* 0x40 */);
if (r < 0)
        fprintf(stderr, "atomic write: %s\n", strerror(errno));   /* EOPNOTSUPP here */
```

And the capability query has to read the fields out of a raw `struct statx`, because the distro headers on this host (glibc 2.39, Ubuntu 24.04) do not carry them yet. The atomic-write members sit at fixed offsets in the 256-byte structure:

```c
unsigned char buf[256];                                  /* struct statx */
syscall(SYS_statx, fd, "", AT_EMPTY_PATH, 0x7ff | STATX_WRITE_ATOMIC, buf);
uint32_t mask, unit_min, unit_max, segs_max;
memcpy(&mask,     buf +   0, 4);
memcpy(&unit_min, buf + 168, 4);      /* stx_atomic_write_unit_min      */
memcpy(&unit_max, buf + 172, 4);      /* stx_atomic_write_unit_max      */
memcpy(&segs_max, buf + 176, 4);      /* stx_atomic_write_segments_max  */
```

Both writes and the statx query are in `mm/secretmem.c`'s neighbour territory — this is all VFS-level, no eBPF, no kernel module, and the probe compiles with plain `gcc -O2` against system headers.

## What each fallback costs per 512-byte record

2,000 records, 4 KiB apart, ext4 on the same LV. All numbers are wall-clock from `CLOCK_MONOTONIC`, single thread, 16 cores:

```
method                                          us/record    records/s
buffered pwrite + fdatasync per record             2012.5          497
O_DIRECT pwrite + fdatasync per record             2005.4          499
pwritev2(RWF_DSYNC) per record                     2005.0          499
pwrite on an O_DSYNC descriptor                    2007.2          498
write temp + fsync + rename + fsync(dir)           4003.9          250
buffered pwrite only (no durability)                  2.3       432447
```

Four different synchronous APIs land inside a 0.4% band around **2,005 µs**. That is not a property of the APIs — it is the device's flush latency, and no amount of descriptor flags gets under it. `O_DIRECT` buys you nothing here: 499 vs 497 records/s. This is the single most useful thing to know when someone tells you "just open it `O_DIRECT` for durability" — the flush dominates, and `O_DIRECT` only removes the page cache.

Temp-file-plus-rename costs exactly twice as much (4,003.9 µs) because it performs two flushes: one for the file data, one for the directory entry. It is the only option here that survives a power cut *and* a torn sector *and* a filesystem that lies about atomicity, which is why object stores and log-structured systems still use it — with the caveat that rename is atomic for the name, not for the bytes.

Now the part that actually changes your architecture: amortising the flush.

```
buffered 512-byte pwrite, one fdatasync every K records (ext4, 2000 records)
K             us/record    records/s
1                2012.5          497
8                 251.2         3981
32                 62.6        15979
128                16.4        60851
512                 6.6       150631
2000                4.9       205405

O_DIRECT 512-byte pwrite, one fdatasync every K records
1                2005.4          499
8                 253.0         3953
32                 89.2        11211
128                49.9        20058
512                31.8        31490
2000               28.1        35613
```

Two conclusions, both measured:

- **Batching turns 2 ms into microseconds.** `K=128` is 123x cheaper per record than `K=1`. A group commit that was not viable at 500 records/s is comfortably viable at 60,000 records/s.
- **Once you batch, `O_DIRECT` loses.** At `K=2000` buffered costs 4.9 µs per record vs 28.1 µs for `O_DIRECT` — 5.7x worse, because each 512-byte direct write becomes its own device command instead of being merged into a single sequential extent by the writeback path. Small-record durability work should be buffered.

This is why the flag's absence is survivable but not free. With `RWF_ATOMIC` you would get 512-byte indivisibility at roughly the no-durability cost (2.3 µs) because there is no flush to wait for — a 870x gap against 2,005 µs. Without it, you buy safety with latency or with batch size.

## Pitfalls worth memorising

1. **`EOPNOTSUPP` is not `EINVAL`.** Both appear in stale documentation as "flag rejected". `EOPNOTSUPP` (95) means the filesystem/device combination does not support atomic writes; `EINVAL` means your length, offset, or iovec count violates the unit. Treating them the same hides a device-capability problem behind a retry loop.
2. **The `statx` mask is a presence flag, not a support flag** (measured: ext4 sets the bit with `unit_min=0`; tmpfs clears the bit at all).
3. **`O_DIRECT` is still mandatory.** Buffered `RWF_ATOMIC` returned `EOPNOTSUPP`, but on a filesystem that supports the flag, a buffered attempt will also be refused for a different reason — atomicity applies to a write that reaches the device, and buffered writes do not reach it.
4. **`O_DSYNC` on the fd does not rescue it.** The flag combination `O_DIRECT|O_DSYNC` plus `RWF_ATOMIC` still returned 95. Do not assume the flag needs a durability hint to be accepted.
5. **Never infer device support from `atomic_write_max_bytes` alone.** `sda` reports 0 for all four attributes while `nvme0n1` and `dm-0` report 512 — and a device-mapper target can pass through values its backing device does not honour. Query the queue three levels down and test the write.
6. **`boundary_bytes=0` means "no boundary", not "zero bytes".** A non-zero boundary is the offset multiple a single atomic write may not straddle — that is the value you must align to when it is set.

## A probe you can ship

Call it once at startup, before you decide which writer to instantiate:

```c
static int rwf_atomic_usable(int fd)
{
    unsigned char sx[256] = {0};
    if (syscall(SYS_statx, fd, "", AT_EMPTY_PATH,
                0x7ff | STATX_WRITE_ATOMIC, sx) < 0)
        return 0;
    uint32_t mask, umin;
    memcpy(&mask, sx + 0, 4);
    memcpy(&umin, sx + 168, 4);
    if (!(mask & STATX_WRITE_ATOMIC) || umin == 0)
        return 0;                     /* the ext4 case: mask set, unit zero */

    struct iovec iov = { aligned_buf, umin };
    return syscall(SYS_pwritev2, fd, &iov, 1, 0, 0, RWF_ATOMIC) == (ssize_t)umin;
}
```

Log the answer. In five years this will flip to `1` on most systems, and the log line is how you will find out — after a benchmark on your own hardware rather than a blog post.

## Frequently Asked Questions

**Does `RWF_ATOMIC` work on ext4 in 2026?**
Not on this host: kernel 6.17, ext4 on device-mapper over NVMe, `EOPNOTSUPP` for every size and flag combination tested. Upstream support for atomic writes is XFS-first; check `statx()` on your own filesystem rather than trusting a kernel-version rule.

**Why does `statx()` set `STATX_WRITE_ATOMIC` when the units are zero?**
The bit reports that the atomic-write fields were filled in by the filesystem. Zero values are the filesystem saying "no support". Check `stx_atomic_write_unit_min > 0`.

**So do I need `fdatasync` per record?**
Only if the ack to your client means "durable on disk". Measured synchronous cost is 2,005 µs per 512-byte record on this stack; batching 128 records per flush costs 16.4 µs each.

**Is `O_DIRECT` faster for small durable writes?**
No — 499 vs 497 records/s at `K=1`, and 28.1 vs 4.9 µs at `K=2000`. It is 5.7x slower once batching is in play.

**What does `atomic_write_boundary_bytes=0` mean?**
No boundary restriction: a single atomic write may span any aligned region up to `atomic_write_unit_max_bytes`. A non-zero boundary is an offset multiple the write must not cross.

**Will the flag ever replace my journal?**
It replaces the flush for a single record, not the filesystem's ordering and metadata guarantees. A database still needs its own write-ahead log for recovery; `RWF_ATOMIC` would just make the log's sector writes indivisible without a flush.

If you are choosing primitives at this level, the [memfd_secret measurements](../2026-12-25-memfd-secret-vs-memfd-create-mlock-secret-memory-measured/) and the [memfd_create vs tmpfs vs O_TMPFILE comparison](../2026-12-19-memfd-create-vs-tmpfs-vs-o-tmpfile-anonymous-files-sealing/) cover sealing and fault costs, and the [sendfile/splice zero-copy numbers](../2026-12-15-sendfile-splice-copy-file-range-zero-copy-measured/) cover the read side of the same storage stack.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "RWF_ATOMIC in 2026: Your NVMe Advertises 512-Byte Atomic Writes, ext4 Says EOPNOTSUPP (Measured)",
  "description": "Measured probe of RWF_ATOMIC on Linux 6.17 with ext4 and tmpfs, plus the per-record cost of six durability fallbacks including batched fdatasync.",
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
