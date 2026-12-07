---
title: "Spring Cloud Gateway vs Zuul vs Apache ShenYu in 2026: Which JVM Gateway Still Wins?"
date: "2026-12-07"
tags: ["api-gateway", "java", "spring-boot", "microservices", "self-hosted"]
draft: false
description: "Spring Cloud Gateway, Netflix Zuul and Apache ShenYu compared for 2026: routing config, filter code, self-hosting with Docker Compose, and the traps that break JVM gateways in production."
---

# Spring Cloud Gateway vs Zuul vs Apache ShenYu in 2026: Which JVM Gateway Still Wins?

Three names dominate the JVM gateway conversation, and they come from three different eras. **Zuul** is the 2014 Netflix original that taught a generation of Java teams what a gateway is. **Spring Cloud Gateway** is the 2017 reactive rewrite that replaced it inside Spring Cloud. **Apache ShenYu** is the plugin-driven challenger that went top-level at Apache and now ships commits daily.

Most comparison posts still recommend Zuul. That advice is a decade out of date. Here is the practical breakdown with live repository data from December 2026.

## TL;DR — The Quick Verdict

- **A Spring Boot estate with Eureka, Config and Spring Security?** Use **Spring Cloud Gateway** (4,925★, Apache-2.0). Routing is declarative YAML, security is one dependency, and your team already knows the idioms.
- **Polyglot backends — Dubbo, gRPC, Spring Cloud, plain HTTP — plus you want a UI to manage routes?** Use **Apache ShenYu** (8,961★). Its plugin architecture treats protocol conversion as a first-class feature instead of a custom filter.
- **Running Zuul?** Only tolerate it as legacy. Zuul 1 is thread-per-request and was removed from Spring Cloud years ago; Zuul 2 never attracted a community outside Netflix.

One line: **Spring Cloud Gateway for the Spring stack, ShenYu for protocol diversity, Zuul for the migration you have not finished yet.**

## Side-by-Side Comparison

| Dimension | Spring Cloud Gateway | Netflix Zuul | Apache ShenYu |
|---|---|---|---|
| GitHub stars | 4,925 | **14,105** | 8,961 |
| Last push | 2026-12-04 | 2026-11-25 | **2026-12-07** |
| License | Apache-2.0 | Apache-2.0 | Apache-2.0 |
| Execution model | Reactive (WebFlux, Netty) | Zuul 1 servlet/blocking, Zuul 2 Netty | Reactive (WebFlux) |
| Config style | YAML routes + Java filters | YAML routes + `ZuulFilter` | Admin UI + selectors/rules, plugins |
| Protocol support | HTTP, WebSocket | HTTP only | HTTP, Dubbo, gRPC, Spring Cloud, SOFA, MQTT |
| Admin UI | None (Actuator only) | None | **Built-in console** |
| Discovery | Eureka, Consul, K8s | Eureka (legacy) | Nacos, Eureka, ZooKeeper, etcd, Consul |
| Dynamic route changes | Config refresh / Actuator | Limited | **Runtime, no restart** |
| Best fit | Spring microservices | Legacy migrations | Heterogeneous service meshes |

The star counts are misleading: Zuul's 14K stars are accumulated legend from 2015-2018, while ShenYu's 8.9K reflect a project that shipped code **today**. Stars measure history; `pushedAt` measures whether the project will still be there next year.

## Scenario Decision Matrix

| Your situation | Pick | Reason |
|---|---|---|
| Spring Boot 3 services behind one entry point | **Spring Cloud Gateway** | Zero-glue integration with discovery and security |
| You need per-route auth, retries and rate limits as code | **Spring Cloud Gateway** | `GlobalFilter` + `GatewayFilter` are composable and testable |
| Backends mix Dubbo, gRPC and REST | **Apache ShenYu** | Protocol plugins instead of adapters you maintain |
| Ops team wants to change routes without a deploy | **Apache ShenYu** | Selectors and rules live in the admin console |
| You are still on `spring-cloud-starter-netflix-zuul` | **Migrate to SCG** | Zuul 1 is blocking and unsupported in modern Spring Cloud |
| Gateway must also do API governance and metrics per app | **Apache ShenYu** | Plugin chain covers rate limiting, logging, metrics, rewrites |

