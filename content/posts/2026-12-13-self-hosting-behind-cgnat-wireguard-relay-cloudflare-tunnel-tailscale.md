---
title: "Self-Hosting Behind CGNAT in 2026: WireGuard Relay vs Cloudflare Tunnel vs Tailscale"
date: "2026-12-13"
tags: ["networking", "self-hosting", "wireguard", "reverse-proxy", "privacy"]
draft: false
cover: "/img/screenshots/frp-dashboard.jpg"
description: "No public IPv4? Four production-tested ways to expose a home server behind carrier-grade NAT in 2026 — WireGuard relay on a VPS, Cloudflare Tunnel, Tailscale/Headscale, and IPv6."
---

Your fiber connection is fast, your server is healthy, and none of it matters — because your ISP put you behind carrier-grade NAT and there is no port to forward. Every inbound connection dies at the ISP's edge router. In 2026 this is the default for most mobile, 5G, CGNAT-fiber, and community-network subscribers, and no amount of router configuration will fix it.

The good news: you do not need a public IP. You need one outbound-initiated tunnel and a decision about who terminates the traffic. This guide compares the four approaches that actually work, with complete configs you can paste, the failure modes nobody warns you about, and a clear verdict for each use case.

## TL;DR — The 30-second verdict

- **You already rent a VPS and care about latency?** Use a **WireGuard relay with nftables DNAT**. One UDP port, no third-party trust, ~full line rate.
- **You want zero server maintenance and free TLS?** Use **Cloudflare Tunnel**. Install one daemon on the LAN box and you are online in minutes — but read the bandwidth and protocol limits first.
- **You need to reach the whole LAN, not one service?** Use **Tailscale** (or self-hosted **Headscale**) as a subnet router. Nothing is exposed publicly at all.
- **Your ISP hands out real IPv6?** Skip everything above. Publish an `AAAA` record and firewall it properly.

The single worst choice is the one most people make: paying for a "static IP add-on" that is still NATed one hop upstream.

## The four approaches side by side

| Capability | WireGuard relay (VPS) | Cloudflare Tunnel | Tailscale / Headscale | IPv6 direct |
|---|---|---|---|---|
| Public IPv4 inbound | Yes (relay IP) | Yes (Cloudflare edge) | No (mesh only) | No |
| Works with CGNAT | Yes | Yes | Yes | Yes |
| Protocols supported | Anything (TCP, UDP, ICMP) | HTTP/S, SSH, RDP; no arbitrary UDP | Anything over the mesh | Anything |
| TLS certificates | You manage (Caddy/LE) | Automatic at the edge | Mesh-encrypted, no public cert | You manage |
| Who sees plaintext | Your VPS only | Cloudflare (TLS terminates there) | Nobody (end-to-end keys) | Nobody |
| Monthly cost | ~$4-6 VPS | Free tier, paid beyond | Free personal plan | Free |
| Bandwidth ceiling | Your VPS transfer cap | Free tier is for personal, non-video traffic | Relay (DERP) is bandwidth-limited | Your ISP uplink |
| Setup effort | High (30-60 min) | Low (10 min) | Low (10 min) | Medium |
| Failure mode | VPS reboot kills access | Provider policy change | Control plane outage | ISP renumbers prefix |
| Project activity (2026-12) | frp 111,181★, updated 2026-12-12 | cloudflared 17,051★, 2026-12-11 | tailscale 40,727★ / headscale 46,807★ | kernel feature |

Star counts and last-push dates were pulled live from GitHub while writing this article. Use them as a liveness signal, not a quality score.

## Decision matrix: pick in ten seconds

| Your situation | Recommended | Why |
|---|---|---|
| Jellyfin/Plex for family, 4+ TB/month | WireGuard relay or IPv6 | Cloudflare's free tier is not built for video streaming |
| Nextcloud, Gitea, a few web apps | Cloudflare Tunnel | Free TLS, no exposed ports, no VPS to patch |
| Admin access to 20 LAN devices | Tailscale subnet router | One install, whole `/24` reachable, nothing public |
| Game server (UDP) | WireGuard relay | Cloudflare Tunnel cannot carry arbitrary UDP |
| Corporate/regulated, no third-party TLS termination | WireGuard relay or Headscale | You keep the keys and the logs |
| Just want SSH from a laptop | Tailscale | Two commands, done |

## 1. WireGuard relay on a VPS (fastest, most control)

The architecture is simple: the home box dials **out** to a cheap VPS over WireGuard, and the VPS forwards inbound ports across that tunnel. Because the tunnel is outbound-initiated from home, CGNAT never notices.

On the **VPS** (`/etc/wireguard/wg0.conf`):

