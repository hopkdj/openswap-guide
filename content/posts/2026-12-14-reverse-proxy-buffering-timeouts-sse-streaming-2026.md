---
title: "504s, Frozen Progress Bars and Dead SSE: Fixing Reverse Proxy Buffering in 2026"
date: "2026-12-14"
tags: ["networking", "nginx", "caddy", "traefik", "troubleshooting"]
draft: false
cover: "/img/screenshots/traefik-dashboard-buffering.jpg"
description: "Uploads that stall at 100%, SSE streams that deliver one event and stop, 413 and 504 errors that only happen through the proxy. Here is every buffering, body-size and timeout knob in nginx, Caddy, Traefik and HAProxy."
---

Your upload progress bar hits 100% and then hangs. Sixty seconds later: `504 Gateway Timeout`. Or your live dashboard uses Server-Sent Events, works perfectly against the app port, and through the reverse proxy delivers exactly one event and then goes silent forever. Or a user tries to upload a 40 MB PDF and gets `413 Request Entity Too Large` from a server whose application limit is 100 MB.

Every one of these is the proxy doing its job too well. Proxies buffer by design — it protects slow backends from slow clients — but buffering, body limits and timeout defaults are tuned for short API calls, not for uploads, streams, or reports that take ninety seconds to build.

This is the reference for the knobs that actually matter, in all four proxies people self-host, with the exact config lines.

## TL;DR

- **Uploads hang at 100%** → the proxy already buffered the whole body and is now waiting on a backend that is still working. Raise `proxy_read_timeout` (nginx), `timeout server` (HAProxy), or remove the artificial cap entirely.
- **Streaming stalls after the first chunk** → response buffering. Turn it off: nginx `proxy_buffering off` **plus** `X-Accel-Buffering: no`, Caddy `flush_interval -1`, Traefik `buffering` middleware, HAProxy `option http-buffer-request` off.
- **`413` before your app ever logs the request** → `client_max_body_size` (nginx defaults to **1 MB**), `request_body { max_size }` (Caddy), `buffering.maxRequestBodyBytes` (Traefik).
- **`504` at a suspiciously round number (30/60/100s)** → a fixed timeout in the chain. Find which component counts down and fix that one; raising everything is how you get a five-minute hang instead of a fast error.
- **Order matters:** client timeout → proxy read timeout → upstream keepalive → application timeout. The *smallest* one wins, and it is almost never the one you edited.

## Default behavior, side by side

Before you change anything, know what you are changing. This table is the shape of each proxy's defaults; confirm the exact values for your version, because all four have moved these around between major releases.

| Behavior | nginx | Caddy | Traefik v3 | HAProxy |
|---|---|---|---|---|
| Request body size limit | **1 MB** (`client_max_body_size`) | Unlimited unless `request_body` set | Unlimited unless buffering middleware set | No limit by default |
| Response buffering | **On** (`proxy_buffering on`) | No buffering, flushes immediately (`flush_interval -1`) | Off; opt-in `buffering` middleware | Off unless `option http-buffer-request` |
| Request buffering | **On** (`proxy_request_buffering on`) | Streams to upstream | Streams | Off by default |
| Default read/response timeout | **60s** (`proxy_read_timeout`) | No artificial response timeout | No default response timeout | **None unless you set one** — always set it |
| WebSocket support | Needs `Upgrade`/`Connection` headers | Automatic | Automatic | Needs `timeout tunnel` |
| SSE / streaming knob | `proxy_buffering off` + `X-Accel-Buffering: no` | `flush_interval -1` (default) | `responseForwarding.flushInterval` | `timeout tunnel` + no buffering |
| Typical first failure | `413` at 1 MB, `504` at 60s | Rarely the proxy's fault | Missing flush on long streams | Silent hang (no timeout configured) |

Two rows deserve emphasis. nginx's 1 MB body limit and 60-second read timeout are the source of more "it works locally" bug reports than any other two defaults on this page. And HAProxy's lack of default timeouts is the inverse trap: connections can pile up forever because nothing ever gives up.

