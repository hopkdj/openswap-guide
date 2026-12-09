---
title: "Erlang HTTP Clients in 2026: hackney vs gun vs ibrowse — HTTP/2, Pooling and the Traps Nobody Documents"
date: "2026-12-10"
tags: ["erlang", "http", "networking", "beam", "developer-tools"]
draft: false
description: "hackney vs gun vs ibrowse compared on real Erlang/OTP code: HTTP/2 and HTTP/3 support, connection pooling, streaming bodies, and the socket leaks that bite in production."
---

Every Erlang service eventually becomes an HTTP client. A release check that calls GitHub, a payment gateway integration, a metrics push to an internal collector, a webhook fan-out to 40 customer endpoints. You pick a library in five minutes and then live with that decision for three years — and the differences between the three realistic options are not in the "hello world" examples, they are in what happens when a connection dies mid-stream at 3 a.m.

This article compares the three libraries that actually matter in the Erlang/OTP ecosystem in 2026: **hackney** (1,417 stars, last push 2026-11-30), **gun** (949 stars, 2026-12-07) and **ibrowse** (516 stars, 2026-05-01). All numbers pulled from GitHub at publish time.

## TL;DR — The Verdict Before the Details

**Use `hackney` for ordinary API calls.** It is the pragmatic default: a synchronous-looking API that still supports HTTP/2, per-host connection pools, streaming request and response bodies, and async delivery of response chunks. If your job is "call this endpoint, parse the JSON, handle the error", hackney gets out of your way.

**Use `gun` when you need protocol control or concurrency on a single connection.** Gun gives you one process per connection with explicit stream references, so 50 concurrent requests over one HTTP/2 connection cost one process instead of 50. It is also the only one of the three with first-class WebSocket support in the same API.

**Only use `ibrowse` for legacy compatibility.** It is HTTP/1.1 only, its API is synchronous and blocking per request, and its main selling point in 2026 is that it is already in your dependency tree. That is a legitimate reason — just do not choose it for new work.

## Side-by-Side Comparison

| | **hackney** | **gun** | **ibrowse** |
|---|---|---|---|
| Stars | 1,417 | 949 | 516 |
| Last push | 2026-11-30 | 2026-12-07 | 2026-05-01 |
| HTTP/1.1 | Yes | Yes | Yes |
| HTTP/2 | Yes (ALPN) | Yes (native, no ALPN required) | No |
| HTTP/3 / QUIC | Experimental, opt-in | No | No |
| WebSocket client | Yes | Yes | No |
| Connection model | Pool of `gen_statem` processes | One connection = one process, multiplexed streams | Pool of worker processes |
| Pooling | Built-in, per-host or named pools | Manual — you keep the connection process | Built-in session pool |
| Streaming bodies | Request and response | Request and response, per stream | Response only (chunked / async) |
| Async delivery | `{async, once}` style chunk messages | Messages tagged with `StreamRef` | `{stream_to, Pid}` messages |
| License | See repo `LICENSE` (GitHub classifies as "Other") | ISC | Dual LGPL / BSD |
| Typical dependency weight | Heaviest (idna, certifi, metrics, ssl_verify_fun) | Lightest (cowlib + ranch) | Light |

The dependency weight difference is real and worth measuring: gun pulls in `cowlib` and `ranch`, both of which you may already have. hackney pulls a longer chain, which occasionally collides with a pinned `idna` or `certifi` in a large umbrella project. Run `rebar3 tree` before you commit.

## Decision Matrix

| Your situation | Pick | Why |
|---|---|---|
| A handful of REST calls per request, JSON in and out | **hackney** | Pooling and error handling work with five lines of code |
| 100+ concurrent requests to the same host | **gun** | HTTP/2 multiplexing over one connection, one process |
| WebSocket plus REST to the same origin | **gun** | Same connection process handles both |
| Streaming a 4 GB object to S3-compatible storage | **hackney** | Request-body streaming is a documented option, not a workaround |
| Existing code already calls `ibrowse:send_req/4` | **ibrowse** | Migrating is a rewrite of your call sites, not a dependency swap |
| You need HTTP/3 today in production | **None** | hackney's HTTP/3 is explicitly experimental; terminate QUIC at a proxy |

## hackney: The Boring Correct Choice

hackney's core API is four functions wide, which is why it spread through the ecosystem.

```erlang
%% rebar.config
{deps, [
    {hackney, "~> 1.0"}   %% pin to whatever hex.pm reports as current
]}.
```

```erlang
application:ensure_all_started(hackney),

{ok, Status, RespHeaders, ClientRef} =
    hackney:request(get, <<"https://api.example.com/v1/status">>,
                    [{<<"accept">>, <<"application/json">>}],
                    <<>>,
                    [{pool, default}, {connect_timeout, 3000}, {recv_timeout, 10000}]),

{ok, Body} = hackney:body(ClientRef),
{ok, Decoded} = thoas:decode(Body),
io:format("status=~p bytes=~p~n", [Status, byte_size(Body)]).
```

