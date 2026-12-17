---
title: "Haskell Optics in 2026: lens vs optics vs microlens — The Honest Comparison"
date: "2026-12-17"
tags: ["haskell", "libraries", "optics", "functional-programming"]
draft: false
description: "lens pulls 33 build-dependencies, microlens pulls zero, and optics sits in between with an abstract interface its maintainers' README calls not actively maintained. A data-backed comparison of Haskell's three optics libraries with real code and migration notes."
---

# Haskell Optics in 2026: lens vs optics vs microlens — The Honest Comparison

A single `import Control.Lens` line can cost your project **33 direct build-dependencies** — that is the actual length of `lens.cabal`'s `build-depends` list, counting `base` and `template-haskell`. On a fresh CI machine, that list is the difference between a build that finishes while you are still typing the next command and one that makes you go get coffee.

Haskell has three serious answers to "how do I update a nested record without rewriting the whole thing": **lens**, **optics** and **microlens**. They share the same vocabulary — lenses, traversals, prisms — but they occupy completely different points on the dependency, expressiveness and maintenance axes. This comparison uses current repository data (December 2026) and code taken from each project's own documentation.

## TL;DR: The 2026 Verdict

- **Default choice for application code → `microlens-platform`.** Zero dependencies for the core, lens-compatible API, and a migration path that usually requires no code changes at all.
- **Need the full vocabulary (prisms, indexed traversals, `Wrapped`, `ALens`) or you are already in the ecosystems that export lens-typed functions? → `lens`.** Active, 2,108 stars, but budget for the dependency footprint.
- **Want optics as an abstract interface, with a minimal `optics-core` that has six dependencies? → `optics`.** Excellent design, but the maintainers' own README says the libraries are "not actively maintained" — read that as a real operational risk, not boilerplate.

If you only need `&`, `.~`, `%~`, `^.` and a `makeLenses`-style splice, microlens gives you 95% of the practical value at a fraction of the build cost.

## The Three Libraries Side by Side

| | **lens** | **optics** | **microlens** |
|---|---|---|---|
| GitHub stars | **2,108** | **392** | **298** |
| Latest release | **v5.3.6** | **v0.4.1** (optics-core 0.5) | **microlens-th 0.4.4.0** |
| Last commit | 2026-12-17 | 2026-12-10 | 2025-09-29 |
| Core dependency count | **33 build-depends entries** | **6** (`optics-core`) | **0** |
| Template Haskell | `makeLenses` in the main package | separate `optics-th` | separate `microlens-th` |
| API compatibility | reference implementation | different design space | mirrors `lens` |
| Maintenance signal | active, commits daily | README: "not actively maintained" | stable, infrequent releases |
| License | BSD-3-Clause | BSD-3-Clause | BSD-3-Clause |

The dependency numbers are the ones that decide most real projects. `lens` lists, among others, `semigroupoids`, `profunctors`, `comonad`, `free`, `kan-extensions`, `bifunctors`, `reflection`, `parallel`, `vector`, `unordered-containers` and `th-abstraction` in its cabal file. `optics-core` needs only `base`, `array`, `containers`, `indexed-profunctors`, `transformers` and `indexed-traversable`. `microlens` advertises "no dependencies" and means it.

## Choosing in Ten Seconds

| Your situation | Use | Why |
|---|---|---|
| New app, record field updates everywhere | **microlens-platform** | Full lens-compatible API, small build |
| Library that must stay light on deps | **microlens** (+ `microlens-th`) | Zero-dependency core |
| You use prisms, indexed optics, `Wrapped` | **lens** | Only lens ships the complete vocabulary |
| Codebase already passes lens types between packages | **lens** | Mixing optic types across libraries is painful |
| You want an abstract interface and minimal core | **optics** | Clean `Optics.Core`, 6 dependencies |
| Corporate policy audits third-party maintenance | **microlens** | Declared stable; lens active; optics flagged |

## lens: The Reference Implementation, and Its Bill

lens is the library that defined the vocabulary. Its README starts with tuple examples that fit on two lines:

```haskell
ghci> import Control.Lens
ghci> ("hello","world")^._2
"world"
ghci> set _2 42 ("hello","world")
("hello",42)
```

For records, the Template Haskell splice generates lenses from a naming convention — the underscore prefix is stripped:

```haskell
{-# LANGUAGE TemplateHaskell #-}
import Control.Lens

data Server = Server
  { _host    :: String
  , _port    :: Int
  , _retries :: Int
  } deriving (Show)

makeLenses ''Server

bump :: Server -> Server
bump = retries %~ (+1)

rebind :: Server -> Server
rebind s = s & host .~ "db.internal" & port .~ 6432
```

