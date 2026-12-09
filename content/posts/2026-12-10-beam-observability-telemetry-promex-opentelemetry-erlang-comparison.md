---
title: "BEAM Observability in 2026: telemetry vs PromEx vs OpenTelemetry Erlang — Which Instrumentation Stack Actually Pays Off?"
date: "2026-12-10"
tags: ["elixir", "erlang", "observability", "monitoring", "beam"]
draft: false
description: "A practical comparison of BEAM instrumentation: raw telemetry, PromEx for Prometheus and Grafana, and the OpenTelemetry Erlang SDK — with real config, cardinality traps and cost trade-offs."
---

Almost every Elixir and Erlang library you install already emits events. Phoenix emits request timings. Ecto emits query durations. Oban emits job outcomes. `telemetry` executes those events into the void unless somebody attaches a handler — and in most applications, nobody does. The team ships, the app runs, and six months later an incident review asks "how long has the checkout path been p99 4 seconds?" and the honest answer is "we have no idea, we never collected it."

The BEAM has an unusually clean instrumentation story: a tiny dispatch library, a metrics specification layer, and two mature collectors. The hard part is not installing them. It is choosing a shape that does not blow up your metric cardinality or your observability bill. Here is the comparison, with real configuration.

## TL;DR — The Verdict

**`telemetry` alone is not observability — it is a hook.** Attach it, log the slow paths, and you get 80% of the debugging value for near-zero cost. Do this on day one of every project.

**`PromEx` is the fastest route to a real Prometheus + Grafana setup in Elixir.** It bundles plugins for Phoenix, Ecto, Oban, the VM and more, plus pre-built dashboards. 715 stars and MIT licensed. If you already run Prometheus, this is the answer and you can stop reading.

**`opentelemetry-erlang` is the right choice if your organisation standardises on OTLP** — traces into Tempo, Jaeger or a vendor backend, correlated spans across services. 411 stars, Apache-2.0, actively pushed (2026-12-07). It is also the most work to operate.

**Do not run all three collectors on the same events without a plan.** Each attached handler costs CPU on the request path, and duplicate metric series cost money in whatever backend you ship to.

## Side-by-Side Comparison

| | **telemetry** | **PromEx** | **opentelemetry-erlang** |
|---|---|---|---|
| Stars | 923 | 715 | 411 |
| Last push | 2026-11-16 | 2026-06-19 | 2026-12-07 |
| License | Apache-2.0 | MIT | Apache-2.0 |
| What it is | Event dispatch (`attach`, `execute`) | Prometheus metrics + Grafana dashboards on top of telemetry | Traces, metrics and logs via OTLP |
| Dependencies | None | `telemetry`, `telemetry_metrics`, Ecto/Phoenix optional | `opentelemetry_api`, `opentelemetry_exporter`, `opentelemetry_telemetry` |
| Metrics backend | Anything you write | Prometheus (pull) | OTLP (push) |
| Distributed tracing | No | No (metrics only) | Yes — this is the point |
| Dashboards included | No | Yes, versioned Grafana JSON | No (Grafana Tempo/Jaeger UI instead) |
| Setup effort | Minutes | Hours | Days |
| Operational cost | ~0 | Low — one `/metrics` endpoint | Medium — collector, batching, sampling |
| Best fit | First instrumentation pass, custom alerting | Single service, existing Prometheus | Multi-service tracing, vendor-neutral standard |

Star counts and push dates were read from GitHub at publish time.

## Decision Matrix

| Your situation | Pick | Why |
|---|---|---|
| Nothing is instrumented yet | **telemetry** + log handlers | One file of code, immediate slow-path visibility |
| Prometheus already scrapes your cluster | **PromEx** | Dashboards and sane metric names come free |
| You must correlate a request across 6 services | **opentelemetry-erlang** | Spans propagate; metrics alone cannot show a call graph |
| Regulated environment where data cannot leave the VPC | **PromEx** | Pull-based, no external vendor, no egress |
| You need both metrics and traces with one agent | **opentelemetry-erlang** | One OTLP pipeline; export metrics and spans together |
| A single-node app with a 3-person team | **telemetry** (and stop there) | A dashboard nobody watches is negative value |

## telemetry: Ten Lines That Change Your Debugging

`telemetry` does exactly one thing: it maps an event name to a list of handlers and calls them with measurements and metadata. No buffering, no sampling, no reporting. That is why it is fast, and why it is not a metrics system.

