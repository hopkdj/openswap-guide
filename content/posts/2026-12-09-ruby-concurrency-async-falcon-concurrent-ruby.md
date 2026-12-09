---
title: "Ruby Concurrency in 2026: Async vs Falcon vs Concurrent Ruby — Which Model Actually Scales?"
date: "2026-12-09"
tags: ["ruby", "concurrency", "async", "falcon", "performance", "web-servers"]
draft: false
cover: "/img/screenshots/ruby-concurrency.jpg"
---

Ruby's concurrency story used to be one sentence long: "spawn more processes, because the GVL means threads will not help." That sentence is now wrong in three different ways, and the three ways have names: **concurrent-ruby**, the **async** gem, and **Falcon**. Each solves a different problem, and picking the wrong one is how teams end up with a 40-thread Puma config that spends most of its life waiting on Postgres sockets.

Here is the mental model that finally made it click for me: threads are about **parallelism inside one process**, fibers are about **concurrency without thread-per-request cost**, and process servers are about **isolation**. Ruby gives you all three. The mistake is assuming they are interchangeable.

## TL;DR: The 30-Second Verdict

**Use concurrent-ruby** inside existing Rails/Sinatra apps when you need thread pools, promises, or thread-safe collections — it is a toolbox, not a runtime, and it drops into any codebase today. **Use the async gem** when your workload is I/O-bound and you want thousands of concurrent operations without thousands of threads; it gives you structured, fiber-based concurrency with a real scheduler. **Use Falcon** when you want that fiber model all the way through the HTTP server, so one process can hold tens of thousands of connections without a thread pool.

Do not adopt Falcon to "fix performance" if your bottleneck is a blocking C extension or a database driver that is not fiber-aware. You will move the queue, not remove it.

## The Three Models Side by Side

Live GitHub data, pulled 2026-12-09.

| Dimension | Concurrent Ruby | Async (socketry/async) | Falcon |
|---|---|---|---|
| GitHub stars | **5,833** | **2,460** | **3,056** |
| Last push | 2026-11-25 | 2026-12-09 | 2026-11-07 |
| Primary abstraction | Threads, executors, promises, actors | Fibers + reactor + structured tasks | Fiber-per-request HTTP server |
| Runtime requirement | Any modern MRI | MRI 3.x with fiber scheduler | MRI 3.x, `io-event` |
| Replaces your web server? | No | No | **Yes** (replaces Puma) |
| Drop-in for existing apps | **Yes** | Mostly | No — deployment change |
| Handles blocking C extensions | Yes (each thread blocks separately) | Poorly (blocks the reactor) | Poorly |
| Best at | Parallel CPU work, thread pools, promises | High-fanout I/O, API aggregation, crawlers | High-connection-count HTTP services |
| Ecosystem maturity | Very high, 15+ years | High and growing | Medium, opinionated |

The star counts tell you something useful: concurrent-ruby is the incumbent utility belt, async is the modern concurrency primitive, and Falcon is the deployment bet. They are not competitors so much as layers.

## Decision Matrix

| Your problem | Pick | Why |
|---|---|---|
| Rails app needs to fan out 5 API calls per request | **async** (inside a controller) or concurrent-ruby promises | Fibers cost far less than threads at high fanout |
| CPU-heavy report generation | **concurrent-ruby** thread pool or processes | GVL means threads help for C-level work and I/O, processes for pure Ruby CPU |
| 20,000 idle WebSocket connections | **Falcon** | Fiber-per-request; thread-per-request dies well before that |
| Legacy app, no deployment changes allowed | **concurrent-ruby** | Zero infrastructure change |
| Need cancellation and timeouts across nested operations | **async** | Structured concurrency with task trees |
| Want to keep Puma but stop blocking on I/O | **async** + fiber-aware clients | Puma runs each request in a thread; fibers still help inside it |

## Concurrent Ruby — The Toolbox You Already Have

Concurrent Ruby (5,833★) is a collection of primitives rather than a concurrency runtime: thread pools, futures, promises, actors, thread-safe collections, and synchronization utilities. It requires no changes to how your app is served, which is why it is in half the Gemfiles in production.

```ruby
require "concurrent"

# Bounded thread pool: 8 workers, bounded queue
pool = Concurrent::FixedThreadPool.new(8, max_queue: 100)

futures = account_ids.map do |id|
  Concurrent::Promises.future_on(pool, id) do |account_id|
    Ledger.balance_for(account_id)   # blocking I/O — fine, it is a thread
  end
end

begin
  balances = Concurrent::Promises.zip(*futures).value!(12)  # 12s deadline
rescue Concurrent::Promises::TimeoutError
  warn "balance aggregation timed out"
  balances = []
ensure
  pool.shutdown
  pool.wait_for_termination(5)
end
```

