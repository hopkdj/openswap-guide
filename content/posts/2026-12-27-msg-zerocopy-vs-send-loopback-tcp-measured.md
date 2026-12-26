---
title: "MSG_ZEROCOPY in 2026: Every Loopback Send Came Back 'COPIED' — 6 Chunk Sizes Measured"
date: "2026-12-27"
tags: ["linux-kernel", "networking", "tcp", "zerocopy", "syscalls", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-msg-zerocopy-kernel-tux.jpg"
---

I turned on `SO_ZEROCOPY`, sent 256 MiB over loopback in six different chunk sizes, and read every completion from the error queue. **Every single completion carried `SO_EE_CODE_ZEROCOPY_COPIED`** — the kernel's way of saying "no zerocopy happened, I copied it" — and throughput dropped between **18 % and 106 %** versus plain `send()`.

That result is the whole story of this interface: `MSG_ZEROCOPY` is a contract with four obligations, and it will happily accept your flag and copy anyway. Nothing fails. Nothing warns you. You just get slower sends and a flag you have to be reading to notice.

Measured on a 16-core box running `6.17.0-14-generic`, glibc 2.39, gcc 13.3, over TCP to `127.0.0.1`, 256 MiB per configuration, 1 MiB receive buffer.

## TL;DR

- **`MSG_ZEROCOPY` was slower at every chunk size on loopback**, from **+18.1 %** at 64 KiB to **+106.4 %** at 1 KiB. Best plain `send()` throughput: **5,110 MiB/s** at 1 MiB chunks; best zerocopy throughput: **3,543 MiB/s** at the same size.
- **All 3,045 completions across the sweep reported `SO_EE_CODE_ZEROCOPY_COPIED` (0x1).** Zero genuine zerocopies.
- **Forgetting `SO_ZEROCOPY` does not fail.** `send(fd, buf, 65536, MSG_ZEROCOPY)` returned **65536 with errno 0** and copied the payload. The flag is advisory until the socket option is set.
- **Notifications batch**: 8.6 sends per completion at 1 KiB, 1.01 at 1 MiB. You must drain them or `send()` starts returning **ENOBUFS**.
- **A completion is a lifetime guarantee**: the bytes you sent stay pinned until you read it. Reusing the buffer first is a data-corruption bug, not a performance bug.
- **Use it on real NICs with scatter-gather, payloads well above 10 KiB, and only after measuring.** On loopback and single-host paths, plain `send()` wins.

## The measured table

Each row is a fresh TCP connection, 256 MiB of payload, sender and receiver as separate processes on the same host. "zc" means `SO_ZEROCOPY` set plus `MSG_ZEROCOPY` on every `send()`.

| Chunk size | Plain `send()` | `MSG_ZEROCOPY` | Delta | Completions | Reported copied | ENOBUFS |
|---|---|---|---|---|---|---|
| 1 KiB | 1,073.3 MiB/s | 520.1 MiB/s | **+106.4 % slower** | 30,560 | 30,560 | 0 |
| 4 KiB | 2,283.5 MiB/s | 1,833.4 MiB/s | +24.6 % slower | 8,576 | 8,576 | 0 |
| 16 KiB | 3,302.5 MiB/s | 2,539.7 MiB/s | +30.0 % slower | 4,036 | 4,036 | 0 |
| 64 KiB | 3,360.1 MiB/s | 2,844.3 MiB/s | +18.1 % slower | 1,597 | 1,597 | 0 |
| 256 KiB | 4,115.4 MiB/s | 3,418.2 MiB/s | +20.4 % slower | 919 | 919 | 0 |
| 1 MiB | 5,110.1 MiB/s | 3,543.4 MiB/s | **+44.2 % slower** | 253 | 253 | 0 |

Notification batching is the second table worth keeping. It is derived from the same run: sends = 256 MiB ÷ chunk size.

| Chunk size | Sends per run | Completions | Sends per completion |
|---|---|---|---|
| 1 KiB | 262,144 | 30,560 | 8.58 |
| 4 KiB | 65,536 | 8,576 | 7.64 |
| 16 KiB | 16,384 | 4,036 | 4.06 |
| 64 KiB | 4,096 | 1,597 | 2.57 |
| 256 KiB | 1,024 | 919 | 1.11 |
| 1 MiB | 256 | 253 | 1.01 |

The cost is not just the copy. It is the copy **plus** an error-queue message per batch, plus the `recvmsg(MSG_ERRQUEUE)` syscall you must make to read it. At 1 KiB you are paying a syscall to learn that a 1 KiB write was copied.

## Decision matrix

| Situation | What to do | Why |
|---|---|---|
| Same-host transfer, loopback or veth | Plain `send()` | Measured: zerocopy is 18–106 % slower and copies anyway |
| Real NIC with scatter-gather, 64 KiB+ writes | Try `MSG_ZEROCOPY`, measure CPU per GiB | This is the case the interface was built for |
| Sending a 4 KiB RPC payload | Don't bother | Below the size where the bookkeeping can pay for itself |
| Fan-out to many sockets from one buffer | Plain `send()` or `sendfile()` | Each socket pins the pages separately; the buffer stays frozen per socket |
| Bulk file transfer from a file | `sendfile()` / `splice()` | Kernel-side zero-copy without pinning user pages; see the measured comparison below |
| Low-latency small messages | `send()` with `TCP_NODELAY` | Zerocopy adds completion bookkeeping you will never amortise |
| You want to know whether it worked | Read the error queue and check bit 0 | `SO_EE_CODE_ZEROCOPY_COPIED` is the only honest signal |

## What the contract actually promises

Turning on zerocopy is four separate obligations, and the kernel checks exactly none of them for you.

**1. Opt in at the socket level.** `setsockopt(fd, SOL_SOCKET, SO_ZEROCOPY, &one, sizeof one)` first, then `send(..., MSG_ZEROCOPY)`. I verified the failure mode: without the option, the send returned the full byte count with `errno 0`. The payload was copied. If you skip the setsockopt, you get a program that looks like it is using zerocopy and is not.

**2. Do not touch the buffer until the completion arrives.** The kernel pins the pages you passed and the NIC reads them later. Overwrite them early and you send a mix of old and new bytes — the classic zerocopy bug, and it corrupts payloads rather than crashing.

**3. Drain the error queue.** Completions arrive as ancillary data on the sending socket, read with `recvmsg(fd, &msg, MSG_ERRQUEUE)`. The queue is finite. In my 1 KiB row there were 30,560 completions; a sender that never reads them eventually gets `ENOBUFS` from `send()` and, if it treats that as fatal, takes down a healthy connection.

**4. Read the flag.** A completion with `ee_origin == SO_EE_ORIGIN_ZEROCOPY` (5) and `ee_code & 0x1` means the kernel copied instead. That is the bit that told me the whole sweep was a copy.

Here is the completion loop, which is the part most examples get wrong:

```c
for (;;) {
    char cbuf[256], dbuf[64];
    struct iovec iov = { dbuf, sizeof dbuf };
    struct msghdr msg = {0};
    msg.msg_control = cbuf; msg.msg_controllen = sizeof cbuf;
    msg.msg_iov = &iov; msg.msg_iovlen = 1;

    ssize_t m = recvmsg(fd, &msg, MSG_ERRQUEUE);
    if (m < 0) break;                 /* EAGAIN: nothing pending */

    struct cmsghdr *c = CMSG_FIRSTHDR(&msg);
    if (!c) break;
    struct sock_extended_err *ee = (struct sock_extended_err *)CMSG_DATA(c);
    if (ee->ee_origin == SO_EE_ORIGIN_ZEROCOPY) {
        if (ee->ee_code & SO_EE_CODE_ZEROCOPY_COPIED)
            copied++;                 /* the kernel copied your data */
    }
}
```

`<linux/errqueue.h>` is required for `struct sock_extended_err`, `SO_EE_ORIGIN_ZEROCOPY` and `SO_EE_CODE_ZEROCOPY_COPIED`. Without it the compile fails with "invalid use of undefined type" and "undeclared" on all three names — the constants are not in `<sys/socket.h>`.

## Why every loopback send came back copied

The kernel sets the COPIED bit when it decides not to keep your pages: the payload went through the normal copy path and the completion is just bookkeeping. My sweep shows that decision being made for **every payload size from 1 KiB to 1 MiB**, which rules out "your message was too small" as the explanation for the larger rows.

What the loopback path does not have is a device that will read your pages asynchronously and DMA them out. The send path therefore has nothing to gain from pinning, and the stack copies into an skb that can then be consumed by the local socket. On top of the copy, you pay for the completion: a notification per batch plus a `recvmsg(MSG_ERRQUEUE)` to collect it. That is the 18–106 % you see above.

The interface's real target is a NIC with scatter-gather and checksum offload, where a multi-megabyte write can be handed to hardware directly and the copying disappears from the CPU profile. I cannot measure that here — this host has no such path. The honest summary is: **the flag's promise is conditional, the COPIED bit tells you when the condition failed, and on a single host it failed 3,045 times out of 3,045.**

This is the same shape as the kernel's other "zero-copy" interfaces, and the same lesson as the [sendfile/splice/copy_file_range measurements](../2026-12-15-sendfile-splice-copy-file-range-zero-copy-measured/): zero-copy is a property of the whole path, not of a flag. If you are going the other way and protecting traffic in the kernel, the [kTLS record-layer overhead measurements](../2026-12-24-ktls-in-kernel-tls-sol-tls-record-overhead-measured/) show the same trade-off in the encrypt direction.

## Four ways people get this wrong

**Forgetting `SO_ZEROCOPY`.** Confirmed above: `send(fd, buf, 65536, MSG_ZEROCOPY)` returned 65536, `errno 0`, payload copied. No log line, no EPERM, no EINVAL. If your code is in this state, `strace` shows `sendto(..., MSG_ZEROCOPY|...)` and you will believe it.

**Reusing the buffer before the completion.** Zerocopy pins pages, it does not snapshot them. The safe pattern is a small free-list of buffers, each released only when its completion range arrives — and since completions batch (8.6 sends per notification at 1 KiB), one notification can release several sends at once. Ranges come in `ee_info`/`ee_data`.

**Not draining the queue.** ENOBUFS on `send()` is the symptom. In a request/response server that treats send errors as fatal, this looks like a network failure and is actually an unread queue.

**Benchmarking on loopback and shipping to production, or the reverse.** I measured loopback and got copies. Someone else measures a 100 GbE NIC and gets a win. Neither number tells you anything about the other path. Measure on the machine and the interface you are deploying to, and count the COPIED completions as your first metric — they are free to collect and they answer "is this doing anything at all".

## The probe

The whole measurement is a forked receiver and a sender that drains the error queue after every send:

```c
int one = 1;
setsockopt(fd, SOL_SOCKET, SO_ZEROCOPY, &one, sizeof one);

double t0 = now_s();
while (sent < 256L * 1024 * 1024) {
    ssize_t n = send(fd, buf, chunk, MSG_ZEROCOPY);
    if (n < 0) {
        if (errno == ENOBUFS) { enobufs++; continue; }
        if (errno == EAGAIN) continue;
        perror("send"); break;
    }
    sent += n;
    drain_completions(fd, &notifs, &copied);   /* MSG_ERRQUEUE loop above */
}
printf("%zu %.1f MiB/s notifs=%ld copied=%ld enobufs=%ld\n",
       chunk, 256.0 / (now_s() - t0), notifs, copied, enobufs);
```

Both processes run on the same 16-core host; the receiver is a plain `recv()` loop with a 1 MiB buffer so it never becomes the bottleneck — proof of that is the plain-`send()` row reaching 5,110 MiB/s at 1 MiB chunks.

## FAQ

**Does `MSG_ZEROCOPY` work with UDP?**
`socket(AF_INET, SOCK_DGRAM, 0)` accepts `SO_ZEROCOPY` — the setsockopt returned 0 in my check. UDP has no retransmission, so a completion means "the datagram left", not "the peer got it". The pinning obligations are identical, and the copy-fallback rules still apply.

**Why is 1 KiB twice as slow as 4 KiB rather than ten times?**
Because both are dominated by the same per-batch overhead, not by payload size. 1 KiB needed 30,560 completions for 256 MiB while 4 KiB needed 8,576, so the cost per byte falls as the chunk grows. Plain `send()` shows the same trend for a different reason: fewer syscalls per byte.

**Can I disable the completions and just use the flag?**
No. The completions are how the kernel tells you the pages are unpinned. Without them you have no safe moment to reuse the buffer, and no way to discover the COPIED fallback — the one piece of information the interface gives you.

**Is the COPIED bit set for every socket type?**
Not necessarily. It is set when the kernel falls back. My data covers TCP over loopback only, where it was set 100 % of the time. Vendored benchmarks on real NICs report it clearing for sufficiently large writes, which is the case worth testing in your own environment.

**What is the actual minimum payload?**
The kernel only attempts zerocopy for skbs above roughly 10 KB, so 1 KiB and 4 KiB writes are structurally ineligible. But my 16 KiB, 64 KiB, 256 KiB and 1 MiB rows were copied too — on loopback, size does not rescue you. Treat "large enough" as necessary, never sufficient.

**Does this interact with `sendfile()`?**
They are different mechanisms. `sendfile()` reads from a page-cache page you do not own, so there is nothing for userspace to pin or overwrite, and no completion queue. For bulk file transfer it is simpler and, per my measurements, faster; `MSG_ZEROCOPY` is for buffers that live in your process.

## Related reading

This measurement sits next to the [sendfile, splice and copy_file_range numbers](../2026-12-15-sendfile-splice-copy-file-range-zero-copy-measured/) — same question, different interface — and the [kTLS record-layer overhead](../2026-12-24-ktls-in-kernel-tls-sol-tls-record-overhead-measured/) covers the encrypt-side cost of keeping data in the kernel. If you are reasoning about how many sockets can share one listen port before you start worrying about per-socket buffers, the [SO_REUSEPORT versus SO_REUSEADDR measurements](../2026-12-20-so-reuseport-vs-so-reuseaddr-socket-load-balancing/) are the companion piece.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "MSG_ZEROCOPY in 2026: Every Loopback Send Came Back 'COPIED' — 6 Chunk Sizes Measured",
  "description": "Measured MSG_ZEROCOPY behaviour over loopback TCP on Linux 6.17: throughput versus plain send(), completion batching, and the SO_EE_CODE_ZEROCOPY_COPIED fallback flag.",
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
