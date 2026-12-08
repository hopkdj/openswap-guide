---
title: "Workbox vs Serwist vs vite-plugin-pwa in 2026: Which Stack Survives a Bad Network?"
date: "2026-12-09"
tags: ["pwa", "service-worker", "javascript", "offline-first", "performance", "web-development"]
draft: false
description: "Workbox 7.4, Serwist 9.6 and vite-plugin-pwa 2.0 compared with real configs: precache limits, update flows, framework support, seven production pitfalls and a decision matrix for 2026."
cover: "/img/screenshots/serwist-service-worker-toolkit.jpg"
---

Your deploy is green. Your bundle hash changed. And somewhere on a train, a user is still looking at last week's build — or worse, at a white screen, because the cached `index.html` they were served points at a JavaScript chunk that your last deploy deleted.

That is not a framework bug. It is a service worker doing exactly what you told it to do, and the person who told it was you, six months ago, copying a config off a blog post.

Three toolkits dominate this problem in 2026: **Workbox 7.4.1**, **Serwist 9.6.0**, and **vite-plugin-pwa 2.0.0**. They get listed together as "the options for offline support", which hides the fact that one is the reference implementation, one is a fork of it created because the original stopped moving, and one is a thin, extremely popular wrapper around the first.

The star counts will mislead you. Workbox has **13,077 stars** and last tagged a release in May 2026. vite-plugin-pwa has **4,325 stars** and pulls **8.2 million downloads a week** — because it is the default answer for anyone building with Vite. Serwist has **1,511 stars**, an order of magnitude less, and is the only one of the three that ships first-party adapters for Next.js, Vite, Nuxt and Rsbuild in a single monorepo.

So pick by build tool and by how much control you need — not by GitHub popularity.

## TL;DR: Pick By Build Tool, Not By Star Count

- **Vite project (Vue, React, Svelte, Solid, Astro, VitePress, SvelteKit)** → `vite-plugin-pwa` 2.0. Zero config gets you a manifest, a precache manifest and a registration script. Reach for `strategies: 'injectManifest'` when you need custom fetch handlers.
- **Next.js** → `@serwist/next` 9.6. `vite-plugin-pwa` does not apply, and `next-pwa` is archived; Serwist is the maintained path.
- **webpack, Rails, Django, Hugo, or any build you do not control** → **Workbox CLI / `workbox-build`** in `generateSW` mode. It needs nothing but a directory of built files.
- **You need Background Sync queues, per-route handlers, or a custom update prompt** → Serwist core or Workbox `injectManifest`. The declarative `generateSW` path cannot express that logic.

One blunt recommendation up front: if you are on Next.js and still wiring `next-pwa` by hand, stop. It is unmaintained, and Serwist exists precisely because that gap was left open.

## The Comparison Table That Matters

| Dimension | Workbox 7.4.1 | Serwist 9.6.0 | vite-plugin-pwa 2.0.0 |
|---|---|---|---|
| GitHub stars | **13,077** | 1,511 | 4,325 |
| Latest release | v7.4.1 (May 2026) | npm 9.6.0 (repo active Nov 2026) | v2.0.0 (Oct 2026) |
| Weekly npm downloads | **13.2M** (`workbox-build`) | 1.06M (`serwist`), 613K (`@serwist/next`) | 8.2M |
| License | MIT | MIT | MIT |
| Build tools | webpack, Rollup, CLI, anything | Next.js, Vite, Nuxt, Rsbuild, webpack | Vite only |
| Config style | declarative (`generateSW`) or handwritten SW (`injectManifest`) | handwritten SW in TypeScript | declarative, optional handwritten |
| TypeScript | types shipped, runtime is JS | written in TS, first-class | written in TS |
| Precache manifest injection | yes | yes | yes, via `workbox-build` |
| Built-in offline fallback | no, compose manually | `fallbacks` option | no, Workbox options |
| Update UX | `workbox-window` | `@serwist/window` | built-in `prompt` / `autoUpdate` |
| Service worker in dev mode | no | framework-dependent | yes (`devOptions.enabled`) |
| Maintenance posture | Chrome team, slow cadence | active fork | active |

The download numbers are the interesting column. `workbox-build` at 13.2M/week is not 13 million developers — it is mostly `vite-plugin-pwa` and every other tool that shells out to it. The two figures overlap heavily. What the numbers do tell you is that Workbox's primitives are the substrate everything else sits on, and that betting against the substrate is usually a mistake even when the wrapper is nicer.

## Decision Matrix: Ten Seconds to a Choice

