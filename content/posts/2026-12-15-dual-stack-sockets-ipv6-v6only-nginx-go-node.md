---
title: "Dual-Stack Sockets in 2026: Why [::]:443 Serves IPv6 but Refuses IPv4"
date: "2026-12-15"
description: "You added an IPv6 listen line, IPv6 works, and every IPv4 client gets connection refused. The cause is two different defaults for IPV6_V6ONLY — measured here with real socket probes across nginx, Go, Node.js and Python, plus the log and allowlist problems that ::ffff: addresses create."
tags: ["ipv6", "networking", "nginx", "linux", "self-hosted"]
draft: false
cover: "/img/screenshots/nginx-logo.jpg"
---

You added one line to the nginx server block — `listen [::]:443 ssl;` — reloaded, and IPv6 clients were happy. Then a monitoring probe that talks IPv4 got `connection refused`, and `ss -lntp` showed the socket listening on `[::]:443`. Everything looks bound. Half your users cannot connect.

This is not an nginx bug. `::` is a wildcard *in the IPv6 address family*, and whether it also accepts IPv4 depends on a single socket option whose default is **set differently by different software**. Linux itself defaults to dual-stack; nginx defaults to IPv6-only. Understanding that split fixes the outage in one line and explains a whole family of other oddities — from `Address already in use` on a port that looks free, to client IPs showing up as `::ffff:10.0.0.5` in your logs.

## TL;DR

- **`::` only means "both families" when `IPV6_V6ONLY` is 0.** Linux's default for that option is `0` (`net.ipv6.bindv6only = 0`), so a raw `AF_INET6` bind on `::` accepts IPv4 through IPv4-mapped addresses.
- **nginx turns the option on by default.** Its docs: the `ipv6only` parameter "is turned on by default". So `listen [::]:443 ssl;` is IPv6-only and does **not** serve IPv4. You need a second `listen 443 ssl;` line.
- **Go and Node.js bind wildcards dual-stack.** Measured: `net.Listen("tcp", ":43212")` → `[::]:43212`; Node's `listen(43213)` → `{address: "::", family: "IPv6"}`.
- **Python does not.** `socket.create_server(("", port))` defaults to `family=AF_INET` (0.0.0.0 only). Dual-stack needs `family=AF_INET6, dualstack_ipv6=True`.
- **Once a dual-stack `::` socket exists, binding `0.0.0.0` on the same port fails** with `EADDRINUSE (98)` — measured. That is why two processes cannot "split" the families behind your back.
- **IPv4 clients arrive as `::ffff:a.b.c.d`.** String-comparing client IPs against `10.0.0.5` starts failing the day you enable IPv6.

## What Each Bind Actually Does

There are only three listening sockets in this story, and they behave very differently:

| Bind | Family | `IPV6_V6ONLY` | Accepts IPv4 | Accepts IPv6 | Coexists with `0.0.0.0:port`? |
|---|---|---|---|---|---|
| `0.0.0.0:443` | `AF_INET` | n/a | Yes | No | — |
| `[::]:443` | `AF_INET6` | `1` (nginx default) | **No** | Yes | Yes (separate socket) |
| `[::]:443` | `AF_INET6` | `0` (kernel default, Go, Node) | **Yes**, via `::ffff:` | Yes | **No** — `EADDRINUSE` |

The last row is the one that surprises people in both directions. If you bind `::` with `v6only=0`, you have already claimed the IPv4 port; a second `listen 443;` in nginx then fails with `Address already in use`. If you bind `::` with `v6only=1`, the families are independent sockets and you must bind both.

Measured on a Debian 13 host, kernel 6.17:

```
IPV6_V6ONLY default: 0
bind 0.0.0.0 on same port: 98 Address already in use
accepted peer: ('::ffff:127.0.0.1', 54960, 0, 0)
```

The third line is the important one: a plain IPv4 client connected to `127.0.0.1:43210`, and the accepting socket reported it as an IPv6 address in mapped form.

## Decision Matrix

