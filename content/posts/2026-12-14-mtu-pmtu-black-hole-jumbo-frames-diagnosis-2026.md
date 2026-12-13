---
title: "Your Packets Vanish on Jumbo Frames: Diagnosing MTU and PMTU Black Holes in 2026"
date: "2026-12-14"
tags: ["networking", "linux", "troubleshooting", "docker"]
draft: false
description: "SSH hangs after the banner, small requests work and big POSTs die, jumbo frames break half your LAN. A complete 2026 guide to MTU, PMTU discovery, MSS clamping and tunnel overhead."
---

You enable jumbo frames on the storage VLAN, and suddenly the Proxmox host can ping the NAS but `rsync` stalls at 0% forever. Or your Docker container can fetch a 2 KB JSON file but hangs on every upload over 1.4 KB. Or SSH connects, prints the banner, then freezes and dies with "connection reset by peer" twenty seconds later.

All three are the same bug wearing different costumes: **the packet is bigger than one link in the path, the "fragmentation needed" message never arrives, and the connection black-holes silently.** No error in `dmesg`, no error in the app log — just a hang.

This guide covers how to prove it in under two minutes, what MTU every common encapsulation actually costs you, and the server-side safety nets that fix it permanently.

## TL;DR

- **Symptom is "small works, big hangs"** → assume PMTU black hole until proven otherwise. Test with `ping -M do -s <size>`.
- **Jumbo frames (MTU 9000) only work if every single hop agrees.** One 1500-MTU switch, VM interface, or VPN hop turns your storage network into a packet shredder.
- **Tunnels eat MTU.** WireGuard costs 60 bytes, VXLAN costs 50, IPsec up to 73, PPPoE 8. Set the inner interface explicitly instead of letting the kernel discover it the hard way.
- **The permanent fix is not "lower every MTU to 1400."** It is: correct MTU on tunnel interfaces + `tcp_mtu_probing=1` on Linux hosts + MSS clamping at the router for traffic you do not control.
- **Verify with `tracepath`, not `ping`.** `ping` shows you where the path breaks; `tracepath` prints the discovered PMTU per hop, which is what you actually want in a ticket.

## MTU costs per path type

The table below is the planning reference. "Payload" is the usable IP MTU on that interface; "TCP MSS" is what a client will advertise (`MTU − 40` for IPv4, `MTU − 60` for IPv6 — yes, IPv6 headers are 20 bytes bigger and that alone breaks tunnels that "worked fine on IPv4").

| Path / encapsulation | Header cost | Interface MTU to set | IPv4 TCP MSS | Notes |
|---|---|---|---|---|
| Plain Ethernet LAN | 0 | 1500 | 1460 | Baseline |
| Ethernet + 802.1Q VLAN tag | 4 | 1500 (tag is L2) | 1460 | Tag does not reduce IP MTU |
| PPPoE (DSL) | 8 | 1492 | 1452 | Classic 1492 rule |
| WireGuard | ~60 (IPv4 outer) | 1420 | 1380 | 1440 if outer is IPv6 + dual-stack |
| VXLAN (UDP 4789) | 50 | 1450 | 1410 | Plus underlay VLAN tags if any |
| IPsec ESP tunnel | 50–73 | 1400–1420 | 1360–1380 | Depends on cipher/auth combo |
| Docker bridge / default CNI | 0 on host | 1500, or 1450 with overlay | 1460 | Overlay networks need explicit MTU |
| Jumbo storage LAN | 0 | 9000 | 8960 | Every NIC, switch port and VM must agree |

**Do not set 9000 "because the NAS supports it."** Jumbo frames are an all-or-nothing L2 property. A single 1500-only device in the path means every 9 KB frame is dropped at that hop, and because the sender already committed to the frame size at L2, there is no ICMP message and no retransmission strategy that saves you — the TCP stream just crawls at whatever fragment survives or dies entirely.

## Decision matrix: match the symptom to the check

