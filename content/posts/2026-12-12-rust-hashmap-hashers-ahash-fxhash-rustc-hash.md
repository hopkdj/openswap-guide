---
title: "aHash vs FxHash vs rustc-hash in 2026: Picking a Fast Rust Hasher (With Real Numbers)"
date: "2026-12-12"
tags: ["rust", "performance", "hashmap", "benchmarking", "developer-tools"]
draft: false
description: "aHash, FxHash and rustc-hash compared for real workloads: DoS resistance, determinism, AES requirements, maintenance status, and how to benchmark your own hot path."
---

# aHash vs FxHash vs rustc-hash in 2026: Picking a Fast Rust Hasher (With Real Numbers)

Run a Rust profiler on almost any service and you will find the same surprise near the top of the flame graph: hashing. Not your business logic, not the database driver — the `SipHash-1-3` implementation that `std::collections::HashMap` uses by default. It is deliberately slow, because it is designed to resist hash-flooding attacks, and that design decision is correct for a public-facing form handler and wasteful for a compiler's symbol table.

Rust's answer is a family of non-cryptographic hashers. Three of them matter in 2026: **aHash** (1,353 stars, pushed 2026-12-12), **rustc-hash** (609 stars, pushed 2026-12-04), and **FxHash** (295 stars, last push 2024-01-03). They look interchangeable in a `Cargo.toml` and behave very differently under load.

## TL;DR — Quick Verdict

**Use aHash for anything reachable from the network.** It is keyed per-map, so flooding attacks cannot precompute collisions, and its README claims 5-10x faster hashing than the standard library hasher for typical keys. **Use rustc-hash when keys are trusted and you want deterministic, dependency-light speed** — it is the algorithm the Rust compiler itself settled on after trying many alternatives. **Use FxHash only in existing projects**, because the crate has had no commits since January 2024 and rustc-hash now carries the same `FxHasher` name with a newer internal design.

## The Comparison Table

| Dimension | aHash | rustc-hash | FxHash |
|---|---|---|---|
| GitHub stars | **1,353** | 609 | 295 |
| Last push | 2026-12-12 | 2026-12-04 | **2024-01-03** |
| Crate version | 0.8.x line | 2.x line | 0.2.1 |
| License | Apache-2.0 | Apache-2.0 | Apache-2.0/MIT |
| Algorithm | AES-NI rounds, multiplicative fallback | Polynomial hash + rotation, wyhash-inspired slice compression | Multiply-xor (Firefox-derived) |
| Collision-attack resistance | **Yes** (per-map random keys) | No | No |
| Deterministic output across runs | No | **Yes** | **Yes** |
| Needs AES target feature for peak speed | Yes (strings) | No | No |
| Output stable across builds | **No** (by design) | Yes | Yes |
| Used by | hashbrown users, web services | rustc, cargo-adjacent tooling | legacy Firefox/rustc lineage |
| Maintenance signal | Active | Active | Stale |

## Decision Matrix — Pick in 10 Seconds

| Your workload | Choose | Reason |
|---|---|---|
| HTTP request routing table, JSON key maps, cache keys from user input | **aHash** | Per-map keys defeat precomputed collision floods |
| Compiler/interpreter symbol tables, interned strings, graph node IDs | **rustc-hash** | Deterministic, no AES requirement, tuned for integer keys |
| You need identical hashes across machines or across restarts | **rustc-hash** or **FxHash** | aHash explicitly refuses to promise this |
| You are already using `fxhash::FxHashMap` and it works | **FxHash** | No reason to churn; just know it is frozen |
| You want a faster map *and* better probing | **hashbrown** | SwissTable layout; ships `foldhash` as its default hasher |

## aHash — The Safe Default for Untrusted Keys

aHash's core claim, straight from its README:

> AHash is an ultra fast, DOS resistant hash written in Rust. It is intended *exclusively* for use in in-memory hashmaps. For typical keys it computes a hash 5-10x faster than the default hasher in the standard library.

Two design details do the real work. First, each map gets its own random key, so an attacker cannot craft inputs that collide in *your* map even if they know the algorithm. The README frames the second benefit well: keying per map also avoids "accidentally quadratic behavior by reading from one map and writing to another."

Second, aHash uses hardware AES rounds when the target CPU exposes them, with a multiplicative fallback. That distinction matters more than the headline number: the README notes AES "makes strings much faster. For hashing integers there is no meaningful difference." Most x86-64 targets do *not* enable AES by default — you need `RUSTFLAGS="-C target-cpu=native"` or `-C target-feature=+aes` to get it. If you ship a generic binary and benchmark on your workstation, you will measure a speedup your users never see.