Two details matter more than the API. First, **`max_queue`**: an unbounded queue turns a slow downstream into an out-of-memory event. Second, **`value!(timeout)`**: promises without deadlines are just deferred outages. Concurrent Ruby gives you the primitives to do this correctly, but it will happily let you do it incorrectly.

It also ships thread-safe collections that solve real problems:

```ruby
cache = Concurrent::Map.new
cache.compute_if_absent("rate:42") { RateLimiter.bucket_for(42) }
counter = Concurrent::AtomicFixnum.new(0)
counter.increment
```

Where concurrent-ruby stops being the right tool: it cannot make blocking I/O cheaper. Eight threads still mean eight stuck threads when the downstream stalls. That is the gap fibers fill.

**Name-collision warning:** concurrent-ruby exposes a `Concurrent::Async` module, and there is also a top-level `Async` gem. They are unrelated. If both are loaded, qualify calls explicitly or you will spend an afternoon debugging the wrong `async`.

## The Async Gem — Structured Fiber Concurrency

The `async` gem (2,460★, pushed today) gives Ruby a reactor and lightweight tasks. A task is a fiber; thousands can be suspended on I/O simultaneously in a single thread.

```ruby
require "async"
require "async/http/internet"

Async do |task|
  internet = Async::HTTP::Internet.new

  # fan out: 200 concurrent requests, one thread
  tasks = urls.map do |url|
    task.async do |subtask|
      subtask.with_timeout(5) do
        response = internet.get(url)
        [url, response.status, response.read]
      ensure
        response&.close
      end
    end
  end

  results = tasks.map(&:wait)   # structured: parent waits for children
  puts results.size
ensure
  internet&.close
end
```

The essential property is **structured concurrency**: `task.async` creates a child bound to the parent's lifetime, `with_timeout` cancels the whole subtree, and an exception in a child propagates at `wait`. That is a materially better failure model than raw threads, where a raised exception can vanish unless `Thread.abort_on_exception` is set.

The gem's constraint is the fiber scheduler: **every blocking call inside the reactor must be fiber-aware**. `Net::HTTP` is (on Ruby 3.x with the scheduler installed), `async-http` obviously is, and `pg` needs the adapter path or a fiber-aware pool. A single call into a blocking C extension parks the entire reactor — every task in that process stops. This is the number one reason people try async, see worse latency, and retreat.

```ruby
# Fiber-aware HTTP client usage outside a web request
require "async"
require "async/http/endpoint"

Async do
  endpoint = Async::HTTP::Endpoint.parse("https://example.com")
  Async::HTTP::Client.new(endpoint).get("/").tap(&:finish)
end
```

## Falcon — The Whole Stack, Fibers All the Way Down

Falcon (3,056★) is a web server built on the same primitives. Instead of a thread pool, it accepts connections and runs each request in a fiber on a reactor. One process, many thousands of connections, no per-request thread.

```ruby
# config.ru — a normal Rack app
require "async"
require "async/http/server"

app = ->(env) do
  [200, {"content-type" => "text/plain"}, ["hello from a fiber\n"]]
end

run app
```

```bash
gem install falcon
falcon serve --bind https://localhost:9292 --count 4
```

`--count 4` starts four forked reactor processes; each handles many connections concurrently. Memory per connection is far lower than thread-per-request, which is the entire argument for Falcon in WebSocket- or SSE-heavy services.

Falcon's costs are deployment-shaped: your app server changes, your middleware must not block the reactor, and your observability stack (request queue depth, thread pool saturation) no longer describes reality. Teams that move to Falcon without rewriting blocking calls in middleware end up with a server that handles 10,000 idle connections and stalls on one slow query.

## Benchmarking Concurrency Honestly

Concurrency benchmarks are the most misleading genre in Ruby performance writing, because they usually measure a `sleep`. A `sleep 0.1` benchmark will show fibers beating threads by 100x and tell you nothing about your application, which spends its time in JSON serialization and Postgres round-trips.

Measure these instead:

- **Concurrent connections at fixed p99.** Ramp connections until p99 latency crosses your SLO; compare thread-per-request against fiber-per-request at the same process count.
- **Memory per idle connection.** This is where fibers win decisively and where the number is stable enough to plan capacity around.
- **Throughput on I/O-bound endpoints** with a real downstream (a database, not a sleep).
- **Throughput on CPU-bound endpoints.** Here the GVL dominates and none of these libraries help; you need processes or a different runtime.
- **Cancellation behavior under load.** Kill the downstream and watch whether in-flight work drains or leaks.

A minimally honest harness:

```ruby
require "benchmark"

def measure(label, concurrency:, total: 2_000)
  elapsed = Benchmark.realtime do
    # replace with your real endpoint call
    queue = Queue.new
    total.times { |i| queue << i }
    workers = concurrency.times.map do
      Thread.new do
        while (job = (queue.pop(true) rescue nil))
          sleep 0.001  # stand-in for network latency
        end
      end
    end
    workers.each(&:join)
  end
  puts format("%-18s conc=%-5d %.2fs (%.0f ops/s)", label, concurrency, elapsed, total / elapsed)
end

[8, 32, 128].each { |c| measure("threads", concurrency: c) }
```

Repeat it with `Async` tasks instead of threads. If the fiber version is not clearly better, your workload is not I/O-bound enough to justify the migration.

## Pitfalls That Cost Real Incidents

**Shared mutable state does not become safe because it is inside a fiber.** Fibers in one thread interleave at I/O boundaries. Any object mutated across a suspension point needs the same discipline a thread would need — usually none at all, because you should pass immutable data between tasks.

**Thread pools need a bounded queue and a rejection policy.** `Concurrent::FixedThreadPool.new(8)` with a thousand queued jobs is a memory leak with a friendly name. Set `max_queue` and handle `Concurrent::RejectedExecutionError`.

**Fiber-aware clients are not optional.** `pg`, `redis`, `mysql2`, and most HTTP clients predate the fiber scheduler. Use `async-postgres`, `async-redis`, `async-http`, or wrap blocking sections in `Async::Task#async(..., blocking: true)` so the reactor knows to run them on a separate thread.

**Do not mix servers and models.** Running Falcon behind a process manager tuned for Puma (with `WEB_CONCURRENCY` and thread counts) produces confusing capacity math. Falcon's knobs are reactors and processes, not threads.

**`Thread.report_on_exception` is your friend.** Set it in test and staging. Silent thread death is the classic Ruby concurrency bug: the request returns 200, the background work never happened.

**Timeouts must be nested, not global.** A 30-second request timeout with a 5-second database timeout and no timeout on the third-party call is an outage waiting for a slow vendor. Set a deadline at the task level and let it propagate.

## Related Reading

If you are deciding where concurrency sits in your deployment, our [Ruby app server comparison](../2026-09-08-ruby-app-servers-puma-passenger-unicorn-comparison/) covers Puma, Passenger and Unicorn — the models Falcon is replacing. For work that should happen outside the request cycle entirely, the [Ruby background job processor guide](../2026-07-28-ruby-background-job-processors-sidekiq-shoryuken-faktory-sucker-punch-comparison/) compares Sidekiq, Shoryuken, Faktory and Sucker Punch, including which ones are fiber-safe. And if you are choosing an HTTP client that plays well with the scheduler, see the [Ruby HTTP client comparison](../2026-08-15-ruby-http-clients-faraday-httparty-http-rb-comparison/).

## FAQ

**Does Ruby 3.x finally have real parallelism?**
Not for Ruby-level code. The GVL still serializes Ruby bytecode execution in MRI. Threads help when work happens in C extensions that release the GVL (I/O, some numeric libraries) and when your code is I/O-bound. For CPU-bound Ruby, use processes (Puma workers, `fork`) or a different runtime.

**Is the async gem production-ready in 2026?**
Yes, it is actively maintained with commits in December 2026 and underpins Falcon. The risk is not stability but ecosystem coverage: you must verify every blocking call in the hot path is fiber-aware.

**Can I use Falcon with Rails?**
Rails runs on Rack, and Falcon serves Rack, so it works — with caveats. Middleware that performs blocking I/O, and ActiveRecord's connection pool sizing, both need attention. Test under realistic load before switching production traffic.

**Which one replaces Sidekiq?**
None of them. Sidekiq is a durable job queue with retries and a Redis-backed store; these libraries are in-process concurrency primitives. Use async tasks for request-scoped fanout and keep durable background work in a queue.

**How many threads should a Puma worker have?**
Size to your database connection pool and your I/O wait ratio, not to CPU count. A worker with 16 threads and a 5-connection pool just moves contention into the pool. Measure queue time before increasing either number.

**What about JRuby and TruffleRuby?**
They remove the GVL, so threads give real parallelism for Ruby code. If CPU-bound concurrency is your problem and you can accept the runtime trade-offs, that is a bigger lever than any library in this article — see our [Ruby runtime comparison](../2026-10-04-jruby-vs-truffleruby-vs-mri-ruby-runtimes-comparison/) for the details.

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Ruby Concurrency in 2026: Async vs Falcon vs Concurrent Ruby — Which Model Actually Scales?",
  "description": "Threads, fibers or processes? A practical comparison of concurrent-ruby, the async gem and Falcon for Ruby services, with code, decision matrix and production pitfalls.",
  "datePublished": "2026-12-09",
  "dateModified": "2026-12-09",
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
