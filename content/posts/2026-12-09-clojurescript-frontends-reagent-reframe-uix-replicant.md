---
title: "Reagent vs Re-frame vs UIx in 2026: Picking a ClojureScript Frontend That Survives Contact With Production"
date: "2026-12-09"
tags: ["clojurescript", "frontend", "react", "reagent", "re-frame", "uix"]
draft: false
cover: "/img/screenshots/clojurescript-frontend.jpg"
---

ClojureScript's pitch is seductive: immutable data, a REPL that reaches into a running browser tab, and a language where an entire UI state tree is just a map. Then you start building the actual product, and you have to answer a question nobody puts on the conference slide: **which rendering layer do you commit to?** Reagent gives you atoms and hiccup. Re-frame gives you an event bus and a subscription graph. UIx hands React's own model back to you with hooks and compiler optimization. Replicant throws React away entirely.

The choice is not cosmetic. It decides how your team debugs state, how much boilerplate every new screen costs, whether server-side rendering is even possible, and whether you can upgrade React without a rewrite. This is the comparison I assembled after migrating a data-heavy dashboard from Reagent to UIx and maintaining a second product that stayed on Re-frame.

## TL;DR: The Verdict Up Front

**Pick Reagent** for small-to-medium apps and internal tools where one developer owns the UI and you want the shortest path from a map to a screen. **Pick Re-frame** the moment you have more than one screen mutating shared state — its event/subscription discipline is worth the boilerplate, and its tooling for tracing state changes is still unmatched in the ClojureScript ecosystem. **Pick UIx** if you need modern React semantics (hooks, concurrent features, Suspense) with real performance headroom and you are willing to write something closer to React than to idiomatic Clojure. **Pick Replicant** only if you want to escape React's runtime entirely and your UI is genuinely data-driven rather than stateful-widget-driven.

If you are building a public product in 2026 and expect to hire React developers, **UIx or Re-frame** are the defensible choices; Reagent is the fast start that turns into a refactor.

## The Four Contenders at a Glance

Live GitHub data pulled on 2026-12-09.

| Dimension | Reagent | Re-frame | UIx | Replicant |
|---|---|---|---|---|
| GitHub stars | **4,898** | **5,544** | **542** | **536** |
| Last push | 2026-12-05 | 2026-05-05 | 2026-05-20 | 2026-11-06 |
| Rendering base | React (class + function components) | React via Reagent | React 18/19 native | Own DOM renderer, no React |
| State model | `ratom` / `cursor` / `rswap!` | Event bus + subscription graph over one `app-db` | React state + hooks + atoms | Plain functions of immutable data |
| SSR | Possible but awkward | Via Reagent, awkward | Supported through React SSR | Native string rendering |
| Boilerplate per screen | Low | Medium-high (events + subs + views) | Medium | Low |
| Learning curve | Gentle | Steep (6 concepts before hello world) | Moderate if you know React | Gentle, but unusual |
| Best fit | Internal tools, prototypes | Multi-screen apps with shared state | Modern React interop, perf-sensitive UIs | Static/data-driven views |

The star gap between Reagent/Re-frame and UIx/Replicant is a maturity gap, not a quality verdict — but it does predict how many Stack Overflow answers you will find at 2 a.m.

## Decision Matrix

| If this describes you | Choose | Because |
|---|---|---|
| One dev, one screen, ship this month | **Reagent** | `(defn view [] [:div @state])` is the entire architecture |
| Multiple screens, undo, time-travel debugging, audit trails | **Re-frame** | Every state transition is a named, replayable event |
| You must track upstream React features (concurrent rendering, Suspense, transitions) | **UIx** | Built directly on React with hooks and a compiler-powered `$` macro |
| Your views are pure functions of server-provided data | **Replicant** | No virtual DOM tax, no React runtime, string rendering for free |
| Team includes React developers you want to onboard quickly | **UIx** | Their mental model transfers almost 1:1 |
| Legacy app already on Reagent and stable | **Stay on Reagent** | Migration cost exceeds the benefit unless you need hooks or SSR |

## Reagent — The Default That Earned Its Place

Reagent (4,898★, last push 2026-12-05) wraps React in hiccup and reactive atoms. A component is a function returning a vector; reactivity comes from `ratom` dereferences inside that function.

```clojure
(ns app.views
  (:require [reagent.core :as r]
            [reagent.dom.client :as rdom]))

(defonce counter (r/atom 0))
(defonce items (r/atom [{:id 1 :name "alpha"} {:id 2 :name "beta"}]))

(defn item-row [{:keys [id name]}]
  [:li {:key id} name])

(defn app []
  [:div
   [:h1 "Count: " @counter]
   [:button {:on-click #(swap! counter inc)} "increment"]
   [:ul (for [it @items] [item-row it])]])

(defonce root (rdom/create-root (js/document.getElementById "app")))
(rdom/render root [app])
```

