---
title: "SO_REUSEPORT vs SO_REUSEADDR in 2026: Zero-Downtime Restarts Without a Load Balancer"
date: "2026-12-20"
tags: ["linux", "networking", "nginx", "envoy", "zero-downtime"]
draft: false
description: "What SO_REUSEPORT and SO_REUSEADDR each actually do, how the kernel hashes connections across listeners, and the exact config for nginx, Envoy, Gunicorn and Go — plus the accept-queue and uid traps."
---

# SO_REUSEPORT vs SO_REUSEADDR in 2026: Zero-Downtime Restarts Without a Load Balancer

Two socket options with almost identical names do completely different jobs, and confusing them is how a "seamless deploy" turns into ten seconds of connection resets. `SO_REUSEADDR` is about **rebinding a port that is still occupied by a closing socket**. `SO_REUSEPORT` is about **several sockets listening on the same port at the same time**, with the kernel choosing between them.

Get the second one right and you can deploy a new binary, wait for old connections to drain, and kill the old process — no external load balancer, no `iptables` juggling, no downtime. Get it wrong and you get a port hijack, an unbalanced worker, or a truncated accept queue that drops connections during the exact second you are deploying.

## TL;DR

- **`SO_REUSEADDR`** — always set it on a listening socket. It lets you rebind while old sockets sit in `TIME_WAIT`. It does **not** let two processes serve the same port on Linux.
- **`SO_REUSEPORT`** — set it when you want **multiple live listeners** on one port, with the kernel distributing incoming connections. Linux 3.9+; used by nginx (`reuseport`), Envoy (`enable_reuse_port`), Gunicorn (`--reuse-port`) and Go's `net.ListenConfig`.
- **Distribution is a hash, not round-robin.** One busy client, one hash, one worker.
- **For graceful restarts**, pair `SO_REUSEPORT` with `net.ipv4.tcp_migrate_req=1` (Linux 5.14+) so connections still sitting in the old socket's accept queue move to a surviving listener instead of being dropped.
- **Never** turn on `SO_REUSEPORT` on Windows thinking it is the same thing — the closest name there, `SO_REUSEADDR`, is a known hijacking vector and Microsoft's guidance is `SO_EXCLUSIVEADDRUSE`.

## What each option actually does

| Behaviour | `SO_REUSEADDR` | `SO_REUSEPORT` |
|---|---|---|
| Rebind a port while old connections are in `TIME_WAIT` | Yes | Yes (it also enables reuse of the port) |
| Two sockets listening on the same address:port simultaneously | **No** on Linux (second `bind()` fails with `EADDRINUSE`) | **Yes**, if every socket sets it |
| Kernel load-balances connections across listeners | No | Yes, by 4-tuple hash |
| Available since | BSD 4.2 era, POSIX | Linux 3.9 (2013); BSD's older option of the same name has different semantics |
| Security model | No uid restriction | All sockets in the group must share the same effective UID |
| Typical use | Every server, always | Clustered workers, zero-downtime restarts, multi-process accept scaling |
| Portable to Windows | Name exists, semantics are dangerous — use `SO_EXCLUSIVEADDRUSE` to defend a port | Not the Linux behaviour |

Two source-compatibility traps live in this table. First, `SO_REUSEPORT` predates Linux: on BSD it has long meant "allow multiple binds", which is why the Linux implementation had to add uid checks and hashing to make it safe. Second, on Windows `SO_REUSEADDR` lets another process bind your port and steal traffic — code that is correct on Linux can be actively harmful on Windows.

```c
/* The two options, in the order you should think about them. */
int one = 1;
setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);   /* survive TIME_WAIT */
setsockopt(fd, SOL_SOCKET, SO_REUSEPORT, &one, sizeof one);   /* join a listener group */

struct sockaddr_in addr = { .sin_family = AF_INET, .sin_port = htons(8080),
                            .sin_addr.s_addr = htonl(INADDR_ANY) };
if (bind(fd, (struct sockaddr *)&addr, sizeof addr) < 0)
    perror("bind");      /* EADDRINUSE here usually means a group member lacks SO_REUSEPORT */
if (listen(fd, 4096) < 0)
    perror("listen");
```

Set both, in that order, before `bind()`. `SO_REUSEPORT` must be set on **every** socket that wants to join the group; a single socket without it will make the group reject the newcomer with `EADDRINUSE`, which is the most common setup mistake.