| What you see | Most likely cause | First command to run |
|---|---|---|
| SSH banner then freeze | PMTU black hole on the path | `ping -M do -s 1472 <host>` |
| `curl` GET works, large POST hangs | MSS too big for a tunnel hop | `tracepath <host>` |
| Container uploads >1.4 KB fail | Docker bridge MTU mismatch with VPN underlay | `ip link show docker0` |
| LAN `ping` works, `mount -t nfs` hangs | Jumbo frame mismatch on storage VLAN | `ping -M do -s 8972 <nas>` |
| HTTP/3 or QUIC fine, TCP stalls | UDP passes, ICMP blocked | `nstat -az \| grep -i frag` |
| Intermittent stalls only from one subnet | Asymmetric routing, one direction exceeds MTU | `tracepath` from *both* ends |
| Everything breaks after adding a VLAN | Trunk dropped MTU on the switch port | `ip -s link show <if>` |

## Step 1: prove the black hole in 60 seconds

The `-M do` flag sets the Don't Fragment bit, which is the whole trick — you are simulating what TCP does by default on modern stacks. The `-s` value is **payload only**, so it excludes the 8-byte ICMP header and the 20-byte IP header. That is why the classic maximum is 1472 and not 1500.

```bash
# Find the largest unfragmented payload that survives (IPv4)
ping -M do -s 1472 -c 2 10.20.0.5     # 1500-byte IP packet
ping -M do -s 1400 -c 2 10.20.0.5     # 1440-byte IP packet
ping -M do -s 8972 -c 2 10.20.0.10    # 9000-byte jumbo frame

# Binary search the real MTU without guessing
for s in 1472 1452 1422 1400 1372 1300; do
  if ping -M do -s $s -c 1 -W 1 10.20.0.5 >/dev/null 2>&1; then
    echo "OK   payload=$s  mtu=$((s+28))"; break
  else
    echo "FAIL payload=$s"
  fi
done
```

Then confirm *where* it breaks with `tracepath`, which uses the same PMTU machinery as the kernel and prints the discovered value per hop:

```bash
tracepath -n 10.20.0.5
#  1?: [LOCALHOST]  pmtu 1500
#  1:  192.168.1.1   0.412ms
#  2:  10.0.0.1      1.104ms  pmtu 1420   <-- tunnel starts here
#  3:  10.20.0.5     1.331ms  reached
```

If `tracepath` shows `pmtu 1500` while your 1472-byte pings fail, the ICMP "fragmentation needed" packets are being filtered — usually a cloud security group, a `DROP` rule in the FORWARD chain, or an ISP that thinks ICMP is optional. That is the definition of a black hole.

One command that tells you whether the kernel already noticed the problem:

```bash
nstat -az | grep -iE "IcmpInErrors|IcmpInDestUnreachs|IpExtInNoRoutes|TcpExtTCPLostRetransmit"
```

A climbing `IcmpInDestUnreachs` with stalled throughput means PMTU discovery *is* working. Flat counters plus stalls means messages are being dropped.

## Step 2: set MTU deliberately on every interface you own

Linux lets you change MTU live. Do it on the tunnel/overlay interface, not on the physical NIC, unless you genuinely control the whole L2 domain.

```bash
# Inspect current values
ip link show | grep -E "^[0-9]+:"
ip -d link show wg0 | grep -i mtu

# Set tunnel MTU explicitly (1420 for WireGuard over IPv4 underlay)
ip link set dev wg0 mtu 1420

# VXLAN: 1450 leaf MTU, and remember the underlay must carry 1500
ip link add vxlan100 type vxlan id 100 dev eth0 dstport 4789
ip link set dev vxlan100 mtu 1450

# Make it persistent for the WireGuard interface
```

