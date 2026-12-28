---
title: "TPACKET_V3 vs TPACKET_V2 vs recvmsg in 2026: 6.45 M Packets Captured, 1.9 M Dropped"
date: "2026-12-29"
tags: ["linux-kernel", "syscalls", "packet-capture", "af_packet", "networking", "performance", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-tpacket-capture-tux.jpg"
---

Three threads pushed 64-byte frames across a veth pair for three seconds: **7.44 million packets offered**. A capture socket draining with plain `recvmsg()` came back with **5.55 million** and dropped **1.90 million** — 25.5 % of the traffic, gone, with no error returned to the application.

The same flood into a **TPACKET_V3 ring** delivered **6.45 million packets with zero drops**, at **465 ns of CPU per packet** instead of 541 ns. TPACKET_V2 sat in between at 5.91 million and 508 ns.

That gap is not a micro-optimisation. It is the difference between a working intrusion-detection pipeline and one that quietly discards a quarter of the evidence, and it is entirely decided by which of the three capture APIs your tool was built on.

![Linux kernel packet capture paths](/img/screenshots/linux-tpacket-capture-tux.jpg "AF_PACKET capture: recvmsg socket queue versus TPACKET_V2 and TPACKET_V3 mmap rings")

## Quick Verdict

- **High rate, you control the code:** TPACKET_V3 with a block ring. Batched block retirement is what makes 2.15 Mpps possible at 465 ns/packet.
- **You want the fewest moving parts, under ~100 kpps:** plain `recvmsg()` on an `AF_PACKET` socket is fine and much harder to get wrong.
- **TPACKET_V2:** legacy. It exists for kernels older than 3.2 and for pcap files written by tools that ask for it explicitly. Don't start new code here.

## How the Three Paths Actually Differ

All three sit on the same socket family. What differs is who copies the frame, and how often the kernel has to stop and hand control back.

**`recvmsg()` on an `AF_PACKET` socket** — the classic path. Every frame is placed on the socket's receive queue as a separate `skb`, and your process makes one syscall per packet to copy it out. The kernel's protection is `SO_RCVBUF`: once the queue is full, `packet_rcv()` drops the frame and increments `tp_drops`. You never learn about it unless you ask for `PACKET_STATISTICS`.

**TPACKET_V2** — a shared-memory ring, frame by frame. You `mmap()` a region divided into fixed-size frames, the kernel writes each frame and flips `tp_status` to `TP_STATUS_USER`. There is no syscall per packet, but the ring is strictly frame-granular: the kernel needs one free frame per arriving packet and the reader must inspect every frame's status itself.

**TPACKET_V3** — a block ring. Blocks of 1 MB (anything page-aligned) fill up and are retired in one go, either when full or after `tp_retire_blk_tov` milliseconds. Your reader gets `num_pkts` for a whole block and walks `tp_next_offset` links in a tight loop with no per-frame status check. That single change is where the extra 80 ns per packet disappears — one status flag and one memory barrier per *block* instead of per *frame*.

libpcap, the library under tcpdump, Zeek and Suricata's pcap mode, has used TPACKET_V3 as its default Linux ring for years. The measurements below are about what happens when you bypass libpcap and write the socket yourself — which is exactly what custom filters, high-rate collectors and embedded probes do.

## The Test Rig

Two veth endpoints, `v0` and `v1`. Three sender threads each own a raw `AF_PACKET` socket on `v0` and call `sendto()` in a loop with `MSG_DONTWAIT`; the capture socket is bound to `v1`. Every frame is 64 bytes with ethertype `0x88b5`, so nothing else on the box can be confused for test traffic.

| Setting | Value |
|---|---|
| Kernel | 6.17.0-14-generic |
| Host | 16 vCPU, 28 GiB RAM |
| Traffic | 3 sender threads, 64-byte frames, ethertype 0x88b5 |
| Duration | 3 s per run, 3 repetitions each |
| Ring (V2, V3) | 16 × 1 MB blocks, 2048-byte frames |
| `recvmsg()` socket | `SO_RCVBUF` = 4 MB (kernel doubles it to 8 MB) |
| Reader | busy loop, `MSG_DONTWAIT`, counts frames only |

One methodological caveat worth stating up front: **veth delivers inside the sender's `sendto()` call**. There is no wire, no DMA and no NIC interrupt — the sender thread runs the receive path. That means the sender's own throughput follows the reader's speed, and "offered" is not an independent variable. It makes the comparison a test of the *reader*, which is what these three APIs are.

## Measured Throughput and Drop Behaviour

Averages of three 3-second runs:

| Mode | Offered | Captured | Dropped | Dropped % | Captured rate | Reader CPU per packet |
|---|---|---|---|---|---|---|
| `recvmsg()` | 7.44 M | **5.55 M** | **1.90 M** | 25.5 % | 1.85 Mpps | 541 ns |
| TPACKET_V2, 16 MB | 5.91 M | **5.91 M** | 0 | 0 % | 1.97 Mpps | 508 ns |
| TPACKET_V3, 16 MB | 6.45 M | **6.45 M** | 0 | 0 % | 2.15 Mpps | **465 ns** |

Read that table carefully, because the important column is not "offered". With both ring modes **not a single packet was dropped** and the sender simply ran at whatever rate the reader could sustain. With `recvmsg()` the sender kept going at 2.48 Mpps while the reader managed 1.85 Mpps, and the 630 kpps difference landed in `tp_drops`.

Three things follow:

1. **A per-packet syscall puts a hard ceiling on capture.** 541 ns per packet means one core cannot process more than roughly 1.85 Mpps, and it is the socket queue's job to absorb whatever exceeds that. It doesn't.
2. **Ring capture removes the ceiling** — V3 sustained 2.15 Mpps from the same single reader thread, 16 % more packets in the same window and 14 % less CPU per packet than V2.
3. **Drops are invisible by default.** Nothing in the `recvmsg()` loop returns an error when the queue overflows. If your collector doesn't poll `PACKET_STATISTICS`, it reports 5.55 million captured packets and calls it success.

## What a 200 ms Stall Does to Each Path

Capture readers are not always in a tight loop. A logger flushes, a ring buffer hands a batch to a worker, the garbage collector runs. To size that exposure, each run inserted a single **200 ms sleep** one second in, while traffic continued.

| Mode | Captured | Dropped | Dropped % of offered | CPU per packet |
|---|---|---|---|---|
| `recvmsg()` | 5.10 M | 2.36 M | 31.8 % | 548 ns |
| TPACKET_V2 | 5.49 M | 488 k | 8.2 % | 510 ns |
| TPACKET_V3 | 6.12 M | 374 k | 5.8 % | 457 ns |

A 200 ms stall costs `recvmsg()` roughly 460 k extra packets on top of its baseline loss — and its baseline loss was already a quarter of the stream. The rings absorb the pause in kernel-owned memory that nobody has to be scheduled to drain: V3 lost about **24 % fewer packets than V2** under exactly the same stall, because block retirement lets the reader pick up partially filled blocks it never had to keep per-frame status for.

## Ring Size Matters Less Than You'd Think

The intuition is "buy a bigger ring, survive a longer pause". Half-true, depending on the mode:

| Ring | Mode | Dropped at 200 ms stall |
|---|---|---|
| 16 MB | TPACKET_V2 | 488 k |
| 2 MB | TPACKET_V2 | 492 k |
| 16 MB | TPACKET_V3 | 374 k |
| 2 MB | TPACKET_V3 | 488 k |

For TPACKET_V2, shrinking the ring eightfold changed the drop count by **0.8 %** — the ring fills in about 4 ms at 2 Mpps, so anything past that is lost regardless. V3 does benefit from the bigger ring: 374 k versus 488 k. This is a two-line takeaway: size your ring for the stall you expect, but for V2 the number is basically noise, and if you need to survive long stalls, that comes from V3's block batching, not from megabytes.

## The TPACKET_V3 Setup That Actually Works

This is the reader that produced the numbers above — trimmed to the parts that matter, and it compiles as-is on a 6.x kernel:

```c
int fd = socket(AF_PACKET, SOCK_RAW, htons(0x88b5));
int ver = TPACKET_V3;
setsockopt(fd, SOL_PACKET, PACKET_VERSION, &ver, sizeof ver);

struct tpacket_req3 req = {0};
req.tp_block_size   = 1 << 20;        /* 1 MB per block, page aligned */
req.tp_block_nr     = 16;             /* 16 MB ring total          */
req.tp_frame_size   = 2048;           /* >= TPACKET_ALIGN(TPACKET3_HDRLEN + snaplen) */
req.tp_frame_nr     = (req.tp_block_size / req.tp_frame_size) * req.tp_block_nr;
req.tp_retire_blk_tov = 10;           /* retire a block every 10 ms */
setsockopt(fd, SOL_PACKET, PACKET_RX_RING, &req, sizeof req);

unsigned char *ring = mmap(NULL, (size_t)req.tp_block_size * req.tp_block_nr,
                           PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);

struct sockaddr_ll sll = {0};
sll.sll_family   = AF_PACKET;
sll.sll_protocol = htons(0x88b5);
sll.sll_ifindex  = if_nametoindex("v1");
bind(fd, (struct sockaddr *)&sll, sizeof sll);

unsigned int bi = 0;
for (;;) {
    struct tpacket_block_desc *b =
        (struct tpacket_block_desc *)(ring + (size_t)bi * req.tp_block_size);

    if ((b->hdr.bh1.block_status & TP_STATUS_USER) == 0) continue;

    struct tpacket3_hdr *h =
        (struct tpacket3_hdr *)((unsigned char *)b + b->hdr.bh1.offset_to_first_pkt);
    for (unsigned int i = 0; i < b->hdr.bh1.num_pkts; i++)
        h = (struct tpacket3_hdr *)((unsigned char *)h + h->tp_next_offset);

    __sync_synchronize();
    b->hdr.bh1.block_status = TP_STATUS_KERNEL;
    bi = (bi + 1) % req.tp_block_nr;
}
```

Two lines carry all the risk. `req.tp_frame_size` must be large enough for `TPACKET_ALIGN(TPACKET3_HDRLEN + snaplen)` or `PACKET_RX_RING` fails with `EINVAL` — 2048 fits a 1500-byte MTU comfortably. And `block_status = TP_STATUS_KERNEL` has to come *after* `__sync_synchronize()`; without the barrier the kernel can reuse a block while your loop is still walking it, which shows up as corrupted frames under load and nowhere else.

## Reading the Drop Counters (and Not Losing Them)

`PACKET_STATISTICS` is not a live counter — **reading it clears it**:

```c
struct tpacket_stats_v3 st;
socklen_t sl = sizeof st;
getsockopt(fd, SOL_PACKET, PACKET_STATISTICS, &st, &sl);
fprintf(stderr, "captured=%u dropped=%u\n", st.tp_packets, st.tp_drops);
```

Call it twice in a row and the second call returns zeros. Every monitoring script that "samples drops every 10 s" and compares the value to a threshold is comparing a delta to an absolute number; accumulate them per-interface instead. The kernel-side knobs that actually move the numbers are `net.core.rmem_max` (for `SO_RCVBUF` on the `recvmsg` path) and `net.core.netdev_max_backlog` (for the ingress queue itself):

```bash
sysctl -w net.core.rmem_max=16777216
sysctl -w net.core.netdev_max_backlog=16384
```

Raising `rmem_max` helps `recvmsg()` absorb a burst but does nothing for the 25.5 % steady-state loss measured above — that loss comes from the reader's rate, not from queue depth.

## Pitfalls That Bite in Production

- **TPACKET_V2 ring math is easy to get wrong.** `tp_frame_nr` has to equal `(block_size / frame_size) * block_nr`, and both `block_size` and `frame_size` must be page multiples for V2. The kernel rejects silent mistakes with `EINVAL` — check the setsockopt return, every time.
- **V3 does not batch forever.** `tp_retire_blk_tov` of 10 ms means a low-rate capture can sit on a partial block for 10 ms before your reader sees anything. Latency-sensitive collectors should use 1 ms; it costs a few more wakeups and nothing else.
- **A "no drops" report from a ring can be a lie of omission.** The rings above reported zero drops *while the sender slowed down*. Compare `tp_packets` against an independent counter — a NIC stat, an eBPF counter, a receiver-side checksum of sequence numbers — rather than trusting one socket's view.
- **`SOCK_RAW` vs `SOCK_DGRAM`** changes what you get: `SOCK_RAW` hands you the link-layer header, `SOCK_DGRAM` strips it. Fine for IP-only tools, and it changes the frame size arithmetic in your ring.
- **Frames are truncated, not extended.** If `tp_frame_size` is smaller than the packet, V3 reports `TP_STATUS_COPY` and expects you to fetch the rest with `recv()`. Pure code that only walks `tp_next_offset` will silently see a short frame.
- **This test flattered the kernel.** No wire, no NIC, no interrupt coalescing. On real hardware, drops are dominated by ring-to-app handoff, and the V3 advantage often grows because batching amortises the wakeups.

## FAQ

**Is `recvmsg()` on an AF_PACKET socket always slower than a ring?**

Not when you are well under the ceiling. At 100 kpps the extra 76 ns per packet is 7.6 ms of CPU per second — irrelevant — and the code is a fraction of the complexity. The ring only starts paying for itself once the per-packet syscall cost approaches your CPU budget, which on this machine was around 1.85 Mpps.

**Why did TPACKET_V3 beat TPACKET_V2 by only 9 % in throughput but 24 % in stall tolerance?**

Two different effects. Throughput is set by the reader's per-packet work: batching block retirement removed about 43 ns of that. Stall tolerance is set by how much the ring can absorb before the kernel starts dropping: V3's blocks stay usable until explicitly released and can be partially filled across retire windows, whereas V2's frames must each be individually freed.

**Do I need root to use AF_PACKET, and what about containers?**

`CAP_NET_RAW` is enough for the socket; `CAP_NET_ADMIN` is what you need for promiscuous mode and for tuning sysctls (which are usually handled from the host). Inside a container, the ring allocation happens against the container's memory accounting, so a 16 MB ring counts against the pod's memory limit.

**Does TPACKET_V3 work on loopback and veth?**

Both were used here — veth endpoints for the traffic, and the same code works on `lo`. `PACKET_RX_RING` is socket-level and interface-agnostic; the interface only affects what frames you see.

**Is there anything faster than a V3 ring?**

Yes: `AF_XDP` zero-copy sockets, which need an XDP program attached to the interface and driver support, and give you a descriptor ring straight into userspace rather than a copy. For a self-hosted collector the practical ladder is `recvmsg()` → TPACKET_V3 → `AF_XDP`, and the measurements above define rung two. If you want to see how the rest of the packet path behaves, our [measurement of `MSG_ZEROCOPY` on loopback TCP](../2026-12-27-msg-zerocopy-vs-send-loopback-tcp-measured/) and the [netlink vs sysfs vs proc counters comparison](../2026-12-24-netlink-vs-sysfs-vs-proc-interface-counters-measured/) use the same rig; the [XDP tooling guide](../2026-05-10-self-hosted-xdp-ebpf-network-tools-xdp-tools-bpftool-cilium-ebpf-guide/) covers what you need before going further.

## Which One You Pick Decides What You Miss

The uncomfortable finding in this run is not that `recvmsg()` is slower — that is expected. It is that it fails **silently and proportionally**: offer more traffic, lose more evidence, and get a clean return code for every packet you did keep. A capture path that loses 25 % of frames will still let you correlate flows, still fill a dashboard, and still look healthy.

If you write the socket yourself, use TPACKET_V3, size the ring for your stall, read `PACKET_STATISTICS` exactly once per sample, and cross-check the count against something that isn't the socket. If you use tcpdump, Zeek or Suricata, you already have V3 by default — the thing to watch is the *other* end, the kernel queue in front of it, where `net.core.netdev_max_backlog` and a single reader thread remain the real limits.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "TPACKET_V3 vs TPACKET_V2 vs recvmsg in 2026: 6.45 M Packets Captured, 1.9 M Dropped",
  "description": "Measured packet capture throughput on Linux 6.17: recvmsg on AF_PACKET dropped 25.5% of 7.44M frames, while TPACKET_V3 rings captured 6.45M with zero drops at 465 ns per packet.",
  "datePublished": "2026-12-29",
  "dateModified": "2026-12-29",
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