That is genuinely pleasant to write, and lens is fast: the library is lavishly `INLINE`-annotated and the optic types are designed so GHC can specialize them away. The costs are structural rather than functional:

- **33 direct dependencies.** They are not optional. `Control.Lens` imports across the `profunctors`/`semigroupoids` family, which is where most of the tree comes from.
- **Compile times and floating orphans.** Every module that imports `Control.Lens` recompiles against a large interface; in projects where optics appear in imported types, a lens bump can trigger a wide rebuild.
- **The learning cliff.** The `Lens` hierarchy diagram in the README is famous for a reason. You can use 5% of the library happily for years, but the moment you need `ALens`, `IndexedTraversal` or `Wrapped`, the type errors become their own research project.

Is it still maintained? The repository shows commits on 2026-12-17 and release v5.3.6, so yes — this is the one library of the three with obvious day-to-day momentum.

## optics: The Abstract Interface, With a Maintenance Caveat

`optics` — from Well-Typed — is a re-think rather than a rewrite. Its README states the intent plainly: roughly comparable in functionality to `lens`, "but explore a different part of the design space". In practice that means optics are described by an abstract interface, composition is done with a dedicated operator, and the package family is split so you can depend on just the core:

- `optics-core` — definitions, 6 dependencies
- `optics` — batteries-included umbrella package
- `optics-extra`, `optics-th`, `optics-sop`, `optics-vl`, `indexed-profunctors`

Because `optics` treats optics as an interface rather than one concrete type, the same optic can be used at multiple instantiations, which is what makes it attractive for libraries that want to accept "any optic" from callers. The core API is small enough to read:

```haskell
import Optics

data Server = Server { host :: String, port :: Int }

portL :: Lens' Server Int
portL = lens port (\s p -> s { port = p })

main :: IO ()
main = do
  let s = Server { host = "db.internal", port = 5432 }
  print (view portL s)          -- 5432
  print (over portL (+1) s)     -- Server {host = "db.internal", port = 5433}
```

The `optics-th` package supplies the Template Haskell machinery (`makeFieldLabelsNoPrefix` and friends) if you would rather not write the accessor by hand, and the umbrella `optics` package re-exports the common surface so you do not have to track which sub-package a combinator lives in.

Here is the part that belongs in your decision, not in a footnote. The README carries this notice:

> These libraries are not actively maintained. Use of these libraries as well as feedback is welcome, but Well-Typed cannot guarantee any level of unpaid maintenance or support.

Commits still happen — the repository was touched on 2026-12-10 and released v0.4.1 — but "we will accept patches, we do not promise support" is a different promise from the one lens makes. If your organization requires an actively supported dependency, that sentence is the answer. If you are comfortable reading the source of a 6-dependency library, the design is excellent and the risk is bounded.

## microlens: The One You Should Probably Use

microlens exists because of an obvious asymmetry: lens is huge, but the lenses most code needs are a tiny subset. The README explains the origin directly — the author wanted lenses to be "a nearly unquestionable win" for libraries that cannot afford lens's dependency tree — and then goes further than most projects by publishing build times:

| Package | Build time with dependencies | Pure build time |
|---|---|---|
| `microlens` | **3.5s** | 3.5s |
| `microlens-th` | **7.2s** | 4.5s |
| `microlens-ghc` | 5.7s | 3.3s |
| `microlens-mtl` | 8.8s | 3.7s |
| `microlens-platform` | 1m47s | 4.9s |
| `microlens-contra` | 1m12s | 2.1s |

The distinction between the two columns is the whole argument: `microlens-platform` takes 1m47s *only because of its dependencies*; its own code compiles in under five seconds.

The API mirrors lens, so porting is mechanical:

```haskell
{-# LANGUAGE TemplateHaskell #-}
import Lens.Micro           -- ^., set, over, _1, _2
import Lens.Micro.TH        -- makeLenses

data Server = Server
  { _host    :: String
  , _port    :: Int
  , _retries :: Int
  } deriving (Show)

makeLenses ''Server

bump :: Server -> Server
bump = over retries (+1)

rebind :: Server -> Server
rebind s = set host "db.internal" (set port 6432 s)
```

Which package in the family to install is answered by the README's own flow chart, which is worth quoting because it is the most useful paragraph in the ecosystem:

- **If you don't know where to start, start with `microlens-platform`.**
- Need `Prism` or `Iso`? Use `microlens-pro`.
- Library author worried about dependency footprint? Start with `microlens` and add `microlens-th` when you want generated record lenses.

The migration notes are similarly honest. The README lists exactly what does *not* port: `ALens`, indexed traversals and `Wrapped` (so stay on lens if you use them); custom instances of `Each`, `At`, `Ix`, `Zoomed` or `Field*` that you export; exported `Getter`/`Fold` needing `microlens-contra` for full compatibility. Everything else, it says, compiles without code changes because the API mirrors lens — "if it compiles and you didn't have to change any type signatures, it works."