## Decision matrix: symptom to knob

| Symptom | Real cause | Where to fix |
|---|---|---|
| `413` with an empty app log | Body limit at proxy layer | `client_max_body_size` / `request_body max_size` |
| `504` exactly 60s after request start | `proxy_read_timeout` | nginx location or `proxy_send_timeout` |
| `504` after 30s with a healthy backend | Upstream/transport timeout | Traefik `respondingTimeouts`, Caddy transport `dial_timeout` |
| Streaming stops after first chunk | Buffering or compression | `proxy_buffering off`, disable gzip for that route |
| WebSocket closes every 60s | Idle timeout on the tunnel | `timeout tunnel`, `proxy_read_timeout` for ws route |
| Upload progress reaches 100% then stalls | Request buffering + slow backend | `proxy_request_buffering off` |
| Large download eats gigabytes of RAM | Response buffering to disk/memory | `proxy_max_temp_file_size 0`, or buffer off |
| Works on app port, fails via proxy | Hop-by-hop headers or HTTP/1.0 | `proxy_http_version 1.1`, `Connection ""` |

## Why buffering exists, and when it becomes the bug

A reverse proxy that buffers means: read the entire client request into memory or a temp file, then talk to the backend; read the entire backend response, then dribble it to the client. Benefits are real — a backend thread is never held hostage by a 3G client, and a crashed backend mid-response is invisible if the buffer already has the bytes.

The cost is latency and memory. For a 20 ms JSON API, irrelevant. For an event stream, fatal: the proxy holds events until the buffer flushes, which may be never for a stream that sends one event per minute. For a 2 GB upload, you have just converted a streaming transfer into a disk write plus a disk read.

The rule that keeps you out of trouble: **stream the routes that are streams, buffer the routes that are request/response.** A chat endpoint and a report download have opposite needs, and they should not share a `location` block.

## nginx: the four lines that fix 90% of it

```nginx
# /etc/nginx/conf.d/app.conf
server {
    listen 443 ssl;
    http2 on;
    server_name app.example.com;

    # 1. Body limit: default is 1 MB and it fires before your app sees anything
    client_max_body_size 100m;
    client_body_timeout 300s;

    # Upload endpoint: do not buffer the body, stream it upstream
    location = /api/upload {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_request_buffering off;      # send bytes as they arrive
        proxy_read_timeout 300s;          # backend may take minutes to respond
        proxy_send_timeout 300s;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 2. SSE / streaming endpoint: no buffering, no compression, no caching
    location = /api/events {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";    # keepalive to upstream, not "close"
        proxy_buffering off;
        proxy_cache off;
        gzip off;                          # gzip on a stream = no stream
        chunked_transfer_encoding on;
        proxy_read_timeout 3600s;          # idle streams must not be reaped
        add_header X-Accel-Buffering no;   # belt and braces for app-level responses
    }

    # 3. WebSocket endpoint
    location /ws/ {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

    # 4. Default API: buffering is fine, timeouts just need to be honest
    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_read_timeout 120s;
        proxy_connect_timeout 5s;
        proxy_max_temp_file_size 0;        # never spill big responses to disk
    }
}
```

Two nginx specifics that cost people entire afternoons:

- **`proxy_buffering off` alone is not always enough.** If the upstream response carries no `Content-Length` and the application sets its own buffering (many frameworks do), nginx may still coalesce. Setting `X-Accel-Buffering: no` from the application — or as a header in the proxy — is the reliable switch.
- **`proxy_http_version 1.1` is mandatory for streaming and WebSockets.** The default is HTTP/1.0 to the upstream, which does not support chunked transfer or upgrade, so your perfectly configured `Connection "upgrade"` is silently dropped.

Test the streaming route without a browser, so you can see the timing:

