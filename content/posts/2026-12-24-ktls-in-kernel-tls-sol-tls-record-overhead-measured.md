---
title: "kTLS in 2026: In-Kernel TLS Measured at 2.0 GB/s (and the setsockopt Bug That Fakes Success)"
date: "2026-12-24"
tags: ["ktls", "tls", "linux-kernel", "networking", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-ktls-sol-tls-record-layer.jpg"
---

Every TLS-terminating proxy on a busy box burns CPU in exactly two places: the handshake, which happens once per connection, and the record layer, which happens once per 16 KiB of traffic. `kTLS` — the Linux kernel's in-kernel TLS record layer — is supposed to take the second one off the table. On a 16-core host running kernel `6.17.0-14-generic`, pushing 256 MiB over loopback, the numbers are blunt: **plain `send()` runs at 3.4–3.6 GB/s, kTLS TX runs at 2.0 GB/s** — in-kernel encryption is **42% slower** than plaintext on the same socket. With `sendfile()` the gap widens to **5.9 GB/s plain vs 1.9 GB/s encrypted**.

So why does anyone ship it? Because the point was never raw throughput on loopback. It is where the CPU goes, who owns the buffer, and whether the NIC can do the crypto. This article gives you the real measurements, the exact `setsockopt` sequence, the errno table, and the one trap that will make you publish a benchmark of unencrypted traffic while every return code says `0`.

## TL;DR

- **kTLS costs throughput, not latency, on loopback:** −42% on `send()`, −67% on `sendfile()`. It pays you back in CPU accounting, zero-copy paths and hardware offload, not in GB/s.
- **The option level is `SOL_TLS` = 282**, which is defined in *neither* glibc's `<sys/socket.h>` nor the shipped `<linux/tls.h>`. Pass `SOL_TCP` instead and `TLS_TX` (value 1) silently becomes `TCP_NODELAY` — `setsockopt` returns **0** and the socket stays in plaintext.
- **Prove encryption from the wire, never from `rc == 0`.** Plaintext payload `41 41 41 41 41`; after the fix the first bytes are `17 03 03 00 7c`, i.e. TLS 1.2 application data.
- **Records cost exactly 29 bytes of overhead** (5 B header + 8 B explicit IV + 16 B GCM tag). 50 × 100 B writes produced 6,450 bytes on the wire.
- **Small writes are where kTLS hurts most:** 100,000 × 100 B took 53.2 ms plain (**532 ns/send**) vs 286.5 ms with kTLS (**2,865 ns/send**) — 5.4×.
- **You cannot turn kTLS RX on after TX on the same socket** — `setsockopt` returns `EBUSY`.

## kTLS vs plain sockets vs userspace crypto: the measured table

All figures below: 256 MiB single stream, loopback `127.0.0.1`, TLS 1.2, `AES-128-GCM`, two runs each, kernel 6.17.0-14-generic, glibc 2.39, gcc 13.3.

| Path | Time (256 MiB) | Throughput | vs plain |
|---|---|---|---|
| `send()` 64 KiB, plaintext | 75.6 / 77.8 ms | **3.4–3.6 GB/s** | baseline |
| `send()` 64 KiB, kTLS TX | 130.2 / 131.5 ms | **2.0 GB/s** | −42% |
| `sendfile()` 1 MiB, plaintext | 45.8 / 48.3 ms | **5.6–5.9 GB/s** | +65% |
| `sendfile()` 1 MiB, kTLS | 142.5 / 144.6 ms | 1.9 GB/s | −67% |
| `sendfile()` kTLS + `TLS_TX_ZEROCOPY_RO=1` | 142.5 / 144.3 ms | 1.9 GB/s | no change |
| `send()` 64 KiB, kTLS TX+RX | 152.5 / 155.4 ms | 1.7 GB/s | −53% |

Two reference points matter for the "why bother" argument. First, the zero-copy read-only hint (`TLS_TX_ZEROCOPY_RO`) bought **nothing** in this setup — 142.5 vs 142.5 ms is noise, because loopback `sendfile()` already had the pages pinned. Second, `openssl speed -evp aes-128-gcm -seconds 2` on the same box reports **14,708,088k = 14.7 GB/s** at 16 KiB blocks. Userspace AES-GCM on this CPU runs at roughly **7× the kTLS TX rate**. The kernel path is not a speed feature; it is a CPU-attribution and offload feature.

## Decision matrix: when kTLS is the right answer

| Use case | Recommendation | Why |
|---|---|---|
| Terminating TLS in `nginx`/`HAProxy` at 10 GbE | Enable kTLS **only** with NIC offload (`ethtool -k` shows `tls-hw-tx-offload: on`) | The win is the crypto moving to the NIC, not the kernel |
| `sendfile()`-heavy static file serving | kTLS if you are CPU-bound on handshakes; measure the 1.9 GB/s ceiling first | Plain `sendfile` is 3× faster; only offload flips that |
| Millions of tiny TLS writes (telemetry, RPC) | **Do not** use kTLS | +2.3 µs per record, 5.4× measured penalty |
| Container egress with per-tenant CPU accounting | kTLS is a clean win | Crypto time shows up in the task's `cgroup` accounting, not a userspace daemon |
| Need TLS 1.3 with a hand-rolled probe | Not via this API | Installed headers have no `tls13_crypto_info_*`; a 36-byte struct with a 12-byte IV is rejected with `EINVAL` |
| You just want the fastest possible throughput | Userspace OpenSSL at 14.7 GB/s | kTLS TX tops out at 2.0 GB/s here |

## How kTLS actually hooks into a socket

kTLS is a TCP upper-layer protocol: you push the transport into "TLS mode" with `setsockopt(fd, IPPROTO_TCP, TCP_ULP, "tls", sizeof("tls"))`, then hand the kernel a key/IV/salt/sequence block and declare which direction you want. From that point on every `send()` or `sendfile()` on the socket emits TLS records; the application buffers plaintext and the payload that leaves the machine is ciphertext.

The order of operations is unforgiving. `TCP_ULP` on an unconnected TCP socket fails with errno 107 (`ENOTCONN`), and on an `AF_UNIX` socket with errno 95 (`EOPNOTSUPP`). Set it **after `connect()`**, or on the socket returned by `accept()`.

```c
#define _GNU_SOURCE
#include <sys/socket.h>
#include <netinet/tcp.h>
#include <linux/tls.h>
#include <string.h>
#include <stdio.h>

/* Not in glibc's <sys/socket.h>, not in <linux/tls.h>. Define it yourself. */
#ifndef SOL_TLS
#define SOL_TLS 282
#endif

int enable_ktls_tx(int fd, const unsigned char key[16], const unsigned char salt[4],
                   const unsigned char iv[8])
{
    if (setsockopt(fd, IPPROTO_TCP, TCP_ULP, "tls", sizeof("tls")) < 0) {
        perror("TCP_ULP");          /* EOPNOTSUPP on AF_UNIX, ENOTCONN before connect */
        return -1;
    }

    struct tls12_crypto_info_aes_gcm_128 ci;
    memset(&ci, 0, sizeof ci);
    ci.info.version     = TLS_1_2_VERSION;
    ci.info.cipher_type = TLS_CIPHER_AES_GCM_128;
    memcpy(ci.key,     key,  TLS_CIPHER_AES_GCM_128_KEY_SIZE);   /* 16 */
    memcpy(ci.iv,      iv,   TLS_CIPHER_AES_GCM_128_IV_SIZE);    /*  8 */
    memcpy(ci.salt,    salt, TLS_CIPHER_AES_GCM_128_SALT_SIZE);  /*  4 */
    memset(ci.rec_seq, 0,    TLS_CIPHER_AES_GCM_128_REC_SEQ_SIZE);

    /* Level SOL_TLS(282), NOT SOL_TCP. See the trap below. */
    if (setsockopt(fd, SOL_TLS, TLS_TX, &ci, sizeof ci) < 0) {
        perror("TLS_TX");
        return -1;
    }
    return 0;
}
```

Building the fixture is a one-liner on any distro with the kernel TLS module available:

```bash
modprobe tls                       # CONFIG_TLS=m; option 254, in-tree since 4.13
lsmod | grep -w tls
ethtool -k eth0 | grep -i tls      # tls-hw-tx-offload / tls-hw-rx-offload
```

## The trap: `SOL_TCP` makes `setsockopt` succeed and encrypt nothing

This is the single most expensive bug in the whole exercise, and it is worth internalising because it looks exactly like success:

- `setsockopt(fd, SOL_TCP, 1 /* TLS_TX */, &ci, 40)` returns **0**. Value 1 at level `IPPROTO_TCP` is `TCP_NODELAY`. The socket is not in TLS mode. The receiver read plaintext `41 41 41 41 41`.
- `setsockopt(fd, SOL_TCP, 2 /* TLS_RX */, &ci, 40)` returns **EINVAL (22)**, because value 2 at `IPPROTO_TCP` is `TCP_MAXSEG` and it rejects a 40-byte option buffer. That error reads like "kTLS RX is unsupported on this kernel". It is not — you are calling `TCP_MAXSEG`.

Ground truth is one command away, and you should always run it before trusting a benchmark:

```bash
sudo tcpdump -i lo -c 1 -X 'tcp port 9443'
# plaintext:  41 41 41 41 41 41 41 41  ...
# kTLS fixed: 17 03 03 00 7c  ...      <- handshake_done? no: TLS 1.2 application_data, len 124
```

The flip side of the same bug: a receiver loop bounded by the *payload* byte count deadlocks as soon as framing appears, because ciphertext is larger than plaintext (29 bytes per record). Loop until `recv()` returns 0.

## Record overhead and the small-write penalty

kTLS does not invent a new record format; it emits standard TLS 1.2 records with an explicit 8-byte IV and a 16-byte GCM tag on top of the 5-byte record header. Measured: 50 writes of 100 bytes produced **6,450 bytes on the wire** — exactly 29 B per record extra.

Per-call cost measured with 100,000 × 100 B writes:

| Mode | Total | Per `send()` |
|---|---|---|
| plaintext | 53.2 ms | **532 ns** |
| kTLS TX | 286.5 ms | **2,865 ns** |

That is **+2.3 µs per record**, a 5.4× per-call multiplier that disappears on bulk transfers and dominates anything message-shaped. If your workload is request/response at 200 bytes a message, kTLS will cost you more than the userspace library you were trying to displace.

## Error paths (all measured, not copied from docs)

| Call | Condition | Result |
|---|---|---|
| `TCP_ULP` on `AF_UNIX` | any | `EOPNOTSUPP` (95) |
| `TCP_ULP` before `connect()` | unconnected TCP | `ENOTCONN` (107) |
| `setsockopt(SOL_TCP, TLS_TX)` | wrong level | **rc=0, no encryption** |
| `setsockopt(SOL_TCP, TLS_RX)` | wrong level | `EINVAL` (22) |
| `TLS_RX` after `TLS_TX` | same socket | `EBUSY` (16) |
| `TLS_RX` with a 36-byte hand-rolled TLS 1.3 struct | 12-byte IV | `EINVAL` (22) |

The `EBUSY` case is the one that shapes application design: a kernel socket is TX-only or TX+RX, decided once. A full-duplex TLS server must either set both at the same moment or use two sockets.

## Where kTLS earns its place in production

The honest summary of the numbers is that kTLS loses on raw throughput and wins on accounting and offload. Three deployment notes worth internalising:

1. **Measure with `ethtool -k` before you measure with a benchmark.** Without `tls-hw-tx-offload: on`, the crypto runs in a single software `crypto_info` transform inside the sending task's context — 2.0 GB/s, 42% below plaintext, and the CPU user time lands on whoever called `send()`.
2. **Keep records big.** kTLS inherits TLS record semantics: a 100-byte `send()` is a 129-byte record. Coalesce writes into `writev()` or `sendfile()` before you blame the kernel.
3. **Do not mix it with splice-heavy pipelines.** `sendfile()` dropped from 5.9 GB/s to 1.9 GB/s, so a proxy that used to be memory-bandwidth-bound now has a crypto-shaped wall at the same point in the path.

If your real problem is sockets rather than crypto, the cost model of the accept path is a different measurement entirely — see our numbers on [SO_REUSEPORT vs SO_REUSEADDR balancing](../2026-12-20-so-reuseport-vs-so-reuseaddr-socket-load-balancing/) and the [epoll vs poll vs select cost table](../2026-12-20-epoll-vs-poll-vs-select-io-multiplexing-kqueue-iocp/). If what you actually want is to stop leaking the hostname in the handshake, that is [Encrypted Client Hello (RFC 9849)](../2026-12-21-encrypted-client-hello-ech-rfc9849-sni-privacy-deployment/), and if the traffic has to leave through a proxy that cannot see TLS at all, [MASQUE CONNECT-UDP](../2026-12-21-masque-connect-udp-connect-ip-usque-http3-tunnel-2026/) is the tunnel layer.

## FAQ

**Is kTLS faster than OpenSSL in userspace?**
No, not on this hardware. Measured userspace AES-128-GCM is 14.7 GB/s (`openssl speed`), and kTLS TX over loopback is 2.0 GB/s. kTLS wins when the NIC does the crypto, when you want the CPU time attributed to the sending task, or when you want `sendfile()` to emit ciphertext without copying through a userspace buffer.

**Why does `setsockopt` return 0 but nothing is encrypted?**
Because you passed `SOL_TCP` instead of `SOL_TLS`. Option 1 at `IPPROTO_TCP` is `TCP_NODELAY`, which succeeds and does nothing cryptographic. Always verify with `tcpdump` that the first payload byte is `0x17` (TLS application data) rather than your plaintext.

**Does kTLS support TLS 1.3?**
The kernel does, but the API in the installed headers does not expose it: there is no `tls13_crypto_info_*` struct, and a manually-built 36-byte structure with a 12-byte IV is rejected with `EINVAL`. For TLS 1.3 you need a newer userspace library that fills the kernel's TLS 1.3 structures, or you stay in userspace.

**Why is `TLS_TX_ZEROCOPY_RO` not making my `sendfile()` faster?**
Because it only removes a reference-counting/COW step on pages that are already page-cache pages. Measured 142.5 ms with the flag vs 142.5 ms without. It matters when the send buffer is a shared, writable mapping; loopback `sendfile()` is not that case.

**Can I enable TLS RX on a socket that already has TX enabled?**
No. The second call returns `EBUSY` (16). Enable both directions at the same time, or leave the receive side in userspace.

**What does kTLS actually save, in one sentence?**
One copy per record and one context switch per record, at the price of ~2.3 µs per record and a 42% bulk-throughput penalty in software-only mode.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "kTLS in 2026: In-Kernel TLS Measured at 2.0 GB/s (and the setsockopt Bug That Fakes Success)",
  "description": "Measured kTLS throughput on Linux 6.17: 2.0 GB/s vs 3.6 GB/s plaintext, 29 bytes of record overhead, and the SOL_TCP vs SOL_TLS trap that makes setsockopt succeed without encrypting anything.",
  "datePublished": "2026-12-24",
  "dateModified": "2026-12-24",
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