## Spring Cloud Gateway — The Default for Spring Teams

Spring Cloud Gateway runs on Spring WebFlux and Reactor Netty. Routes are declared in YAML and evaluated by predicate factories; anything beyond predicates becomes a filter.

```yaml
spring:
  cloud:
    gateway:
      default-filters:
        - AddResponseHeader=X-Gateway, scg
      routes:
        - id: orders
          uri: lb://order-service          # resolved through discovery
          predicates:
            - Path=/api/orders/**
            - Method=GET,POST
          filters:
            - StripPrefix=1
            - name: CircuitBreaker
              args:
                name: ordersBreaker
                fallbackUri: forward:/fallback/orders
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 50
                redis-rate-limiter.burstCapacity: 100
                key-resolver: "#{@userKeyResolver}"
        - id: legacy
          uri: http://10.0.4.21:8080
          predicates:
            - Path=/legacy/**
```

Cross-cutting logic goes in a `GlobalFilter`. This one injects a correlation ID and logs the response time — the two things you will actually want at 3 AM:

```java
@Component
public class CorrelationFilter implements GlobalFilter, Ordered {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String id = Optional.ofNullable(exchange.getRequest().getHeaders().getFirst("X-Request-Id"))
                .orElseGet(() -> UUID.randomUUID().toString());
        exchange.getResponse().getHeaders().add("X-Request-Id", id);
        long start = System.nanoTime();

        return chain.filter(exchange.mutate()
                        .request(r -> r.header("X-Request-Id", id)).build())
                .doFinally(sig -> log.info("{} {} -> {} in {}ms", 
                        exchange.getRequest().getMethod(),
                        exchange.getRequest().getPath(),
                        exchange.getResponse().getStatusCode(),
                        (System.nanoTime() - start) / 1_000_000));
    }

    @Override
    public int getOrder() { return -1; }
}
```

**The trap everyone hits:** SCG runs on a handful of event-loop threads. One blocking call — a JDBC query, a synchronous HTTP client, `Thread.sleep`, a `.block()` — stalls *every* request on that loop. If you must call a blocking library, wrap it in `Mono.fromCallable(...).subscribeOn(Schedulers.boundedElastic())` and cap the pool. This single mistake accounts for most "the gateway is randomly slow" incidents.

Operationally, SCG is a Spring Boot jar. Containerize it like one:

```dockerfile
FROM eclipse-temurin:21-jre-alpine
COPY target/gateway.jar /app/gateway.jar
ENTRYPOINT ["java","-XX:MaxRAMPercentage=75","-jar","/app/gateway.jar"]
```

Actuator exposes `/actuator/gateway/routes` and `/actuator/gateway/refresh`, which is how you push route changes without a restart when routes come from a config server.

## Netflix Zuul — Legendary, and Mostly History

Zuul 1 routes are configured like this:

```yaml
zuul:
  routes:
    orders:
      path: /api/orders/**
      serviceId: order-service
      stripPrefix: true
  sensitiveHeaders: Cookie,Set-Cookie
```

Custom logic implements `ZuulFilter` with an explicit filter type and order:

```java
@Component
public class AuthPreFilter extends ZuulFilter {

    @Override public String filterType() { return "pre"; }
    @Override public int filterOrder() { return 10; }
    @Override public boolean shouldFilter() { return true; }

    @Override
    public Object run() {
        RequestContext ctx = RequestContext.getCurrentContext();
        String token = ctx.getRequest().getHeader("Authorization");
        if (token == null || !validator.isValid(token)) {
            ctx.setSendZuulResponse(false);
            ctx.setResponseStatusCode(401);
            ctx.setResponseBody("{\"error\":\"unauthorized\"}");
        } else {
            ctx.addZuulRequestHeader("X-User", validator.subject(token));
        }
        return null;
    }
}
```

