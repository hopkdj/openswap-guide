---
title: "Rust YAML in 2026: serde_yaml Is Deprecated — saphyr vs yaml-rust2 vs serde_yaml_ng"
date: "2026-12-17"
tags: ["rust", "yaml", "libraries", "configuration"]
draft: false
cover: "/img/screenshots/saphyr-yaml-benchmarks.jpg"
description: "serde_yaml stopped receiving releases in 2024 and its crates.io version is literally 0.9.34+deprecated. Here is what replaced it: saphyr, yaml-rust2, serde_yaml_ng and serde_norway, with code, benchmarks, and a migration checklist."
---

# Rust YAML in 2026: serde_yaml Is Deprecated — saphyr vs yaml-rust2 vs serde_yaml_ng

The version string on crates.io says it all: **`serde_yaml 0.9.34+deprecated`**. The most-downloaded YAML crate in the Rust ecosystem — **511.8 million downloads** — has received no release since March 25, 2024, and its README now carries a single parenthetical line: "(This project is no longer maintained.)"

That leaves every Rust project parsing YAML with the same awkward question: keep the dependency that still compiles, switch to one of the forks, or move to a YAML 1.2 implementation that never depended on Serde in the first place? The answer depends on whether you need `#[derive(Deserialize)]` and how much you care about YAML 1.2 compliance. This guide sorts out the four real options with current data.

## TL;DR: The 2026 Verdict

**Need Serde derives and the smallest possible diff → `serde_yaml_ng`.** Need a stable API and battle-tested behavior in a tool you maintain for years → `yaml-rust2`. Need YAML 1.2 compliance and active feature development → `saphyr` (but be aware its Serde integration is still unreleased). The original `serde_yaml` is not coming back; the `+deprecated` suffix is the developer's own swan song.

## What Actually Happened to serde_yaml

The timeline matters, because "unmaintained" is often mistaken for "abandoned overnight":

1. **March 2024** — `serde_yaml 0.9.34` ships with a `+deprecated` build metadata suffix. Cargo treats it as version 0.9.34, so nothing breaks; the string is just brutally honest.
2. **May 2024** — `serde_yaml_ng` appears, an explicit fork "from the latest commit of serde-yaml" (`200950`), MIT-licensed, API-compatible.
3. **April 2024** — the `saphyr-serde` crate name is reserved on crates.io as `v0.0.0` with the description "tmp". Two and a half years later it is still a placeholder, so the `saphyr` crate today is a parser and DOM library, not a Serde backend.
4. **December 2024** — `serde_norway 0.9.42` is published, another drop-in continuation of serde_yaml under Apache-2.0.
5. **2025–2026** — `yaml-rust2` and `saphyr` keep shipping releases for YAML 1.2 support; both are actively committed to in late 2026.

The practical consequence: hundreds of crates still depend on `serde_yaml` transitively, and you can find them with `cargo tree -i serde_yaml`. Just because it compiles does not mean a future CVE in its libyaml binding will be patched.

## The 2026 Rust YAML Landscape