| Your situation | Pick | Why |
|---|---|---|
| Next.js App Router, need install + offline | `@serwist/next` | Only maintained first-party path; `cacheOnNavigation` alone saves a day of work |
| Vite SPA, want it working today | `vite-plugin-pwa` | `registerType: 'autoUpdate'` plus defaults is genuinely enough |
| Astro, VitePress, SvelteKit docs site | `vite-plugin-pwa` | Documented integrations; build-time precache of hashed assets |
| Hugo, Jekyll, Rails, Django, no bundler | Workbox CLI `generateSW` | Operates on a directory of files; no framework coupling |
| Custom fetch handlers, sync queue, retries | Serwist core or Workbox `injectManifest` | Declarative config cannot express request-level logic |
| Multi-framework monorepo, mixed bundlers | Serwist | One core library, per-framework adapters, consistent API |
| Legacy webpack 4 build you cannot move | Workbox `generateSW` | Actively supports older bundlers; no migration required |
| Team that will not maintain a service worker | `vite-plugin-pwa` with `autoUpdate` | Fewest moving parts, most of it generated |

## Workbox 7.4: The Reference Implementation

Workbox is the canonical set of libraries: `workbox-precaching` for the manifest, `workbox-routing` for matching, `workbox-strategies` for the cache policies, `workbox-expiration` for eviction. Everything else in this article eventually calls into these.

Its two modes matter more than any option:

- **`generateSW`** writes the whole service worker for you from a config object. Fast, zero maintenance, and unable to express custom logic.
- **`injectManifest`** compiles a service worker you wrote and injects the file list at the `self.__WB_MANIFEST` placeholder. Full control, your bugs.

For anything outside a JavaScript bundler — a Hugo site, a Rails app with Sprockets, a Go binary that emits static files — the CLI is the pragmatic choice:

```js
// workbox-config.js — generateSW mode
module.exports = {
  globDirectory: 'public/',
  globPatterns: ['**/*.{js,css,html,woff2,svg,avif}'],
  globIgnores: ['**/admin/**', '**/sw.js'],
  swDest: 'public/sw.js',
  // Default is 2 MiB and anything larger is silently skipped
  maximumFileSizeToCacheInBytes: 4 * 1024 * 1024,
  navigateFallback: '/offline.html',
  cleanupOutdatedCaches: true,
  clientsClaim: true,
  skipWaiting: false,
  runtimeCaching: [
    {
      urlPattern: /^https:\/\/fonts\.gstatic\.com\/.*/i,
      handler: 'CacheFirst',
      options: {
        cacheName: 'google-fonts',
        expiration: { maxEntries: 20, maxAgeSeconds: 60 * 60 * 24 * 365 },
        cacheableResponse: { statuses: [0, 200] },
      },
    },
  ],
};
```

```bash
npx workbox generateSW workbox-config.js
```

Two lines in that config deserve attention. `navigateFallback` sends every navigation that misses the cache to `offline.html` instead of the browser's error page — that one option is the difference between "our app feels broken" and "our app feels built for this". And `skipWaiting: false` is deliberate: it keeps the old worker alive until the user accepts the update, which is the only safe default if your app has forms.

When you outgrow the config file, `injectManifest` looks like this:

```js
// src/sw.js — injectManifest mode
import { precacheAndRoute, cleanupOutdatedCaches } from 'workbox-precaching';
import { registerRoute, NavigationRoute, createHandlerBoundToURL } from 'workbox-routing';
import { StaleWhileRevalidate } from 'workbox-strategies';
import { ExpirationPlugin } from 'workbox-expiration';
import { clientsClaim } from 'workbox-core';

self.skipWaiting();
clientsClaim();
cleanupOutdatedCaches();
precacheAndRoute(self.__WB_MANIFEST);

// Documents: network first, fall back to the cached shell
registerRoute(
  new NavigationRoute(createHandlerBoundToURL('index.html'), {
    denylist: [/^\/admin/, /^\/api/],
  })
);

// Images: serve instantly, refresh in the background
registerRoute(
  ({ request }) => request.destination === 'image',
  new StaleWhileRevalidate({
    cacheName: 'images',
    plugins: [
      new ExpirationPlugin({ maxEntries: 200, maxAgeSeconds: 60 * 60 * 24 * 30 }),
    ],
  })
);
```

The `denylist` is not optional in practice. Without it, a client-side route like `/admin` gets served the cached shell with a 200 status, and your server-side auth never runs. That is a security bug wearing a performance hat.

## vite-plugin-pwa 2.0: Zero Config, Real Limits

`vite-plugin-pwa` is the reason most Vite projects have a service worker at all. Version 2.0 requires **Node 20.19+** and Vite 5+, and it wraps `workbox-build` — which means every Workbox option is available under the `workbox` key, and every Workbox footgun is inherited.

The honest minimal setup:

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import { VitePWA } from 'vite-plugin-pwa';

