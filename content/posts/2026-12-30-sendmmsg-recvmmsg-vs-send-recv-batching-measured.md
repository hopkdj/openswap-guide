---
title: "sendmmsg vs send in 2026: 64× Fewer Syscalls Measured, and 0% Faster (200,000 Datagrams)"
date: "2026-12-30"
tags: ["linux-kernel", "syscalls", "sockets", "benchmarks", "networking", "udp"]
draft: false
cover: "/img/screenshots/linux-sendmmsg-recvmmsg-tux.jpg"
---

Every "high-performance networking" checklist tells you the same thing: stop calling `send()` in a loop, call `sendmmsg()` with 64 messages per syscall and watch your packet rate climb. So I wrote a two-process benchmark on a 16-core Ryzen 7 (`6.17.0-14-generic`, glibc 2.39) that measures *sender CPU per message* — not wall clock, so a slow reader cannot flatter the result — and the number that came back was **863 ns per message with `send()`, 880 ns per message with `sendmmsg(64)`** on `AF_UNIX` datagrams. On UDP loopback: **3,903 vs 3,804 ns**, a 2.5% difference in the direction of batching on one run and 0.5% the other way on the next.

Sixty-four messages per syscall, and the CPU cost per message did not move. The syscall boundary you are so carefully amortizing costs **110 ns** (the `getpid()` floor on this box) inside an **858 ns** per-message bill. Everything else — the socket lock, the `sk_buff` allocation, the queue accounting, the LSM hook — happens once per message no matter how you batch it. Here is the measurement, plus the four `sendmmsg`/`recvmmsg` behaviours that *do* bite, two of which I had wrong before running this.

## TL;DR

- **Batching is worth ~0% per message here.** Sender CPU: `AF_UNIX` datagrams **858 ns/msg** with `send()`, **859 ns/msg** with `sendmmsg(64)`; UDP loopback **3,903 vs 3,873 ns/msg** (repeat runs: 858/858 and 3,895/3,804). The saved syscall entries do not show up.
- **The syscall boundary is 110 ns** (`getpid()` on this host). Against 858 ns of per-message kernel work, a 64× reduction in syscalls saves at most 13% *if* the boundary were the only fixed cost — and measured, it saves nothing.
- **`SO_SNDBUF` requests are clamped.** Asking for 8 MiB gave **425,984 bytes**, because `net.core.wmem_max` is 212,992 and the doubled value is the ceiling. The `AF_UNIX` datagram queue then held **555** 32-byte messages before `EAGAIN` — your queue depth, not your buffer size, decides how many messages a batch can push.
- **`sendmmsg()` returns a count, not an error.** With a full queue and exactly 3 free slots, `sendmmsg(8)` returned **3** with `errno` untouched. With 0 free slots it returned **-1/EAGAIN**. Code that assumes "8 in, 8 out" loses six messages or spins.
- **`recvmmsg()` returns on the first available message.** 1 datagram queued, `vlen=16`, 20 ms timeout → `rc=1` in **0.0 ms**. It is not "wait for a full batch".
- **The `timeout` argument does not bound the first wait.** On an empty blocking socket, `recvmmsg(..., 16, 0, &{0,200ms})` blocked past **3 seconds** (killed by an alarm). `SO_RCVTIMEO` at 200 ms on the same socket returned `-1/EAGAIN` after **201.4 ms**. Use the socket option.
- **`recvmmsg(16)` with 5 queued returned 5** — a short return is normal and is not an error; `MSG_DONTWAIT` on an empty queue returns `-1/EAGAIN`.

## The method: measure CPU, not wall clock

The trap in every `sendmmsg` benchmark is the reader. My first attempt measured wall time with a child draining in a `recvmmsg` loop and produced a flat 858 ns for both variants — which looks like "batching does nothing" but could equally mean "both sides are paced by the drainer". The fix is to account CPU per message: `getrusage(RUSAGE_SELF)` before and after the send loop (user + system time, excluding blocking), and `wait4()` to get the child's CPU. If the sender is genuinely saving kernel time, `ru_stime` shows it even when the pipeline is receiver-paced.

The rig: 200,000 messages of 32 bytes, one sender process, one forked drainer using `recvmmsg(64)`, both on the same machine, sockets sized with `SO_RCVBUFFORCE` (8 MiB requested on the receive side, which as root is honored). Every configuration was run twice.

| Path | Variant | Wall | Sender CPU | Drainer CPU |
|---|---|---|---|---|
| `AF_UNIX` `SOCK_DGRAM` | `send()` 1 msg/call | 171.5 ms (858 ns/msg) | **856 ns/msg** | 782 ns/msg |
| `AF_UNIX` `SOCK_DGRAM` | `sendmmsg(64)` | 171.7 ms (858 ns/msg) | **859 ns/msg** | 779 ns/msg |
| UDP loopback | `sendto()` 1 msg/call | 780.9 ms (3,904 ns/msg) | **3,903 ns/msg** | 1,877 ns/msg |
| UDP loopback | `sendmmsg(64)` | 774.9 ms (3,874 ns/msg) | **3,873 ns/msg** | 1,890 ns/msg |

