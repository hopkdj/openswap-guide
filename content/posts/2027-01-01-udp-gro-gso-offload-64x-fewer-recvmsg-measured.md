---
title: "UDP_GRO in 2026: 64× Fewer recvmsg() Calls on the Same 1.6 MB — and Zero Benefit Without UDP_SEGMENT"
date: "2027-01-01"
tags: ["linux-kernel", "syscalls", "sockets", "benchmarks", "networking", "udp"]
draft: false
cover: "/img/screenshots/linux-udp-gro-gso-offload-tux.jpg"
---

You set `UDP_GRO=1` on your receive socket, restart the service, and the packet rate does not move. You send the same 128-byte datagrams, you call `recvmsg()` in the same loop, you still make **12,800 syscalls for 1.6 MB** of traffic. Nothing is broken: `UDP_GRO` on the receiver **cannot coalesce anything the sender did not tag**. In a 200-round test on this box, 200 plain 128-byte datagrams into a GRO-enabled socket still produced **200 separate `recvmsg()` calls**.

Flip one thing on the *sending* side — send the batch with `UDP_SEGMENT` (GSO) instead of a `send()` loop — and the same 1.6 MB arrives in **200 `recvmsg()` calls instead of 12,800**, with receive time dropping from **26.5 ms to 0.67 ms**. The offload is a two-sided contract, and almost every write-up that tells you to "enable UDP GRO" leaves out the half that does the work.

Measured on this box: 16 vCPU Ryzen 7 7840HS, Linux 6.17.0-14-generic, glibc 2.39, loopback (`lo`, MTU 65536). Each round sends 64 segments of 128 bytes (8,192 B), 200 rounds per configuration, 1.6 MB total, receiver draining until the round's bytes are accounted for so nothing is dropped and nothing is timed while idle.

**TL;DR:** `UDP_SEGMENT` (send side) is the half that matters — it turns 64 `send()` calls into **1 `sendmsg()`**. `UDP_GRO` (receive side) turns those 64 datagrams back into **1 `recvmsg()`** carrying an 8,192-byte buffer and a `cmsg` telling you the segment size was 128. Both together: **40× faster receive, 51× faster send** on 8 KB rounds. Neither alone does anything for the other side. And if your protocol treats one datagram as one message, GRO will silently hand you 64 messages in one buffer — you must re-split by `gso_size`.

## The four configurations, measured

| Send path | Receive path | `send`/`sendmsg` calls | `recvmsg` calls | Send time (1.6 MB) | Recv time (1.6 MB) | Largest `recvmsg` return |
|---|---|---|---|---|---|---|
| 64 × `send()` | plain `recvmsg()` | **12,800** | **12,800** | 44.74 ms | **28.01 ms** | 128 B |
| 64 × `send()` | `UDP_GRO=1` | **12,800** | **12,800** | 43.86 ms | 26.27 ms | 128 B |
| `sendmsg()` + `UDP_SEGMENT` | plain `recvmsg()` | **200** | **12,800** | 5.59 ms | 26.54 ms | 128 B |
| `sendmsg()` + `UDP_SEGMENT` | `UDP_GRO=1` | **200** | **200** | **0.87 ms** | **0.67 ms** | **8,192 B** |

Read rows 1 and 2 together. Turning on GRO changed the receive cost by **6%** (28.01 → 26.27 ms) and the call count by **0%**. That 6% is noise — the second row did the same work as the first. Now read rows 3 and 4: with the sender tagging segments, the receiver's GRO socket collapses 12,800 datagrams into 200 buffers of 8,192 B, and the time falls **by a factor of 40** (26.54 → 0.67 ms).

Per round, 8,192 bytes: plain/plain costs **224 µs to send and 140 µs to receive**; GSO+GRO costs **4 µs to send and 3 µs to receive**. The syscall counts fall 64× and the *time* falls 50×, which is the difference between this and every "batching" trick that only reduces the call count.

Row 3 is the one that surprises people: GSO on the sender with a plain receiver is a **send-side win only** — the kernel on the receiving side still has to materialise 64 separate datagrams, so `recvmsg()` is called 12,800 times and costs the same 26.5 ms. You can adopt GSO for your own egress reduce and get nothing on a peer that does not use GRO.

## Decision matrix

