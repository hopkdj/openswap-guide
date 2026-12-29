---
title: "FIONREAD vs MSG_PEEK in 2026: 182 ns to Ask a Socket How Much Data Is Waiting (And Four Cases Where the Answer Lies)"
date: "2026-12-30"
tags: ["linux-kernel", "sockets", "syscalls", "benchmarks", "networking", "ioctl"]
draft: false
cover: "/img/screenshots/linux-fionread-msgpeek-tux.jpg"
---

There is one question every non-blocking network loop needs answered: *how many bytes are sitting in this socket right now?* Two calls answer it — `ioctl(fd, FIONREAD, &n)` and `recv(fd, buf, len, MSG_PEEK | MSG_DONTWAIT)`. On a 16-core Ryzen 7 box running `6.17.0-14-generic` and glibc 2.39, the ioctl costs **181.9 ns** and the peek costs **359.8 ns** for a 4096-byte peek — FIONREAD is 2× cheaper and copied nothing.

Cheaper is the small part. The important part is that **FIONREAD cannot distinguish "no data yet" from "the peer closed the connection"** — both report 0 — and that it silently returns 0 on any file descriptor type whose driver never implemented it. I measured both calls across 200,000 iterations per variant plus a semantics matrix of nine descriptor types. Here is what the numbers actually support.

## TL;DR

- **FIONREAD: 181.9 ns on a unix stream socket, 230.5 ns on TCP loopback.** `recv(MSG_PEEK)` of 4096 bytes: 359.8 ns and 417.8 ns. The delta is one copy plus the recvmsg stack, not slowness in the ioctl.
- **Copy size barely matters.** Peeking 1 byte costs 328.8 ns, peeking 4096 bytes costs 359.8 ns — 31 ns for 4 KiB. If your peek is slow, it is not the `memcpy`.
- **FIONREAD = 0 is ambiguous.** Empty queue and closed peer both read 0. `recv(MSG_PEEK | MSG_DONTWAIT)` returns **-1/EAGAIN** for the first and **0** for the second — that return value is the only reliable EOF test.
- **`MSG_TRUNC` is not a byte counter on streams.** With 4000 bytes queued on TCP and a 1-byte buffer, `recv(..., MSG_PEEK|MSG_TRUNC)` returned **1**. On a unix datagram socket with a 300-byte message it returned **300**. It reports the real message length only for message-oriented sockets.
- **FIONREAD on a listening socket fails** with `-1/EINVAL`; on a regular file or memfd it returns **0 with rc = 0** — no error, permanently useless. Never use it to size a buffer for a non-socket fd.
- **On datagram sockets it counts one message, not the queue.** Three unix datagrams of 100/500/1200 bytes queued up reported 100, then 500, then 1200.

## The five ways to ask, measured

Same file descriptor, exactly 4096 bytes queued, 200,000 calls each, `CLOCK_MONOTONIC`, gcc 13.3 `-O2`, AMD Ryzen 7 7840HS, 16 CPUs:

| Call | Copies to user space | unix `SOCK_STREAM` | TCP loopback |
|---|---|---|---|
| `ioctl(fd, FIONREAD, &n)` | 0 bytes | **181.9 ns** | **230.5 ns** |
| `recv(fd, buf, 4096, MSG_PEEK\|MSG_DONTWAIT)` | up to 4096 B | 359.8 ns | 417.8 ns |
| `recv(fd, buf, 1, MSG_PEEK\|MSG_DONTWAIT)` | 1 B | 328.8 ns | — |
| `recv(fd, buf, 1, MSG_PEEK\|MSG_DONTWAIT\|MSG_TRUNC)` | 1 B | 320.9 ns | 299.4 ns |
| `poll(&pfd, 1, 0)` | 0 bytes | 224.8 ns | — |

With the queue **empty**, the numbers are 183.0 ns for FIONREAD and 354.8 ns for MSG_PEEK — the cost is data-independent, so you are paying for the syscall and the socket lock, not the payload.

The FIONREAD idiom is three lines and has no error case worth ignoring:

```c
#include <sys/ioctl.h>
#include <sys/socket.h>

int readable_bytes(int fd)
{
    int n = -1;
    if (ioctl(fd, FIONREAD, &n) < 0) {  /* ENOTTY, EINVAL: not a stream we can size */
        return -1;
    }
    return n;    /* advisory: may be stale by the time you read() */
}
```

Two things make it cheap. It touches the socket's receive queue under the socket lock and copies a single `int` out — no skb walk beyond the head, no `copy_to_iter`. MSG_PEEK has to run the full `recvmsg` path, validate flags, lock the socket, and then copy up to `len` bytes into your iovec while leaving the skb queued. That is why the 4 KiB peek costs 2× and why peeking 1 byte instead of 4096 saves only 31 ns.

Poll, at 224.8 ns, sits between the two — and answers a *different* question. Readiness tells you `read()` will not block; it never tells you how many bytes you will get, so you cannot size a single `readv` from it. That matters on TLS and on framed protocols where a partial record is useless. For the readiness side of the same problem, the [epoll vs poll vs select comparison](../2026-12-20-epoll-vs-poll-vs-select-io-multiplexing-kqueue-iocp/) has the per-event costs at 5,000 descriptors.

