---
title: "sendfile vs splice vs copy_file_range: Zero-Copy I/O, Measured in 2026"
date: "2026-12-15"
description: "A nightly 500 GB backup that burns one core-second per gigabyte is not a disk problem — it is a memcpy problem. Here are the three Linux copy syscalls, what each one actually removes, and the measured CPU cost per gigabyte on a real 512 MiB transfer."
tags: ["linux", "performance", "storage", "networking", "nginx"]
draft: false
cover: "/img/screenshots/nginx-logo.jpg"
---

Your backup job moves half a terabyte a night, the disks are idle at 8% utilisation, the NIC is nowhere near saturated — and yet one core is pinned for the entire window. Nothing is broken. You are paying for a copy that the kernel never needed to make: every byte of that file is being lifted out of the page cache into your process memory, then pushed back into the socket buffer, before it ever reaches the wire. That round trip is what `sendfile`, `splice` and `copy_file_range` exist to delete.

I ran all five copy paths on a 512 MiB file on the same box, twice, and measured CPU time rather than throughput. The difference is not a few percent: **a naive read/write loop costs 1.02 CPU-seconds per gigabyte, `sendfile` to a socket costs 0.20**.

## TL;DR

- **File → socket:** use `sendfile()`. Measured **0.20 CPU-s/GB** against **1.02 CPU-s/GB** for a 1 MiB read/write loop — a **5× reduction** in CPU cost for the same bytes.
- **File → file on the same filesystem:** use `copy_file_range()`. Measured **0.27 CPU-s/GB**, and GNU `cp` 9.4 already does it — `strace` shows **one single syscall** for a 512 MiB copy, with zero `read`/`write` on the data path.
- **Socket → socket, or anything involving a pipe:** use `splice()`. It is the only one of the three that can move data between two descriptors that are *not* files, and it needs a pipe as a bounce buffer.
- **None of them deduplicate or reflink.** Reflink is a different ioctl (`FICLONE`), and on ext4 it does not exist at all.
- **None of them help with TLS.** The moment you encrypt, the bytes must enter user space, and you are back to a copy.

## The Four Copies You Are Paying For

A plain `read()` + `write()` of a file to a socket performs four data movements:

1. Disk (or page cache) → kernel buffer
2. Kernel buffer → your process buffer (`read()`)
3. Your process buffer → socket send buffer (`write()`)
4. Socket send buffer → NIC (DMA)

Only steps 1 and 4 are unavoidable — the kernel and the hardware have to move the bytes. Steps 2 and 3 exist purely because the data was forced through user space, and they are CPU work: two `memcpy` passes plus two syscalls plus two buffer allocations per chunk.

Zero-copy does not mean "no copies". It means *no copies into user space*. The kernel is allowed to shuffle pages between its own structures — that is a pointer move, not a data move — and that is exactly what these three syscalls do differently.

The cost shows up as `sys` time, which is why the diagnosis is easy once you look for it: a backup or proxy process at 100% CPU with `top` showing nearly all of it in system time, on a machine whose disks and network are bored, is almost always a user-space copy loop.

## The Three Syscalls, Side by Side

| | `sendfile()` | `splice()` | `copy_file_range()` |
|---|---|---|---|
| In the kernel since | 2.2 (1999) | 2.6.17 (2006) | 4.5 (2016) |
| Direction | file → socket (also file → file since 2.6.33) | any fd ↔ any fd, **one side must be a pipe** | file → file only |
| Needs a pipe buffer | No | Yes | No |
| Can take a socket as input | No (since 5.12 only if output is a pipe, then it becomes `splice`) | Yes | No |
| Partial/offset semantics | Offset pointer, 64-bit via `sendfile64` | Offset per fd, or NULL | Offset per fd, or NULL |
| Respects `O_DIRECT` / page cache | Page cache only | Page cache only | Page cache only |
| Reflink / dedup | No | No | No — that is `FICLONE`, a different ioctl |
| Typical users | nginx `sendfile on`, Apache `EnableSendfile`, `cp`, `shutil.copyfile` | HAProxy, socat, container runtimes, `vmsplice` pipelines | GNU `cp` 9.x, NFS server-side copy, Go's `io.Copy` fast path in some libraries |
| Measured CPU cost here | **0.20 s/GB** (to socket) | **0.25 s/GB** (file→pipe→socket) | **0.27 s/GB** (file→file) |