```ini
[Interface]
Address = 10.99.0.1/24
ListenPort = 51820
PrivateKey = <VPS_PRIVATE_KEY>
PostUp = sysctl -w net.ipv4.ip_forward=1
PostUp = nft -f /etc/nftables-relay.conf

[Peer]
# home server
PublicKey = <HOME_PUBLIC_KEY>
AllowedIPs = 10.99.0.2/32
```

On the **home server**:

```ini
[Interface]
Address = 10.99.0.2/24
PrivateKey = <HOME_PRIVATE_KEY>
MTU = 1420

[Peer]
PublicKey = <VPS_PUBLIC_KEY>
Endpoint = vps.example.com:51820
AllowedIPs = 10.99.0.0/24
PersistentKeepalive = 25
```

The `PersistentKeepalive = 25` is not optional. CGNAT mappings typically expire in 30-180 seconds of silence; without keepalives, the tunnel goes one-way and your services appear "randomly down."

Forwarding rules on the VPS (`/etc/nftables-relay.conf`) — TCP 80/443 in, everything masqueraded back out:

```nft
table ip relay {
  chain prerouting {
    type nat hook prerouting priority dstnat; policy accept;
    iifname "eth0" tcp dport { 80, 443 } dnat to 10.99.0.2
    iifname "eth0" udp dport 25565 dnat to 10.99.0.2
  }
  chain postrouting {
    type nat hook postrouting priority srcnat; policy accept;
    oifname "eth0" ip saddr 10.99.0.0/24 masquerade
  }
  chain forward {
    type filter hook forward priority filter; policy accept;
    iifname "eth0" oifname "wg0" accept
    iifname "wg0" oifname "eth0" ct state established,related accept
    tcp flags syn tcp option maxseg size set 1360
  }
}
```

That last rule is the one people forget. WireGuard eats 60-80 bytes per packet; a 1500-byte MSS arrives at your home server and gets dropped by PMTUD blackholes, producing the classic "small pages load, uploads hang forever" symptom. Clamping to 1360 fixes it globally.

**Cost math:** a $4/month VPS with 1 TB transfer serves roughly 30 GB/day of tunneled traffic. If you stream 4K video to three people, you will blow through it. Check your provider's overage policy before pointing Jellyfin at it.

## 2. Cloudflare Tunnel (fastest to set up, strictest limits)

`cloudflared` opens outbound QUIC connections to Cloudflare's edge; traffic reaches your origin through that tunnel, so no ports are open and no VPS is needed.

```yaml
# /etc/cloudflared/config.yml
tunnel: 6ff42ae2-765d-4adf-8112-31c55c1551ef
credentials-file: /etc/cloudflared/6ff42ae2-765d-4adf-8112-31c55c1551ef.json

ingress:
  - hostname: cloud.example.com
    service: http://192.168.1.50:8080
  - hostname: ssh.example.com
    service: ssh://192.168.1.10:22
  - service: http_status:404
```

Install it as a service so it survives reboots:

```bash
sudo cloudflared service install <TUNNEL_TOKEN>
sudo systemctl enable --now cloudflared
sudo cloudflared tunnel ingress validate
```

**Where it bites:**

- **Arbitrary UDP is not supported.** Game servers, SIP, WireGuard itself — none of it traverses a standard tunnel.
- **TLS terminates at Cloudflare.** Your origin sees plaintext HTTP. If your threat model excludes the edge provider, this is disqualifying.
- **Free tier is for personal, non-video traffic.** Streaming a media library through the tunnel is the fastest way to get an account flagged. For that workload, use a relay or IPv6.
- **Large uploads and long-lived WebSockets** need tuning (`--protocol http2`, and check the 100-second idle timeout on your app).

For web apps, dashboards, and SSH via browser, it is unbeatable: free certificates, DDoS absorption, and zero exposed ports.

## 3. Tailscale or Headscale subnet router (nothing public at all)

If the goal is "my devices can reach my LAN" rather than "the internet can reach my server," stop publishing anything. Install Tailscale on one always-on LAN machine and advertise the subnet:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --advertise-routes=192.168.1.0/24 --accept-dns=false
# approve the route in the admin console, then verify from a remote device:
tailscale status
ip route get 192.168.1.50
```

Now every device in your tailnet reaches `192.168.1.0/24` with WireGuard encryption and NAT traversal. No ports, no DNS records, no certificates.

If you do not want a third-party control plane, **Headscale** (46,807★, actively developed) is a self-hosted implementation of the Tailscale coordination server. Point clients at it with `tailscale up --login-server https://headscale.example.com`. The trade-off is honest: you now operate the control plane, including key expiry and node registration — and if that box dies while you are travelling, re-enrollment gets painful. Keep one pre-authenticated node offline as a backup path.

## 4. IPv6: the option everyone forgets