export default defineConfig({
  plugins: [
    VitePWA({
      // 'prompt' is safer than 'autoUpdate' if the app has forms
      registerType: 'prompt',
      includeAssets: ['favicon.svg', 'robots.txt'],
      manifest: {
        name: 'Field Notes',
        short_name: 'Notes',
        start_url: '/',
        display: 'standalone',
        theme_color: '#0d1117',
        icons: [{ src: '/pwa-192.png', sizes: '192x192', type: 'image/png' }],
      },
      workbox: {
        globPatterns: ['**/*.{js,css,html,woff2}'],
        navigateFallback: '/offline.html',
        cleanupOutdatedCaches: true,
        runtimeCaching: [
          {
            urlPattern: /^https:\/\/fonts\.googleapis\.com\/.*/i,
            handler: 'CacheFirst',
            options: {
              cacheName: 'google-fonts-cache',
              expiration: { maxEntries: 10, maxAgeSeconds: 60 * 60 * 24 * 365 },
              cacheableResponse: { statuses: [0, 200] },
            },
          },
        ],
      },
      // Service worker in `vite dev` — invaluable, and a common source of confusion
      devOptions: { enabled: true },
    }),
  ],
});
```

The update prompt is a virtual module, and this is where the plugin earns its keep:

```ts
// main.ts
import { registerSW } from 'virtual:pwa-register';

const updateSW = registerSW({
  onNeedRefresh() {
    if (confirm('A new version is available. Reload now?')) {
      updateSW(true);
    }
  },
  onOfflineReady() {
    console.log('Cached. This app now works without a network.');
  },
});
```

Where it stops being convenient: the plugin is Vite-only, by design. SvelteKit, Astro and Nuxt work because they run on Vite — not because the plugin knows anything about them. If you later swap the bundler, the service worker work is redone.

## Serwist 9.6: The Maintained Fork

Serwist's own README is refreshingly direct about its origin: *"It is a fork of Workbox that came to be due to its development being stagnated."* The API will look familiar if you have written Workbox code, with renamed packages and TypeScript throughout.

![Serwist service worker toolkit documentation homepage](/img/screenshots/serwist-service-worker-toolkit.jpg "Serwist 9.6 documentation: ten lines of code to a working service worker")

For Next.js, the adapter does the part `next-pwa` never did well — wiring the precache manifest into the build:

```js
// next.config.mjs
import withSerwistInit from '@serwist/next';

const withSerwist = withSerwistInit({
  cacheOnNavigation: true,
  swSrc: 'app/sw.ts',
  swDest: 'public/sw.js',
  // Precache an offline route produced by your app router
  additionalPrecacheEntries: [{ url: '/~offline', revision: '2026-12-09' }],
});

export default withSerwist({ reactStrictMode: true });
```

The worker itself is plain TypeScript, and the `fallbacks` block is the feature Workbox makes you assemble by hand:

```ts
// app/sw.ts
import { defaultCache } from '@serwist/next/worker';
import type { PrecacheEntry, SerwistGlobalConfig } from 'serwist';
import { Serwist } from 'serwist';

declare global {
  interface WorkerGlobalScope extends SerwistGlobalConfig {
    __SW_MANIFEST: (PrecacheEntry | string)[] | undefined;
  }
}

declare const self: ServiceWorkerGlobalScope;

const serwist = new Serwist({
  precacheEntries: self.__SW_MANIFEST,
  skipWaiting: true,
  clientsClaim: true,
  navigationPreload: true,
  runtimeCaching: defaultCache,
  fallbacks: {
    entries: [
      {
        url: '/~offline',
        matcher({ request }) {
          return request.destination === 'document';
        },
      },
    ],
  },
});