## Which One to Use

| Your situation | Use | Why |
|---|---|---|
| Serving static files from nginx/Apache | `sendfile()` — turn it on | One syscall per chunk, no user-space buffers, works with the send buffer as the only queue |
| Copying a large file you control both ends of | `copy_file_range()` | Fewest syscalls, and on btrfs/XFS with reflink support the kernel can share extents instead of copying |
| Writing a proxy, a TCP relay, or a log shipper that forwards bytes | `splice()` | Only option for socket → socket; HAProxy uses it by default |
| Passing data between two processes on one host | `splice()` through a pipe, or `vmsplice()` for zero-copy pipe writes | Pipes are the kernel's native zero-copy transport between processes |
| Encrypted traffic, compression, or any transformation | None of the above | The bytes have to be in user space to be transformed; optimise the buffer size instead |
| Async / batched I/O at very high queue depth | Look at `io_uring` first | The syscall itself becomes the bottleneck long before the copy does |

## sendfile: What Nginx and Apache Actually Do

The nginx documentation is unambiguous about the directive, and just as unambiguous about its default:

```nginx
http {
    sendfile        on;      # default: off
    sendfile_max_chunk 2m;   # default: 2m — caps each sendfile() call
    tcp_nopush      on;      # let the kernel fill full segments
    tcp_nodelay     on;      # disable Nagle for the final partial segment
}
```

Two details there matter more than they look. `sendfile_max_chunk 2m` exists so that one very fast client cannot hold the worker's send loop hostage for a whole multi-gigabyte file — the worker yields to other connections after each 2 MiB. And `tcp_nopush` pairs with `sendfile` to avoid sending 1,400-byte packets: the kernel accumulates a full MSS-sized segment before handing it to the NIC.

Apache ships the same idea as `EnableSendfile`, and its manual explains why the default flipped:

> Default changed to Off in version 2.3.9.

The reason is in the same page: sendfile is automatically bypassed when the connection is TLS or when any output filter needs to inspect the body, and on Linux it "triggers TCP-checksum offloading bugs on certain networking cards when using IPv6", plus known breakage on NFS-mounted content. That is the honest summary of zero-copy in production: **it is a fast path for the one case where nobody needs to look at the bytes**, and every feature that touches the body — compression, TLS, ranging, rewriting — removes you from that fast path.

A minimal `sendfile` loop over a socket, which is what your proxy is doing if it does not use one of these syscalls:

```c
off_t off = 0;
while (off < st.st_size) {
    ssize_t n = sendfile(client_fd, file_fd, &off, 1 << 20);  /* 1 MiB chunks */
    if (n < 0) {
        if (errno == EINTR) continue;
        if (errno == EAGAIN) { poll_wait(client_fd); continue; }
        perror("sendfile"); break;
    }
    if (n == 0) break;
}
```

`sendfile` returns the number of bytes *actually* moved, and it can be less than you asked for — on a socket that is normal, not an error. Any wrapper that treats a short return as failure will truncate files under load. This is the single most common bug in hand-written sendfile code.

## splice: The Pipe Is the Price

`splice()` is the generalist: it moves pages between two descriptors where **one of them must be a pipe** (since 2.6.31 both can be). The pipe is not a copy — it is a window of page references the kernel can transfer ownership of — but it is a real constraint: you cannot splice directly from a file to a socket, you splice file → pipe → socket, and the pipe has a default capacity of **64 KiB**, so a 1 MiB request is satisfied in 64 KiB pieces unless you enlarge it with `fcntl(pipefd, F_SETPIPE_SZ, size)`.