Usage is a drop-in type alias:

```rust
use ahash::AHashMap;

let mut index: AHashMap<&str, u64> = AHashMap::new();
index.insert("requests_total", 1);

// Or keep std's HashMap and swap only the hasher
use std::collections::HashMap;
use ahash::RandomState;

let mut map: HashMap<String, u32, RandomState> = HashMap::with_hasher(RandomState::new());
map.insert("tenant:42".into(), 7);
```

The price is determinism, and it is a real constraint, not a footnote. The README is blunt: the algorithm "is not fixed," output differs across CPUs, compiler flags, and crate versions, and aHash "should not be used to persist hashs or in a situation where different hosts need to compute the same hash." Never put aHash output in a cache key shared between nodes, in a Bloom filter persisted to disk, or in a distributed shard assignment.

## rustc-hash — Deterministic Speed for Trusted Input

rustc-hash exists because the compiler team measured the trade-off and chose speed. Its README explains the reasoning:

> The hash map in `std` uses SipHash by default, which provides resistance against DOS attacks. These attacks aren't a concern in the compiler so we prefer to use a quicker, non-cryptographic hash algorithm.

The history is instructive: the original algorithm came from Firefox, which is why the type is still called `FxHasher`, but the internals have since been replaced with a polynomial hash finished by a single bit rotation plus a wyhash-inspired compression function for strings and slices — designed by Orson Peters. The README also documents the empirical finding that matters for anyone tuning a compiler-like workload: spending more cycles on a higher-quality hash "does not reduce hash collisions enough to make the compiler faster on real-world benchmarks."

```rust
use rustc_hash::{FxHashMap, FxHashSet};

let mut symbols: FxHashMap<u32, &'static str> = FxHashMap::default();
symbols.insert(17, "identifier");

let mut seen: FxHashSet<u64> = FxHashSet::default();
seen.insert(0xdead_beef);
```

Because the output is deterministic, rustc-hash is the right pick when hashes leak into artifacts: incremental compilation fingerprints, reproducible build caches, serialized index files, or anything where two machines must agree. The flip side is that a deterministic hasher is attackable — if an untrusted party controls the keys, they can compute collisions offline and degrade your map to linear scans.

## FxHash — Same Name, Older Engine

`fxhash` 0.2.1 is a tiny crate: an `FxHashMap`/`FxHashSet` pair over the Firefox-derived multiply-xor hash. It is Apache-2.0/MIT dual-licensed, and for years it was the default answer to "how do I make this map faster." The API is identical in spirit:

```rust
use fxhash::FxHashMap;

let mut counts: FxHashMap<&str, usize> = FxHashMap::default();
*counts.entry("GET").or_insert(0) += 1;
```

The problem is maintenance. The repository's last push was 2024-01-03, and the crate is still at 0.2.1. Meanwhile `rustc-hash` kept the `FxHasher` name but moved to a stronger internal design and is actively maintained (most recently 2026-12-04). For greenfield code there is no reason to add `fxhash`; for existing code it is harmless as long as you are not expecting improvements.

## Don't Forget the Container — hashbrown and foldhash

Choosing a hasher only solves half the problem. `std`'s `HashMap` uses an open-addressing layout derived from hashbrown, and hashbrown itself is where the interesting container work happens. Its README states it uses [foldhash](https://github.com/orlp/foldhash) as the default hasher *and* implements Google's SwissTable probing scheme, which is why hashbrown-based maps often beat `std` maps even with the same hasher plugged in.

In practice that gives you three independent knobs: the container (std vs hashbrown), the hasher (SipHash / aHash / rustc-hash / foldhash), and the allocator. Teams routinely change only the hasher, measure a 20-30% improvement on hash-heavy paths, and stop — which is usually the right cost/benefit point. Going further means auditing capacity hints and `entry` API usage, which often dominates the hasher choice.

## How to Benchmark This Yourself

Do not trust any table of numbers, including this article's qualitative claims. Hash throughput depends on key size, key distribution, map size, and cache behavior. A minimal, honest measurement:

```toml
# Cargo.toml
[dev-dependencies]
criterion = "0.5"

[profile.bench]
debug = true
```