```ini
# /etc/wireguard/wg0.conf — set MTU at creation time, it survives restarts
[Interface]
Address = 10.99.0.2/24
PrivateKey = <client-private-key>
MTU = 1420

[Peer]
PublicKey = <server-public-key>
Endpoint = vpn.example.com:51820
AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

WireGuard's own documentation recommends starting at 1420 and lowering to 1380 if the outer path is IPv6 or has additional encapsulation. The number is not a mystery — it is `1500 − 20 (outer IPv4) − 8 (UDP) − 32 (WireGuard data header + tag)`, rounded down to a safe multiple.

For Docker, the default bridge inherits the host MTU, which is exactly wrong when the host's real path is 1420:

```json
{
  "mtu": 1420,
  "default-address-pools": [
    { "base": "172.31.0.0/16", "size": 24 }
  ]
}
```

```bash
# /etc/docker/daemon.json above, then:
systemctl reload docker    # a reload is not enough for MTU — existing networks keep the old value
docker network inspect bridge --format '{{.Options}}'
```

Existing networks keep their old MTU after a reload. You have to `docker network rm` and recreate user-defined networks (or restart the daemon and recreate them) before the new value applies.

## Step 3: clamp MSS at the edge so you stop caring

Interface MTU only protects traffic that originates on the box you configured. The moment a client behind a different MTU talks to your service through a router, you need MSS clamping — rewriting the MSS option in the SYN so the sender never builds an oversized segment in the first place.

Modern nftables version (correct place is the **forward** chain, and it needs the route lookup):

```bash
nft add table inet mangle
nft 'add chain inet mangle forward { type filter hook forward priority mangle; policy accept; }'
nft add rule inet mangle forward tcp flags syn tcp option maxseg size set rt mtu
nft list chain inet mangle forward
```

Legacy iptables equivalent, still what most tutorials show:

```bash
iptables -t mangle -A FORWARD -p tcp --tcp-flags SYN,RST SYN -j TCPMSS --clamp-mss-to-pmtu
```

Two mistakes worth naming, because they are extremely common:

1. **Clamping in INPUT instead of FORWARD.** INPUT only sees traffic destined for the router itself. Traffic passing *through* it — the actual broken case — never hits that rule.
2. **Clamping to a hardcoded value like `--set-mss 1360`.** It works until the path changes. `--clamp-mss-to-pmtu` follows the route table and stays correct.

On Linux endpoints you cannot clamp (containers you do not control, appliances), enable PMTU probing so the kernel backfills lost ICMP messages on its own:

```bash
cat >> /etc/sysctl.d/99-mtu.conf <<'EOF'
net.ipv4.tcp_mtu_probing = 1
net.ipv4.tcp_base_mss = 1024
net.ipv4.route.min_pmtu = 552
EOF
sysctl --system
```

`tcp_mtu_probing=1` makes the kernel reduce the MSS and probe upward when it detects a stall. It is a rescue mechanism, not a fix — it costs throughput and only kicks in after a retransmission timeout. Use it as a safety net, not as your MTU policy.

## Step 4: verify the fix from both ends

```bash
# 1. Path MTU discovered correctly?
tracepath -n <peer>

# 2. Large transfers actually complete at expected speed?
iperf3 -c <peer> -t 20 -P 4

# 3. No silent retransmission storms?
ss -tin state established '( dport = :443 )' | grep -E "retrans|mss"