That `hackney:body(ClientRef)` call is not optional. **If you never read the body, the connection is not returned to the pool cleanly.** This is the most common hackney leak in the wild: a service that calls an endpoint, ignores the response because it only cares about the status code, and slowly accumulates connections until `max_connections` blocks every caller. When you only need the status, close explicitly:

```erlang
case hackney:request(head, Url, [], <<>>, [{pool, default}]) of
    {ok, Status, _Hdrs, ClientRef} ->
        ok = hackney:close(ClientRef),
        Status;
    {error, Reason} ->
        {error, Reason}
end.
```

Pooling is configured once, at startup, not per request:

```erlang
{ok, _} = hackney:start_pool(default, [
    {max_connections, 100},
    {timeout, 30000}          %% idle connection lifetime in ms
]).
```

Two more options that matter in production: `{follow_redirect, true}` (off by default — surprising when you integrate with a service that 301s to a CDN) and `{ssl_options, [{verify, verify_peer}, {cacerts, public_key:cacerts_get()}]}`. On OTP 25+, `public_key:cacerts_get()` reads the system trust store, which is far better than vendoring a CA bundle. Also set `{protocols, [http2, http1]}` explicitly if you want ALPN negotiation instead of relying on defaults.

**Where it hurts:** the async API (`{async, once}`) returns chunk messages that you must reassemble yourself, and the docs for that path are thin. If you need real streaming semantics, gun's model is more explicit.

## gun: One Connection, Many Streams

Gun's conceptual model is different and, once it clicks, better for high-concurrency clients. `gun:open/3` starts a connection process. Every request on that connection is a **stream reference** you track yourself. With HTTP/2, twenty streams share one TCP connection and one Erlang process.

```erlang
{ok, ConnPid} = gun:open("api.example.com", 443, #{
    protocols => [http2],
    transport => tls,
    tls_opts => [{verify, verify_peer}, {cacerts, public_key:cacerts_get()}],
    retry => 5,
    retry_timeout => 500
}),

{ok, http2} = gun:await_up(ConnPid, 5000),

StreamRef1 = gun:get(ConnPid, "/v1/users/42",
                     [{<<"accept">>, <<"application/json">>}]),
StreamRef2 = gun:get(ConnPid, "/v1/orders?limit=10", []),

%% Responses arrive as messages; await by stream, in any order
{response, nofin, 200, _Headers} = gun:await(ConnPid, StreamRef1, 5000),
{ok, Body1} = gun:await_body(ConnPid, StreamRef1, 5000),

{response, fin, 200, _} = gun:await(ConnPid, StreamRef2, 5000),
gun:close(ConnPid).
```

Note `{response, fin, 200, _}` versus `{response, nofin, 200, _}`: `fin` means the response body is already complete and there is nothing more to await. Matching only on `{response, _, 200, _}` and then calling `await_body` on a `fin` stream is a classic beginner hang.

WebSocket upgrade uses the same connection:

```erlang
{ok, _} = gun:ws_upgrade(ConnPid, "/socket", [], #{compress => true}),
receive
    {gun_ws, ConnPid, _StreamRef, {text, Frame}} -> handle(Frame)
after 30000 -> timeout
end.
```

**Where it hurts:** you own lifecycle. If the connection process dies, every in-flight stream dies with it — gun's `retry` option reconnects the socket but does not replay your requests. Wrap your calls in a supervised worker that opens a connection, does a bounded batch of work, and closes; do not share one connection process across unrelated parts of your application without a supervisor strategy. Also: gun does not pool for you. "Pooling" in gun means *you* decide how many connection processes to run.

## ibrowse: Still Correct, Increasingly Irrelevant

ibrowse does one thing well: HTTP/1.1 with connection pools and pipelining, in a small dependency. The API is a single call.

```erlang
application:ensure_all_started(ibrowse),

{ok, "200", Headers, Body} =
    ibrowse:send_req("https://api.example.com/v1/status", [], get, [],
                     [{response_format, binary},
                      {max_sessions, 20},
                      {connect_timeout, 5000},
                      {ssl_options, [{verify, verify_peer},
                                     {cacerts, public_key:cacerts_get()}]}]),
```

Async mode streams chunks to a process instead of blocking:

```erlang
{ok, ReqId} = ibrowse:send_req(Url, [], get, [],
                               [{stream_to, self()}, {async, once}]),
receive
    {ibrowse_async_headers, ReqId, "200", _H} ->
        ibrowse:stream_next(ReqId);
    {ibrowse_async_response, ReqId, Chunk} ->
        handle(Chunk), ibrowse:stream_next(ReqId);
    {ibrowse_async_response_end, ReqId} ->
        done
end.
```