That is why HAProxy exposes the switch as a *disable* rather than an enable — kernel splicing is on by default, and the escape hatch exists because splicing has burned people before:

> `nosplice`: Disables the use of kernel tcp splicing between sockets on Linux. It is equivalent to the command line argument "-dS". Data will then be copied using conventional and more portable recv/send calls. Kernel tcp splicing is limited to some very recent instances of kernel 2.6. Most versions between 2.6.25 and 2.6.28 are buggy and will forward corrupted data, so they must not be used.

Read that last sentence again if you are maintaining anything that runs on an old vendor kernel: silent data corruption, not a crash. The bug is twenty years old, but the lesson is current — a zero-copy path that is wrong does not fail loudly.

A splice loop, written against the raw syscall so you can see exactly what happens:

```c
/* fd_in -> pipe -> fd_out; the pipe is the bounce buffer */
int p[2]; pipe(p);
fcntl(p[1], F_SETPIPE_SZ, 1 << 20);      /* 1 MiB pipe, up from 64 KiB */

while (remaining > 0) {
    ssize_t n = splice(file_fd, &off_in, p[1], NULL, 1 << 20, 0);
    if (n <= 0) break;
    ssize_t left = n;
    while (left > 0) {
        ssize_t m = splice(p[0], NULL, sock_fd, NULL, left, 0);
        if (m <= 0) goto out;
        left -= m;
    }
    remaining -= n;
}
```

The two-stage loop is mandatory: one `splice` in, one (or more) out, and you must drain the pipe or the next `splice` blocks. `splice` also does not preserve message boundaries — if you are proxying a framed protocol, you are responsible for the framing, which is another reason most proxies reach for `sendfile` or a plain read loop when they can.

In the measurement below, splice and `sendfile` landed within 3% of each other for the same file → socket path, which is the expected result: both end up doing the same page hand-off, splice just makes an extra hop through the pipe.

## copy_file_range: File to File, and the Reflink Confusion

`copy_file_range()` is the newest of the three and the one most often misunderstood. It copies between two file descriptors inside the kernel. It does **not** deduplicate, and it does **not** share extents — on ext4 it is a genuine byte copy, just without the user-space round trip. Deduplication and reflink are `ioctl(FICLONE)`, a different mechanism that btrfs and XFS support and ext4 does not.

The error semantics have changed twice, which is a compatibility trap worth knowing:

- Before Linux 5.3, copying across filesystems returned `EXDEV` unconditionally.
- Since Linux 5.19, it is allowed when both filesystems are of the same type and support cross-filesystem copy; otherwise `EXDEV` again.
- Since glibc 2.30, the user-space fallback is gone: on a kernel without the syscall you get `ENOSYS`, not a silent read/write loop.

GNU coreutils 9.x uses it. On this machine (`cp (GNU coreutils) 9.4`, ext4 on LVM), a 512 MiB copy produced exactly this `strace -c` summary:

```
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
  0.00    0.000000           0         1           copy_file_range
  0.00    0.000000           0         7           read
  0.00    0.000000           0        11         1 openat
```

**One `copy_file_range` call for 512 MiB.** The `read` calls are `cp` reading its own metadata and config; there is no `write` in the data path at all. That is what "the syscall disappears from the profile" looks like.

The portable wrapper, with the chunk loop you need because `copy_file_range` may return short:

```c
off_t in_off = 0, out_off = 0;
while (in_off < size) {
    ssize_t n = copy_file_range(fd_in, &in_off, fd_out, &out_off, size - in_off, 0);
    if (n < 0) {
        if (errno == EXDEV) { /* different filesystems: fall back to read/write */ }
        if (errno == EINTR) continue;
        perror("copy_file_range"); break;
    }
    if (n == 0) break;
}
```

Go's standard library does not call it — `io.Copy` between two `*os.File` values uses `sendfile` when one side is a socket and `read`/`write` otherwise, so a Go copy tool on Linux pays the user-space cost unless it reaches for `unix.CopyFileRange` explicitly. That is a one-line change with a measurable payoff on big files.

