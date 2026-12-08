---
title: "pgvector vs pgvectorscale vs VectorChord in 2026: Postgres Vector Search Past 10 Million Rows"
date: "2026-12-08"
tags: ["postgresql", "pgvector", "vector-search", "database", "self-hosted"]
draft: false
cover: "/img/screenshots/pgvectorscale-benchmark.jpg"
---

Every Postgres vector search project follows the same trajectory. Month one, `pgvector` is perfect: one table, one HNSW index, single-digit millisecond queries. Month nine, the table holds twelve million rows, the index no longer fits comfortably in RAM, index rebuilds take hours, and `ef_search` has been raised so high that queries now scan half the graph. The database did not get worse — the index type stopped matching the workload.

In 2026 there are three credible answers inside Postgres itself: **pgvector** (the original HNSW/IVFFlat extension), **pgvectorscale** (Timescale's StreamingDiskANN plus statistical binary quantization), and **VectorChord** (the successor to pgvecto.rs, built around RaBitQ compression). They are not interchangeable, and the wrong pick shows up as either a memory bill or a recall cliff.

## TL;DR: The 30-Second Verdict

- **Under ~2 million vectors**, use plain **pgvector**. It is the simplest thing that works, it is in every managed Postgres, and the operational surface is tiny.
- **2 million to a few hundred million vectors on one node**, use **pgvectorscale**. StreamingDiskANN is designed for indexes that live on disk, and its label-aware indexes make filtered search practical instead of catastrophic.
- **Storage-cost-dominated workloads with very large collections**, use **VectorChord**. RaBitQ compression with reranking targets exactly the "we cannot afford RAM for this index" problem.
- **Do not** pick a specialized extension before you have measured recall and latency on your own data. Vendor benchmarks use different datasets, dimensionality, and recall targets than yours.

## Head-to-Head Comparison (December 2026)

Repository data pulled on 2026-12-08.

| Dimension | pgvector | pgvectorscale | VectorChord |
|---|---|---|---|
| GitHub stars | **23,964** | 3,176 | 1,851 |
| Language | C | Rust | Rust |
| License | PostgreSQL License | PostgreSQL License | Custom / source-available — verify before commercial use |
| Last push | 2026-12-08 | 2026-10-14 | 2026-08-06 |
| Index types | HNSW, IVFFlat | StreamingDiskANN | vchordrq (RaBitQ-based) |
| Quantization | halfvec, bit, sparsevec | Statistical binary quantization (SBQ) | RaBitQ4 / RaBitQ8 types |
| Max indexed dimensions | 2,000 | Configurable (`num_dimensions`) | Higher-dimensional support by design |
| Filtered search | Post-filter or partial index | Native label columns in the index | Filtered queries with reranking |
| Memory model | Index ideally resident in RAM | Disk-resident graph with memory cache | Compressed vectors, disk-friendly |
| Operationally simplest | ✅ | Medium | Medium |
| Managed Postgres availability | Near-universal | Timescale Cloud, some managed hosts | Limited |

The license row matters. pgvector and pgvectorscale are both under the PostgreSQL License, which is about as permissive as it gets. VectorChord's repository lists a custom license — read it before you build a product on it, especially if you plan to offer the database as a service.

## Why pgvector Stops Scaling

pgvector's HNSW implementation stores the graph in memory-mapped pages, and each node keeps `m` bidirectional links. A 1,536-dimension float32 vector is 6 KB before any graph overhead, so ten million rows is tens of gigabytes of vector data plus graph links plus WAL. Once the working set exceeds `shared_buffers` and the OS page cache, every graph hop becomes a random read. Latency does not degrade linearly — it degrades in steps as the cache hit rate collapses.

There are three standard mitigations, and each has a ceiling:

1. **Lower precision.** `halfvec` halves storage, `bit` vectors compress further, but both trade recall for space and require reranking to stay usable.
2. **Reduce dimensions.** Truncating to 256 or 512 dimensions works better than most teams expect, particularly with models trained for it, but it changes your similarity semantics.
3. **Partition by tenant or category.** Effective, but only if your queries are always scoped — and they usually are not.

pgvector remains an excellent default. It is the wrong tool only when the index is bigger than the memory you are willing to rent.

## pgvector: The Default, And Still The Right One For Most Teams

Start here. The official image ships the extension preinstalled, so a working instance is one command away:

```bash
docker run --name pgvector \
  -e POSTGRES_PASSWORD=secret \
  -p 5432:5432 -d pgvector/pgvector:pg17
```

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE documents (
  id        bigserial PRIMARY KEY,
  tenant_id int NOT NULL,
  body      text,
  embedding vector(1536)
);

-- HNSW with sane starting parameters
CREATE INDEX documents_embedding_idx ON documents
  USING hnsw (embedding vector_cosine_ops)
  WITH (m = 16, ef_construction = 64);

-- Query-time recall/latency dial
SET hnsw.ef_search = 80;

SELECT id, body
FROM documents
ORDER BY embedding <=> $1
LIMIT 10;
```

Practical rules that save weeks: build the index with `maintenance_work_mem` at least as large as the finished index (otherwise the build spills and crawls), raise `max_parallel_maintenance_workers` for large builds, and remember that **HNSW indexes cap at 2,000 dimensions**. If your model outputs more, index a reduced representation or move to an extension that supports it.

**Verdict:** if you are under a couple of million vectors and your index fits in memory, stop reading and ship pgvector. The rest of this article is about what to do when that stops being true.

## pgvectorscale: DiskANN Plus Statistical Binary Quantization

pgvectorscale adds `StreamingDiskANN` — an index built for graphs that live on SSD rather than in RAM — plus SBQ, which compresses vectors into a binary representation with a statistical correction and reranks candidates using the full-precision vectors.

Install it through the Timescale image, which bundles the extension:

```bash
docker run --name pgvectorscale \
  -e POSTGRES_PASSWORD=secret \
  -p 5432:5432 -d timescale/timescaledb-ha:pg17
```

```sql
CREATE EXTENSION IF NOT EXISTS vectorscale CASCADE;

CREATE TABLE documents (
  id        bigserial PRIMARY KEY,
  labels    int[],
  embedding vector(1536)
);

CREATE INDEX documents_diskann_idx ON documents
  USING diskann (embedding vector_cosine_ops)
  WITH (num_neighbors = 50, search_list_size = 100);

-- Add label columns to the index itself for filtered search
CREATE INDEX documents_diskann_labels_idx ON documents
  USING diskann (embedding vector_cosine_ops, labels);
```

Two features justify the extra moving part. **Label-aware indexes** mean a `WHERE labels && ARRAY[42]` filter is applied during graph traversal rather than after it, which avoids the classic failure where post-filtering returns three rows out of a requested ten. And **`num_dimensions`** lets you index a prefix of each vector — the practical version of dimension reduction, and a natural fit for models trained with Matryoshka-style representations.

```sql
-- Query-time tuning, scoped to a session or transaction
SET LOCAL diskann.query_search_list_size = 100;
```

Build parameters are the usual trade: higher `num_neighbors` and `search_list_size` produce a better graph and a slower build; `max_alpha` (default 1.2) controls how aggressively the graph is diversified.

![pgvectorscale benchmark chart published in the project README](/img/screenshots/pgvectorscale-benchmark.jpg "Official pgvectorscale benchmark comparison from the project repository")

**Verdict:** the right choice when your index no longer fits in RAM but you refuse to shard. Read the vendor's benchmark chart with your own dataset in mind — the shape of the curve transfers, the absolute numbers do not.

## VectorChord: RaBitQ and Cheap Index Builds

VectorChord is the successor to pgvecto.rs, rebuilt around RaBitQ quantization. The pitch is storage economics: 4-bit and 8-bit native vector types that keep recall close to full precision, with automatic reranking to recover quality.

```bash
docker run --name vectorchord-demo \
  -e POSTGRES_PASSWORD=mysecretpassword \
  -p 5432:5432 \
  -d ghcr.io/tensorchord/vchord-postgres:pg18-v1.1.1
```

```sql
CREATE EXTENSION IF NOT EXISTS vchord CASCADE;

CREATE TABLE items (
  id        bigserial PRIMARY KEY,
  embedding vector(1536)
);

-- Default build; residual quantization is configurable per index
CREATE INDEX items_embedding_idx ON items
  USING vchordrq (embedding vector_l2_ops);

ANALYZE items;

SET vchordrq.probes = 10;

SELECT id FROM items ORDER BY embedding <-> $1 LIMIT 10;
```

The project claims RaBitQ8 loses under 1% recall versus full precision while cutting storage dramatically, and that a dollar of storage holds hundreds of thousands of vectors. Treat those as vendor claims until you reproduce them — quantization interacts badly with outlier-heavy embedding distributions, and recall loss on your corpus may be larger than on theirs.

Where VectorChord genuinely differentiates is **index build cost**. Building an HNSW graph over tens of millions of vectors is CPU-days; a quantized index build is materially cheaper, which matters when you rebuild weekly after a model refresh.

**Verdict:** compelling for storage-bound deployments and fast rebuild cycles. Its ecosystem is the youngest of the three, its license needs legal review, and its release cadence has been slower in late 2026 — check the changelog before standardizing on it.

## Tuning Postgres for Vector Workloads

Extension choice is half the work. These settings decide whether the other half succeeds:

```sql
-- Index builds: give them room, then take it back
SET maintenance_work_mem = '8GB';
SET max_parallel_maintenance_workers = 4;

-- Query planning: vector queries benefit from more work memory
SET work_mem = '64MB';

-- Keep autovacuum aggressive on hot tables; dead tuples poison graph indexes
ALTER TABLE documents SET (autovacuum_vacuum_scale_factor = 0.02);
```

Three habits pay off repeatedly. **Benchmark recall, not just latency** — build a ground-truth set with exact nearest neighbours on a sample and measure overlap at your chosen `ef_search`. **Watch index size as a first-class metric**, alerting when it grows faster than row count. **Test filtered queries separately**, because a filter that returns 0.1% of rows turns a good index into a sequential scan with extra steps.

## Decision Matrix: Match The Engine To Your Row Count

| Situation | Pick | Reasoning |
|---|---|---|
| Prototype, < 500K vectors | **pgvector** | Available everywhere, zero extra infrastructure |
| 1–5M vectors, index fits in RAM | **pgvector** + `halfvec` | Simplest path; halve storage before adding complexity |
| 5–100M vectors, single node, tight RAM | **pgvectorscale** | Disk-resident graph, label-aware filtered search |
| Multi-tenant search with mandatory filters | **pgvectorscale** | Labels inside the index avoid post-filter collapse |
| Storage cost is the dominant constraint | **VectorChord** | RaBitQ4/RaBitQ8 compression with reranking |
| Frequent full rebuilds after model updates | **VectorChord** | Cheaper index construction |
| Managed Postgres requirement | **pgvector** | Broadest host support by a wide margin |
| Strict license review | **pgvector** or **pgvectorscale** | Both under the PostgreSQL License |

## Pitfalls That Will Bite You In Production

**1. `ef_search` is not a quality setting you can max out.** Raising it increases recall and latency together; past a point you are doing a linear scan with extra bookkeeping. Tune it against a measured recall target, per query class.

**2. Index build memory is not optional.** An HNSW build that exceeds `maintenance_work_mem` degrades badly. Size the setting to the expected index, not to the table.

**3. Post-filtering silently returns fewer rows.** `WHERE tenant_id = 7 ORDER BY embedding <=> ... LIMIT 10` can return three rows if the planner filters after the index scan. Either use partial indexes per tenant or an extension with native filtered search.

**4. Dead tuples corrupt recall.** Deleted and updated rows leave graph entries behind. Aggressive autovacuum on vector tables is not optional, and `REINDEX CONCURRENTLY` after large churn restores quality.

**5. Quantization requires reranking.** Binary or 4-bit representations are for candidate generation. Always rerank the top candidates with full-precision vectors, or accept a recall hit you did not measure.

**6. Dimension limits are hard limits.** pgvector's HNSW caps at 2,000 dimensions. Discovering this after loading 40 million rows is an expensive week.

If you are planning the surrounding infrastructure, our [embedded vector search comparison](../2026-10-13-embedded-vector-search-lancedb-sqlite-vec-pgvector-guide/) covers the non-Postgres options, the [Postgres job queue guide](../2026-11-03-postgres-job-queues-graphile-worker-pgmq-river-pgqueuer/) explains how to run ingestion work inside the same database, and the [zero-downtime migration playbook](../2026-10-26-postgres-zero-downtime-migrations-pgroll-reshape-graphile-migrate/) is what you want before altering a table with a live vector index.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "pgvector vs pgvectorscale vs VectorChord in 2026: Postgres Vector Search Past 10 Million Rows",
  "description": "Comparing pgvector, pgvectorscale, and VectorChord for large-scale vector search inside Postgres: index types, quantization, filtered search, memory behavior, install commands, and tuning.",
  "datePublished": "2026-12-08",
  "dateModified": "2026-12-08",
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

## FAQ

**At what row count should I stop using plain pgvector?**
There is no universal number — it depends on dimensions, precision, and available RAM. The practical trigger is when your index no longer fits in memory and p95 latency becomes unstable. For 1,536-dimension float32 vectors, that usually happens somewhere between two and ten million rows.

**Is pgvectorscale a replacement for pgvector?**
No. It is an add-on extension: you still use pgvector's `vector` type and distance operators, then create a `diskann` index instead of an `hnsw` index. Both can coexist in one database, and you can migrate an index without changing your schema.

**Does VectorChord work with existing pgvector tables?**
It operates on the same `vector` column type, so you can point a `vchordrq` index at an existing table. Test recall on a copy before switching production traffic — quantization behaviour is dataset-dependent.

**Can I run these extensions on managed Postgres?**
pgvector is available almost everywhere. pgvectorscale is available on Timescale Cloud and a limited set of managed hosts. VectorChord's managed availability is narrower still. If you cannot install extensions, your only lever is `halfvec` plus dimension reduction.

**How do I measure recall without a labelled dataset?**
Compute exact nearest neighbours with a sequential scan on a random sample of queries (`SET enable_indexscan = off`), then compare the index's top-k results. Overlap at k=10 is a practical proxy for recall and takes minutes to build.

**Which extension is fastest for filtered search?**
pgvectorscale's native label columns are the strongest option when filters are selective and known ahead of time, because filtering happens during traversal. Partial indexes in pgvector work well for a small, stable set of filter values but do not generalize.

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
