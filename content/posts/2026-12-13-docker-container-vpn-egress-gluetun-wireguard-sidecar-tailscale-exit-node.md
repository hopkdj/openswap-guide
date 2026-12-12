---
title: "Route Any Docker Container Through a VPN in 2026: Gluetun vs WireGuard Sidecar vs Tailscale Exit Node"
date: "2026-12-13"
tags: ["docker", "networking", "wireguard", "privacy", "self-hosting"]
draft: false
cover: "/img/screenshots/gluetun-logo.jpg"
description: "Three practical ways to force container traffic through a VPN with a real kill switch: Gluetun, a WireGuard sidecar container, and a Tailscale exit node. Full compose configs and leak tests."
---

You set up a torrent client or a scraper in Docker, pointed it at a VPN, and felt safe. Then you checked the container's public IP from inside and it answered with your home address. A VPN client running next to your workload is not a VPN for your workload — if the tunnel drops for two seconds, the app keeps talking over the default route.

Fixing that takes a network namespace, a firewall that fails closed, and a container that owns both. There are three mainstream ways to do it in 2026, and they differ enormously in effort, blast radius, and how gracefully they fail.

## TL;DR — the verdict up front

- **Torrent clients, scrapers, anything that must never leak:** use **Gluetun**. It bundles the provider configs, a fail-closed firewall, DNS-over-TLS and port forwarding in one container, and it is the only option here that is purpose-built for this job.
- **You already have a `.conf` file and want zero extra software:** use a **WireGuard sidecar**. Ten lines of compose, but you own the kill switch (and you will get it wrong at least once).
- **You want one exit IP for the whole house and per-app control:** use a **Tailscale exit node**. Best ergonomics, worst throughput if traffic gets relayed.

All three work by the same trick: the VPN container owns the network namespace, and the app joins it with `network_mode: "service:<vpn>"`. The app then has no interface of its own to leak from.

## Comparison at a glance

| | Gluetun | WireGuard sidecar | Tailscale exit node |
|---|---|---|---|
| Project | qdm12/gluetun, 16,392★, pushed 2026-12-12 | linuxserver/wireguard, ~2.6k★ | tailscale/tailscale, 40,727★, pushed 2026-12-12 |
| Provider configs built in | 30+ commercial providers | None — you supply keys | N/A (mesh, not a provider) |
| Kill switch | Yes, default-on firewall | Manual (`iptables`/`nft` + `PostUp`) | Yes, while exit node is selected |
| DNS leak protection | DNS-over-TLS to a pinned resolver | You must set it | MagicDNS through the tailnet |
| Port forwarding | Yes, with provider hooks | Manual, provider-specific | Not applicable |
| Per-container routing | Yes (one Gluetun per group) | Yes | Yes (`--exit-node` per node) |
| Fail behavior | Tunnel down → no traffic | Depends entirely on your rules | Falls back to direct if not pinned |
| Typical throughput | Provider-limited | Near line rate | Line rate direct / slow via DERP |
| Operational cost | One container + env vars | You debug `wg` by hand | Control plane dependency |
| Best for | Anonymous egress | Fixed corporate/self-hosted VPN | Remote access + unified egress |

## Decision matrix

| Situation | Pick | Why |
|---|---|---|
| qBittorrent, *arr stack, IP must never leak | Gluetun | Fail-closed firewall plus port forwarding in one image |
| Connecting to your own office/home VPN | WireGuard sidecar | You already have the config; no provider abstraction needed |
| 15 containers, only 2 need the VPN | Gluetun (one instance) | Cheapest isolation without touching the rest |
| Laptop + phone + server all need one exit IP | Tailscale exit node | Clients opt in per device, no compose editing |
| You cannot trust a third-party control plane | Sidecar with your own keys | Everything stays in your config files |
| Need a stable public port for seeding | Gluetun | Provider port-forwarding automation is built in |

## 1. Gluetun: the purpose-built option

Gluetun is a thin Go container that runs OpenVPN or WireGuard to your provider, then hands its network namespace to whatever you point at it. Because the firewall is up **before** the tunnel connects and drops everything that is not tunneled, a dropped connection means a dead app rather than an exposed one.