```bash
curl -N -H "Accept: text/event-stream" https://app.example.com/api/events
# -N disables curl's own buffering. If events arrive one per second here but
# arrive in bursts of 10 in the browser, the proxy (or the browser tab's
# compression) is buffering — not your app.
```

## Caddy: streaming is the default, so the bugs are elsewhere

Caddy flushes responses immediately unless you ask it not to. That means most Caddy streaming problems are not Caddy's buffering but an upstream or transport timeout:

```caddyfile
app.example.com {
    # Body limit: unlimited by default — set one deliberately
    request_body {
        max_size 100MB
    }

    # Long uploads and slow backends
    reverse_proxy app_backend:8080 {
        flush_interval -1              # immediate flush; correct for SSE/streams
        transport http {
            dial_timeout 5s
            response_header_timeout 300s   # backend may think for minutes
            read_timeout 3600s             # long-lived streams
        }
    }

    # Everything else keeps defaults; add explicit timeouts only where justified
    reverse_proxy /api/* api_backend:9000 {
        transport http {
            dial_timeout 3s
            response_header_timeout 60s
        }
    }

    encode gzip
}
```

If you set `flush_interval` to a positive number you have just reintroduced buffering — it exists to batch small writes, which is the opposite of what a stream wants. And `encode gzip` combined with SSE will hold data until the compression window fills: exclude the stream path from compression, or accept a stream that arrives in unpredictable chunks.

## Traefik: buffering is opt-in, timeouts are not obvious

Traefik does not buffer responses by default, but it has three separate timeout layers that all produce `504`s with different timing, plus middleware that will happily buffer if you enable it.

```yaml
# Dynamic configuration
http:
  middlewares:
    # Only for endpoints where you WANT request buffering (protect a fragile backend)
    upload-buffer:
      buffering:
        maxRequestBodyBytes: 104857600   # 100 MB, or the proxy rejects with 413
        memRequestBodyBytes: 2097152     # spool to disk beyond 2 MB
        maxResponseBodyBytes: 10485760
        retryExpression: "IsNetworkError() && Attempts() < 2"

    # Streaming endpoint: no buffering middleware, flush frequently
    no-buffer:
      buffering:
        maxResponseBodyBytes: 0

  serversTransports:
    long-lived:
      responseHeaderTimeout: 300s
      idleConnTimeout: 3600s

  services:
    events:
      loadBalancer:
        serversTransport: long-lived
        responseForwarding:
          flushInterval: 100ms     # do not wait for a full buffer before sending
        servers:
          - url: "http://app:8080"

  routers:
    events:
      rule: "Host(`app.example.com`) && Path(`/api/events`)"
      service: events
      entryPoints: [websecure]

# Static configuration: entrypoint-level timeouts
entryPoints:
  websecure:
    address: ":443"
    transport:
      respondingTimeouts:
        readTimeout: 0        # 0 disables — required for long-lived streams
        writeTimeout: 0
        idleTimeout: 3600s
```

The trap here is `readTimeout` on the entrypoint: it is an *idle* read timeout applied to the connection, and a value tuned for a normal API (say 60s) will kill a stream that legitimately sends one event every two minutes. Set it to `0` on the entrypoint that serves streams, and control timeouts per service instead.

## HAProxy: the one that hangs forever

HAProxy's defaults are safe in the sense that nothing is buffered — and dangerous because nothing times out. A stalled backend connection can sit open indefinitely, and there is no log line because nothing failed.

```haproxy
# /etc/haproxy/haproxy.cfg
global
    maxconn 4096

defaults
    mode http
    option httplog
    timeout connect 5s
    timeout client  60s      # client inactivity — NOT total request duration
    timeout server  60s      # backend inactivity
    timeout http-request 30s # headers must arrive within this
    timeout http-keep-alive 10s

frontend fe_app
    bind *:443 ssl crt /etc/ssl/private/app.pem alpn h2,http/1.1
    default_backend be_app

backend be_app
    balance roundrobin
    # 1. Do NOT buffer request bodies unless you must: keeps uploads streaming
    # option http-buffer-request      # <-- leave commented out
    server app1 10.0.0.11:8080 check

backend be_events
    balance roundrobin
    # 2. Tunnel mode: no inspection, no idle reaping, for SSE and WebSockets
    timeout server 1h
    timeout client 1h
    timeout tunnel 1h
    server app1 10.0.0.11:8080 check

backend be_upload
    balance roundrobin
    timeout server 5m
    timeout client 5m
    server app1 10.0.0.11:8080 check
```