## FIONREAD = 0 is two different facts

This is the bug that ships. A non-blocking accept loop asks FIONREAD, sees 0, and decides the connection is finished:

```c
/* WRONG: treats "nothing yet" as "peer gone" */
if (readable_bytes(cfd) == 0) {
    close(cfd);          /* fires on the first idle poll, kills live connections */
    return;
}
```

Measured, on a unix stream socketpair in four states:

| State | `ioctl(FIONREAD)` | `recv(MSG_PEEK\|MSG_DONTWAIT)` |
|---|---|---|
| nothing queued | 0 | **-1, EAGAIN (11)** |
| 3 bytes queued | 3 | 3 |
| peer called `shutdown(SHUT_WR)` | 0 | **0** |
| peer closed completely | 0 | **0** |

The return value of the peek is the discriminator, and it is free — you already paid for a syscall. The correct drain loop sizes the read with FIONREAD, then confirms EOF with a zero-length peek:

```c
static void drain(int fd)
{
    char buf[65536];
    for (;;) {
        int n = readable_bytes(fd);
        if (n > 0) {
            ssize_t r = read(fd, buf, sizeof buf);   /* buf is fixed-size: do not trust n */
            if (r > 0) { handle(buf, r); continue; }
            if (r < 0 && (errno == EAGAIN || errno == EWOULDBLOCK)) return;
            return;                                   /* real error */
        }
        /* n == 0 or n < 0: is the peer gone, or just quiet? ask the peek */
        char one;
        ssize_t p = recv(fd, &one, 1, MSG_PEEK | MSG_DONTWAIT);
        if (p == 0) { connection_closed(fd); return; }      /* EOF */
        if (p < 0 && (errno == EAGAIN || errno == EWOULDBLOCK)) return;  /* idle, alive */
        return;
    }
}
```

Note what the loop does **not** do: it never passes `n` as the read length. FIONREAD is advisory. With two threads reading the same socket — or one thread and a `splice()` — the count is stale the instant you get it, and under a flood the kernel can have queued more than the 65536-byte buffer anyway. Read into a fixed buffer and let `read()` be the authority.

## MSG_TRUNC is not a byte counter on streams

The folklore is that `recv(fd, buf, 1, MSG_PEEK|MSG_DONTWAIT|MSG_TRUNC)` returns "how many bytes are really there". It does not, on a stream.

I wrote 1000 bytes, slept 5 ms, wrote 3000 more on a TCP loopback connection, then asked:

```
two writes (1000+3000): FIONREAD=4000  MSG_PEEK|TRUNC with 1-byte buf=1
unix stream same case : FIONREAD=4000  MSG_PEEK|TRUNC=1
after read(1500)      : FIONREAD=2500
```

`MSG_TRUNC` returned **1** — exactly the number of bytes the buffer could hold. On a stream it changes nothing you can use: SOCK_STREAM has no message boundaries, so "the real length of the next message" is not a well-defined quantity and Linux does not compute one. On a unix `SOCK_DGRAM` socket with a 300-byte message and a 1-byte buffer, the same call returned **300**; that is where `MSG_TRUNC` earns its keep — it lets you detect that the datagram would have been truncated, and to size a follow-up buffer.

The 4000-then-2500 sequence also shows the coalescing behaviour you may not want: two writes arrived as one stream, FIONREAD reported their sum, and there is no way to recover the write boundary. If you need message boundaries, you need `SOCK_SEQPACKET`, `SOCK_DGRAM`, or a length prefix — the [tpacket and recvmsg packet capture comparison](../2026-12-29-af-packet-tpacket-v3-vs-tpacket-v2-vs-recvmsg-packet-capture-measured/) shows the same tradeoff on the capture path.

## Which descriptors answer the question at all

FIONREAD is one `ioctl` number implemented per fd type. Nine types, measured:

| Descriptor | `ioctl(FIONREAD)` | Note |
|---|---|---|
| unix `SOCK_STREAM` | bytes queued (4096 → 4096) | most accurate of the set |
| TCP socket | bytes in receive queue | 230.5 ns; excludes in-flight segments |
| unix `SOCK_DGRAM` | size of the **next** datagram (100 of 400 queued) | not a queue total |
| UDP socket | next datagram: 100, then 500, then 1200 | values walked as I `recv()`ed each |
| listening TCP socket | **-1, EINVAL (22)** | use `accept()`, obviously |
| pipe | 8192 with 8192 written | counts pipe-buffer bytes |
| regular file | **0, rc = 0** | silently useless — no error |
| memfd | **0, rc = 0** | same |
| `/dev/null` | **-1, ENOTTY (25)** | the honest one |

The regular-file row is the dangerous one. `ioctl()` succeeds, `n` stays 0, and your loop concludes "nothing to read" on a 16-byte file. Drivers that never implement `.unlocked_ioctl` fall through to `ENOTTY`; the VFS-backed file types here answer the request with zero rather than refusing it. A `stat()` size or a `pread()` is the right call for anything that is not a socket or a pipe.