## How the kernel picks a listener

When a connection request arrives on a port with a reuseport group, the kernel computes a hash over the packet's 4-tuple — source address, source port, destination address, destination port — and uses it to index the group's socket array. That has three consequences worth internalizing:

**1. It is a hash, so it is statistical, not fair.** With many short-lived connections from many clients, the distribution converges on even. With three long-lived connections from three clients, you can get an all-or-nothing split. A single client opening 500 keep-alive connections to the same destination hashes to **one** worker for all 500, because the 4-tuple for each connection differs only by source port — which does vary — and the destination is fixed. This is the well-known "one hot client" problem: reuseport balances *connections*, not *load*.

**2. Loopback is a pathological test bed.** Our own test on this box (Linux 6.17, four Python sockets sharing port 18099) sent **1,000 sequential connections from localhost and every single one was accepted by listener #0**. That is not a bug in the option — it is what happens when the packet hash does not vary the way it does on a real NIC path. If you "verify" reuseport balancing with `curl` from the same machine, you will conclude it does not work; test from a second host, or through a veth pair, before drawing conclusions.

**3. You can override the hash.** Linux exposes BPF-based selection hooks so a program can steer connections by any key you like — the canonical use case is UDP/QUIC, where a client's source port changes when it migrates networks and the kernel's 4-tuple hash would send the flow to a different worker mid-connection. The `SO_ATTACH_REUSEPORT_CBPF` and `SO_ATTACH_REUSEPORT_EBPF` options exist for exactly this.

You can confirm a group exists at all — sometimes the first question during an incident — with `ss`, which prints one `LISTEN` line per socket:

```bash
ss -ltn 'sport = :8080'
# LISTEN 0 4096 0.0.0.0:8080 0.0.0.0:*     <- four identical lines = a 4-socket reuseport group
# LISTEN 0 4096 0.0.0.0:8080 0.0.0.0:*
# LISTEN 0 4096 0.0.0.0:8080 0.0.0.0:*
# LISTEN 0 4096 0.0.0.0:8080 0.0.0.0:*
```

## Wiring it up: nginx, Envoy, Gunicorn, Go

**nginx** — `reuseport` has been a `listen` parameter since 1.9.1 and makes nginx create one listening socket per worker process:

```nginx
worker_processes auto;

events {
    worker_connections 8192;
}

http {
    server {
        listen 443 ssl reuseport;
        listen 80 reuseport;
        server_name example.com;

        ssl_certificate     /etc/nginx/tls/fullchain.pem;
        ssl_certificate_key /etc/nginx/tls/privkey.pem;
        location / { proxy_pass http://app_backend; }
    }
}
```

Before `reuseport`, nginx serialized `accept()` behind a userspace accept mutex; with it, the kernel does the handoff. The trade-off is that the balance is now hash-based: one very busy client (a mobile app hitting you through carrier NAT, for example) pins to one worker instead of being spread by nginx.

**Envoy** — off by default, enabled per listener. This is the flag Envoy's own hot-restart flow relies on so a new process can take over a port while the old one drains:

```yaml
static_resources:
  listeners:
    - name: https
      address:
        socket_address:
          address: 0.0.0.0
          port_value: 443
      enable_reuse_port: true
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
                stat_prefix: ingress_http
                route_config:
                  name: local_route
                  virtual_hosts:
                    - name: app
                      domains: ["example.com"]
                      routes:
                        - match: { prefix: "/" }
                          route: { cluster: app_cluster }
                http_filters:
                  - name: envoy.filters.http.router
                    typed_config:
                      "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
```

**Gunicorn** — one flag. Combined with `--preload` and a `SIGHUP` reload it gives a Python service the same "start new, drain old" pattern:

```bash
gunicorn app:wsgi \
  --bind 0.0.0.0:8000 \
  --workers 8 \
  --reuse-port \
  --graceful-timeout 30 \
  --preload
```

**Go** — `net.Listen` does not set `SO_REUSEPORT` for you, but `net.ListenConfig` exposes the raw socket through `Control`, so the sibling binary that starts alongside the old one can take the same port:

```go
package main

import (
	"context"
	"log"
	"net"
	"syscall"

	"golang.org/x/sys/unix"
)

func main() {
	lc := net.ListenConfig{
		Control: func(network, address string, c syscall.RawConn) error {
			var setErr error
			if err := c.Control(func(fd uintptr) {
				setErr = unix.SetsockoptInt(int(fd), unix.SOL_SOCKET, unix.SO_REUSEPORT, 1)
			}); err != nil {
				return err
			}
			return setErr
		},
	}
	ln, err := lc.Listen(context.Background(), "tcp", "0.0.0.0:8080")
	if err != nil {
		log.Fatal(err)
	}
	log.Println("listening on", ln.Addr(), "with SO_REUSEPORT")
	log.Fatal(http_srv(ln))
}
```

## Graceful restart, the part nobody documents

Here is the sequence that causes connection resets during a deploy, and it has nothing to do with the socket option:

1. Old process owns a listener. Clients connect. Some connections are still in the **accept queue** (SYN-ACK sent, `accept()` not yet called).
2. New process starts, sets `SO_REUSEPORT`, binds successfully. Now two listeners share the port.
3. Old process is told to shut down and closes its listening socket — without draining the queue.
4. Connections that the kernel had already assigned to that socket are **dropped**. Clients see a reset or a timeout, even though the new process is healthy and accepting.

Linux 5.14 added a knob for exactly this. With `net.ipv4.tcp_migrate_req=1`, closing a reuseport listener reassigns pending requests from its accept queue to another listener in the same group instead of dropping them:

```bash
sysctl -w net.ipv4.tcp_migrate_req=1
# persist it
echo 'net.ipv4.tcp_migrate_req = 1' >> /etc/sysctl.d/99-tcp-migrate.conf
sysctl --system
```

The deploy sequence that actually works:

```bash
# 1. start the new binary; it joins the reuseport group
./app-v2 &
NEW_PID=$!
sleep 2                       # let it bind and warm caches
curl -fsS http://127.0.0.1:8080/healthz

# 2. stop accepting on the old process (it finishes in-flight requests)
kill -TERM $OLD_PID
sleep 5                       # in-flight drain window, longer than your longest request

# 3. it exits; connections that were queued on its socket migrate to app-v2
wait $OLD_PID || true
```

If you cannot enable `tcp_migrate_req` (older kernel, or a shared host you do not control), the fallback is `systemd` socket activation: the init system owns the listening socket and passes the same file descriptor to the new process, so there is never a moment with two listeners and never a queued connection orphaned by a closing socket.

Two related latency notes are worth pairing with this: `SO_REUSEPORT` multiplies **accept queues**, so a worker that is slow to call `accept()` has its own backlog filling up and dropping SYNs even when other workers are idle. Size `somaxconn` and the `listen()` backlog for the *per-socket* case, not the aggregate you were used to. And once a connection is established, its latency is governed by other options entirely — see our notes on [TCP_NODELAY, Nagle and delayed ACKs](../2026-12-14-tcp-nodelay-nagle-delayed-ack-40ms-latency-2026/) and on [reverse-proxy buffering and streaming timeouts](../2026-12-14-reverse-proxy-buffering-timeouts-sse-streaming-2026/).

## Decision matrix

| Situation | Use | Why |
|---|---|---|
| Ordinary server, one process | `SO_REUSEADDR` only | `SO_REUSEPORT` adds a group with one member and no benefit |
| nginx / Envoy / Gunicorn with multiple workers | `SO_REUSEPORT` | Kernel-level accept distribution, no userspace lock contention |
| Zero-downtime binary upgrade with no LB | `SO_REUSEPORT` + `tcp_migrate_req=1` | New process joins the group; old process drains; queued connections migrate |
| HAProxy with `nbthread` | Single listener, threads | One process, one accept queue, threads share it — reuseport adds nothing |
| WebSocket / long-lived streaming where workers hold state | Reverse proxy in front, or sticky routing | One connection = one worker forever; hashing cannot rebalance load |
| Windows server | `SO_EXCLUSIVEADDRUSE` | Prevents another process from binding your port |
| Any host with a PORT you do not want other users to grab | Skip reuseport | Same-uid restriction is the only protection; a compromised service account can join the group |

## Pitfalls that bite in production