`timeout client` and `timeout server` are **inactivity** timers, not request-duration limits — a 40-minute upload that is actively transferring will not trip a 60s timeout. A backend that accepts the connection and then thinks for 90 seconds will. That distinction is why "it times out even though data is flowing" usually points at `timeout http-request` or an application-level limit, not the proxy.

## The timeout ladder: find who gives up first

Every request through a proxy chain passes through a stack of independent clocks:

1. **Browser / client** — fetch has no default timeout, but HTTP clients in code often do (Go's default `http.Client` has none; many wrappers set 30s).
2. **CDN or cloud LB** — Cloudflare cuts at 100 seconds on the free/pro tiers; AWS ALB idle timeout defaults to 60 seconds.
3. **Your reverse proxy** — nginx `proxy_read_timeout` 60s by default.
4. **Upstream connection pool** — keepalive idle timeouts, Traefik `idleConnTimeout`.
5. **Application / framework** — Gunicorn `--timeout 30`, Puma, PHP `max_execution_time 30`, Node server timeouts.
6. **Database or job** — statement timeout, lock wait timeout.

The fix is not "raise everything to 3600 so it never times out" — that turns a clean error into a mystery hang and holds worker slots hostage. The correct pattern is a **staircase**: each layer's timeout slightly larger than the layer it wraps, so the innermost component fails first with a useful error, and the proxy reports it instead of inventing a `504`.

```text
app 30s  <  proxy read 35s  <  upstream LB idle 40s  <  CDN 100s
```

For genuinely long work (report generation, video transcoding, big imports), do not stretch timeouts at all: return `202 Accepted` with a job ID and poll. Timeout ladders are for requests, and a request that needs five minutes is a job.

## Pitfalls worth the read

1. **`gzip on` silently defeats `proxy_buffering off`.** Compression needs a window; a stream inside a compression window is not a stream. Exclude the SSE path from `gzip`/`encode`, or send `Content-Encoding: identity`.
2. **`proxy_cache` on an event stream freezes it.** Even with buffering off, a cached response is served once and never updated. Add `proxy_cache_bypass`/`proxy_no_cache` for stream paths, or simply do not cache them.
3. **Cloudflare's 100-second limit is not configurable on lower tiers.** If your 504 arrives at almost exactly 100s, the proxy is innocent. Move long work to a job queue or use an Enterprise-plan feature you probably do not have.
4. **`X-Accel-Buffering: no` must come from the application** for framework-generated responses (Rails, Django streaming, Spring `SseEmitter`). A proxy-level `add_header` runs on the response before the app's own headers in some configurations — test, do not assume.
5. **HTTP/1.0 to upstream breaks WebSocket upgrades.** nginx defaults to 1.0 to upstream. `proxy_http_version 1.1` plus `Connection "upgrade"` is the pair; one without the other fails.
6. **Body limits exist in at least three layers.** nginx `client_max_body_size`, then the app framework (Spring `spring.servlet.multipart.max-file-size`, Express `body-parser` limit, PHP `post_max_size` and `upload_max_filesize`), then object storage. Raising only the first moves the `413` downstream.
7. **`request_body` limits in Caddy return `413` before routing.** If you need per-route limits, set them inside the route handler rather than globally, otherwise a legitimate large upload to one endpoint is rejected by a rule meant for another.
8. **Restarting the proxy is not enough for some changes.** nginx `reload` is fine for most directives but drops in-flight streams; HAProxy `reload` keeps old processes until connections close, which is good for streams and confusing when you expect the new config to apply instantly.
9. **HTTP/2 multiplexing hides per-connection limits.** A browser reuses one connection for many streams; a single global proxy timeout can kill unrelated requests together, which looks like random failures rather than a config error.

## Why self-host the proxy instead of paying for a managed edge

The four failures in this article are all configuration visibility problems. A managed edge gives you a dashboard and a support tier; it does not give you `ss -tin`, the ability to set `flush_interval`, or the freedom to disable compression on one route at 2 a.m. Self-hosting the proxy means the timeout ladder is yours to design — and once you write it down, these bugs stop recurring.

If you are still choosing the proxy, our [nginx vs Caddy vs Traefik comparison](../nginx-vs-caddy-vs-traefik-self-hosted-web-server-guide-2026/) covers the operational trade-offs, and the [advanced HAProxy, Traefik middleware and Envoy WASM guide](../2026-05-03-self-hosted-load-balancer-advanced-haproxy-lua-traefik-middleware-envoy-wasm/) goes deeper on programmable routing. When the proxy is also your TLS terminator, the [mutual TLS guide](../2026-04-24-self-hosted-mutual-tls-mtls-nginx-caddy-traefik-envoy-guide-2026/) shows the client-certificate settings that interact with these same timeouts.

![Traefik dashboard showing routers, services and middleware health](/img/screenshots/traefik-dashboard-buffering.jpg "Traefik dashboard — the routers and middlewares you are configuring")

## FAQ

### Why do I get 504 exactly 60 seconds after starting a request?

nginx's `proxy_read_timeout` defaults to 60 seconds and measures the gap between reads from the upstream. A backend that accepts the connection and then works silently for over a minute trips it even though it is healthy. Either raise `proxy_read_timeout` for that location or, better, stream progress or return a job ID so the request completes quickly.

### How do I know whether the proxy or the application is buffering my stream?

Run `curl -N` directly against the application port and note the timing. If events arrive one per second there but in bursts through the proxy, the proxy is buffering — check `proxy_buffering`, gzip/`encode`, and any caching layer. If they arrive in bursts on the app port too, the application or its framework is buffering before the socket.

### Is turning off buffering bad for performance?

Only for small, fast responses where batching helps. For streaming and large transfers, buffering is pure overhead: it adds latency, doubles memory or disk I/O, and delays the first byte. The practical setup is buffering on for the default API location and off for streams, uploads and downloads — which is what the nginx config in this article does.

### Why does the upload hang at 100% instead of finishing?

The client finished sending, so the progress bar is honest: the bytes are in the proxy's buffer and the proxy is now waiting for the backend to respond. With request buffering on (nginx's default for proxied locations), that wait is billed against `proxy_read_timeout`. Turn on `proxy_request_buffering off` for upload routes so the backend starts consuming immediately, and make sure the backend's own processing time fits inside the read timeout.

### Does HTTP/2 or HTTP/3 change any of this?

It changes the transport, not the buffering logic. HTTP/2 and HTTP/3 multiplex streams over one connection, which makes a single global idle timeout affect many requests at once, and QUIC's `idle_timeout` can silently close streams that were fine over TCP. Keep per-route timeouts explicit, and remember that `X-Accel-Buffering` is still an nginx-only hint — Caddy and Traefik need their own flush settings.

### What is the single most common mistake in these configs?

Setting every timeout to the same large value. It removes the fast, informative failure and replaces it with a slow, silent hang, while holding upstream worker slots for the full duration. Build a staircase instead: the innermost component should fail first, with an error the proxy can pass through.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "504s, Frozen Progress Bars and Dead SSE: Fixing Reverse Proxy Buffering in 2026",
  "description": "Every buffering, body-size and timeout knob in nginx, Caddy, Traefik and HAProxy, with real configs for SSE, WebSocket and large uploads.",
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