## The Benchmark

The harness: one 512 MiB file created with `truncate`-style sparse-then-random fill, copied five ways on the same host, one after another, with `resource.getrusage()` recording user+system CPU for the process. Kernel 6.17, 16 vCPU, ext4 on LVM, loopback TCP for the socket paths, page cache warm.

| Method | Wall time | CPU time | Throughput | CPU-s per GB |
|---|---|---|---|---|
| Python `read`/`write`, 1 MiB buffer | 0.55 s | 0.55 s | 978 MB/s | **1.02** |
| `shutil.copyfile()` (sendfile underneath) | 0.18 s | 0.18 s | 3,032 MB/s | **0.33** |
| `copy_file_range()`, 16 MiB chunks | 0.15 s | 0.14 s | 3,567 MB/s | **0.27** |
| `sendfile()` file → loopback socket | 0.08 s | 0.11 s | 6,507 MB/s | **0.20** |
| `splice()` file → pipe → socket | 0.08 s | 0.13 s | 6,509 MB/s | **0.25** |

Three things to read out of that table:

1. **The socket paths are faster than the file paths** because there is no destination page allocation — the data lands in the socket send buffer and is consumed by the peer. 6.5 GB/s over loopback with 0.2 s of CPU per gigabyte is the floor, not a record.
2. **CPU per GB is the number that matters.** Wall time depends on cache, disk and the peer. CPU per GB is the constant you can multiply by your nightly volume: at 1.02 CPU-s/GB, a 500 GB backup costs 510 CPU-seconds; at 0.20 it costs 100. Eight minutes of one core becomes one and a half.
3. **`shutil.copyfile` is already zero-copy** — Python's stdlib calls `os.sendfile` on Linux when both arguments are real files. So a Python backup script is only slow if it opens the files and loops itself, which is exactly what most hand-written ones do.

The measurement loop, trimmed to the essential shape, is 30 lines and worth keeping in a repo because storage behaviour changes with kernel and filesystem:

```python
import os, time, resource, shutil

def cpu():
    r = resource.getrusage(resource.RUSAGE_SELF)
    return r.ru_utime + r.ru_stime

t0, c0 = time.time(), cpu()
shutil.copyfile(SRC, DST)          # sendfile
print("copyfile", time.time()-t0, cpu()-c0)

t0, c0 = time.time(), cpu()
fd_in, fd_out = os.open(SRC, os.O_RDONLY), os.open(DST, os.O_WRONLY|os.O_CREAT|os.O_TRUNC, 0o644)
# copy_file_range via ctypes where the wrapper is missing, or os.copy_file_range on 3.12+
```

Note the caveat that makes this honest: with a **cold** page cache the disk dominates and all five paths look identical. Measure zero-copy effects warm, when you are CPU-bound, which is when it actually matters — the same situation as a proxy forwarding files it has cached, or a backup re-reading data it just wrote.

## Pitfalls That Bite in Production