**Port hijacking is only blocked by uid, not by capability checks.** All sockets in a reuseport group must have the same effective UID, which stops user A from intercepting user B's traffic — but any process running as the same user can join the group and receive connections. If you run unrelated services under one account, do not reuse the option between them.

**Each socket has its own accept queue.** A worker doing blocking work (a slow GC pause, a Python worker blocked on a lock) will overflow its own backlog while the rest are idle. Linux drops the SYN or sends a reset depending on `tcp_abort_on_overflow`. Monitoring per-worker `ListenOverflows` in `nstat` is how you catch it.

**Long-lived connections pin to a worker permanently.** A gRPC stream or WebSocket established during a deploy stays on the old process until *that* process exits, regardless of how many new workers start. Your `terminationGracePeriodSeconds` / `--graceful-timeout` must exceed your longest-lived connection, or you will cut live streams.

**UDP is the hard case.** For UDP services (including QUIC/HTTP3), the kernel hash changes when the client's source port changes — and QUIC clients change source port deliberately when they migrate from Wi-Fi to cellular. That is why production QUIC servers use a BPF reuseport selector keyed on the connection ID rather than accepting the default hash.

**`SO_REUSEPORT` does not make `TIME_WAIT` disappear.** It does not change the state of client-side sockets that closed first. If you are chasing `EADDRINUSE` on an outbound connection, the option you want is `SO_REUSEADDR` or `SO_LINGER`, not reuseport.

**Don't confuse it with the request-level hashing you probably want.** Reuseport hashes at the connection level. Session affinity, per-tenant routing, and weighted splits belong in nginx `hash`, Envoy `ring_hash`, or a custom BPF selector. The [self-hosted reverse proxy comparison](../2026-04-29-openresty-vs-nginx-vs-caddy-self-hosted-web-server-guide-2026/) covers which of those supports what, and the [I/O multiplexing benchmark](../2026-12-20-epoll-vs-poll-vs-select-io-multiplexing-kqueue-iocp/) explains why accept-handling cost stops mattering once you are on epoll.

## FAQ

**Does `SO_REUSEPORT` require `SO_REUSEADDR` too?**
No, but almost every implementation sets both. `SO_REUSEPORT` alone allows binding alongside other reuseport listeners; `SO_REUSEADDR` additionally permits rebinding over `TIME_WAIT` sockets, which you want after a crash. nginx, Envoy and Gunicorn all set both under the hood.

**Why does my second `bind()` still fail with `EADDRINUSE`?**
Because the first socket did not set `SO_REUSEPORT`. The kernel only permits a second listener if *both* sockets opted in when they were created, and they must be bound to the same address and port with the same protocols. A mismatch — one bound to `0.0.0.0`, the other to `127.0.0.1` — also fails.

**Is `SO_REUSEPORT` a load balancer?**
It distributes connections, not load. The kernel hashes the 4-tuple and hands the connection to one socket; it has no idea how busy that worker is. If one client opens 1,000 keep-alive connections to one destination, those connections hash by source port so they *do* spread, but a single connection's entire life stays on one worker.

**Why do all my local tests hit the first listener?**
Loopback traffic is a pathological case for the hash — in our test on Linux 6.17, 1,000 sequential localhost connections all landed on listener #0. Test from a second machine, or over a veth pair, before concluding the grouping is broken. If production is also uneven, look at client count (few, long-lived clients) rather than the option itself.

**Do I still need a reverse proxy if I use `SO_REUSEPORT`?**
Yes, for routing, TLS termination, retries, and health checking. `SO_REUSEPORT` only replaces the userspace accept lock and enables in-place restarts. It will not retry a request on another worker, nor stop sending traffic to a worker that is alive but broken.

**What is the safest graceful reload alternative?**
`systemd` socket activation: `ListenStream=8080` in the `.socket` unit, the service receives the fd via `LISTEN_FDS`. It works with any kernel version, avoids two simultaneous listeners, and never orphans queued connections — at the cost of coupling deployment to the init system.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "SO_REUSEPORT vs SO_REUSEADDR in 2026: Zero-Downtime Restarts Without a Load Balancer",
  "description": "What SO_REUSEPORT and SO_REUSEADDR each do, how Linux hashes connections across listener groups, and the exact nginx, Envoy, Gunicorn and Go configuration plus accept-queue traps.",
  "datePublished": "2026-12-20",
  "dateModified": "2026-12-20",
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