serwist.addEventListeners();
```

The trade-off is community size, and it is real: 1,511 stars against Workbox's 13,077 means fewer answered questions when something behaves oddly. In exchange you get a project that ships, adapters that match modern framework layouts, and TypeScript types that do not require `@types` archaeology.

## The Caching Policy That Actually Survives a Bad Network

Toolkits are easy; policy is where offline support succeeds or fails. Four rules cover most of it.

**Precache only immutable, hashed assets.** `app.7f3c9a.js` can be cached forever because its name changes when it changes. `index.html` cannot — cache it with `NetworkFirst`, or do not precache documents at all and rely on a fallback route.

**Never `CacheFirst` a document.** This is the white-screen bug from the opening paragraph. The user gets last week's HTML, which references chunks that no longer exist on the server, and the app dies on hydration. Network-first for navigations, cache-first for everything with a hash in the filename.

**Decide the update UX before you ship, not after.** `skipWaiting: true` plus `clientsClaim: true` swaps the worker under a running page. In a dashboard that is fine. In a checkout form it silently discards typed input. If you have forms, use the prompt flow and let the user choose the moment.

**Budget the storage.** Call `navigator.storage.estimate()` before you precache 40 MB of media, and ask for persistence:

```js
const { usage, quota } = await navigator.storage.estimate();
console.log(`using ${(usage / 1e6).toFixed(1)} MB of ${(quota / 1e6).toFixed(0)} MB`);
await navigator.storage.persist(); // best-effort, may be ignored
```

On iOS this matters more than anywhere else. Safari caps script-writable storage and evicts it after seven days without interaction, so an installed app that a user opens weekly can quietly lose its cache. Background Sync and Periodic Background Sync are not available there at all — the queue-and-retry pattern needs a foreground fallback. Test on a real iPhone, not a desktop responsive mode.

## Where This Fits a Static Site

Static sites benefit most and are served worst by framework plugins, because there is often no bundler to hook into. The pattern that works: run `workbox generateSW` after your build step, point `globDirectory` at the output folder, and precache only the HTML you want available offline.

Two related pieces round out the experience. Search is the other half of feeling "app-like" offline — our [Pagefind vs Orama vs FlexSearch comparison](../2026-11-04-pagefind-vs-orama-vs-flexsearch-static-site-search/) covers indexes that stream fragments on demand instead of shipping a 12 MB JSON blob. If your offline page needs a discussion thread, the [self-hosted comment systems guide](../giscus-vs-remark42-vs-isso-self-hosted-comment-systems-guide-2026/) compares Giscus, Remark42 and Isso — Giscus is the only one with nothing to host. And for the form that must still work when the tab comes back online, see [self-hosted contact form backends](../2026-06-18-self-hosted-contact-form-backends-formspree-formtools-opnform/).

## Seven Pitfalls That Break Offline Mode in Production

1. **Files silently missing from the precache.** `maximumFileSizeToCacheInBytes` defaults to 2 MiB; larger files are skipped with a warning buried in the build log. Set it explicitly and read the log once.
2. **`sw.js` served with a long `Cache-Control`.** If the browser caches the worker script itself, the update check never sees a new version. Serve `/sw.js` with `no-cache`.
3. **Scope surprises.** A worker at `/app/sw.js` only controls `/app/*` unless you send `Service-Worker-Allowed: /`. Half your routes silently stay uncontrolled.
4. **`autoUpdate` shipped on an app with forms.** Tabs reload mid-typing. Choose `prompt` and wire `onNeedRefresh`.
5. **Dev-mode confusion.** With `devOptions.enabled`, the worker stays registered in `vite dev` and serves stale modules. Clear it in DevTools → Application → Service Workers before debugging a phantom bug.
6. **No `cleanupOutdatedCaches()`.** Every deploy adds a cache and none are removed; users accumulate gigabytes until the quota fights back.
7. **Testing only with DevTools "Offline".** That simulates a dead network, not a flaky one. Throttle to Slow 3G and hard-reload a deep link; that is where `navigateFallback` earns its place.

## FAQ

**Do I still need Workbox if I use vite-plugin-pwa?**
No. The plugin bundles `workbox-build` and generates the worker for you. You only add `workbox-*` packages directly when you switch to `strategies: 'injectManifest'` and write the worker yourself.

**Is Serwist a drop-in replacement for Workbox?**
Close, but not literal. The concepts and option names match; package names differ (`serwist`, `@serwist/next`, `@serwist/vite`) and imports change. Expect a mechanical port measured in hours, not a same-day swap on a large codebase.

**Why does my site keep serving old files after a deploy?**
Usually one of three things: documents precached with a cache-first strategy, `sw.js` cached by the browser or a CDN, or `skipWaiting: false` with no update prompt in the UI. Check the Application panel — if the worker shows "waiting", your update flow is the problem.

**Does offline mode work on iOS Safari?**
Yes, with limits. The service worker and Cache API work; Background Sync, Periodic Background Sync and the install prompt do not. Storage can be evicted after seven days of no interaction, so treat iOS as "offline-capable", not "offline-guaranteed".

**How large should my precache be?**
Keep it under roughly 5 MB of compressed assets. Precache the shell, the critical CSS and the routes users open most; push images, video and long-tail documents into runtime caching with an expiration policy.

**Can I add this to a Hugo or Jekyll site?**
Yes — use the Workbox CLI rather than a framework plugin. Point `globDirectory` at the build output, exclude anything large or non-essential, and precache a dedicated `/offline.html` as the navigation fallback.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Workbox vs Serwist vs vite-plugin-pwa in 2026: Which Stack Survives a Bad Network?",
  "description": "Workbox 7.4, Serwist 9.6 and vite-plugin-pwa 2.0 compared with real configs: precache limits, update flows, framework support, seven production pitfalls and a decision matrix for 2026.",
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

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