| Situation | Do this | Why |
|---|---|---|
| High-rate UDP telemetry, logs, metrics: many small datagrams, one reader | `UDP_SEGMENT` on the sender **and** `UDP_GRO` on the receiver | 64× fewer syscalls on both ends, 40× less receive time on this rig |
| You only control the sender | `UDP_SEGMENT` | Cuts your `send` calls 64× and your send time 8×; the peer gets 64 normal datagrams if it does not use GRO |
| You only control the receiver | Nothing you can enable | Measured: 200 plain datagrams → 200 `recvmsg()` calls with `UDP_GRO=1`. GRO needs the sender's tags |
| Protocol where one datagram = one message (QUIC-style, custom RPC) | GRO **plus** a re-split loop on `gso_size` | Otherwise you read 64 messages as one 8,192-byte message |
| You need one message per `recvmsg()` and no re-splitting | Skip GRO, keep GSO | You keep the send-side win and the message boundary guarantee |
| You wanted a fix for a slow 4-quadrant `recvmsg()` loop, not a syscall problem | Profile first | If per-message kernel work dominates, [batching calls on their own does nothing](../2026-12-30-sendmmsg-recvmmsg-vs-send-recv-batching-measured/) |

## Why this works when `sendmmsg()` did not

A previous measurement on this same box found that `sendmmsg(64)` cut syscalls 64× and improved sender CPU per message by **±2%, sign inconsistent** (858 ns vs 859 ns on `AF_UNIX`, 3,903 vs 3,873 ns on UDP loopback). The conclusion there was that the syscall boundary — 110 ns of `getpid()` floor inside an 858 ns per-message bill — is not where the time goes. Every message still gets its own `sk_buff`, its own socket lock, its own queue accounting.

GSO is not that. `UDP_SEGMENT` asks the kernel to build **one large skb** and carry 64 logical datagrams inside it, segmented only at the last possible moment (or, on loopback, never — the receiver gets the large skb and, with `UDP_GRO`, keeps it as a unit). The per-message kernel work is amortised, not just the syscall entry. That is why 64× fewer calls here becomes 50× less time instead of 0%.

Two consequences worth stating plainly:

- **GRO does nothing without GSO tags.** The kernel's UDP GRO path keys off the `gso_size` metadata attached to the skb by the sender. Plain `send()` creates skbs with no such metadata. I verified this twice: 200 plain 128-byte datagrams into a `UDP_GRO=1` socket produced exactly 200 `recvmsg()` calls and 25,600 bytes.
- **Coalescing does not span batches.** Sending 8 consecutive GSO super-packets of 8,192 B with no handshake between them produced exactly **8 `recvmsg()` calls of 8,192 B each**. GRO merges the 64 segments inside one super-packet; it does not merge two super-packets into a 64 KB read. If you were hoping for "one 64 KB read per batch of batches", that is not what you get.

## The send side: `UDP_SEGMENT`

```python
import socket, struct

SOL_UDP, UDP_SEGMENT, UDP_GRO = 17, 103, 104

tx = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
tx.connect(("127.0.0.1", 9000))

batch = b"x" * (128 * 64)          # 64 logical datagrams of 128 B, one buffer
tx.sendmsg([batch], [(SOL_UDP, UDP_SEGMENT, struct.pack("H", 128))])
# 1 syscall, 64 datagrams on the wire
```

The `cmsg` payload is a `uint16_t` segment size. The kernel splits `batch` into `len(batch) / gso_size` datagrams, each carrying the same UDP header and source port — a receiver without GRO sees 64 ordinary datagrams, which is why this is safe to deploy unilaterally.

The limits are real, and they are not all documented in one place. Measured here on 6.17:

| Attempt | Result | Interpretation |
|---|---|---|
| 128 segments × 128 B (16,384 B) | **OK** | 128 segments is accepted |
| 129 segments × 128 B (16,512 B) | **EINVAL** | The hard cap is **128 segments per `sendmsg`**, independent of byte count |
| 48 segments × 512 B (24,576 B) | **OK** | Segments, not bytes, is the limit — 24,576 B passes when it is 48 segments |
| 46 × 1,400 B (64,400 B) | **OK** | Largest real-world batch size that fits |
| 47 × 1,400 B (65,800 B) | **EMSGSIZE** | Datagram-size ceiling, not a segment-count ceiling |
| `gso_size=65,507`, 1 segment | **OK** | The classic UDP payload maximum |
| `gso_size=65,508` or 65,535 | **EMSGSIZE** | 65,507 B is the real edge |
| `gso_size=0` | **OK, 1 datagram** | Zero disables segmentation — one `sendmsg`, one datagram, no error |