Two things make Reagent pleasant: **`cursor`** lets you hand a subtree a lens into a larger atom, and **`r/track`** memoizes derived values so expensive computations do not rerun on unrelated updates. Form-2 and form-3 components give you local state and lifecycle when you need them, without leaving hiccup.

Its weaknesses are structural, not incidental. Reagent still leans on React class components internally, function-component ergonomics arrived late, and hooks are not first-class. Reactive updates are per-atom-dereference: a component that dereferences a big map re-renders when any part changes unless you split atoms or use cursors carefully. On a dashboard with 200 rows and several derived aggregates, that is the difference between smooth and janky, and the fix is manual.

## Re-frame — Discipline You Pay For Monthly

Re-frame (5,544★) is an architectural framework, not a rendering library. It imposes a cycle: **event → handler → `app-db` → subscription → view**.

```clojure
(ns app.core
  (:require [re-frame.core :as rf]
            [reagent.dom.client :as rdom]))

(rf/reg-event-db
 :cart/add
 (fn [db [_ item]]
   (update db :cart conj item)))

(rf/reg-event-fx
 :cart/checkout
 (fn [{:keys [db]} _]
   {:http-xhrio {:method :post
                 :uri "/api/checkout"
                 :params {:cart (:cart db)}
                 :on-success [:cart/cleared]}}))

(rf/reg-sub :cart/items (fn [db _] (:cart db)))
(rf/reg-sub :cart/total
  :<- [:cart/items]
  (fn [items _] (reduce + (map :price items))))

(rf/reg-event-db :cart/cleared (fn [db _] (assoc db :cart [])))

(defn cart-badge []
  (let [total @(rf/subscribe [:cart/total])]
    [:span.badge "$" (str total)]))

(rf/dispatch-sync [:initialize-db])
(rdom/render (rdom/create-root (js/document.getElementById "app")) [cart-badge])
```

What you get in return for the ceremony: **`re-frame-10x`** gives you a live event stream, subscription dependency graph, and time-travel replay in the browser. When a checkout button silently stops working on a Tuesday afternoon, an event log beats `console.log` archaeology every time. Large ClojureScript teams standardize on Re-frame for exactly this reason — the framework makes state changes auditable by construction.

The costs are real too. Every screen needs three registrations (event, sub, view), interop with React libraries requires adapters, and the global event namespace becomes a bottleneck in code review. Re-frame also assumes a single global `app-db`, which is fine for apps and awkward for embedded widgets.

## UIx — React With the Benefits and the Bills

UIx (542★, last push 2026-05-20) is the smallest of the four by stars and the most modern by design: it targets modern React directly (hooks, `useState`, `useEffect`, Suspense, transitions) and uses a compiler-enabled `$` macro to turn hiccup into optimized React element creation.

```clojure
(ns app.ui
  (:require [uix.core :refer [defui $ use-state useEffect]]
            [uix.dom]))

(defui counter []
  (let [[count set-count!] (use-state 0)]
    (useEffect
      (fn []
        (js/console.log "mounted")
        (fn [] (js/console.log "cleanup")))
      #js [])
    ($ :div
       ($ :h1 "Count: " count)
       ($ :button {:on-click #(set-count! inc)} "increment"))))

(defonce root (uix.dom/create-root (js/document.getElementById "app")))
(uix.dom/render-root ($ counter) root)
```

The `$` macro is the interesting part: it analyzes props at compile time, hoists static values out of render paths, and produces props objects React can diff efficiently. In practice UIx components re-render less than hand-written `React.createElement` wrappers doing the same job, and you keep full access to the React ecosystem — component libraries, `react-router`, animation packages — without an adapter layer.

The costs: a very small community, documentation you will read once and then re-read, and a codebase that looks more like React-with-parentheses than idiomatic Clojure. If your team's ClojureScript fluency is the point, that is a genuine trade-off.

## Replicant — Walking Away From React

Replicant (536★, last push 2026-11-06) renders hiccup to the DOM — or to a string — with its own renderer. No virtual DOM, no React runtime, no hooks.

```clojure
(ns app.view
  (:require [replicant.dom :as d]))

(defn rows [items]
  [:table
   [:tbody
    (for [{:keys [id name qty]} items]
      ^{:key id} [:tr [:td name] [:td qty]])]])

(def el (js/document.getElementById "app"))
(d/render el (rows [{:id 1 :name "alpha" :qty 3}
                    {:id 2 :name "beta" :qty 7}]))
```

The pitch: your UI is a pure function of data, so let the renderer compute a patch and apply it. Bundle size drops substantially without React, server rendering is native (render to string on the server, hydrate on the client with the same hiccup), and there are no hook rules to violate because there are no hooks.

The catch is that everything React gives you free — ecosystem components, devtools, error boundaries, animation libraries, form libraries — you now build or find elsewhere. Replicant is the right answer for a read-mostly dashboard or a marketing page rendered from EDN; it is the wrong answer for a complex stateful editor.

## Build Setup That Actually Works in 2026