```yaml
services:
  gluetun:
    image: qmcgaw/gluetun:latest
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    ports:
      - "8080:8080"        # qBittorrent Web UI — declared HERE, not on the app
      - "6881:6881"        # forwarded torrent port
      - "6881:6881/udp"
    environment:
      - VPN_SERVICE_PROVIDER=protonvpn
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=${WG_PRIVATE_KEY}
      - WIREGUARD_ADDRESSES=10.2.0.2/32
      - SERVER_COUNTRIES=Netherlands
      - VPN_PORT_FORWARDING=on
      - FIREWALL_OUTBOUND_SUBNETS=192.168.1.0/24   # lets the app reach your LAN
      - DNS_ADDRESS=1.1.1.1
      - DOT=on
      - TZ=Europe/Amsterdam
    volumes:
      - ./gluetun:/gluetun
    restart: unless-stopped

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    network_mode: "service:gluetun"
    depends_on:
      gluetun:
        condition: service_healthy
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Amsterdam
      - WEBUI_PORT=8080
    volumes:
      - ./qbittorrent:/config
      - /srv/downloads:/downloads
    restart: unless-stopped
```

Three rules that make or break this setup:

1. **All `ports:` belong to Gluetun.** The app shares its namespace, so publishing `8080` on the app either fails or silently does nothing.
2. **`depends_on: condition: service_healthy`** is mandatory. Without it the app can start inside a namespace that has no tunnel yet, and it will retry its tracker connections over whatever route exists.
3. **`FIREWALL_OUTBOUND_SUBNETS`** is how the containerized app reaches your NAS or reverse proxy. Omit it and Sonarr cannot see qBittorrent on the LAN.

Verification, not vibes:

```bash
# public IP as seen from inside the VPN namespace
docker exec gluetun wget -qO- https://ipinfo.io/ip
# DNS resolver in use
docker exec gluetun cat /etc/resolv.conf
# then kill the tunnel and confirm the app goes dark
docker exec gluetun nft list ruleset | head -40
```

If that last command shows an empty ruleset, your kill switch does not exist.

## 2. WireGuard sidecar: minimal, but you own the firewall

If you already have a `.conf` from your own server or a provider, a sidecar is the smallest possible stack:

```yaml
services:
  wg:
    image: lscr.io/linuxserver/wireguard:latest
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    sysctls:
      - net.ipv4.conf.all.src_valid_mark=1
    volumes:
      - ./wg0.conf:/config/wg0.conf:ro
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Amsterdam
    ports:
      - "8080:8080"
    restart: unless-stopped

  app:
    image: lscr.io/linuxserver/qbittorrent:latest
    network_mode: "service:wg"
    depends_on: [wg]
```

The gap is the kill switch. The sidecar brings the interface up, but nothing stops the app from using the host's default route if the tunnel drops. You have to add it yourself:

```bash
# inside the sidecar's PostUp
iptables -I OUTPUT ! -o wg0 -m mark ! --mark $(wg show wg0 fwmark) -j REJECT
iptables -I OUTPUT -o lo -j ACCEPT
```

That mark-based rule is the canonical fail-closed pattern, and it is also the one people most often write incorrectly (forgetting `lo`, or using `-A` instead of `-I` so it lands after an ACCEPT). If you are going to hand-roll this, budget an afternoon for testing with the tunnel deliberately stopped.

The sidecar approach wins when the endpoint is yours: a corporate VPN, a friend's network, a VPS you control. It loses when a provider rotates endpoints, changes ciphers, or requires re-auth — Gluetun absorbs all of that.

## 3. Tailscale exit node: one egress for everything

Tailscale is not a VPN provider, but an exit node does the same job for egress: traffic from a client is routed through a chosen node and out to the internet from there.

```bash
# on the node that should be the exit point (enable IP forwarding first)
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding=1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
sudo tailscale up --advertise-exit-node

# on any client, route all traffic through it
sudo tailscale up --exit-node=exit-1 --exit-node-allow-lan-access
```

For containers, run Tailscale as the namespace owner — the same pattern as Gluetun:

```yaml
services:
  ts:
    image: tailscale/tailscale:latest
    cap_add: [NET_ADMIN]
    devices: ["/dev/net/tun:/dev/net/tun"]
    environment:
      - TS_AUTHKEY=${TS_AUTHKEY}
      - TS_STATE_DIR=/var/lib/tailscale
      - TS_EXTRA_ARGS=--exit-node=exit-1 --exit-node-allow-lan-access
    volumes:
      - ./ts-state:/var/lib/tailscale
    ports:
      - "8080:8080"
    restart: unless-stopped
```

Check which path you are on before trusting the numbers:

```bash
tailscale ping exit-1
# "via DERP(ams)" means relayed — expect a fraction of line rate
# "direct" means NAT traversal succeeded
```

