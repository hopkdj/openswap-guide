---
title: "TCP_NODELAY vs Nagle's Algorithm: Fixing the 40 ms Latency Tax in 2026"
date: "2026-12-14"
tags: ["networking", "tcp", "latency", "linux-networking"]
draft: false
cover: "/img/screenshots/nginx-logo.jpg"
---

Your RPC service handles 3,000 requests per second, the CPU sits at 8%, the network is idle — and yet the p99 latency chart has a floor at exactly **40 ms**, then 80 ms, then 120 ms. That staircase is not random jitter. It is two 1980s algorithms arguing with each other: **Nagle's algorithm** on the sender and **delayed ACK** on the receiver. Both were written to protect the network from tiny packets. Together they turn an innocent pair of writes into a fixed timer wait on every single request.

This is one of the cheapest performance problems to fix — usually a one-line socket option — and one of the most commonly misdiagnosed. Below: what each mechanism actually does, how to reproduce the stall yourself, what to change in nginx, Go, Java and Python, and the traps that make people revert the fix.

## TL;DR

- **Request/response traffic over TCP (RPC, HTTP APIs, database drivers): set `TCP_NODELAY` on both ends.** Nagle only helps bulk streams; on interactive traffic it just adds a timer.
- **Serving static files with nginx: keep `tcp_nodelay on` (default) and add `tcp_nopush on` with `sendfile on`.** They are not opposites — one flushes headers, the other packs them with the first chunk of the file.
- **Assembling one big response from many small writes: use `TCP_CORK` or `MSG_MORE`**, not a pile of `write()` calls hoping the kernel merges them.
- **Bulk transfer (rsync, object storage, image pulls): leave Nagle alone.** Disabling it there multiplies packet count and softirq CPU for no latency win.
- **Still seeing 40 ms after setting `TCP_NODELAY`?** Check `net.ipv4.tcp_autocorking`, then check whether your "writes" are actually 4 KB JSON blobs being sent one field at a time.

## Nagle and delayed ACK: what each one is protecting

Nagle's algorithm (RFC 896, 1984) is a sender-side rule: **while there is unacknowledged data in flight, do not send a new small segment.** Buffer small writes until either a full MSS can be assembled or the outstanding data gets ACKed. On a telnet-era link this prevented 40-byte keystroke packets from crowding out bulk traffic. Delayed ACK (RFC 1122) is the receiver-side mirror: **do not ACK every segment immediately** — wait a moment in case there is response data to piggyback the ACK onto. RFC 1122 allows up to 200 ms; Linux uses a 40 ms floor with a "quickack" heuristic that disables the delay when traffic looks lossy or out-of-order.

Either one alone is harmless. Together they deadlock into a timer:

```
client                                server
  write(4B header)  ---> seg1
                                        recv(4) returns 4 bytes
                                        "should I ACK now? maybe data is coming" -> hold ACK
  write(4B body)   [held by Nagle: seg1 still unacked]
                                        (still waiting for the next read to fill)
                    ... 40 ms timer fires ...
  <--- delayed ACK for seg1 -------------------
  seg2 sent --->                        recv(4) returns, response written
```

The request needed two round trips' worth of ACK timing to deliver eight bytes. This is the classic **write-write-read** pattern, and it is still everywhere: HTTP/1.1 header and body written by different code paths, TLS record boundaries, protobuf framing, and any client that sends a length prefix and a payload separately.

## The knobs compared

| Mechanism | What it holds back | State | Default | Use it when |
|---|---|---|---|---|
| Nagle (RFC 896) | A small segment while unacked data is outstanding | Per-socket, on unless disabled | Enabled | Bulk streams only |
| Delayed ACK (RFC 1122) | The ACK itself, hoping to piggyback | Per-connection heuristic | Linux 40 ms floor | Never intentionally |
| `TCP_NODELAY` | Nothing — disables Nagle | Socket lifetime | Off at API level; **on** in Go and Netty | RPC, APIs, interactive |
| `TCP_CORK` | Partial segments until uncork or 200 ms | Until uncorked | Off | Header + body assembly |
| `MSG_MORE` | Same as cork, per call | Single `write`/`send` | Off | Bulk multi-part messages |
| `TCP_QUICKACK` | Disables delayed ACK briefly | **Resets itself** — must re-arm | Off | Rare: latency-critical receiver |
| `tcp_autocorking` | Coalesces even NODELAY sockets | Sysctl, kernel ≥ 4.1 | On (`1`) | A/B test only |

## Decision matrix

| Your situation | Pick | Why |
|---|---|---|
| gRPC / HTTP RPC, small payloads, many round trips | `TCP_NODELAY` both ends + batch writes | Removes the write-write-read timer |
| nginx or Caddy serving files | `sendfile` + `tcp_nopush` + `tcp_nodelay` | Headers and first chunk leave in one packet |
| Response built from 20 fragments | `TCP_CORK` or `MSG_MORE` | One full MSS instead of 20 packets |
| Reverse proxy → upstream over kept-alive connections | HTTP/1.1 keepalive pool, NODELAY on | Avoids reconnect ACKs and handshake cost |
| Still 40 ms with NODELAY everywhere | Check `tcp_autocorking`, qdisc, app batching | The timer is gone; something else coalesces |
| rsync, S3 uploads, container image pulls | Leave Nagle on | You want MSS-sized segments, not per-write packets |

