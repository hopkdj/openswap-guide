---
title: "WireGuard Gets Blocked, MASQUE Doesn't: CONNECT-UDP, CONNECT-IP and usque in 2026"
date: "2026-12-21"
tags: ["networking", "vpn", "http3", "quic", "wireguard", "proxy"]
draft: false
cover: "/img/screenshots/masque-quic-clienthello.jpg"
description: "MASQUE tunnels UDP and full IP inside HTTP/3, so a VPN looks like ordinary QUIC traffic. Here is how CONNECT-UDP (RFC 9298) and CONNECT-IP (RFC 9484) differ, how to run usque and masque-go, and where the real performance limits are."
---

# WireGuard Gets Blocked, MASQUE Doesn't: CONNECT-UDP, CONNECT-IP and usque in 2026

WireGuard has one weakness that has nothing to do with cryptography: it is trivially identifiable on the wire. Its handshake has a fixed, well-documented shape, so any middlebox that wants to say "no" only needs one signature. People notice this at exactly the worst moment — on a train, in a hotel, behind a corporate resolver that drops unknown UDP.

MASQUE takes a different approach. Instead of inventing a new protocol that must be allowed, it smuggles your traffic inside **HTTP/3**, so the tunnel on the wire is an ordinary QUIC + TLS 1.3 connection to a website. It is standardized as **CONNECT-UDP (RFC 9298)** and **CONNECT-IP (RFC 9484)**, and it is the same machinery Cloudflare's own WARP client uses.

![QUIC Initial ClientHello structure from the usque research notes](/img/screenshots/masque-quic-clienthello.jpg "QUIC Initial packet and ClientHello structure — the layer MASQUE tunnels inside")

## TL;DR

- **You want a tunnel that survives hostile networks** → use a MASQUE client. `usque` is the practical open-source option (1,673★, active in December 2026) and it can register its own account, so there is no dashboard work at all.
- **You want to tunnel UDP between your own machines** → build a CONNECT-UDP proxy with `masque-go` (271★). It ships a real `cmd/proxy` and `cmd/client`, not just a library.
- **You want a full layer-3 tunnel to your own server** → CONNECT-IP (RFC 9484) is the right standard, but the server-side tooling is still thin (`connect-ip-go`, 84★). WireGuard remains the saner choice for site-to-site in 2026 — and the author of usque says so himself.

## Two RFCs, Two Very Different Tunnels

MASQUE is not one protocol, it is a family. Both members ride inside an HTTP/3 connection and both use HTTP Datagrams and the Capsule Protocol (RFC 9297) to carry something that is not a request/response pair. They differ in what they tunnel:

| Protocol | RFC | What it tunnels | Client-visible abstraction | Typical use | Maturity in 2026 |
|---|---|---|---|---|---|
| CONNECT-UDP | RFC 9298 | One UDP flow per CONNECT request | A datagram socket | QUIC itself, DNS, gaming, WireGuard-over-MASQUE | Solid, shipping in browsers and CDNs |
| CONNECT-IP | RFC 9484 | A whole IP tunnel (IPv4 and/or IPv6) | A TUN device | Full VPN replacement, roaming laptop | Working implementations, thin server tooling |
| WireGuard | None (protocol spec) | IP packets | A TUN device | Site-to-site, self-hosted VPN | Mature, kernel-accelerated, easy to fingerprint |
| SOCKS5 | RFC 1928 | TCP streams, optionally UDP | Socket API | Application-level proxying | Universal, but tunnels no IP layer |
| HTTP CONNECT | RFC 9110 | TCP streams only | TCP socket | Classic HTTPS proxying | Universal, UDP-less by design |

The interesting row is CONNECT-UDP, because it is self-referential in a useful way: **QUIC is UDP**, so a CONNECT-UDP proxy can carry a QUIC connection inside a QUIC connection. That is exactly how a client like usque reaches Cloudflare's WARP service — the outer connection is HTTP/3 (which looks like HTTPS browsing), the inner is an IP tunnel carrying whatever you want.

There is a reason CONNECT-UDP matters even if you never run a VPN: it is how a browser in a locked-down network reaches a QUIC-capable origin when UDP is otherwise blocked, and how a proxy relays a game's UDP while everything else stays on TCP. If you are already terminating HTTP/3, our guide to [self-hosted HTTP/3 reverse proxies with HAProxy, nginx and Caddy](../2026-05-21-self-hosted-http3-reverse-proxies-haproxy-nginx-caddy-guide/) covers the layer underneath — MASQUE needs a working HTTP/3 stack with datagram support before any of this works.

## usque: The Client You Can Actually Run Today

`usque` is an open-source reimplementation of WARP's MASQUE mode, written in Go on top of `quic-go`. It is the only project we found that gives you a complete, usable path with nothing to sign up for beyond the registration call itself. The CLI is small enough to memorize:

```bash
# 1. Create an account and enroll a MASQUE device key (writes config.json)
usque register                       # add -n <device-name> to label the device
#    ZeroTrust instead of personal WARP:
# usque register --jwt <team-token>

# 2. Re-enroll an existing key (useful when moving hosts)
usque enroll

# 3. Pick an exposure mode — this is the real decision
usque socks                          # SOCKS5 on 0.0.0.0:1080, TCP + UDP, no auth
usque socks -b 127.0.0.1 -p 8080 -u user -w pass
usque http-proxy                     # HTTP CONNECT proxy
usque l4-socks                       # TCP-only SOCKS5 over L4, cheaper than full SOCKS
usque nativetun                      # real TUN device (Linux/Windows, needs tun.ko + iproute2)
usque portfw                         # forward specific TCP/UDP ports through the tunnel
```

The modes are not equivalent, and the difference matters more than the docs suggest. `socks` and `http-proxy` emulate an entire user-space network stack so that both TCP and UDP work across platforms — correct, but the README warns they are resource hungry. `l4-socks` and `l4-http-proxy` skip that emulation and only handle TCP, which is faster but UDP-less. `nativetun` is the fastest path on Linux but requires a TUN device and root.

Config lives in `config.json` next to the binary (`-c` to point elsewhere). Once the proxy is up, verify it the boring way:

```bash
curl -x socks5://user:pass@127.0.0.1:8080 https://ifconfig.me
```

## Building Your Own CONNECT-UDP Proxy

If you are not trying to borrow Cloudflare's egress, `masque-go` is the cleanest reference implementation available — a client and proxy for RFC 9298, both with runnable commands. Building the proxy from source:

```bash
git clone https://github.com/quic-go/masque-go
cd masque-go
go build -o masque-proxy ./cmd/proxy
go build -o masque-client ./cmd/client

# Run the proxy. -t is the URI template; -b the bind address; -k/-c the TLS pair.
./masque-proxy \
  -t "https://proxy.example.com/.well-known/masque/udp/{target_host}/{target_port}/" \
  -b :443 \
  -k /etc/ssl/private/proxy.key \
  -c /etc/ssl/private/proxy.crt

# Send one UDP payload through it
./masque-client -t "https://proxy.example.com/.well-known/masque/udp/{target_host}/{target_port}/" \
  https://example.com
```

Those flags are the whole surface of `cmd/proxy` — four options, no config file, no certificate automation. That is the honest state of self-hosted MASQUE in 2026: the protocol is standardized and the libraries work, but you are assembling glue. Note two implementation details from the source that will matter when you debug: the proxy sets `EnableDatagrams: true` on the HTTP/3 server (without it, nothing works and the error is unhelpful), and the sample client sets `InitialPacketSize: 1350` — a reminder that QUIC's datagram sizing is doing real work here and MTU is not a detail.

For a full layer-3 tunnel instead, `connect-ip-go` implements RFC 9484 and is the base usque forked for its own use. Server-side, expect to write more of the routing yourself: assigning addresses, pushing routes, handling reconnects.

## Where It Breaks: Performance and Traps

The numbers are respectable but not WireGuard numbers. The usque README reports **833.60 Mbps down and 772.88 Mbps up** on a 1 Gbps line, Warp+ subscription, SOCKS5 mode, Firefox and speedtest.net, on a Ryzen 7 host. That is a userspace Go QUIC stack beating 80% of a gigabit — genuinely good — but it is still a userspace stack, and Cloudflare's official client (Rust + quiche) and WireGuard's kernel module both go faster.

Five things to plan around:

**1. Congestion control is limited.** `quic-go` at the time of writing supports `reno`, and the usque author is explicit that it is not the most performant option on high-latency paths. CUBIC or BBR would change the picture; you cannot select them here.

**2. Idle disconnects are normal.** The remote end drops quiet sessions with `H3_NO_ERROR`, exactly as it does on WARP's WireGuard mode. usque reconnects on the next outbound packet, so a proxy that "goes quiet for a while and then works again" is behaving correctly, not failing.

**3. Registration is rate limited.** `usque register` creates a real WARP account. Scripting it in a loop gets you HTTP rate limits. Register once, keep `config.json` (it holds your device key), back it up.

**4. There is no DNS handling.** No DoH client, no resolver config, no split-DNS. Point your applications at the proxy and resolve through it, or run your own resolver.

**5. Don't expect a WireGuard feature set.** No kernel module, no roaming, no `wg`-style peer management, no WireGuard protocol support at all. The README is refreshingly direct about this: if WireGuard works for you, keep WireGuard.