All four work with `shadow-cljs`, which remains the most practical ClojureScript build tool. A minimal `shadow-cljs.edn` for a Reagent or Re-frame app:

```clojure
{:source-paths ["src"]
 :dependencies [[reagent "1.2.0"]
                [re-frame "1.4.3"]]
 :builds {:app {:target :browser
                :output-dir "public/js"
                :asset-path "/js"
                :modules {:main {:init-fn app.core/init}}
                :devtools {:preloads [re-frame-10x.preload]}}}}
```

And the deps-only alternative, which is increasingly common for small apps:

```clojure
;; deps.edn
{:paths ["src" "resources"]
 :deps {org.clojure/clojurescript {:mvn/version "1.11.132"}
        reagent/reagent         {:mvn/version "1.2.0"}
        com.day8/re-frame       {:mvn/version "1.4.3"}}
 :aliases {:dev {:main-opts ["-m" "cljs.main" "-co" "dev.edn" "-c" "app.core"]}}}
```

For UIx and Replicant, swap the dependency coordinates and keep the same build target. Both compile cleanly with `:optimizations :advanced`; verify your externs for any raw `js/` interop before shipping a release build, because advanced compilation is where interop bugs surface.

## Production Pitfalls Nobody Warns You About

**Reagent re-render storms.** Dereferencing one large atom in a parent component re-renders every child on any change. Split state into narrow atoms, use `cursor`, or wrap expensive children in `r/track`. Do this before you have 200 rows, not after.

**Re-frame's global event namespace.** With 40 screens you end up with 300 keywords and no ownership. Namespace events by feature (`:billing/invoice-paid`, not `:invoice-paid`) and keep handlers in feature folders, or code review becomes keyword archaeology.

**UIx and React version pinning.** UIx tracks React closely. Pin your React version explicitly in `package.json` and test upgrades in a branch — a React minor bump can change hook semantics in ways that only show up under concurrent rendering.

**Replicant and third-party widgets.** Date pickers, rich text editors, and chart libraries assume React or at least a component lifecycle. Integrating them means managing DOM nodes manually; budget for it.

**SSR hydration mismatches.** All four support some form of server rendering, but hydration only works if the server and client produce byte-identical hiccup. Dates, random IDs, and locale formatting are the usual culprits — render them client-side or pass them in as data.

**Advanced compilation and dynamic access.** `(aget obj "someField")` and `(goog.object/get ...)` survive advanced compilation; `(.-someField obj)` may not unless the field is in your externs. This bites hardest in UIx interop code.

## Where This Fits in Your Stack

The frontend is one layer of a ClojureScript product. If you are still choosing the HTTP layer underneath it, our [Clojure HTTP client comparison](../2026-09-07-clojure-http-clients-clj-http-httpkit-hato-comparison/) covers `clj-http`, `http-kit` and `hato`, including which ones play nicely with shadow-cljs hot reload. Server-side routing and middleware are covered in the [Ring vs Compojure vs Reitit guide](../2026-08-29-ring-vs-compojure-vs-reitit-clojure-web-framework-comparison/), and if your build has outgrown a single `shadow-cljs.edn`, the [Clojure build tools comparison](../2026-09-20-clojure-build-tools-leiningen-vs-tools-build-vs-boot/) explains the trade-offs between Leiningen, `tools.build` and Boot.

## FAQ

**Is Reagent still maintained in 2026?**
Yes — the repository shows commits through December 2026. Development is conservative and focused on React compatibility rather than new abstractions, which is appropriate for a library this widely depended on.

**Can I mix Reagent and UIx in one app?**
Technically yes, since both render React elements, but you inherit two state models and two interop styles. In practice pick one per application shell and isolate the other behind a mount point if you must.

**Does Re-frame require Reagent?**
Re-frame's official implementation is built on Reagent, and most examples assume it. There are experimental adapters for other renderers, but you lose the ecosystem's shared assumptions and most of the documentation stops applying.

**How much does Replicant actually save in bundle size?**
Removing the React runtime typically removes tens of kilobytes gzipped from the final bundle, and more importantly removes React's scheduler from the runtime profile. Measure with your own build — the exact number depends on what else you import.

**Which one should a solo developer learn first?**
Reagent. It teaches hiccup, reactive atoms, and component composition with the least ceremony, and everything you learn transfers to Re-frame. Move to Re-frame when state coordination, not rendering, becomes your bottleneck.

**Is ClojureScript frontend development still a viable career bet in 2026?**
It is a specialist niche with a small but stable job market, concentrated in fintech, data tooling, and companies with existing Clojure backends. The leverage is high — teams are small and ClojureScript developers are scarce — but the pool of employers is narrow.

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Reagent vs Re-frame vs UIx in 2026: Picking a ClojureScript Frontend That Survives Contact With Production",
  "description": "A hands-on comparison of Reagent, Re-frame, UIx and Replicant for ClojureScript frontends: state models, React interop, SSR, build setup and production pitfalls.",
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