## Reproduce it in ten minutes

Two tiny programs are enough to see the timer with your own eyes. Run the server and client on **different hosts or different network namespaces** — loopback ACK timing is not representative.

```python
# server.py - deliberately a two-read server, the shape that triggers delayed ACK
import socket
s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("0.0.0.0", 9009))
s.listen(16)
c, _ = s.accept()
header = c.recv(4)          # first segment arrives -> ACK is delayed
body = c.recv(4)            # Nagle is holding the body until that ACK
c.sendall(b"OK")
c.close()
```

```python
# client.py - two writes and a read, measured twice with and without TCP_NODELAY
import socket, time
for nodelay in (0, 1):
    s = socket.create_connection(("SERVER_IP", 9009))
    s.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, nodelay)
    t0 = time.perf_counter()
    s.sendall(b"PING")      # length prefix
    s.sendall(b"1234")      # payload, written separately
    s.recv(2)
    print("TCP_NODELAY=%d  %.1f ms" % (nodelay, (time.perf_counter() - t0) * 1000))
    s.close()
```

With `TCP_NODELAY=0` expect a stall close to **40 ms** on a real link; with `1`, roughly the RTT. Do not trust anyone's benchmark numbers, including these: timer floors, kernel versions and qdisc/pacing settings all shift the result. The signature to look for is *quantization* — p99 at 40, 80, 120 ms rather than a smooth curve.

## nginx: two directives that are not opposites

People often assume `tcp_nopush` and `tcp_nodelay` are a toggle pair. They are not: `tcp_nopush` (which maps to `TCP_CORK`) is only meaningful **because `sendfile` is on** — it lets nginx put the response headers into the same packet as the beginning of the file. `tcp_nodelay` applies to everything else and is already `on` by default.

```nginx
server {
    listen 443 ssl;
    sendfile    on;
    tcp_nopush  on;   # pack headers + first file chunk; requires sendfile
    tcp_nodelay on;   # default: flush small writes immediately

    location /static/ { root /var/www; }
}

# Upstreams are a different story: HTTP/1.0 closes each request.
upstream app {
    server 127.0.0.1:8080;
    keepalive 32;
}
server {
    location /api/ {
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_pass http://app;
    }
}
```

Without `proxy_http_version 1.1` and an empty `Connection` header, the upstream pool is never reused, so every request pays a handshake plus a fresh socket's Nagle/delayed-ACK dance. If you are chasing tail latency on a reverse proxy, this is usually worth more than any kernel sysctl.

## Application code: three one-liners and one surprise

**Go already did it.** Go's `net` package sets `TCP_NODELAY` by default on every TCP connection, which is why Go services rarely show the 40 ms staircase unless someone deliberately turns it off.

```go
conn, err := net.Dial("tcp", "127.0.0.1:9009")
if err != nil {
    return err
}
if tc, ok := conn.(*net.TCPConn); ok {
    tc.SetNoDelay(true)   // already the default; explicit for the next reader
}
```

**Java and Netty:** `socket.setTcpNoDelay(true)` on plain sockets; Netty's `ChannelOption.TCP_NODELAY` is enabled by default, so look for code that explicitly sets it to `false`.

**Python:** the `socketserver` framework leaves Nagle on unless you flip the class attribute — an easy thing to miss when your RPC server is a `StreamRequestHandler` subclass.

```python
import socketserver

class Handler(socketserver.StreamRequestHandler):
    disable_nagle_algorithm = True   # default False -> Nagle stays on
    def handle(self):
        header = self.rfile.read(4)
        body = self.rfile.read(4)
        self.wfile.write(b"OK")
```

**The surprise:** the kernel has its own coalescing since 4.1. `tcp_autocorking` merges sends when the qdisc already holds a packet for that flow — *even on sockets with `TCP_NODELAY`*. On a busy host with multiple queued packets, you can still see delayed arrivals after setting the socket option.

```bash
sysctl net.ipv4.tcp_autocorking        # 1 = on, default
sysctl -w net.ipv4.tcp_autocorking=0   # only for an A/B measurement, then revert
```

If disabling it changes nothing, put it back: the flag trades latency for packet count globally, and the real problem is likely elsewhere.

## Measure before and after

Do not tune by folklore. Three commands answer almost every question.

```bash
# Per-socket RTT, cwnd, send queue, quickack state
ss -ti dst 10.0.0.5

# Watch the wire: gaps of 40 ms between segments are the fingerprint
tcpdump -i any -nn -ttt -c 40 'tcp port 9009'

# See the application's own write pattern with durations
strace -f -tt -T -e trace=sendto,recvfrom,write -p $(pidof myapp)
```