| Crate | Version | crates.io downloads | YAML spec | Serde support | Status |
|---|---|---|---|---|---|
| [serde_yaml](https://github.com/dtolnay/serde-yaml) | 0.9.34+deprecated | 511.8M | 1.1 (libyaml semantics) | Yes | **Unmaintained since Mar 2024** |
| [serde_yaml_ng](https://github.com/acatton/serde-yaml-ng) | 0.10.0 | 35.8M | 1.1 only | Yes | Fork, last release May 2024 |
| [serde_norway](https://github.com/cafkafk/serde-norway) | 0.9.42 | 29.1M | 1.1 | Yes | Fork, last release Dec 2024 |
| [yaml-rust2](https://github.com/Ethiraric/yaml-rust2) | 0.13.2 | 86.6M | 1.2 | No (YAML AST) | Maintenance mode, stable API |
| [saphyr](https://github.com/saphyr-rs/saphyr) | 0.4.1 | 4.4M | 1.2 | `saphyr-serde` not released | Active development |

Notice the asymmetry in the download column: `serde_yaml` has 511M downloads and `saphyr` 4.4M, which reflects history, not merit. `yaml-rust2`'s 86.6M downloads come from tools that inherited the `yaml-rust` lineage. `saphyr-parser` alone has 18.3M.

## Use-Case Decision Matrix

| You need | Choose | Reason |
|---|---|---|
| `#[derive(Deserialize)]` on config structs, today | **serde_yaml_ng** | Drop-in, same API shape, one import rename |
| Stay on the exact original implementation | **serde_norway** | Fork of serde_yaml 0.9 with active maintenance |
| Strict YAML 1.2 parsing, no Serde | **saphyr** | Passes the official YAML test suite, pure Rust |
| Stable API you will not have to chase | **yaml-rust2** | Maintainers explicitly promise API stability |
| Kubernetes manifests / multi-document streams | **yaml-rust2** or **saphyr-parser** | Both expose document-level loading |
| Streaming parse with events, zero DOM | **saphyr-parser** | `EventReceiver` API |
| JSON Schema validation of YAML files | External tooling | See the Kubernetes YAML validation guide below |

## serde_yaml_ng: The Drop-In Fork

`serde_yaml_ng` follows Serde conventions and is the least disruptive migration for code that already uses `serde_yaml`. The dependency block is unchanged except for the crate name:

```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde_yaml_ng = "0.10"
```

```rust
use std::collections::BTreeMap;

fn main() -> Result<(), serde_yaml_ng::Error> {
    let mut map = BTreeMap::new();
    map.insert("x".to_string(), 1.0);
    map.insert("y".to_string(), 2.0);

    let yaml = serde_yaml_ng::to_string(&map)?;
    assert_eq!(yaml, "x: 1.0\ny: 2.0\n");
    Ok(())
}
```

Because the module paths mirror the original, the fastest migration is a rename at the top of your files:

```rust
use serde_yaml_ng as serde_yaml;
```

Two caveats are documented by the fork itself. It says it follows **YAML specification 1.1**, which means legacy boolean rules still apply: `yes`, `no`, `on`, and `off` parse as booleans, and `Norway` is famously `false` in the wrong context. If your configs are written by humans and use those words as strings, quote them. The fork also has had no release since May 2024, so it is a compatibility bridge rather than a growth story — `serde_norway` is the other bridge, published later (December 2024) under Apache-2.0 with the same API.

## yaml-rust2: Maintenance Mode With a Deliberate Promise

The `yaml-rust2` README opens with an unusually candid notice: the crate "will receive only basic maintenance and keep a stable API," while **`saphyr` "will accept new features, at the cost of a less stable API"**. That is a project coordinating its own users toward a successor rather than pretending to compete.

Usage is a straightforward DOM API:

```rust
use yaml_rust2::{YamlLoader, YamlEmitter};

let s = "
foo:
    - list1
    - list2
bar:
    - 1
    - 2.0
";
let docs = YamlLoader::load_from_str(s).unwrap();
let doc = &docs[0]; // multi-document support: docs is a Vec

let mut out_str = String::new();
let mut emitter = YamlEmitter::new(&mut out_str);
emitter.dump(doc).unwrap();
```

There is no Serde integration here — you get a `Yaml` enum (`String`, `Integer`, `Real`, `Boolean`, `Array`, `Hash`, `Alias`, `Null`) and write your own conversion, or use a helper crate. In exchange you get a stable API, 0.13.x releases through November 2026, and a dependency that large tools have relied on for years. One practical detail: `YamlLoader::load_from_str` returns **all documents**, so `docs[0]` is your first document rather than the whole file — a frequent bug in multi-document manifests.

## saphyr: The Active Pure-Rust YAML 1.2 Implementation

`saphyr` is the successor in every sense: it is where `yaml-rust2`'s maintainer points feature work, its parser tests against the official YAML test suite, and it releases frequently (0.4.1 in November 2026). The repository contains `saphyr-parser` (event-level) and `saphyr` (DOM-level):

```rust
use saphyr::{LoadableYamlNode, Yaml, YamlEmitter};

let docs = Yaml::load_from_str("[1, 2, 3]").unwrap();
let doc = &docs[0];
assert_eq!(doc[0].as_integer().unwrap(), 1);

let mut out_str = String::new();
let mut emitter = YamlEmitter::new(&mut out_str);
emitter.dump(doc).unwrap();
```

For tools that want to avoid a DOM entirely, `saphyr-parser` exposes parsing as events:

```rust
impl EventReceiver for EventSink {
    fn on_event(&mut self, ev: Event) {
        self.events.push(ev);
    }
}

let mut parser = Parser::new_from_str(yaml);
parser.load(&mut sink, true).unwrap();
```

The catch is the Serde gap. `saphyr-serde` exists on crates.io only as a `0.0.0` placeholder published in April 2024, described as "tmp". If your application is built around `#[derive(Deserialize)]`, `saphyr` cannot replace `serde_yaml` for you yet — you would be writing manual conversion from `saphyr::Yaml` to your structs. That is fine for a CLI that reads a handful of keys and painful for a large config surface.

## Benchmarks: yaml-rust2 vs yaml-rust vs libfyaml

The benchmark chart shipped in the `saphyr` repository compares the legacy `yaml-rust` parser, its successor `yaml-rust2`, and the C library `libfyaml` on four workloads (`big`, `nested`, `small_objects`, `strings_array`):

![YAML parser benchmark chart comparing yaml-rust, yaml-rust2 and libfyaml](/img/screenshots/saphyr-yaml-benchmarks.jpg "Benchmark chart from the saphyr repository: yaml-rust vs yaml-rust2 vs libfyaml across four YAML workloads. Lower is better.")

Reading it honestly: **`yaml-rust2` is consistently cheaper than the original `yaml-rust`** — roughly 4% to 21% lower on the four workloads, with the largest gains on `strings_array` and `big` documents. `libfyaml`, a C implementation, is still the fastest in most categories, which is what you would expect from a library with no Rust AST overhead. `saphyr` itself is not in this chart; treat the numbers as evidence that the pure-Rust lineage improved, not as proof that Rust beats C. The y-axis carries no unit label in the published SVG, so do not quote absolute numbers from it.

## Migrating Off serde_yaml: A Checklist

1. **Find every consumer**, including transitive ones: `cargo tree -i serde_yaml`. You may discover three different versions in one lockfile.
2. **Rename in `Cargo.toml`** and add the alias shim `use serde_yaml_ng as serde_yaml;` in the source files that need it. Type errors will point at the places where you leaked `serde_yaml::Value` into a public API.
3. **Audit YAML 1.1 semantics** before and after: `yes`/`no`/`on`/`off` booleans, and timestamps. Comparing parsed output over your real config corpus is the only reliable check.
4. **Decide about YAML 1.2.** If you want `yes` to stay a string, you need `saphyr` or `yaml-rust2`, and you need to accept a manual conversion layer until `saphyr-serde` ships.
5. **Pin the fork version with `=`,** since forks move independently of the original's semver promises.
6. **Keep the parser behind a small module** in your codebase — an enum or wrapper with `parse_config<T>()` — so the next migration in 2028 is a one-file change.

## Pitfalls That Bite in Real Projects

- **Two crate versions, two `Value` types.** After migrating one dependency to `serde_yaml_ng`, a function that accepts `serde_yaml::Value` will not accept a `serde_yaml_ng::Value`. Convert at the boundary or migrate the whole workspace at once.
- **Error types change too.** `serde_yaml::Error` becomes `serde_yaml_ng::Error`; any `impl From<serde_yaml::Error> for MyError` needs updating, and pattern matches on variant names should be re-checked.
- **`serde_yaml`'s deprecation is invisible to Cargo.** Nothing warns you. Add a CI step that greps the lockfile, or `cargo deny` with a ban rule, so a new dependency cannot quietly reintroduce it.
- **Maintenance mode is not abandonment.** `yaml-rust2` still takes fixes; dropping it because its README says "basic maintenance" would be a misreading. Read the notice as "no new features, API frozen".
- **`saphyr` is 0.x.** Pin it, and expect API changes between minor versions — its own README calls out API friendliness as a goal that comes at the cost of stability elsewhere in the family.
- **Multi-document files.** `YamlLoader::load_from_str` and `Yaml::load_from_str` both return a `Vec` of documents. Taking `[0]` on a Kubernetes manifest with three `---` separators silently ignores two-thirds of the file.

For the multi-language view of the same problem, our [YAML parser comparison across Python, JavaScript, Java and C](../2026-06-20-yaml-parsing-libraries-pyyaml-serdayaml-jsyaml-snakeyaml-libyaml/) covers PyYAML, js-yaml, SnakeYAML and libyaml. If your YAML is configuration rather than data, the [TOML parsing library comparison](../2026-09-27-toml-parsing-libraries-tomllib-tomlkit-toml-rs-go-toml-comparison/) is the companion piece, including `toml-rs`. And if you consume YAML from the command line rather than from code, [yq vs dasel](../2026-06-17-self-hosted-yaml-data-processors-yq-vs-dasel/) covers the query tools.

## FAQ

**Is serde_yaml dead?**
Yes. Its last release was `0.9.34+deprecated` on March 25, 2024, and the README states the project is no longer maintained. It still compiles and still has 511.8 million downloads, but no further fixes are coming.

**What is the best replacement for serde_yaml?**
For most projects, `serde_yaml_ng` (0.10.0) or `serde_norway` (0.9.42) — both are forks that keep the API and add nothing new. If you want YAML 1.2 semantics, use `yaml-rust2` or `saphyr`, but you will lose `#[derive(Deserialize)]` convenience until `saphyr-serde` is released.

**Does saphyr support Serde?**
Not in a released crate. `saphyr-serde` is reserved on crates.io as `0.0.0` (April 2024) with the description "tmp". Today `saphyr` gives you a `Yaml` enum and you map it to your types manually.

**Why does my YAML parse `no` as `false` after migrating?**
Because the Serde-based crates follow YAML 1.1 boolean rules. Quote such values, or move to a YAML 1.2 parser (`saphyr`, `yaml-rust2`) where `no` is a string.

**Is yaml-rust2 abandoned?**
No. Its README says it will receive basic maintenance and keep a stable API, with new features going to `saphyr`. It shipped 0.13.x releases in November 2026.

**Should I parse YAML into a DOM or into structs?**
Use Serde-based parsing for typed configuration; use a DOM (`yaml-rust2`, `saphyr`) when you must preserve arbitrary structure, handle multi-document streams, or write YAML back out.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Rust YAML in 2026: serde_yaml Is Deprecated — saphyr vs yaml-rust2 vs serde_yaml_ng",
  "description": "serde_yaml stopped shipping releases in 2024. A comparison of the replacement crates saphyr, yaml-rust2, serde_yaml_ng and serde_norway with code samples, benchmarks and a migration checklist.",
  "datePublished": "2026-12-17",
  "dateModified": "2026-12-17",
  "image": "https://www.pistack.xyz/img/screenshots/saphyr-yaml-benchmarks.jpg",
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
