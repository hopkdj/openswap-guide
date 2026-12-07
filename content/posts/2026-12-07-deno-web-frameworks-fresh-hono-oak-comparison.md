---
title: "Fresh vs Hono vs Oak in 2026: Which Deno Framework Should You Actually Use?"
date: "2026-12-07"
tags: ["deno", "typescript", "web-frameworks", "self-hosted", "javascript"]
draft: false
description: "Hands-on comparison of the three Deno server frameworks that still matter in 2026 — Fresh, Hono and Oak — with real code, star counts and a migration path off unmaintained Oak."
---

# Fresh vs Hono vs Oak in 2026: Which Deno Framework Should You Actually Use?

You moved to Deno because you were tired of `node_modules` black holes and build steps that break on every minor release. Then you opened the framework docs and found three tabs: Fresh, Hono, Oak. Two of them look similar, one of them is quietly **unmaintained**, and every blog post comparing them was written before Deno 2 shipped npm compatibility.

Pick wrong and you inherit either a dead dependency or a framework that fights your deployment target. Here is the honest breakdown, with live star counts pulled from GitHub in December 2026.

## TL;DR — The Quick Verdict

- **Building a server-rendered site with forms, sessions and some interactivity?** Use **Fresh** (13,775★). Islands keep the client payload near zero and file-system routing removes 90% of your boilerplate.
- **Building an API, a webhook receiver, or anything you might later move to Cloudflare Workers or Bun?** Use **Hono** (33,381★). It is the only one of the three that treats "runtime" as a deployment detail instead of an identity.
- **Already running Oak in production?** Keep it running, but stop starting new services on it. Oak is flagged **UNMAINTAINED** by its own maintainers, and its middleware ecosystem is the only thing it still wins on.

If you want one sentence: **Fresh for pages, Hono for endpoints, Oak for legacy.**

## The Comparison Table (December 2026 data)

| Dimension | Fresh | Hono | Oak |
|---|---|---|---|
| GitHub stars | **13,775** | **33,381** | 5,403 |
| Last push | 2026-10-17 | 2026-12-07 | 2026-11-02 |
| Status | Active | Very active | **Marked unmaintained** |
| Rendering model | Server-side JSX + islands | Handler functions (JSX optional) | Middleware chain, manual responses |
| Routing | File-system (`routes/`) | Explicit (`app.get`) or file-based via plugin | Explicit (`new Router()`) |
| Client JS shipped | 0 by default, per-island opt-in | 0 unless you add a client bundle | 0 (server only) |
| Runtime portability | Deno only | Deno, Node, Bun, Workers, Lambda | Deno, Node, Bun, Workers (per README) |
| Middleware | Small built-in set | Large built-in + third-party set | Largest classic middleware set |
| Learning curve | Lowest for Next.js users | Lowest for Express users | Medium |
| Best fit | Content sites, dashboards | APIs, edge functions, BFF | Existing Deno services |

Two things jump out. First, Hono has roughly **2.4× Fresh's stars** and ships commits daily. Second, Oak's description literally contains `[UNMAINTAINED]` — that single word should decide every greenfield decision you make.

## Scenario Decision Matrix

| Your situation | Pick | Why |
|---|---|---|
| Marketing site or docs with a blog | **Fresh** | File routing + zero JS by default = perfect Lighthouse scores without tuning |
| JSON API behind a mobile app | **Hono** | Tiny router, typed context, works unchanged if you move to Workers later |
| Form-heavy internal tool with auth | **Fresh** | Islands let you hydrate only the interactive widgets |
| Multi-runtime library you publish | **Hono** | Same source runs on Deno, Node, Bun and Workers |
| You inherited an Oak service | **Oak (frozen)** | Don't rewrite for fun; freeze the version and plan a slow migration |
| WebSocket-heavy realtime app | **Hono + Deno.upgradeWebSocket** | Oak does not support upgrade flows in all adapters |
| You need Express-style middleware you already know | **Hono** | `app.use()` semantics map almost 1:1 |

## Fresh — The Framework That Refuses to Ship JavaScript

Fresh's pitch is uncompromising: **zero runtime JavaScript by default**. Pages are JSX components rendered on the server; interactivity is opt-in through "islands" — isolated components that hydrate independently in the browser. No bundler config, no `webpack.config.js`, no hydration mismatch debugging at 2 AM.

Scaffolding is one command:

```bash
deno run -Ar jsr:@fresh/init
cd fresh-project
deno task dev
```

Routes come from the filesystem. A file at `routes/pricing.tsx` becomes `/pricing`, and dynamic segments use brackets:

```tsx
// routes/blog/[slug].tsx
import { Handlers, PageProps } from "$fresh/server.ts";

interface Post { title: string; body: string; }

export const handler: Handlers<Post> = {
  async GET(_req, ctx) {
    const post = await loadPost(ctx.params.slug); // your data layer
    if (!post) return ctx.renderNotFound();
    return ctx.render(post);
  },
};

export default function PostPage({ data }: PageProps<Post>) {
  return (
    <article>
      <h1>{data.title}</h1>
      <p>{data.body}</p>
    </article>
  );
}
```

The island pattern is where Fresh earns its keep. A counter component lives in `islands/Counter.tsx` and is the *only* thing hydrated:

```tsx
// islands/Counter.tsx
import { useState } from "preact/hooks";

export default function Counter({ start = 0 }: { start?: number }) {
  const [n, setN] = useState(start);
  return <button onClick={() => setN(n + 1)}>Clicked {n} times</button>;
}
```

Import it inside a server route and Fresh ships ~2 KB of JavaScript for that widget — nothing else. On a documentation site with 200 pages, the total client payload stays flat no matter how many pages you add.

**Where Fresh hurts:** islands cannot pass functions or class instances across the server/client boundary, and anything global (a database client, a config object) must be imported server-side only. If your app is 80% interactive, you will end up hydrating everything, which defeats the point.

## Hono — One Router, Every Runtime

Hono is a Web-Standards router. `Request` in, `Response` out, no proprietary abstractions, **under 12 KB** for the `hono/tiny` preset with zero dependencies. That constraint is why it runs unchanged on Deno, Node, Bun, Cloudflare Workers and Lambda.

```ts
import { Hono } from "hono";
import { logger } from "hono/logger";
import { cors } from "hono/cors";

const app = new Hono();

app.use("*", logger());
app.use("/api/*", cors());

app.get("/api/health", (c) => c.json({ ok: true, runtime: Deno.version.deno }));

app.post("/api/webhooks/github", async (c) => {
  const signature = c.req.header("x-hub-signature-256") ?? "";
  const body = await c.req.text();
  if (!verify(body, signature)) return c.json({ error: "bad signature" }, 401);
  await enqueue(JSON.parse(body));
  return c.json({ queued: true }, 202);
});

Deno.serve({ port: 8000 }, app.fetch);
```

Three details matter in production:

1. **Middleware is opt-in and typed.** `c.set("user", user)` and `c.get("user")` give you typed context without `any` casts.
2. **Validation is built in.** `@hono/zod-validator` turns a Zod schema into a request guard, so a malformed payload never reaches your handler.
3. **The same file deploys anywhere.** On Deno you call `Deno.serve(app.fetch)`; on Workers you `export default app`. That is the whole migration.

**Where Hono hurts:** it gives you no rendering opinion. For a content site you will bolt on JSX or a template engine yourself, and you will hand-roll caching and streaming decisions. It is a superb API framework and a mediocre website framework.

## Oak — Still Good, No Longer Maintained

Oak brought Koa-style middleware to Deno in 2020 and for two years it was the default choice. The code still reads beautifully:

```ts
import { Application, Router } from "@oak/oak";

const router = new Router();

router.get("/api/status", (ctx) => {
  ctx.response.body = { status: "ok", pid: Deno.pid };
});

const app = new Application();
app.use(async (ctx, next) => {
  const start = performance.now();
  await next();
  console.log(`${ctx.request.method} ${ctx.request.url} ${performance.now() - start}ms`);
});
app.use(router.routes());
app.use(router.allowedMethods());

await app.listen({ port: 8000 });
```

Middleware composition, `ctx.state` for request-scoped data, and a familiar `router.get/post/put` API made it the least surprising option for Express refugees.

The problem is governance, not code quality. The repository description now reads **`[UNMAINTAINED]`**, and the README explicitly notes that **send and WebSocket upgrades are not supported** in several adapters — a hard blocker for anything realtime. Community middleware has drifted: some packages still import `https://deno.land/x/oak` while others moved to `jsr:@oak/oak`, and mixing the two produces duplicate type identities that TypeScript reports as mysterious incompatibilities.

**Verdict:** Oak is a fine frozen dependency. It is a bad bet for a service you expect to run for three years.

## Running Any of Them in Production (Self-Hosted)

Deno compiles to a single binary, which makes self-hosting genuinely pleasant. Docker Compose for a Hono API behind Caddy:

```yaml
services:
  api:
    image: denoland/deno:2.5.0
    working_dir: /app
    command: ["run", "--allow-net", "--allow-env", "--allow-read", "main.ts"]
    volumes:
      - ./:/app
    environment:
      - DATABASE_URL=postgres://app:secret@db:5432/app
    restart: unless-stopped

  db:
    image: postgres:17-alpine
    environment:
      - POSTGRES_PASSWORD=secret
      - POSTGRES_USER=app
      - POSTGRES_DB=app
    volumes:
      - pgdata:/var/lib/postgresql/data

  caddy:
    image: caddy:2-alpine
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
    depends_on: [api]

volumes:
  pgdata:
  caddy_data:
```

With a two-line `Caddyfile`:

```
api.example.com {
    reverse_proxy api:8000
}
```

Two operational notes from running this setup:

- **Permissions are the whole security model.** `--allow-net` without arguments grants *all* network access. Scope it: `--allow-net=0.0.0.0:8000,db:5432`. Same for `--allow-read` and `--allow-env`.
- **Cache your dependencies.** `deno cache main.ts` in the Docker build layer turns a 20-second cold start into a 300 ms one. For Fresh, run `deno task build` at image build time, not at boot.

## Pitfalls, Migration Notes and Performance Traps

**1. `deno.land/x` versus JSR.** JSR (`jsr:@scope/pkg`) is the current registry; `deno.land/x` still resolves but new releases often land on JSR only. Pin one style per project — mixed specifiers give you two copies of the same library.

**2. npm compatibility is not free.** `npm:express` works, but those packages assume Node globals. Prefer Deno-native or Web-Standards libraries; wrap npm packages behind a thin adapter so you can swap them later.

**3. Fresh islands serialize props.** Only JSON-compatible values cross the boundary. Passing a `Date` gives you a string; passing a class instance silently drops methods. Convert explicitly on the server.

**4. Oak's middleware ordering is a footgun.** `app.use(router.routes())` must come *after* logging middleware but *before* `allowedMethods()`. Get it backwards and OPTIONS requests return 405 in production while working locally.

**5. Benchmark numbers lie at small scale.** All three frameworks handle thousands of requests per second on a single core for hello-world workloads. The real differences show up in cold starts (Hono wins on Workers), bundle size (Hono wins again), and render throughput (Fresh wins because it never hydrates).

**6. Migrating off Oak is mostly mechanical.** Oak handlers map to Hono almost line by line: `ctx.request.body()` becomes `c.req.json()`, `ctx.response.body = x` becomes `return c.json(x)`, and `ctx.state` becomes `c.set/c.get`. Budget one day per service, not one sprint.

If you are still deciding on the runtime itself, our [Node vs Bun vs Deno runtime comparison](../2026-08-28-nodejs-vs-bun-vs-deno-javascript-runtimes-comparison/) covers the startup, memory and npm-compatibility numbers. If you are choosing between JavaScript server frameworks more broadly, see the [Express/Koa/Fastify/Hono breakdown](../2026-07-28-nodejs-http-frameworks-express-koa-fastify-hono-comparison/), and for typed end-to-end APIs read the [tRPC vs Elysia vs ts-rest comparison](../2026-09-01-trpc-vs-elysia-vs-ts-rest-typesafe-apis-comparison/).

## FAQ

**Is Fresh faster than Hono?**
For HTML pages, yes in practice — Fresh sends no client JavaScript, so time-to-interactive is lower on low-end devices. For pure JSON endpoints, Hono's RegExpRouter is faster and its memory footprint is smaller.

**Is Oak dead?**
The repository is marked unmaintained and receives no feature work. Critical fixes may still land, but no new service should adopt it in 2026. Existing deployments are fine if you pin versions.

**Can I use Hono with JSX and server-side rendering?**
Yes — Hono ships a JSX middleware and supports streaming SSR. It is more manual than Fresh: you own the render pipeline, asset hashing and hydration strategy.

**Does Deno work with existing npm packages like Prisma or Drizzle?**
Drizzle works well on Deno with the `npm:` specifier. Prisma needs its generated client and engine binaries, which complicates container builds; most Deno teams use Drizzle, Kysely or plain `postgres.js` instead.

**Which framework should I choose for Deno Deploy?**
Fresh if you are rendering pages, Hono if you are serving APIs. Both deploy with zero configuration from a GitHub repository, but Hono's bundle is smaller and its cold starts are consistently faster.

**Do I need TypeScript to use these?**
All three are TypeScript-first and ship their own types. Plain JavaScript works, but you lose the typed context and route params that justify the frameworks in the first place.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Fresh vs Hono vs Oak in 2026: Which Deno Framework Should You Actually Use?",
  "description": "A hands-on comparison of Fresh, Hono and Oak for Deno in 2026, with real star counts, code samples, self-hosting Docker Compose configs and a migration path off unmaintained Oak.",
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