In `ss -ti` look at `rtt` (if RTT is 40 ms, you have a routing problem, not a Nagle problem), `send`/`cwnd` (a permanently full send queue points at the receiver), and `quickack 1`. In `strace`, two `sendto` calls **40 ms apart** with a sub-millisecond read in between is Nagle, confirmed. If your writes are already 16 KB each, Nagle cannot be holding anything — go look at TLS record sizes and upstream connection reuse instead.

## Pitfalls worth the read

1. **`TCP_NODELAY` everywhere has a cost.** A service doing 50,000 small writes per second with NODELAY produces 50,000 packets and a matching interrupt storm. Fix the write pattern (buffer, `writev`, `MSG_MORE`) before you blame the kernel.
2. **`TCP_CORK` and `TCP_NODELAY` are mutually exclusive in spirit.** Setting cork then NODELAY (or the reverse) on the same socket is how you get "it worked in staging" latency.
3. **`TCP_QUICKACK` is not sticky.** The kernel resets it after each use; code that calls `setsockopt` once at startup has no effect. That is a feature — it means you rarely need it at all.
4. **Loopback hides the problem.** Two processes on the same host often ACK immediately, so your test passes and production stalls. Reproduce across a veth pair or two machines.
5. **Nagle is not the same as keepalive.** `tcp_keepalive` probes dead peers after hours; it has nothing to do with latency. Confusing the two wastes an afternoon in `sysctl`.
6. **HTTP/2 and TLS do not automatically fix it.** TLS can buffer small records into one segment, which *masks* the issue, but a server that flushes each record and a proxy that re-frames will bring it back. The socket option is still the reliable fix.
7. **Reader-side batching is a real fix too.** If your handler can read a length prefix and then read exactly N bytes in one `recv` loop, the receiver ACKs the header together with data and the timer never starts. Cheaper than a global sysctl change.

## Why fix this on your own hardware

If you self-host an API gateway, a database, or an object store, you own both ends of every connection — something you cannot do with a managed service. That control is the whole point: you can set the socket option on the client, keep the upstream pool alive, and watch the segments with `tcpdump` instead of filing a support ticket. For the wider picture, our [TCP congestion control guide](../2026-05-21-self-hosted-tcp-congestion-control-bbr-cubic-fq-codel-guide/) covers BBR, CUBIC and fq_codel, and if the 40 ms staircase is not what you are seeing, our [PMTU and jumbo frame diagnosis guide](../2026-12-14-mtu-pmtu-black-hole-jumbo-frames-diagnosis-2026/) covers the black-hole variant. Streaming and long-lived responses have their own buffering traps, covered in [reverse proxy buffering and SSE timeouts](../2026-12-14-reverse-proxy-buffering-timeouts-sse-streaming-2026/).

## FAQ

**Is `TCP_NODELAY` safe to enable on both ends?**
Yes for request/response traffic. The only cost is more packets when the application writes small fragments; both ends being correct does not double-count anything. For bulk streams it is counterproductive — leave it off.

**Why are my p99 numbers at exactly 40 ms and 80 ms multiples?**
That quantization is a timer, not congestion. Nagle plus delayed ACK produces one 40 ms wait per write-write-read round trip; two sequential round trips produce 80 ms. Confirm with `strace` timestamps and `tcpdump` gaps before changing anything.

**Go sets `TCP_NODELAY` by default — why is my Go client still slow?**
Because the kernel may still coalesce with `tcp_autocorking`, or because the delay is upstream (TLS handshakes, connection pool exhaustion, a reverse proxy without keepalive). Check `ss -ti` for a full send queue and `strace` for the actual write pattern.

**Does this affect database connections?**
Yes — PostgreSQL and MySQL clients that send a query and then parameters separately hit the same pattern, and many driver defaults were changed over the years for exactly this reason. Check the driver's socket option rather than assuming.

**Should I set `tcp_autocorking=0` on production servers?**
No, not as a default. It is a diagnostic step. Measure with it toggled; if the difference is real, you have found a coalescing problem, but the durable fix is usually at the application's write boundaries.

**Is there a downside to `tcp_nopush` in nginx?**
`tcp_nopush` holds the final partial packet briefly, which is exactly what you want when bundling headers with a file. If your server sends many tiny dynamic responses and you have disabled `sendfile`, the directive does nothing at all — check `sendfile` first.

**What about UDP or QUIC?**
Neither Nagle nor delayed ACK exists in UDP; QUIC implements its own pacing and ACK policy in user space. If you have migrated to HTTP/3, these two knobs stop being your problem entirely.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "TCP_NODELAY vs Nagle's Algorithm: Fixing the 40 ms Latency Tax in 2026",
  "description": "Why RPC calls stall at 40 ms: Nagle's algorithm plus delayed ACK, how to reproduce it, and what to set in nginx, Go, Java and Python.",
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