# 4. Jumbo frames on the storage VLAN: 8972 payload must pass end to end
ping -M do -s 8972 -c 3 <nas>
```

`ss -tin` is the underrated one: it prints the negotiated MSS and the retransmission counters for that exact socket. If `mss` shows 1460 on a connection to a host you know is behind a 1420 tunnel, clamping is not applied and you have found your bug without touching a single packet capture.

## Pitfalls worth the read

1. **`ping -s` is payload, not packet size.** `-s 1472` is a 1500-byte frame. People test `-s 1500`, see it fail, and conclude MTU is broken when their test was 28 bytes too big.
2. **GRO/LRO inflate what `ping` reports.** With generic receive offload, `ping -M do -s 1472` can "succeed" locally on a path that cannot carry it, because the NIC coalesces before the kernel sees it. Check with `ethtool -k eth0 | grep -E "generic-receive-offload|large-receive-offload"` and retest with offloads off if results look impossible.
3. **IPv6 has no in-flight fragmentation.** IPv6 routers never fragment; only the source may. The minimum link MTU is 1280, so a tunnel that collapses IPv6 below 1280 is simply broken, not slow. IPv6 also costs 20 more header bytes, which is why a tunnel that was fine on IPv4 fails on IPv6 with the same MTU.
4. **Cloud security groups drop ICMP by default.** On AWS/GCP/Azure, "fragmentation needed" is ICMP type 3 code 4. If you allow ICMP echo but not unreachable, you have built a black hole on purpose.
5. **Some switches silently drop oversized frames instead of counters.** `ip -s link` on the *switch* port may show zero drops while the frame never arrives. If jumbo works between two hosts on the same switch but not across a trunk, suspect the trunk, not the NIC.
6. **MSS clamping does nothing for UDP.** QUIC, VXLAN, WireGuard and DNS over UDP do their own size discovery. If your overlay runs UDP, you must fix the interface MTU — there is no MSS field to rewrite.
7. **Changing Docker's MTU requires recreating networks.** `systemctl reload docker` updates the default for *new* networks only. Old ones keep 1500 and keep breaking.
8. **Do not chase MTU on the internet-facing NIC.** Lowering your public interface to 1400 to "fix" a client's problem hurts every client that was fine. Clamp at the router, fix the tunnel, and leave the edge alone.

## Why self-host the diagnosis instead of buying a probe

Every measurement in this article is a kernel feature you already own: `ping`, `tracepath`, `ss`, `nstat`, `ip`, `ethtool`, `nft`. Vendors sell "network performance monitoring" appliances that will chart the same counters, but the diagnosis is always the same three commands, and you can run them today from an SSH session. Owning the path also means owning the fix — you cannot clamp MSS on someone else's router, which is exactly why cloud-managed networking keeps these failures alive for years.

For the tunnel side of the math, our [VXLAN tunneling guide](../2026-05-12-self-hosted-vxlan-tunneling-ovs-frr-ovn-guide/) covers the encapsulation layout in detail, and the [WireGuard throughput tuning comparison](../2026-11-25-wireguard-throughput-tuning-kernel-vs-wireguard-go-boringtun/) shows what happens to real numbers when MTU and offloads are mismatched. If your stalls only appear under load rather than at a fixed packet size, the problem is congestion control, not MTU — our [BBR vs CUBIC vs fq_codel guide](../2026-05-21-self-hosted-tcp-congestion-control-bbr-cubic-fq-codel-guide/) is the right next read.

## FAQ

### Why does SSH connect and print the banner, then hang?

The banner exchange is small — a few hundred bytes, comfortably under any MTU. The moment the session negotiates encryption and starts sending key exchange packets near the MTU, the oversized packets are dropped, ICMP never arrives, and the client waits for a retransmission that cannot succeed. Test with `ping -M do -s 1400 <host>` against the same host: if it fails, the SSH hang is a symptom, not a separate bug.

### Should I just set MTU 1400 everywhere and stop worrying?

It works, and it costs you roughly 6-7% of potential payload per packet on a clean 1500 path. The better default: leave physical LANs at 1500, set tunnel interfaces to their calculated value (1420 WireGuard, 1450 VXLAN), enable `tcp_mtu_probing=1`, and clamp MSS at the gateway. That keeps throughput where it belongs and still survives clients on bad paths.

### Is MTU 9000 (jumbo frames) worth it for a home NAS?

For direct 10 GbE transfers with matched NICs and switches, yes — the per-packet overhead drops and CPU interrupts per gigabyte fall noticeably. For anything routed, virtualized across mismatched bridges, or exposed over a VPN, no: the failure mode is a silent hang that costs you an evening. Jumbo frames are a property of an entire L2 domain, so adopt them only where you control every port.

### How do I find the right MTU for a WireGuard tunnel automatically?

Use `tracepath` through the tunnel and subtract the encapsulation overhead from the smallest PMTU you observe, then round down to a multiple of 8. In practice: 1420 for IPv4 underlay, 1400-1410 if the underlay itself is encapsulated, and 1380-1400 for IPv6 underlay. Confirm with `iperf3 -c <peer> -t 20 -P 4` after the change — throughput should rise and retransmission counters in `ss -tin` should fall.

### My pings to 1472 bytes succeed locally but the container still can't upload. Why?

You tested from the host, and the container's interface has a different MTU. Check `ip link show` inside the container namespace (`docker exec <ctr> ip link show eth0`) and compare with `docker network inspect <net> --format '{{.Options}}'`. The host can be 1420 while the bridge network still advertises 1500, and the container inherits the wrong one.

### Does MSS clamping break anything?

It rewrites the MSS option in SYN packets to fit the path MTU, which reduces segment size — never correctness, only efficiency on paths that were never able to carry the larger segments anyway. Keep it in the forward chain with `--clamp-mss-to-pmtu` (or nft's `set rt mtu`) and it adapts to each route instead of imposing one global value.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Your Packets Vanish on Jumbo Frames: Diagnosing MTU and PMTU Black Holes in 2026",
  "description": "Prove PMTU black holes in minutes, calculate MTU for WireGuard, VXLAN, IPsec and Docker, and clamp MSS permanently with nftables.",
  "datePublished": "2026-12-14",
  "dateModified": "2026-12-14",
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