It is readable, and that readability is exactly why it survived so long. But **Zuul 1 is servlet-based**: every request occupies a container thread while it waits on the downstream service. With 200 threads and a 500 ms downstream latency, your gateway tops out around 400 requests per second no matter how much CPU you add. Zuul 2 replaced the servlet stack with Netty and fixed the concurrency model, but Netflix never published migration tooling, the Spring integration was never rebuilt around it, and community usage stayed near zero.

Practical guidance: if you inherit Zuul, **do not add features to it**. Put SCG in front, migrate routes one path prefix at a time, and delete the Zuul module when the last prefix moves.

## Apache ShenYu — Plugin Architecture and a Real Console

ShenYu is an Apache top-level project built around a plugin chain: `divide` (HTTP), `dubbo`, `grpc`, `springCloud`, `sofa`, `rewrite`, `rateLimiter`, `circuitBreaker`, `logging`, `metrics`. Turning a capability on means enabling a plugin and attaching a selector and rule — not writing Java.

Its official Docker Compose distribution is genuinely two containers:

```yaml
services:
  shenyu-admin:
    image: apache/shenyu-admin:latest
    container_name: shenyu-admin
    ports: ["9095:9095"]
    volumes:
      - ./shenyu-admin/logs/:/opt/shenyu-admin/logs
      - ./shenyu-admin/conf/:/opt/shenyu-admin/conf
      - ./shenyu-admin/ext-lib/:/opt/shenyu-admin/ext-lib
    environment:
      - SHENYU_JWT_SECRETKEY=${SHENYU_JWT_SECRETKEY:?must be set}
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O - http://shenyu-admin:9095/actuator/health | grep UP || exit 1"]
      timeout: 2s
      retries: 30

  shenyu-bootstrap:
    image: apache/shenyu-bootstrap:latest
    container_name: shenyu-bootstrap
    ports: ["9195:9195"]
    depends_on: [shenyu-admin]
    volumes:
      - ./shenyu-bootstrap/logs/:/opt/shenyu-bootstrap/logs
      - ./shenyu-bootstrap/conf/:/opt/shenyu-bootstrap/conf
      - ./shenyu-bootstrap/ext-lib/:/opt/shenyu-bootstrap/ext-lib
    environment:
      - shenyu.sync.websocket.urls=ws://shenyu-admin:9095/websocket
```

Two things to notice. First, `SHENYU_JWT_SECRETKEY` is **mandatory** — generate it with `openssl rand -base64 48` and share the same value across admin instances. Second, the bootstrap node learns routes from the admin over a **WebSocket sync channel**; swap that for `shenyu.sync.zookeeper.url` or `shenyu.sync.nacos.url` when you run a cluster.

Traffic flows through the bootstrap on port 9195, so you register your services in the admin console at `http://localhost:9095` (default `admin` / `123456` — change it immediately) and create a selector plus rule:

| Field | Meaning | Example |
|---|---|---|
| Selector | Which traffic this matches | `uri = /api/orders/**` |
| Rule | How matched traffic is handled | `divide` plugin, `loadBalance = roundRobin` |
| Upstream | Actual backend host list | `10.0.4.31:8080`, `10.0.4.32:8080` |
| Plugin config | Per-route behavior | `rewrite`, `rateLimiter`, `circuitBreaker` |

The payoff is protocol conversion. A single `divide` rule can front REST services while a `dubbo` rule exposes Java RPC methods as HTTP, and a `grpc` rule translates JSON to protobuf — all from the same console, all hot-reloaded. In a Spring-only estate this is overkill; in a company where three teams chose three protocols, it is the reason to pick ShenYu.

## Operational Reality: What Breaks in Production

**1. Blocking calls inside a reactive gateway.** Both SCG and ShenYu are Netty-based. Any synchronous JDBC or HTTP call inside a filter drags the event loop down. Audit every filter for `.block()` before launch.