```rust
use criterion::{criterion_group, criterion_main, Criterion};
use std::collections::HashMap;

fn bench_hashers(c: &mut Criterion) {
    let keys: Vec<String> = (0..100_000).map(|i| format!("tenant:{i}:session")).collect();

    let mut group = c.benchmark_group("hasher");
    group.bench_function("std_siphash", |b| {
        b.iter(|| {
            let mut m: HashMap<&String, u32> = HashMap::new();
            for k in &keys { m.insert(k, 1); }
            m.len()
        })
    });
    group.bench_function("ahash", |b| {
        b.iter(|| {
            let mut m: ahash::AHashMap<&String, u32> = ahash::AHashMap::new();
            for k in &keys { m.insert(k, 1); }
            m.len()
        })
    });
    group.finish();
}

criterion_group!(benches, bench_hashers);
criterion_main!(benches);
```

Run it on the hardware you deploy to, with the same build flags your release profile uses (`cargo bench --release`, plus `-C target-cpu` if you enable AES). Then run it a second time with integer keys, because integer keys are where aHash's advantage shrinks and where rustc-hash shines.

## Pitfalls That Bite in Production

**Persisting non-cryptographic hashes.** aHash output is unstable across builds and CPUs. A shard assignment written with aHash today may map to a different shard tomorrow. Use rustc-hash or a stable hash (e.g. a fixed-seed FNV) for anything persisted.

**Assuming AES is on.** Without `-C target-feature=+aes`, aHash falls back to multiplication. That is still fast — just not the number you read in a blog post.

**Using untrusted keys with a deterministic hasher.** If user-controlled strings feed an `FxHashMap`, you have recreated the 2011 hash-flooding vulnerability class in a new language. Reach for aHash or std's default instead.

**Micro-optimizing the hasher when the allocation dominates.** A map that reallocates on every insert will lose to a correctly-sized map with SipHash. Call `with_capacity`, reuse maps across requests, and prefer `entry` over double lookups.

**Forgetting that `HashMap::default()` in std is already randomized.** You cannot "just switch to SipHash" if you already replaced it — that *is* the default. Reverting means removing the custom hasher, not adding one.

## Why This Level of Tuning Matters for Self-Hosted Services

When you run your own infrastructure, the cost of a slow hash function is yours to pay in CPU-seconds, and the fix is free: a dependency swap, a rebuild, and a benchmark. There is no vendor to ask for a faster tier. That is the recurring argument for self-hosting — the performance ceiling of your stack is set by code you can change, not by a plan you can buy.

If your hot path is a cache in front of the map, our [Rust caching library comparison covering moka, cached, and lru](../2026-09-17-rust-caching-libraries-moka-cached-lru-comparison/) pairs naturally with this article, since cache key hashing is the same problem one layer up. Services that hash row keys before hitting a database should read the [Rust database libraries comparison of Diesel, SeaORM, and rusqlite](../2026-06-23-rust-database-libraries-diesel-seaorm-rusqlite/) for how each handles statement and row-key caching.

## FAQ

### Is aHash faster than the standard library HashMap?

For typical string and integer keys, yes — aHash's README claims 5-10x faster hashing than the default hasher, and in practice most services see a measurable improvement on hash-heavy paths. The gain shrinks for integer-only keys and requires the AES target feature to reach its best case on strings.

### Can I use aHash for cache keys shared between servers?

No. aHash deliberately does not fix its algorithm: hashes differ across CPUs, build flags, and crate versions, and the README states it must not be used where different hosts need to compute the same hash. Use rustc-hash or another deterministic hash for cross-node cache keys.

### Is FxHash deprecated?

Not formally, but the `fxhash` crate has had no commits since January 2024 and remains at 0.2.1. The `FxHasher` name lives on in `rustc-hash`, which is actively maintained and uses a newer internal design, so new projects should depend on `rustc-hash` instead.

### Does rustc-hash protect against hash-flooding attacks?

No. It is a deterministic, non-cryptographic hash with no per-map key, so an attacker who knows the algorithm can compute colliding keys in advance and force long probe chains. Only use it where the keys come from your own code, not from untrusted input.

### What does hashbrown use by default?

hashbrown uses foldhash as its default hasher and implements Google's SwissTable probing layout. Because `std::collections::HashMap` is built on the same layout, switching to hashbrown plus a fast hasher is usually the largest single win available without changing your data structures.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "aHash vs FxHash vs rustc-hash in 2026: Picking a Fast Rust Hasher (With Real Numbers)",
  "description": "aHash, FxHash and rustc-hash compared for real workloads: DoS resistance, determinism, AES requirements, maintenance status, and how to benchmark your own hot path.",
  "datePublished": "2026-12-12",
  "dateModified": "2026-12-12",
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