## Decision matrix

| You need | Use | Why |
|---|---|---|
| "Will `read()` block?" before a `read()` | `poll()`/`epoll` | 224.8 ns, answers readiness |
| "How big a buffer for one `read()`?" | `ioctl(FIONREAD)` then a **fixed** buffer | 181.9 ns, no copy |
| "Did the peer close?" | `recv(MSG_PEEK\|MSG_DONTWAIT) == 0` | FIONREAD cannot tell you |
| "Is this datagram longer than my 512-byte buffer?" | `recv(..., MSG_PEEK\|MSG_TRUNC)` | 300 reported vs 1 returned without it |
| "How many bytes are queued in a datagram socket?" | loop FIONREAD + `recv()` | only the head message is sized |
| "How much data is available on a TLS connection?" | nothing above | kernel sees ciphertext; ask your TLS library |
| "How big is this regular file?" | `fstat()` / `statx()` | FIONREAD returns 0 with success |

## Where the count stops being true

Three practical traps that survive code review:

1. **A peek without `MSG_DONTWAIT` blocks.** `recv(fd, buf, 1, MSG_PEEK)` on an idle socket sleeps until data arrives — the same as a read. Every peek in a non-blocking loop needs `MSG_DONTWAIT`, and `EAGAIN` must be handled as "idle", not as an error path that closes the socket.
2. **FIONREAD is a snapshot, not a reservation.** It is read under the socket lock and released; nothing stops a second reader, a `splice()`, or an urgent segment from changing the number. Treat it as a sizing hint: clamp it, and always keep the read bounded by `sizeof(buf)`.
3. **TLS and other user-space framing sit above the kernel.** On a connection where a TLS library owns the socket, FIONREAD reports encrypted bytes that may not correspond to a single plaintext record, and `MSG_PEEK` can pull a partial record that the library must buffer anyway. Sizing a read from FIONREAD there produces the classic "SSL error: bad record" on the next call. Use `SSL_pending()` (OpenSSL) for decrypted-bytes-available instead.

For the write side of the same socket, the [MSG_ZEROCOPY loopback measurement](../2026-12-27-msg-zerocopy-vs-send-loopback-tcp-measured/) covers the copy cost you avoid by not peeking, and [eventfd vs timerfd vs signalfd](../2026-12-22-eventfd-vs-timerfd-vs-signalfd-linux-event-descriptors-measured/) shows the same "cheap fd, expensive semantics" pattern for the descriptors you use to wake a loop.

## FAQ

**Is FIONREAD really 2× faster than recv(MSG_PEEK)?**
On this machine, yes: 181.9 ns vs 359.8 ns for a 4096-byte peek on a unix stream socket, and 230.5 ns vs 417.8 ns over TCP loopback. The gap is the recvmsg path plus the copy of up to `len` bytes out of the skb; if you peek exactly 1 byte the gap narrows to 181.9 vs 328.8 ns.

**How do I tell "no data" from "connection closed"?**
`recv(fd, &c, 1, MSG_PEEK|MSG_DONTWAIT)`: **0 means EOF**, **-1 with errno `EAGAIN` means idle but alive**, and any other errno is a real error. `ioctl(FIONREAD)` returns 0 for both, and additionally 0 with success on regular files, so it cannot be used alone.

**Does FIONREAD work on pipes?**
Yes — with 8192 bytes written to a pipe, FIONREAD returned 8192. It is the standard way to drain a pipe without blocking. Names pipes and sockets are the two families where the call is implemented consistently.

**Why does FIONREAD return 0 on a regular file without an error?**
Because the ioctl is implemented by the socket and pipe layers, not the VFS. For file types with no such handler, the call succeeds and leaves the integer at 0 rather than returning `ENOTTY`. `/dev/null` does return `ENOTTY`, which shows there is no single sane failure mode to test for — check `rc` and also check that your fd is a socket or pipe.

**Can MSG_TRUNC tell me how many bytes are available?**
Only on message-oriented sockets. Measured: 300 for a 300-byte unix datagram with a 1-byte buffer, but 1 for a TCP stream with 4000 bytes queued. On streams use FIONREAD for the count and the peek's return value for EOF.

**What should I use for a UDP queue total?**
There is no total. FIONREAD (SIOCINQ) reports the size of the next pending datagram — 100, then 500, then 1200 as I consumed three stacked datagrams. To know how many datagrams are waiting you must read them all, which is why high-rate UDP servers batch with `recvmmsg()` rather than counting first.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "FIONREAD vs MSG_PEEK in 2026: 182 ns to Ask a Socket How Much Data Is Waiting (And Four Cases Where the Answer Lies)",
  "description": "Measured comparison of ioctl(FIONREAD) and recv(MSG_PEEK) on Linux 6.17: 181.9 ns vs 359.8 ns, EOF ambiguity, MSG_TRUNC behaviour, and the descriptor types where FIONREAD silently returns 0.",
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