**2. Header and body size limits.** Gateways buffer request bodies for logging or signing. Default limits are small; a 12 MB upload will fail with a 413 that looks like a backend bug. Raise limits per route, not globally.

**3. Duplicate auth enforcement.** Teams often validate JWT in the gateway *and* in each service. Pick one owner. Doing both doubles latency and creates the classic "works in staging, 401 in production" clock-skew bug.

**4. Retry storms.** Automatic retries on POST without idempotency keys turn one timeout into three duplicate orders. Restrict retries to safe methods or require `Idempotency-Key`.

**5. ShenYu sync channel silently disconnected.** If the bootstrap loses its WebSocket to the admin, it keeps serving the last known routes — which is fine — but new routes never appear. Alert on sync errors; a healthy gateway with stale config is the worst failure mode because everything *looks* green.

**6. Zuul thread exhaustion under slow backends.** Covered above, but worth repeating: the symptom is a gateway that pegs CPU at 100% while doing no work, because all threads are parked waiting on downstream responses.

For broader gateway selection — Kong, APISIX, Tyk, Gravitee and KrakenD — see our [API lifecycle management comparison](../2026-04-26-self-hosted-api-lifecycle-management-kong-apisix-tyk-gravitee-krakend-guide-2026/). If your gateway runs on Kubernetes, the [Traefik vs NGINX Ingress vs Contour guide](../2026-04-22-traefik-vs-nginx-ingress-vs-contour-kubernetes-ingress-controller-guide-2026/) covers ingress-level routing. And because every gateway eventually needs fault tolerance, the [circuit breaker libraries comparison](../2026-06-21-circuit-breaker-libraries-resilience4j-hystrix-failsafe-go-polly/) explains the patterns SCG and ShenYu encode as filters.

## FAQ

**Is Zuul still supported by Spring Cloud?**
No. Spring Cloud Netflix Zuul reached end of life and was removed from the release train; Spring Cloud Gateway is the supported replacement. Netflix still maintains the Zuul repository, but Spring integration is gone.

**Can Spring Cloud Gateway replace Zuul without code changes?**
Routing YAML translates almost directly, but `ZuulFilter` logic must be rewritten as `GlobalFilter` or `GatewayFilter`. Plan for one sprint per gateway module, mostly in filter code and tests.

**Does Apache ShenYu require Java services?**
No. The `divide` plugin proxies plain HTTP, so any language works. Java-specific plugins (`dubbo`, `sofa`, `springCloud`) are optional add-ons.

**Which gateway is fastest?**
For plain HTTP proxying, all three are within noise of each other when correctly configured and non-blocking. Measured differences come from filter chains and logging, not from the router itself. A blocking filter will cost you 10× more than choosing the "wrong" gateway.

**Can I run Spring Cloud Gateway without Eureka?**
Yes. Use static `uri: http://host:port` routes or Kubernetes service DNS. Discovery is convenient, not mandatory.

**How do I add rate limiting to Zuul?**
There is no first-class support; teams bolt on Redis-based filters or a sidecar. This is one more reason to migrate to SCG, where `RequestRateLimiter` with a Redis token bucket is a few lines of YAML.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Spring Cloud Gateway vs Zuul vs Apache ShenYu in 2026: Which JVM Gateway Still Wins?",
  "description": "A practical 2026 comparison of Spring Cloud Gateway, Netflix Zuul and Apache ShenYu with routing configuration, filter code, official Docker Compose self-hosting and production pitfalls.",
  "datePublished": "2026-12-07",
  "dateModified": "2026-12-07",
  "author": {
    "@type": "Organization",
    "name": "OpenSwap Guide"
  },
  "publisher": {
    "@type": "Organization",
    "name": "OpenSwap Guide",
    "logo": {
      "@type": "ImageObject",
      "url": "https://www.pistack.xyz/logo.png"
    }
  }
}
</script>

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