The 128-segment cap is the one that bites in practice: a naive `batch = payload[i:i+1400]` loop over a 1 MB write will want 749 segments and fail with `EINVAL`, which reads like "this kernel does not support GSO" rather than "chunk your batches". Chunk to ≤128 segments and ≤65,507 bytes and it works.

## The receive side: `UDP_GRO`

```python
rx = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
rx.setsockopt(SOL_UDP, UDP_GRO, 1)      # opt in to super-datagrams
rx.bind(("127.0.0.1", 9000))

buf = 70000          # must exceed the largest super-packet you will receive
while True:
    data, anc, flags, addr = rx.recvmsg(buf, socket.CMSG_SPACE(64))
    gso = 0
    for level, typ, val in anc:
        if level == SOL_UDP and typ == UDP_GRO and len(val) >= 2:
            gso = struct.unpack("H", val[:2])[0]
    # gso == 0 -> ordinary datagram; gso == 128 -> data holds 128 // 128 messages
```

Verified on this box: the ancillary message is level **17** (`SOL_UDP`), type **104** (`UDP_GRO`), and its `uint16_t` value was exactly **128** — the `gso_size` the sender used. `UDP_GRO` has been in the kernel since **Linux 5.0** (the `udp(7)` man page carries the "since Linux 5.0" annotation), so it is present everywhere you are likely to deploy.

**Message boundaries are the trap.** With `UDP_GRO=1`, one `recvmsg()` returns a buffer containing up to 64 of the sender's datagrams. If your protocol encodes "one datagram = one record" — and most UDP protocols do — you have just turned 64 records into one. You must loop `for off in range(0, len(data), gso)` when `gso` is non-zero, and treat a `gso` of 0 as a normal datagram. Any code that does `msgpack.unpackb(data)` on the raw buffer will fail intermittently, and only under load, which is the worst possible time.

**Buffer size is the second trap.** `recvmsg(1024, ..., MSG_TRUNC)` on an 8,192-byte super-packet returned **1,024 bytes with `MSG_TRUNC` set** — the rest is gone, silently if you do not check `flags`. Size your receive buffer for `65,507 + headers` (that is why the snippet asks for 70,000) and check `MSG_TRUNC` before trusting `len(data)`. GRO turned a 128-byte-buffer design into a 64 KB-buffer requirement.

### Latency, not just throughput

Round-trip for one 8,192-byte batch, measured as "first byte of send to last byte drained", 500 samples:

| Path | p50 | p99 |
|---|---|---|
| plain send / plain recv | **331.7 µs** | 669.8 µs |
| plain send / GRO recv | 335.4 µs | 701.4 µs |
| GSO send / plain recv | **140.9 µs** | 383.4 µs |
| GSO send / GRO recv | **6.5 µs** | 19.6 µs |

Again: 335 µs with GRO alone versus 331 µs without it — enabling GRO on the receiver of a plain sender buys literally nothing, and the p99 is 5% *worse*. With both sides cooperating the round trip is **51× shorter**. GRO did not add latency here; the super-packet is delivered whole, so there is no "wait for the coalescing window" penalty to pay on loopback.

## Throughput arithmetic

The GSO+GRO path moved 1.6 MB of payload in **0.67 ms of receive time** and **0.87 ms of send time**. That is **2.4 GB/s** of receive processing for a stream of 128-byte messages — and it is the *syscall* path doing it, no `sendfile`, no `splice`, no zero-copy tricks. For comparison, the plain path moved the same 1.6 MB in 28.01 ms of receive time, which is 57 MB/s.

The useful way to think about it: at 128 bytes per datagram, 1.6 MB is 12,800 messages, and the plain path spends **2.2 µs per message**. The GSO+GRO path spends **52 ns per message** — roughly the cost of one `getpid()`. You are no longer paying per-message kernel cost at all; you are paying per-batch.

## Pitfalls