Two honest caveats. First, an exit node is not an anonymity tool: the exit node's IP is your IP, and it is registered to your tailnet. Second, relayed (DERP) paths are bandwidth-limited, so using an exit node for bulk downloads is a good way to make everyone on the tailnet unhappy.

## Leak testing: the part everyone skips

Whichever route you pick, run these three checks from **inside the app container**, not the VPN container:

```bash
docker exec app curl -s https://ipinfo.io/ip          # must be the VPN exit IP
docker exec app curl -s https://ipinfo.io/org         # must be the provider, not your ISP
docker exec app sh -c 'getent hosts example.com'      # must resolve via tunnel DNS
```

Then the real test — break it on purpose:

```bash
docker exec gluetun wg show          # note the endpoint
docker exec gluetun ip link set wg0 down
docker exec app curl -m 5 -s https://ipinfo.io/ip || echo "BLOCKED (correct)"
docker exec gluetun ip link set wg0 up
```

If the app answers during the outage window, your kill switch is decorative. This single test catches more real leaks than any configuration review.

## Pitfalls worth the read

1. **Publishing ports on the wrong container.** With `network_mode: service:`, only the namespace owner can publish. The app's `ports:` block is ignored, and compose will not warn you.
2. **Forgetting LAN access.** `FIREWALL_OUTBOUND_SUBNETS` (Gluetun) or `--exit-node-allow-lan-access` (Tailscale) — without one of them, your app cannot reach the reverse proxy that serves it.
3. **MTU mismatch.** WireGuard inside Docker often needs `MTU=1420` on the tunnel and a 1360 MSS clamp, or large uploads stall silently.
4. **Health checks you never configured.** `depends_on: service_healthy` does nothing if the VPN container has no health check. Gluetun ships one; sidecars generally do not.
5. **Restarting the VPN container orphans the app's namespace.** After a Gluetun restart, dependent containers should also be recreated (`docker compose up -d --force-recreate app`). Container update tools that restart one service can leave the other holding a dead namespace.
6. **DNS is the quiet leak.** An app that hardcodes `8.8.8.8` bypasses tunnel DNS entirely. Pin DNS inside the namespace and verify with `getent`, not with documentation.

## Why self-host this at all?

Because the alternative is a provider app on your desktop that decides when to reconnect. Owning the namespace means the kill switch is a property of your compose file, not a checkbox in someone's GUI, and it means you can point fifteen containers at the same exit while leaving the rest of your stack on the LAN — no routing table surgery on the host.

For related reading, see our [WireGuard throughput tuning comparison](../2026-11-25-wireguard-throughput-tuning-kernel-vs-wireguard-go-boringtun/), the [self-hosted WireGuard mesh guide](../2026-05-15-self-hosted-wireguard-mesh-networking-webmesh-wirespider-edge-core-guide/), and the [rootless container runtime comparison](../2026-05-09-rootless-container-runtimes-docker-podman-containerd-guide/).

![Gluetun official logo](/img/screenshots/gluetun-logo.jpg "Gluetun — VPN client container with a fail-closed firewall")

## FAQ

**Does `network_mode: service:gluetun` really prevent leaks?**
Yes for routing, because the app has no interface besides the tunnel. It does not prevent an app from using a hardcoded external DNS server, so verify DNS separately.

**Can two containers behind Gluetun reach each other?**
Yes — they share one namespace, so they talk over `127.0.0.1` and their published ports collide. If you need isolation, run a second Gluetun instance.

**Is a Tailscale exit node a replacement for a commercial VPN?**
Not for anonymity. It is excellent for unified egress and remote access, but the exit IP belongs to your own node and is tied to your identity.

**Why does my download speed halve with a VPN container?**
CPU-bound encryption on a weak VPS or NAS is the usual cause, followed by MTU. Test with `iperf3` through the tunnel before blaming the provider.

**Can I use Gluetun with a self-hosted WireGuard server instead of a provider?**
Yes — set `VPN_SERVICE_PROVIDER=custom` with `VPN_TYPE=wireguard` and supply your own endpoint keys. You lose provider server selection but keep the firewall and DNS handling.

**What happens to my app when the VPN container updates?**
It keeps running against a stale namespace and loses connectivity until recreated. Recreate dependent containers after any VPN container change.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Route Any Docker Container Through a VPN in 2026: Gluetun vs WireGuard Sidecar vs Tailscale Exit Node",
  "description": "Compare Gluetun, a WireGuard sidecar container, and a Tailscale exit node for forcing container traffic through a VPN, with complete compose configs, kill-switch rules, and leak tests.",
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