```elixir
# Attach once, at application start
:telemetry.attach(
  "slow-repo-query-logger",
  [:my_app, :repo, :query],
  &__MODULE__.handle_event/4,
  %{threshold_ms: 500}
)

def handle_event([:my_app, :repo, :query], measurements, metadata, config) do
  # telemetry durations are in :native units — convert, never compare raw
  ms = System.convert_time_unit(measurements.total_time, :native, :millisecond)

  if ms > config.threshold_ms do
    require Logger
    Logger.warning("slow query",
      duration_ms: ms,
      query: metadata.query,
      source: metadata.source
    )
  end
end
```

Two details that account for most misuse:

**Units.** `:native` is not milliseconds. On the BEAM it is typically nanoseconds, but the contract is "whatever the runtime uses" — always convert with `System.convert_time_unit/3` (Elixir) or `erlang:convert_time_unit/3`. Comparing `total_time` to `500` gives you an alert that never fires.

**Handler safety.** Handlers run in the emitting process. A handler that raises is caught and logged by telemetry, but a handler that *blocks* — a synchronous HTTP call from inside a query hook — destroys latency across your whole application. Never do I/O in a telemetry handler. Enqueue to a GenServer, an ETS counter, or `:telemetry.execute` a second event.

The other essential piece is `telemetry_poller`, which turns VM state into events on a timer:

```elixir
# in your supervision tree
:telemetry_poller.start_link(period: 10_000)
```

That emits `[:vm, :memory]`, `[:vm, :total_run_queue_lengths]` and similar events every 10 seconds — the cheapest early-warning system you will ever install. A rising run-queue length is the single best leading indicator of a BEAM node about to fall over.

**Where it hurts:** nothing is stored, so there is no history. Two instances produce unrelated numbers. You are building a metrics system from scratch, one handler at a time.

## PromEx: Prometheus and Grafana Without Writing Dashboards

PromEx is an opinionated layer: it attaches telemetry handlers that accumulate Prometheus metrics, exposes them at `/metrics`, and ships Grafana dashboard JSON matched to those metrics. 715 stars, MIT, last pushed 2026-06-19.

```elixir
# lib/my_app/prom_ex.ex
defmodule MyApp.PromEx do
  use PromEx, otp_app: :my_app

  @impl true
  def plugins do
    [
      PromEx.Plugins.Application,
      PromEx.Plugins.Beam,
      {PromEx.Plugins.Phoenix, router: MyAppWeb.Router},
      {PromEx.Plugins.Ecto, repos: [MyApp.Repo]},
      {PromEx.Plugins.Oban, oban: MyApp.Oban}
    ]
  end

  @impl true
  def dashboards do
    [
      {:prom_ex, "application.json"},
      {:prom_ex, "beam.json"},
      {:prom_ex, "phoenix.json"},
      {:prom_ex, "ecto.json"}
    ]
  end
end
```

Add it to the supervision tree and route `/metrics` (excluded from auth, restricted by network policy):

```elixir
children = [
  MyApp.PromEx,
  # ...
]

# router.ex
scope "/metrics" do
  get "/", PromEx.PluginController, :index
end
```

The Grafana dashboards are shipped as JSON in the package and can be pushed with the project's Mix tasks (`mix prom_ex.dashboard.publish` against a configured Grafana instance, or export to files and provision them through GitOps). That is the real value: you inherit someone else's considered metric names and panel layouts instead of inventing `myapp_latency_ms_v3_final`.

**Where it hurts:** Prometheus is pull-based, so every service needs a scrape target and a network path from Prometheus to the pod. PromEx also wants to be the only thing defining those metric names — attaching your own handlers to the same events with different label sets creates duplicate series that look like double counting. And it does not do tracing: a slow request shows up as a histogram bucket, not as a call graph.

## opentelemetry-erlang: Spans, Context Propagation and a Real Bill

The OpenTelemetry Erlang SDK is the correct answer when your problem is *"which of these six services is slow?"* rather than *"how slow is this endpoint?"*.

```elixir
# mix.exs
{:opentelemetry_api, "~> 1.0"},
{:opentelemetry, "~> 1.0"},
{:opentelemetry_exporter, "~> 1.0"},
{:opentelemetry_phoenix, "~> 2.0"},
{:opentelemetry_ecto, "~> 1.0"}
```

```elixir
# config/runtime.exs
config :opentelemetry,
  span_processor: :batch,
  traces_exporter: :otlp

config :opentelemetry_exporter,
  otlp_protocol: :http_protobuf,
  otlp_endpoint: "http://otel-collector:4318"
```

Instrumentation libraries attach to the same telemetry events PromEx uses, but produce spans instead of counters:

```elixir
# Manual span around a piece of business logic
require OpenTelemetry.Tracer, as: Tracer

Tracer.with_span "checkout.authorize" do
  Tracer.set_attributes(%{"payment.provider" => "stripe", "cart.items" => length(items)})
  Payments.authorize(items)
end
```