1. **`UDP_GRO` on the receiver is useless without `UDP_SEGMENT` on the sender.** This is the headline result: 12,800 → 12,800 calls. Check your sender before you touch your receiver.
2. **128 segments per `sendmsg`, 65,507 bytes per `sendmsg`.** Exceeding either gives `EINVAL` (segments) or `EMSGSIZE` (bytes) — different errnos, both look like "not supported". Chunk your batches to 128 × 1,400 or fewer.
3. **GRO destroys datagram boundaries.** `recvmsg()` can return 64 messages in one buffer with a `cmsg` of 128. Re-split on `gso_size`, or do not enable GRO.
4. **`MSG_TRUNC` is silent data loss.** An 8,192-byte super-packet into a 1,024-byte buffer returned 1,024 bytes plus `MSG_TRUNC`. Size buffers for 65,507 B and check the flag.
5. **No coalescing across super-packets.** Eight consecutive GSO sends produced eight `recvmsg()` calls. Do not design a protocol that expects a 64 KB read to be assembled from multiple batches.
6. **`gso_size=0` is accepted and disables segmentation.** If you compute the segment size from a variable and it lands on 0, you get one big datagram instead of 64 small ones, with no error and no warning — and the receiver sees a 64 KB message from a sender that thought it was sending 128-byte ones.
7. **Counters look wrong after you enable GRO.** A metrics pipeline that increments "datagrams received" once per `recvmsg()` will under-report by up to 64×. Derive message counts from `(len(data) // gso)` or the `gso` field, not from call counts.

## Related measurements on the same socket path

If you are optimising a receive loop, these three measure the neighbours of this syscall. [sendmmsg vs send](../2026-12-30-sendmmsg-recvmmsg-vs-send-recv-batching-measured/) establishes that syscall-count reduction alone is worth ~0% per message — which is exactly why GSO/GRO, which reduces per-message kernel work, is a different animal. [FIONREAD vs MSG_PEEK](../2026-12-30-fionread-vs-msg-peek-socket-readable-bytes-measured/) covers how to ask a socket "how much is queued" without consuming it, the question that comes up the moment you start batching reads. And if you decide to bypass the socket layer entirely, [AF_PACKET TPacket v3 vs v2 vs recvmsg](../2026-12-29-af-packet-tpacket-v3-vs-tpacket-v2-vs-recvmsg-packet-capture-measured/) measures the capture path where a ring buffer replaces `recvmsg()` altogether.

## FAQ

**Does `UDP_GRO` work without changing the sender?**
No. Measured twice: 200 plain 128-byte datagrams into a `UDP_GRO=1` socket produced 200 `recvmsg()` calls, and the full 1.6 MB plain-send run went from 28.01 ms to 26.27 ms — noise. GRO keys off the `gso_size` metadata that only `UDP_SEGMENT` attaches.

**How many segments can one `UDP_SEGMENT` `sendmsg()` carry?**
128. 128 × 128 B was accepted, 129 × 128 B returned `EINVAL`, while 48 × 512 B (24,576 B) was accepted — so the limit is the segment count, not the byte count. The byte ceiling is separate: 65,507 B works, 65,508 B returns `EMSGSIZE`.

**Do I lose datagram boundaries when I enable `UDP_GRO`?**
Yes, unless you handle it. One `recvmsg()` can return up to 64 of the sender's datagrams in a single buffer, with an ancillary message (level 17, type 104) carrying the segment size. Split on that value, and treat `gso == 0` as a normal datagram.

**Is `UDP_GRO` slower for latency?**
Not in this test: p50 round trip was 335.4 µs with GRO on a plain sender vs 331.7 µs without, and 6.5 µs with GSO+GSO on both sides. The latency win comes from the sender's segmentation reducing syscalls, not from GRO itself.

**What does the receiver actually see in the `cmsg`?**
`SOL_UDP` (17) as the level, `UDP_GRO` (104) as the type, and a `uint16_t` equal to the sender's `gso_size` — 128 in my test. `len(data)` divided by that value is the number of logical datagrams in the buffer (8,192 / 128 = 64).

**Since when is this available?**
`UDP_GRO` has been in mainline since Linux 5.0 per the `udp(7)` man page; `UDP_SEGMENT` landed earlier. The behaviour described here — including the 128-segment `EINVAL` — was measured on 6.17.0-14-generic.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "UDP_GRO in 2026: 64× Fewer recvmsg() Calls on the Same 1.6 MB — and Zero Benefit Without UDP_SEGMENT",
  "description": "Measured on Linux 6.17: UDP_GRO alone coalesces nothing (12,800 recvmsg calls stay 12,800), UDP_SEGMENT on the sender plus UDP_GRO on the receiver cuts calls to 200 and receive time from 28.01 ms to 0.67 ms, plus the 128-segment EINVAL limit, the 65,507-byte ceiling, and the cmsg format.",
  "datePublished": "2027-01-01",
  "dateModified": "2027-01-01",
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