| Your situation | What to configure | Why |
|---|---|---|
| nginx serving both families | `listen 443 ssl;` **and** `listen [::]:443 ssl;` | nginx's `ipv6only=on` default means the v6 line alone excludes IPv4 |
| nginx behind a v4-only load balancer, v6 direct | `listen 443 ssl;` + `listen [::]:443 ssl ipv6only=on;` | Explicit is better than relying on a default that changed in 1.3.4 |
| Go service, want both | `net.Listen("tcp", ":443")` | Go's wildcard listener is dual-stack already |
| Go service, want v4 only | `net.Listen("tcp", "0.0.0.0:443")` | Explicit family, no mapped addresses in logs |
| Python service, want both | `socket.create_server(("::", 443), family=AF_INET6, dualstack_ipv6=True)` | `create_server` defaults to `AF_INET` |
| Node service, want v4 only | `server.listen(443, "0.0.0.0")` | Default `::` will bind both and break IPv4-string logic |
| systemd socket unit | `ListenStream=0.0.0.0:443` and `ListenStream=[::]:443` | Two sockets; `BindIPv6Only=` controls the v6 one |
| Container publishing | `docker run -p 443:443` then verify with `docker port` | The publish step picks families; don't assume |

## nginx: the Default That Flipped in 1.3.4

The nginx `listen` directive reference is explicit:

> `ipv6only=on|off` — this parameter determines (via the `"IPV6_V6ONLY"` socket option) whether an IPv6 socket listening on a wildcard address `[::]` will accept only IPv6 connections or both IPv6 and IPv4 connections. **This parameter is turned on by default.** It can only be set once on start. Prior to version 1.3.4, if this parameter was omitted then the operating system's settings were in effect for the socket.

That last sentence is the historical trap: tutorials written before 2013 say "just add `listen [::]:80;` and you're dual-stack", because back then nginx inherited the kernel's `v6only=0`. Since 1.3.4 the default flipped and those snippets became IPv6-only. The modern, correct server block:

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name pistack.example;

    ssl_certificate     /etc/letsencrypt/live/pistack.example/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/pistack.example/privkey.pem;
    # ...
}
```

Two more nginx specifics worth memorising:

- **Do not add `ipv6only=off` to "get both in one line".** It works — and then the `listen 443 ssl;` line collides with it (`Address already in use`), and nginx's documented rule is that a parameter like `ipv6only` forces a separate `bind()` per address:port pair. Pick one style and stay consistent.
- **`listen 443 ssl;` and `listen [::]:443 ssl;` are two sockets.** A `limit_req` or `allow`/`deny` block inside the server applies to both, but a firewall rule that only opens 443 in `iptables` (v4) leaves the v6 socket unreachable. Check `ip6tables -L INPUT -n | grep 443` as well.

And the health-check variant of the outage: a local probe hitting `http://127.0.0.1/` gets `connection refused` from an nginx that listens only on `[::]:443`, because `127.0.0.1` is IPv4 and nginx is not accepting IPv4. Probes should use `[::1]` or you should bind both.

## Go and Node: Dual-Stack by Accident, Which Is Also a Problem

Go's wildcard listener opened `[::]:43212` in my test, and Node reported `{"address":"::","family":"IPv6","port":43213}`. Both are dual-stack (kernel `v6only=0`), which is what most people want — and both will hand you IPv4 peers in mapped form:

```go
// The bug: an allowlist that works on IPv4-only listeners stops working
// the moment the process listens on ":" (dual-stack) instead of "0.0.0.0:".
func allowed(remote string) bool {
    host, _, _ := net.SplitHostPort(remote) // "[::ffff:10.0.0.5]" -> "::ffff:10.0.0.5"
    return host == "10.0.0.5"               // false for IPv4 clients
}

// The fix: unmap before comparing (Go 1.18+)
func allowedFixed(remote string) bool {
    host, _, _ := net.SplitHostPort(remote)
    addr, err := netip.ParseAddr(host)
    if err != nil {
        return false
    }
    return addr.Unmap().String() == "10.0.0.5"
}
```

If you want the opposite — a deliberately v4-only listener so your logs, rate limits and allowlists stay boring — bind the address explicitly instead of the wildcard:

```go
// v4 only, never sees ::ffff: addresses
l, err := net.Listen("tcp4", "0.0.0.0:8080")
if err != nil {
    return err
}
```

Node's equivalent is `server.listen(8080, "0.0.0.0")`; the string form of the host is what selects the family. This matters more than it looks: a rate limiter keyed on `req.socket.remoteAddress` will treat `::ffff:1.2.3.4` and `1.2.3.4` as different clients if any part of your stack normalises one and not the other.

## Python: the Default That Is IPv4-Only

`socket.create_server()` is the convenient API, and its signature explains why a python service is v4-only until you say otherwise:

```python
socket.create_server(address, *, family=AF_INET, backlog=None,
                     reuse_port=False, dualstack_ipv6=False)
```

`family=AF_INET` is the default, so `create_server(("", 8000))` is `0.0.0.0:8000`. Asking for dual-stack without changing the family raises an error, as I hit in the probe:

```
ValueError: dualstack_ipv6 requires AF_INET6 family
```

The working form:

```python
import socket

srv = socket.create_server(("::", 8000), family=socket.AF_INET6, dualstack_ipv6=True)
srv.accept()   # IPv4 peers appear as ('::ffff:127.0.0.1', port, 0, 0)
```

Plain `socket.socket(AF_INET6).bind(("::", 8000))` is already dual-stack on Linux (the kernel default is `v6only=0`), so `create_server`'s guard is convenience, not a kernel restriction. The practical consequence: a WSGI/ASGI server you launch on `0.0.0.0:8000` will not answer IPv6 unless you change the bind address — and one launched on `[::]:8000` will answer both.

## Where the Mapped Addresses Leak Into Your Logs

Enabling dual-stack changes the *format* of client addresses, and four things break quietly:

1. **Access-log parsers.** `awk '{print $1}'` on a combined log gives `::ffff:203.0.113.9` instead of `203.0.113.9`. GeoIP and fail2ban jails that match on an IPv4 regex stop matching.
2. **Allowlists in application code.** Any `if client_ip in ALLOWED` where `ALLOWED` holds dotted quads, as in the Go example.
3. **nginx `allow`/`deny`.** Use both families explicitly: `allow 10.0.0.0/8;` covers IPv4, and you need `allow ::ffff:10.0.0.0/104;` or an equivalent v6 rule if the socket hands nginx mapped ports. Verify with `nginx -T` and a request from a known address; the access log tells you which form nginx saw.
4. **Database and queue session identities.** A connection limit of "one per client IP" can double-count the same host if one path normalises and another does not.

The cheap fix is to normalise at the edge: in Go, `addr.Unmap()`; in Python, `ipaddress.ip_address(host)` then `.ipv4_mapped`; in Node, `net.isIPv4()` after stripping the `::ffff:` prefix. Do it once, in the code that parses the peer address, not in seven allowlists.

## Verify Instead of Assuming

Four commands settle any dual-stack question in under a minute:

```bash
# What is actually listening, and in which family
ss -lntp | grep -E ':443|:8080'
#   *:443        -> AF_INET6 wildcard, dual-stack or v6-only depends on the app
#   0.0.0.0:443  -> AF_INET wildcard, IPv4 only
#   [::]:443     -> AF_INET6 wildcard, same caveat

# Which sockets does the process really hold? (fd -> inode -> family)
ss -lntpe | grep 443

# Is the v4 path open at all? (-4 forces IPv4, -6 forces IPv6)
curl -4 -sS -o /dev/null -w 'v4 %{http_code}\n' https://pistack.example/
curl -6 -sS -o /dev/null -w 'v6 %{http_code}\n' https://pistack.example/

# And from the inside: is the socket v6-only?
python3 - <<'PY'
import socket
s = socket.socket(socket.AF_INET6, socket.SOCK_STREAM)
print("IPV6_V6ONLY default on this kernel:", s.getsockopt(socket.IPPROTO_IPV6, socket.IPV6_V6ONLY))
PY
```

The two `curl` calls are the acceptance test for the whole article: if `-4` fails and `-6` succeeds against a host whose DNS has both an A and an AAAA record, you have exactly the nginx default described above. Fix it with the second `listen` line, not with a firewall change.

If the port refuses to bind at all, the cause is on the other side of the same coin: `EADDRINUSE` while `ss` shows nothing often means a process holds the dual-stack `::` socket, so the IPv4 bind is impossible by design.

## Pitfalls Worth the Read