The `stream_next` dance is the part people forget: `{async, once}` delivers exactly one message group and then waits for you to ask for more. Forget it and the request stalls forever with the socket held open.

**Where it hurts:** no HTTP/2 means head-of-line blocking on a single connection, and with many concurrent calls to one host you pay for TLS handshakes that HTTP/2 would have amortised. Its pipelining support helps, but pipelining is widely disabled server-side. There is also no WebSocket client. If you are still on ibrowse because "it is already there", measure the connection count before you migrate — sometimes the honest answer is to leave it alone.

## The Traps That Cost Real Outages

**1. Not consuming the body.** Covered above for hackney; the same applies to gun (`await_body` for `nofin`) and ibrowse (async mode must be driven to completion). An unread body holds a pooled connection hostage.

**2. Redirects are off by default.** `hackney:request` does not follow redirects unless you pass `{follow_redirect, true}`. You will discover this when an upstream migrates `http://` to `https://` and your status-code check starts logging 301s that you treated as errors.

**3. Timeouts are three separate settings.** Connect timeout, receive timeout, and the pool's idle timeout. Setting only the first gives you a client that hangs forever on a server that accepts the connection and then goes silent — the worst failure mode, because it looks healthy from the outside.

**4. TLS verification is not free.** `verify_peer` without `cacerts` fails on every request. `verify_none` works and is wrong. On OTP 25+, `public_key:cacerts_get()` is the correct answer; on older releases you must vendor a CA bundle and rotate it.

**5. Pool sizing is not concurrency.** A pool of 100 connections does not mean 100 concurrent requests are fast; it means 100 sockets. If the upstream allows 20 keep-alive connections, 80 of yours will sit in `TIME_WAIT` after the first burst. Match the pool to the upstream's limit, not to your ambition.

**6. HTTP/2 flow control can starve streams.** With gun multiplexing, one slow consumer of a large response can consume the connection's flow-control window and delay other streams. Set `flow` limits per stream if you mix big downloads with latency-sensitive calls on one connection.

## FAQ

### Which Erlang HTTP client should I use in 2026?

Use `hackney` for typical request/response API calls, `gun` when you need many concurrent requests over one connection, WebSocket support, or fine-grained streaming control, and `ibrowse` only where it already exists in the codebase. All three are maintained, but only hackney and gun speak HTTP/2.

### Does hackney support HTTP/2?

Yes, negotiated via ALPN. hackney also has experimental HTTP/3 (QUIC) support that you enable explicitly with `{protocols, [http3, http2, http1]}`. Treat the HTTP/3 path as experimental — terminate QUIC at a reverse proxy if you need it in production.

### How do I avoid connection leaks with hackney?

Always consume or close the response. Call `hackney:body/1` (or `hackney:skip_body/1` when you do not need the payload), or `hackney:close/1` when you only need status and headers. Every request that returns `{ok, Status, Headers, ClientRef}` holds a connection until you do one of those three things.

### Is gun a drop-in replacement for hackney?

No. Gun is stream-oriented: you open a connection, get stream references, and await messages per stream. There is no `gun:get(Url) -> Body` convenience call. The migration is a rewrite of call sites, not a config change — but it also removes pooling complexity because you control connections directly.

### Can I use these libraries from Elixir?

Yes, all three are plain Erlang applications and work from Elixir, though idiomatic Elixir projects usually wrap them: `Req` and `Finch` sit on top of the same primitives (Finch uses Mint, which is a different HTTP/1+2 client). If you are writing Elixir, our [Elixir HTTP clients comparison](../2026-08-21-elixir-http-clients-tesla-req-httpoison-comparison/) is the better starting point.

### How do I test HTTP client code without hitting a real server?

Run a local listener in the test suite and point the client at it, or inject a module boundary and stub it. Avoid mocking the client library itself — the bugs you are trying to catch (unconsumed bodies, redirect handling, timeout interaction) live in the library, so a mock hides exactly what you need to test.

If you are also running the server side of these connections, see our [Erlang HTTP servers comparison: Cowboy vs Mochiweb vs Yaws](../2026-09-04-erlang-http-servers-cowboy-mochiweb-yaws-comparison/). For payload handling once the bytes arrive, the [Erlang JSON libraries guide](../2026-09-05-erlang-json-libraries-jiffy-jsx-jsone-comparison/) covers jiffy, jsx and jsone, and [Erlang testing frameworks](../2026-09-07-erlang-testing-frameworks-eunit-commontest-proper-comparison/) covers how to property-test the retry logic.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Erlang HTTP Clients in 2026: hackney vs gun vs ibrowse — HTTP/2, Pooling and the Traps Nobody Documents",
  "description": "hackney vs gun vs ibrowse compared on real Erlang/OTP code: HTTP/2 and HTTP/3 support, connection pooling, streaming bodies, and the socket leaks that bite in production.",
  "datePublished": "2026-12-10",
  "dateModified": "2026-12-10",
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