That last point deserves emphasis because it is where most blog posts oversell. MASQUE's advantages are **shape** (it looks like HTTPS), **TLS with modern cipher selection including post-quantum key exchange**, and **adjustable congestion control** — not raw throughput. Its disadvantages are everything about being userspace: one process, one CPU core hotter, no kernel offload. If your bottleneck is a 10 Gbps inter-datacenter link, neither MASQUE nor WireGuard-over-userspace is your answer; tune the kernel path as described in [WireGuard throughput tuning: kernel vs wireguard-go vs boringtun](../2026-11-25-wireguard-throughput-tuning-kernel-vs-wireguard-go-boringtun/).

One more operational trap that catches people running CONNECT-UDP proxies at scale: every UDP flow becomes an HTTP/3 stream with its own URI template match, so a chatty application (DNS, QUIC itself, WebRTC) multiplies the request count. Load balancing has to be sticky per flow, because the proxy holds per-flow state. If you are fronting a UDP relay with a balancer, the same source-hash constraints described in [self-hosted UDP load balancing with HAProxy and Pen](../2026-05-12-self-hosted-udp-load-balancing-haproxy-pen-balance-guide/) apply.

## Decision Matrix: MASQUE vs WireGuard in 2026

| Your problem | Pick this | Why |
|---|---|---|
| ISP or hotel blocks VPN protocols | usque + WARP (or CONNECT-IP to your own edge) | Traffic is HTTP/3 to a normal-looking endpoint |
| Site-to-site link between servers you own | WireGuard | Kernel paths, mature tooling, nothing to glue |
| Relay UDP for a game server or QUIC origin | masque-go CONNECT-UDP proxy | Per-flow UDP without a full IP tunnel |
| Full VPN to a self-hosted edge under a hostile network | CONNECT-IP, accept the glue | RFC 9484 gives you a TUN device over HTTP/3 |
| Low-power device or embedded router | WireGuard | No userspace QUIC stack and no Go runtime |
| Need TCP + UDP over one authenticated proxy | usque `socks` mode | Emulated stack covers both, accepts user/pass |
| Max throughput on a fast link | WireGuard kernel | 833 Mbps in userspace is the ceiling here |
| You want Cloudflare egress specifically | usque `register` | Reimplements WARP MASQUE without the dashboard |

## FAQ

**Is MASQUE a VPN protocol?** Not by itself. MASQUE is a way to proxy UDP (RFC 9298) or a whole IP tunnel (RFC 9484) over HTTP. When a client turns the CONNECT-IP variant into a TUN device, you get something a user would call a VPN — that is what WARP's MASQUE mode is.

**Why does MASQUE evade blocking better than WireGuard?** Because the outer connection is HTTP/3 with TLS 1.3 to a domain that looks like a website. A middlebox that blocks it also blocks QUIC-based web traffic, which is a much costlier policy to enforce. No protocol is unblockable; MASQUE raises the cost.

**Does usque need a Cloudflare account or payment?** No. `usque register` creates a free WARP account and writes `config.json`. Warp+ (paid) gives better routes and speeds, and `--jwt <team-token>` enrolls into a ZeroTrust organization instead.

**Is CONNECT-UDP the same as a SOCKS5 UDP associate?** Conceptually similar, operationally different. SOCKS5 has no standard UDP relay implementation worth trusting across vendors, is TCP-bound for the control channel, and has no datagram semantics defined at the transport layer. CONNECT-UDP is defined in terms of HTTP/3 datagrams and capsule protocol, so it composes with existing HTTP infrastructure.

**Can I use MASQUE with my existing nginx or Caddy?** No. Both terminate HTTP/3 for normal requests; neither implements the Extended CONNECT path, the capsule protocol or the URI template handling that CONNECT-UDP requires. You need a dedicated proxy like `masque-go`.

**What MTU should I use?** Start at 1350 bytes for the QUIC payload, as the masque-go client example does. The tunnel adds HTTP/3 framing plus datagram encapsulation on top of your inner packets, and path MTU discovery over a tunnel that itself relies on UDP is not something to gamble on.

**Does it support IPv6?** usque states SOCKS5 mode supports both IPv4 and IPv6, TCP and UDP. CONNECT-IP tunnels can carry both families; `nativetun` configures addresses from the registration response, so IPv6 depends on what the server hands out.

**Is there a Docker image?** usque documents building from source and a Docker build path in its repository; the upstream project does not publish an official image, so any `docker run` you copy from a blog post is somebody's re-packaging. Build it yourself with `CGO_ENABLED=0 go build -ldflags="-s -w" .` — usque needs Go 1.27.5 or newer.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "WireGuard Gets Blocked, MASQUE Doesn't: CONNECT-UDP, CONNECT-IP and usque in 2026",
  "description": "MASQUE tunnels UDP and full IP inside HTTP/3, so a VPN looks like ordinary QUIC traffic. How CONNECT-UDP (RFC 9298) and CONNECT-IP (RFC 9484) differ, how to run usque and masque-go, and where the real performance limits are.",
  "datePublished": "2026-12-21",
  "dateModified": "2026-12-21",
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