- **`net.ipv6.bindv6only=1` is a global footgun.** It flips the default for every new socket on the host (including Go and Node), and the symptom is a service that worked yesterday refusing IPv4 today. Leave it at 0 and set `ipv6only` per socket instead.
- **`listen [::]:443` in a tutorial is pre-2013 advice.** The nginx default changed to `ipv6only=on` in 1.3.4; modern snippets need both lines.
- **Mixed `ipv6only=off` plus a v4 `listen` line is an `EADDRINUSE`.** nginx forces a separate `bind()` when `ipv6only` is specified, and the two sockets then overlap.
- **Dual-stack breaks "one listener per family" assumptions in scripts.** A startup check that greps `ss` for `0.0.0.0:443` will report the service as down while `*:443` is serving fine.
- **`localhost` is not `127.0.0.1`.** In `/etc/hosts`, `localhost` often maps to both `127.0.0.1` and `::1`; a client that resolves AAAA first and a server bound to v4 only gives you an intermittent `connection refused` on roughly half of the connection attempts.
- **Firewalls are per family.** Opening 443 in `iptables` does nothing for the IPv6 socket; `ip6tables` (or `nft` in the `inet` family) is a separate rule.
- **Containers add a second hop.** Publishing a port and the process listening inside the container each choose a family. After any change, `docker port <container>` shows the published bindings — check that both `0.0.0.0:443->443/tcp` and `[::]:443->443/tcp` are listed before you debug the application.

## Why This Bites Self-Hosters Specifically

A managed load balancer terminates IPv4 and IPv6 in front of you and normalises the peer address before it reaches your app, so both defaults are hidden. Self-hosted, the socket is yours: the family is decided by the `listen` line you wrote, the firewall is two rule sets, and the peer address format that reaches your code is dictated by a socket option nobody told you about. Fixing it is four lines of config — one `listen` line, one `bind()` address, one `curl -4/-6` test, and one `Unmap()` — but only if you know which default you are fighting.

Related reading: if you are bringing IPv6 up on the network side and neighbours are not resolving, our [IPv6 neighbour discovery guide](../2026-05-13-self-hosted-ipv6-neighbor-discovery-ndppd-corerad-ndp-library-guide/) covers ND proxy, `radvd`-style advertisements and the NDP library; if the socket is bound but connections hang with full accept queues, that is the [listen backlog diagnosis](../2026-11-23-listen-backlog-accept-queue-overflow-diagnosis/) — and if restarts fail with `Address already in use` while nothing is listening, our [TIME_WAIT and port exhaustion runbook](../2026-11-22-time-wait-port-exhaustion-diagnosis/) explains when that error is not the kernel's fault.

## FAQ

**Why does `listen [::]:443 ssl;` serve IPv6 but refuse IPv4 in nginx?**
Because nginx sets `IPV6_V6ONLY` to on by default, so the IPv6 wildcard socket only accepts IPv6 connections. Add `listen 443 ssl;` alongside it; the two directives create two sockets, one per family.

**Is `[::]:80` dual-stack on Linux in general?**
Only if `IPV6_V6ONLY` is 0. Linux's default is 0 (`net.ipv6.bindv6only = 0`), so a raw `AF_INET6` wildcard bind does accept IPv4 via mapped addresses — but libraries can override it, and nginx does.

**Why do I get `Address already in use` for `0.0.0.0:8080` when nothing is listening there?**
Something holds the dual-stack `[::]:8080` socket. With `v6only=0`, that socket already owns the IPv4 port, so the v4 bind fails with `EADDRINUSE (98)` — measured in this article's probe.

**Why do my logs show client IPs like `::ffff:203.0.113.9`?**
That is an IPv4-mapped IPv6 address: your listener is dual-stack, so the kernel reports IPv4 peers in mapped form. Normalise before comparing or logging — Go's `netip.Addr.Unmap()`, Python's `ipaddress.ip_address(...).ipv4_mapped`, or strip the `::ffff:` prefix in Node.

**Does Go's `net.Listen("tcp", ":8080")` bind both families?**
Yes on Linux with the default `v6only=0`: it printed `[::]:8080` in my test. Use `"tcp4"` with `0.0.0.0:8080` if you need IPv4 only, and remember that dual-stack will surface mapped addresses.

**How do I make Python's `create_server` dual-stack?**
Pass the family explicitly: `socket.create_server(("::", 8000), family=socket.AF_INET6, dualstack_ipv6=True)`. The default is `family=AF_INET`, so without arguments you get an IPv4-only socket.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Dual-Stack Sockets in 2026: Why [::]:443 Serves IPv6 but Refuses IPv4",
  "description": "IPV6_V6ONLY defaults differ by software: nginx is IPv6-only by default while Linux, Go and Node.js bind dual-stack. Measured probes, the nginx two-listen fix, Python's AF_INET default, and the ::ffff: mapped-address problems in logs and allowlists.",
  "datePublished": "2026-12-15",
  "dateModified": "2026-12-15",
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