## Pitfalls: What Actually Goes Wrong

- **Do not mix optic types across package boundaries.** A `Lens` from `lens` and a `Lens` from `microlens` are different types with the same name. If two internal packages exchange optics, pick one library for both — swapping later means touching signatures, not bodies.
- **`makeLenses` silently requires the underscore convention.** Fields named without a leading underscore produce no lenses; fields named `_` (just an underscore) produce errors. Run the splice early and let the compiler tell you which names were skipped.
- **Template Haskell frustrates Haddock and cross-compilation.** Docs rendered for TH-generated definitions are often poor, and TH blocks ahead-of-time cross compilation without careful staging. `optics` (without `optics-th`) and hand-written `lens`/`lens` definitions avoid this entirely.
- **Partial lenses exist in every library.** `_Just` on a `Nothing`, or `ix 5` on a short vector, fails at runtime. Prefer traversals with `^..` and `%^..` when a missing target is normal, and reserve `^.` for total optics.
- **Dependency audits flag lens, not microlens.** If your build ships a software bill of materials, 33 extra entries need justification. Count them once with `cabal list-bin`-style tree inspection or `cabal build --dry-run` and decide deliberately.
- **Commits are not a support contract.** `optics` is committed to and simultaneously described as not actively maintained by its own maintainers. Judge the README statement, not the commit date.

## FAQ

**Is microlens a drop-in replacement for lens?**
For most application code, yes — the API mirrors lens and typically compiles unchanged. The documented exceptions are `ALens`, indexed traversals, `Wrapped`, custom `Each`/`At`/`Ix`/`Zoomed`/`Field*` instances you export, and exported `Getter`/`Fold` values (which need `microlens-contra`). If you use none of those, migration is a dependency swap.

**Why does lens have 33 dependencies?**
Because `Control.Lens` is built on a family of abstraction libraries — `profunctors`, `semigroupoids`, `comonad`, `free`, `kan-extensions`, `bifunctors` and others — that provide the generality behind prisms, traversals and indexed optics. That generality is the product; it is also the dependency cost.

**Should I use optics in a new project in 2026?**
Only if you specifically want its abstract-interface design or its minimal `optics-core`. Its own README states the libraries are not actively maintained and that paid support requires contacting Well-Typed. Teams that need an actively supported library should choose lens, or microlens for the lightweight case.

**Do I need Template Haskell to use optics?**
No. You can hand-write lenses for the fields you care about, which is a few lines per field and avoids TH entirely. `makeLenses`/`makeFieldLabelsNoPrefix` are conveniences, not requirements.

**Which library is fastest at runtime?**
All three are designed around inlining and the same underlying van Laarhoven-style representation, and microlens explicitly preserves lens's `INLINE` pragmas; its README says performance "shouldn't suffer; if it does, it's a bug". The dramatic difference between them is build time and dependency count, not runtime.

**What is the smallest setup for a library that just needs `&`, `.~` and `%~`?**
Depend on `microlens` alone — the core package has no dependencies and includes the essential lenses, traversals and combinators. Add `microlens-th` if you want generated lenses for your record types.

## Where Optics Fit in a Bigger Haskell Codebase

Optics rarely live alone. In practice they show up alongside the abstractions covered in our [Haskell effect systems comparison](../2026-09-19-haskell-effect-systems-effectful-polysemy-fused-effects-mtl/) — where `mtl`-style state updates are exactly the boilerplate lenses remove — and next to the parsers in [Haskell parser combinators: Megaparsec, Attoparsec, Parsec and Trifecta](../2026-12-06-haskell-parser-combinators-megaparsec-attoparsec-parsec-trifecta/), since a parse tree is usually traversed with a traversal. If your service also makes HTTP calls, the patterns in [Haskell HTTP clients](../2026-12-02-haskell-http-clients-http-client-wreq-req/) pair naturally with prism-based response handling: a prism that matches on a success status composes with a lens into the decoded body, and the composition reads like a path.

The bottom line: **start with `microlens-platform`, move to `lens` only when you need the full vocabulary, and treat `optics` as a deliberate architectural choice with an explicit maintenance caveat.** Installing `lens` by reflex in 2026 means paying 33 dependencies for features most projects never open.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Haskell Optics in 2026: lens vs optics vs microlens — The Honest Comparison",
  "description": "A data-backed comparison of lens, optics and microlens for Haskell: dependency counts, release activity, migration caveats, and the maintainer warning hidden in the optics README.",
  "datePublished": "2026-12-17",
  "dateModified": "2026-12-17",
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