Most CGNAT deployments are CGNAT for IPv4 **only**. Check for a globally routable address:

```bash
ip -6 addr show scope global
ip -6 route show default
```

If you get a `/64` or `/56`, you already have public inbound. Publish an `AAAA` record, allow the service in nftables, and you are done:

```nft
table inet filter {
  chain input {
    type filter hook input priority filter; policy drop;
    ct state established,related accept
    iifname "eth0" ip6 nexthdr tcp tcp dport { 80, 443 } accept
    iifname "eth0" ip6 nexthdr ipv6-icmp accept
  }
}
```

Two caveats. First, your prefix may change on router reboot — use a dynamic DNS updater or a stable interface identifier. Second, IPv6-only visitors are still rare in some regions, so most people run dual-stack: IPv6 direct plus one tunnel as a v4 fallback.

## Pitfalls that cost people weekends

1. **Do not open SSH or SMB to the internet.** Put them behind Tailscale or Cloudflare Access. A CGNAT host with an exposed 22 is scanned within minutes.
2. **MTU is your top suspect** for "pages load but uploads hang." Set WireGuard MTU 1420 and clamp MSS to 1360.
3. **Double NAT inside the home** (ISP router → your router) still applies. Your relay only replaces the missing *public* hop; the inner hop must still forward.
4. **Hairpin access breaks.** From inside the LAN, `cloud.example.com` may resolve to an edge IP and loop back badly. Add a local DNS override pointing at the internal IP.
5. **Relay state drift.** A VPS reboot can leave stale conntrack entries. Use a `systemd` unit with `Restart=always` and `wg-quick@wg0`, and monitor the tunnel from the home side.
6. **Logs are the real cost of tunnels.** Cloudflare sees request metadata; your VPS sees packet headers. If privacy is the reason you self-host, run Headscale or a relay you control.

## How to measure the overhead yourself

Do not trust blog numbers, including mine. Measure:

```bash
# on the relay VPS
iperf3 -s
# on the home server, through the tunnel
iperf3 -c 10.99.0.1 -t 20 -P 4
# compare against the same test on the LAN
```

Typical WireGuard relay throughput on a 1 vCPU VPS lands in the hundreds of Mbps — enough for 4K streaming, not enough to saturate a 2.5G LAN. Cloudflare Tunnel is usually edge-limited rather than CPU-limited. Tailscale direct connections hit line rate; DERP-relayed connections do not, so check `tailscale ping` to see which path you are on.

## FAQ

**Does CGNAT break WireGuard?**
No. WireGuard is designed for outbound-initiated, stateful UDP, which is exactly what CGNAT permits. You cannot accept inbound connections directly, but a relay or a mesh solves that.

**Can I just call my ISP and ask for a public IP?**
Sometimes — many ISPs sell a static IPv4 add-on for a few dollars a month. Verify it is a real public address (`curl -4 ifconfig.me` should match your router's WAN IP) before paying, because some "static IP" products are still NATed.

**Is Cloudflare Tunnel really free for self-hosting?**
For personal web apps, dashboards, and SSH, yes. It is not intended as a free CDN for large media libraries, and accounts that stream terabytes tend to get contacted.

**Which option gives the lowest latency?**
A direct WireGuard relay to a VPS in the same region as your users. Mesh connections are close when NAT traversal succeeds; when it falls back to DERP relays, latency can double.

**Can I run two approaches at once?**
Yes, and you should. A common production pattern is IPv6 direct as primary, Tailscale for admin access, and a relay as the public fallback.

**What happens if my home IP changes?**
Nothing, for all four approaches — every one of them is outbound-initiated from the home side, so a new ISP lease re-establishes the tunnel automatically.

For related reading, see our [tunneled ingress comparison with Pangolin, zrok and sish](../2026-09-30-self-hosted-tunneled-ingress-pangolin-zrok-sish-2026/), the [WireGuard remote-access stack comparison](../2026-11-26-innernet-vs-wg-easy-vs-boringproxy-wireguard-remote-access/), and our [zero-trust network access guide](../2026-05-03-headscale-vs-netbird-vs-openziti-self-hosted-zero-trust-network-access-ztna-guide/).

![frp dashboard — real admin UI from the official fatedier/frp repository](/img/screenshots/frp-dashboard.jpg "frp server dashboard, the relay control plane used in approach 1")

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Self-Hosting Behind CGNAT in 2026: WireGuard Relay vs Cloudflare Tunnel vs Tailscale",
  "description": "Four working ways to expose a self-hosted server behind carrier-grade NAT: WireGuard relay on a VPS, Cloudflare Tunnel, Tailscale or Headscale subnet routers, and direct IPv6.",
  "datePublished": "2026-12-13",
  "dateModified": "2026-12-13",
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