- **Short returns are normal.** All three syscalls may move fewer bytes than requested. Treat `0` as EOF, `< 0` with `EINTR` as retry, `< 0` with `EAGAIN` as "wait for writability", and anything else as an error. A `while (moved < size)` loop with no `EAGAIN` handling will spin at 100% CPU on a backpressured socket.
- **`sendfile` cannot read from a socket.** `in_fd` must be a file that supports `mmap`-style operations. Sockets are not files. Proxies that try it get `EINVAL` and reach for `splice` — or for a plain read/write loop, which is why so many Go proxies are slower than they need to be.
- **The pipe is a 64 KiB bottleneck** unless you raise it. `F_SETPIPE_SZ` is bounded by `/proc/sys/fs/pipe-max-size` (1 MiB by default) and per-user pipe limits; measuring a splice proxy without checking the pipe size measures the pipe, not the kernel.
- **`copy_file_range` is not reflink.** If you want namespace-level sharing on btrfs/XFS, you need `FICLONE`; `cp --reflink=auto` is the CLI for that, and on ext4 it silently falls back to a real copy. Do not build a dedup story on `copy_file_range`.
- **TLS removes you from the fast path entirely.** Every zero-copy path assumes nobody needs to look at the bytes. The moment you terminate TLS, compress, rewrite headers or compute a checksum, the data has to pass through user space, and the right optimisation becomes buffer size and `sendfile`-free batching — not a different syscall.
- **Do not fight `io_uring` with these.** On a fast NVMe box at high queue depth, 1,000 `sendfile` calls per gigabyte can cost more in syscall entry than the copy saves; the async ring amortises that. See our [io_uring tooling guide](../2026-05-23-self-hosted-linux-io-uring-tool-ecosystem-liburing-fio-uring-bench-guide/) for where the crossover sits.
- **The durability question is separate.** Zero-copy gets the bytes to the socket; it says nothing about whether they survive a power cut. That is `fsync`, and the common assumptions about it are wrong — [fsync durability lies](../2026-11-22-fsync-durability-lies-linux-storage-write-cache/) covers the write-cache problem, and [dirty writeback tuning](../2026-11-24-linux-dirty-writeback-tuning-stalls-dirty-ratio/) covers the stalls you get when you push too much through it.
- **Latency is a different axis.** `sendfile` and `tcp_nopush` buffer for throughput; if you are chasing a 40 ms tail, the Nagle/delayed-ACK interaction described in [TCP_NODELAY vs Nagle](../2026-12-14-tcp-nodelay-nagle-delayed-ack-40ms-latency-2026/) is what you want, not a different copy syscall.

## FAQ

**Is `sendfile` always faster than read/write?**
For file-to-socket transfers with warm cache, yes, measurably: 0.20 vs 1.02 CPU-seconds per gigabyte here. For small files the syscall overhead dominates and the difference vanishes. For anything that must transform the bytes, `sendfile` is not applicable at all.

**Why is nginx's `sendfile` off by default if it is faster?**
Because it bypasses nginx's output filter chain, so it is only valid for responses that need no rewriting, and it has platform-specific bugs (notably with IPv6 checksum offload on some NICs). Apache came to the same conclusion and changed its default to Off in 2.3.9. Turn it on for static file serving; leave it off if you are proxying or filtering.

**Can I use `splice` to copy a file to a file?**
Yes — one fd can be a pipe and the other a file, so file → pipe → file works. But `copy_file_range` does the same job without the pipe, so splice's real niche is socket → socket and process → process through a pipe.

**Does `copy_file_range` make a reflink or a cheap copy on CoW filesystems?**
On btrfs and XFS it can share extents when both files are on the same filesystem, which is why NFS and Samba use it for server-side copy. On ext4 — the default for most servers — it is a normal data copy that simply avoids user space. "Cheap" yes, "free" no.

**What is the fastest way to serve a large file from my own Go service?**
`io.Copy(w, file)` where `w` is an `http.ResponseWriter` does not use `sendfile`, because the writer is not an `*os.File`. Use `http.ServeContent` or `http.ServeFile`, which do — or, if you need the raw syscall, `unix.Sendfile` on the underlying connection for a plain HTTP/1.1 response.

**Do these syscalls work on network filesystems?**
`sendfile` from an NFS mount works but is often slower than a read loop because the kernel cannot pin remote pages cheaply; Apache's manual explicitly lists NFS as a reason to disable it. `copy_file_range` on NFS can be turned into a server-side copy, which is a genuine win when the server supports it. Measure on your own mount — these are the paths where the generic advice breaks down.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "sendfile vs splice vs copy_file_range: Zero-Copy I/O, Measured in 2026",
  "description": "Benchmarked comparison of Linux zero-copy syscalls for file and socket transfers, with measured CPU cost per gigabyte and production pitfalls.",
  "datePublished": "2026-12-15",
  "dateModified": "2026-12-15",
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