The payoff is context propagation: an incoming `traceparent` header continues the trace from your edge proxy through Phoenix, Ecto, and out to the next service. That is something neither telemetry alone nor PromEx can give you.

**Where it hurts:** three moving parts instead of one. You need a collector (the OpenTelemetry Collector or a vendor agent), a decision about sampling (head-based sampling in the SDK versus tail-based at the collector), and memory headroom for the batch span processor. Exporting every span of a high-traffic service is a fast way to a five-figure monthly bill — set `OTEL_TRACES_SAMPLER` to a parent-based ratio and start at 5–10%, raising it only when you are actively debugging.

## Cardinality Is the Trap That Costs Money

The most expensive mistake in BEAM observability is not picking the wrong library. It is labelling metrics with unbounded values.

```elixir
# WRONG — one time series per user, per request
:telemetry.execute([:my_app, :request, :stop], %{duration: d},
  %{user_id: user.id, path: "/orders/#{order.id}"})

# RIGHT — bounded label sets
:telemetry.execute([:my_app, :request, :stop], %{duration: d},
  %{route: "/orders/:id", method: "GET", status: 200})
```

Every unique combination of label values is a separate time series in Prometheus and a separate metric stream in OTLP. A `user_id` label on a service with 200,000 users generates 200,000 series; Prometheus will happily accept them until it runs out of memory and then take your monitoring down with it. Route templates, HTTP methods and status classes are bounded. Identifiers, timestamps and free-text error messages are not — put those in traces or logs, where per-request data belongs.

The same rule applies to span attributes: attributes are fine with high cardinality, *metric* labels are not.

## FAQ

### Do I need PromEx if I already use telemetry?

No. `telemetry` is the dispatch layer; PromEx is one possible consumer of it. You need PromEx (or an equivalent reporter) when you want Prometheus metrics and Grafana dashboards without writing the aggregation code yourself. If you only want slow-path logging and custom alerts, plain telemetry handlers are enough.

### Can PromEx and OpenTelemetry run in the same application?

Yes, and it is a common setup: PromEx for metrics and dashboards, OpenTelemetry for distributed traces. Both attach to telemetry events. Watch the CPU cost of duplicated handlers on very hot events, and keep metric labels bounded — the two systems will multiply your cardinality problems if you are careless with attributes.

### Why are my telemetry durations wrong?

Almost always a units problem. `telemetry` reports times in `:native` units, which are not milliseconds. Convert with `System.convert_time_unit(value, :native, :millisecond)` before comparing to a threshold or emitting a metric. Also check whether you are reading `duration` or `total_time` — libraries emit different measurement keys.

### How much overhead does OpenTelemetry add?

With batch span processing and 5–10% sampling, overhead is usually a low single-digit percentage of request latency. The larger cost is memory for the batch queue and network egress to the collector. Unsampled, full-fidelity export on a high-throughput service is where the horror stories come from.

### Should I instrument with telemetry directly or use library-provided spans?

Use library instrumentation (Phoenix, Ecto, Oban, Finch) wherever it exists — it already knows the right event names and attributes. Add manual spans only for your own business logic, where the interesting boundary is "authorize payment", not "call this function".

### What is the minimum viable observability setup for a small Elixir app?

Attach telemetry handlers that log slow queries and slow requests, run `telemetry_poller` with a 10-second period, and expose an Erlang VM metrics endpoint (`:erlang.memory/0`, run queue lengths, process count) to whatever you already scrape. That combination catches most real incidents and costs a few hours to build.

For the services that will sit in front of these metrics, see our [Elixir web frameworks comparison: Phoenix vs Plug vs Ash](../2026-08-12-elixir-web-frameworks-phoenix-plug-ash-comparison/). If the slow path you are chasing turns out to be a background worker, [Elixir background processing: Oban vs Broadway vs Quantum](../2026-09-18-elixir-background-processing-oban-broadway-quantum/) covers the queue-level instrumentation. And if the bottleneck is cache misses rather than database time, [Elixir caching libraries: Nebulex vs Cachex vs Concache](../2026-10-20-elixir-caching-nebulex-cachex-concache-comparison/) is the next read.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "BEAM Observability in 2026: telemetry vs PromEx vs OpenTelemetry Erlang — Which Instrumentation Stack Actually Pays Off?",
  "description": "A practical comparison of BEAM instrumentation: raw telemetry, PromEx for Prometheus and Grafana, and the OpenTelemetry Erlang SDK — with real config, cardinality traps and cost trade-offs.",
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