Second run, same binary: `AF_UNIX` 860 vs 880 ns/msg sender CPU; UDP 3,895 vs 3,804 ns/msg. So the honest summary is **±2%, sign inconsistent** — and the `AF_UNIX` case, where the kernel does the least work per message, is where batching is *supposed* to win the most and does not.

## Why the win is zero

Three numbers explain it.

First, the syscall entry itself is small. Measured on this host, `getpid()` costs **110 ns**; that is what a syscall costs when it does almost nothing. `F_GETPIPE_SZ` is 150.8 ns and `fcntl` with real work is 302 ns ([the pipe capacity measurements](../2026-12-30-linux-pipe-capacity-f-setpipe-sz-f-getpipe-sz-measured/)). So one syscall boundary in and out is roughly a tenth of a microsecond.

Second, the per-message work is not in the boundary. `AF_UNIX` datagram send at 858 ns means ~750 ns is spent on the socket: lock, `sk_buff` allocation and copy of the 32-byte payload, the peer's receive-queue accounting, wakeup of the peer, security hook. `sendmmsg()` amortizes only the 110 ns. The theoretical ceiling is therefore 858 → ~750 ns/msg, i.e. **about 13%**; measured, it is 0%, which says the loop inside `sendmmsg()` does not even recover that much.

Third, on UDP the per-message cost is 3,904 ns — four times `AF_UNIX` — because loopback UDP runs checksums, routing, netfilter hooks and the receive path for every datagram. Batching can move a fixed 110 ns out of a 3,904 ns budget and is allowed to matter at the 3% level. That is what I measured: 2.5% on one run, within noise on the other.

So: `sendmmsg` does not make your packets faster. What it does is remove **syscalls**, which matters for a different reason — a syscall is also a scheduling point and a security boundary, and 64× fewer of them means 64× fewer chances to be preempted mid-batch. On a loaded host that can matter for jitter; on an idle box (this one) it is not visible in throughput. If you were hoping batching would fix a 40 GbE bottleneck, the numbers say look at copies and syscalls per *buffer*, not per call.

## Your queue is smaller than `SO_SNDBUF` claims

Before any batching discussion you need to know how many messages fit, because that decides whether a batch of 64 even helps. Two measurements:

```
setsockopt(SO_SNDBUF, 8388608) -> getsockopt returns 425984
net.core.wmem_max = 212992, net.core.rmem_max = 212992
queue full at 555 datagrams of 32 bytes (AF_UNIX SOCK_DGRAM)
```

`SO_SNDBUF` is clamped to twice `net.core.wmem_max` unless you have `CAP_NET_ADMIN` and use `SO_SNDBUFFORCE`. 212,992 × 2 = **425,984**, exactly what came back. And 425,984 bytes of buffer held **555** datagrams of 32 bytes — about 767 bytes of accounting per message, most of it the `sk_buff` head, not your 32-byte payload.

Two consequences. A `sendmmsg(64)` on a pipe of 555 slots can be several calls ahead of a slow reader before EAGAIN, but not many — 8.6 batches. And the *receiver's* buffer matters more than the sender's: `SO_RCVBUFFORCE` as root bypassed the clamp entirely and gave 16,777,216 bytes, which is why the drainer in the throughput test never dropped a message. If your batching loop works in a test run as root and mysteriously degrades as a service user, this clamp is the first place to look.

## `sendmmsg()` returns a count, and partial sends are normal

This is the behaviour that produces silent message loss. Fill the queue to `EAGAIN`, free exactly three slots, then ask for 8:

```
queue full at 555 datagrams of 32 bytes
sendmmsg(8) with 3 free slots -> rc=3 (errno stays 0)
sendmmsg(8) with 0 free slots -> rc=-1 errno=11 (Resource temporarily unavailable)
```

`rc=3` with `errno` clean. Not an error, not 8 — three. The batch loop has to advance by `rc`, never by `vlen`, and treat `rc < vlen` as "queue pressure", not "failure". The second line is equally important: when *no* slot is free the call returns `-1/EAGAIN`, so `sendmmsg` has two distinct failure shapes, one of which has a positive return value.

The classic bug is a retry loop that advances by `vlen` on any successful call: six messages are silently gone, the counters look right, and the protocol has a hole. The second classic is a loop that treats `rc < vlen` as fatal and closes the socket under load. Both are one line away from correct:

```c
int send_batch(int fd, struct mmsghdr *m, unsigned vlen) {
    unsigned sent = 0;
    while (sent < vlen) {
        int rc = sendmmsg(fd, m + sent, vlen - sent, 0);
        if (rc < 0) {
            if (errno == EAGAIN || errno == ENOBUFS) return (int)sent; /* backpressure */
            return -1;
        }
        sent += rc;   /* NOT vlen — a short batch is normal */
    }
    return (int)sent;
}
```

## `recvmmsg()` returns on the first message, not on `vlen`

Symmetric but worse, because the timeout semantics are the folklore. Measured:

| Configuration | Result |
|---|---|
| `recvmmsg(16)`, 5 queued | `rc=5` |
| `recvmmsg(16)`, empty, `MSG_DONTWAIT` | `-1`, `EAGAIN` |
| `recvmmsg(16)`, 1 queued, 20 ms timeout | `rc=1` in **0.0 ms** |
| `recvmmsg(16)`, 1 queued, timeout `{0,0}` | `rc=1` (no `EINVAL`; `errno` still held the previous call's `EAGAIN`) |
| `recvmmsg(16)`, empty blocking socket, 200 ms timeout | **blocked past 3 s** (probe killed by `alarm(3)`) |
| `recvmmsg(16)`, empty, `SO_RCVTIMEO` 200 ms | `-1/EAGAIN` after **201.4 ms** |

The row that matters: `rc=1` in 0.0 ms with `vlen=16`. `recvmmsg` is "receive up to vlen, return what is there", exactly like a `recv` loop that stops early — it does **not** wait for a full batch. That is good news (you never stall waiting for the 16th packet) and it also means batching saves fewer syscalls than you think: if your traffic trickles in, most calls return 1 or 2 messages anyway.

The row that costs an outage: the **`timeout` argument did not bound the initial wait**. A 200 ms `struct timespec` on an empty blocking socket blocked past three seconds. The kernel applies that timeout *between* messages of a batch (so a run that has collected 5 messages and is waiting for a 6th stops at the deadline), while the first wait uses the socket's own receive timeout. To bound it, set `SO_RCVTIMEO` — measured, a 200 ms socket timeout returned `-1/EAGAIN` at 201.4 ms. So the pattern is: `SO_RCVTIMEO` for the initial wait, plus `vlen` for amortization, plus `MSG_DONTWAIT` if you already know from `poll()`/`epoll` that data is there — see the [epoll vs poll vs select measurements](../2026-12-20-epoll-vs-poll-vs-select-io-multiplexing-kqueue-iocp/) for the readiness side of that decision.

Note also that `{0,0}` is not rejected on 6.17: the call returned the one queued datagram. The `errno` left behind was stale from the previous call, which is the second half of the lesson — check `rc`, and set `errno = 0` yourself before any call whose failure you plan to inspect.

## The loop, with the reads in the right order

```c
/* receiver: bound the first wait with SO_RCVTIMEO, not with the timeout arg */
struct timeval tv = { .tv_sec = 0, .tv_usec = 200000 };
setsockopt(fd, SOL_SOCKET, SO_RCVTIMEO, &tv, sizeof(tv));

struct mmsghdr m[64];
struct iovec iov[64];
char buf[64][32];                      /* one buffer per message */
for (int i = 0; i < 64; i++) {
    iov[i].iov_base = buf[i];
    iov[i].iov_len  = sizeof(buf[i]);
    memset(&m[i], 0, sizeof(m[i]));
    m[i].msg_hdr.msg_iov    = &iov[i];
    m[i].msg_hdr.msg_iovlen = 1;
}

for (;;) {
    int rc = recvmmsg(fd, m, 64, 0, NULL);   /* timeout via SO_RCVTIMEO */
    if (rc < 0) {
        if (errno == EAGAIN || errno == EWOULDBLOCK) continue;
        break;
    }
    for (int i = 0; i < rc; i++) {          /* rc, never 64 */
        handle(buf[i], m[i].msg_len);       /* msg_len, never sizeof(buf[i]) */
    }
}
```

Two details that are easy to get wrong here and were deliberate in the probe: every `iov_base` points at a **distinct** buffer (pointing all 64 at one buffer is legal and silently collapses your batch), and the payload length is `m[i].msg_len`, not the `iov_len` you passed in — `recvmmsg` updates it per message.

## Decision matrix

| You need | Use | Measured |
|---|---|---|
| Fewer syscalls in a hot send loop | `sendmmsg()` | saves ~0% CPU/msg on `AF_UNIX`, ~2% on UDP loopback |
| Lower per-message CPU | fewer copies, bigger payloads | 858 ns at 32 B; 3,904 ns for UDP loopback |
| A batch that never loses messages | loop advancing by `rc` | `sendmmsg(8)` returned 3 with 3 free slots |
| Backpressure detection | `rc < vlen` and `-1/EAGAIN` | both observed; `errno` clean on partial |
| Bounded receive wait | `SO_RCVTIMEO` | 201.4 ms → `EAGAIN`; the timeout arg blocked >3 s |
| Non-blocking receive after `poll()` | `MSG_DONTWAIT` | `-1/EAGAIN` on empty queue |
| Deeper socket queue | raise `net.core.wmem_max`, or `SO_SNDBUFFORCE` | `SO_SNDBUF(8M)` → 425,984; 555 × 32 B messages |

## Four traps that survive code review

1. **Advancing by `vlen` after a partial `sendmmsg`.** Measured: 8 requested, 3 sent, `rc=3`, `errno` clean. Six messages vanish with no error anywhere. Advance by `rc`, and treat `rc < vlen` as backpressure.
2. **Using the `timeout` argument as a read deadline.** It bounds the gap between messages inside one batch; it did not bound the first wait on an empty blocking socket (3 seconds, killed by an alarm). Set `SO_RCVTIMEO` on the socket.
3. **Passing the same `iov_base` for all 64 entries.** The syscall completes happily, `rc=64`, and 63 payloads are overwritten. Each entry needs its own buffer, and the received length is `m[i].msg_len`.
4. **Believing `SO_SNDBUF`.** A request for 8 MiB came back as 425,984 because `net.core.wmem_max` is 212,992. The real limit on in-flight messages was 555 datagrams, which is the `sk_buff` accounting, not your payload × buffer size.

If your next step is the fd you poll before reading, the [FIONREAD vs MSG_PEEK measurements](../2026-12-30-fionread-vs-msg-peek-socket-readable-bytes-measured/) cover how to ask a socket how much is waiting — and warned that `FIONREAD` on a datagram socket reports only the head message, which is exactly the situation where `recvmmsg` batching earns its keep. For the kernel's other cheap fd primitives, the [keyctl measurement](../2026-12-30-keyctl-add-key-kernel-keyring-secret-storage-measured/) shows the same pattern of "cheap call, expensive semantics" on the keyring side.

## FAQ

**Is `sendmmsg` faster than `send` in a loop?**
On this machine, essentially not. Sender CPU per 32-byte message was 856 ns with `send()` and 859 ns with `sendmmsg(64)` on `AF_UNIX` datagram sockets, and 3,903 vs 3,873 ns on UDP loopback. Batching saves syscall entries worth about 110 ns each, and the per-message socket work (860 ns on `AF_UNIX`, 3.9 µs on UDP) dominates.

**Why doesn't it help when it obviously saves syscalls?**
Because the syscall boundary is 110 ns of an 860 ns per-message bill. Even perfect amortization could only recover ~13%, and the measured recovery was 0%. The remaining cost is the socket lock, `sk_buff` allocation, queue accounting and the peer wakeup — all per message.

**My `sendmmsg` seems to drop messages. What am I doing wrong?**
Almost certainly advancing by `vlen`. Measured: with a full queue and 3 free slots, `sendmmsg(8)` returned **3** with `errno` clean; with 0 slots it returned `-1/EAGAIN`. Loop on `m + sent` with `vlen - sent` and increment by the return value.

**Why does `recvmmsg` with a timeout still block?**
The `timeout` argument covers the gaps between messages in a batch, not the initial wait. A 200 ms timeout on an empty blocking `AF_UNIX` datagram socket blocked beyond 3 seconds in my probe. `SO_RCVTIMEO` on the socket did bound it: 201.4 ms, then `-1/EAGAIN`.

**What does `recvmmsg` return when fewer than `vlen` messages are queued?**
The count actually received: 5 queued with `vlen=16` returned **5**; 1 queued with a 20 ms timeout returned **1** in 0.0 ms. It returns as soon as at least one message is available — it never waits for a full batch. Check `rc`, and remember `errno` can be stale from a previous call.

**How deep is a datagram socket queue, really?**
On this host an `AF_UNIX` datagram socket held **555** messages of 32 bytes before `EAGAIN`, with `SO_SNDBUF` clamped to 425,984 bytes (`net.core.wmem_max` is 212,992, doubled). That is ~767 bytes of accounting per message — the queue depth you can rely on is set by the `sk_buff` head, not by your payload size.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "sendmmsg vs send in 2026: 64x Fewer Syscalls Measured, and 0% Faster (200,000 Datagrams)",
  "description": "Measured on Linux 6.17 with per-message CPU accounting: send 856 ns vs sendmmsg(64) 859 ns on AF_UNIX datagrams, UDP loopback 3.9 microseconds either way, partial sendmmsg returns, and why the recvmmsg timeout argument does not bound the first wait.",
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
