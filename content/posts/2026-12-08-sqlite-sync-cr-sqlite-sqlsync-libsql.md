---
title: "cr-sqlite vs SQLSync vs libSQL in 2026: Three Ways to Sync SQLite Without a Backend Rewrite"
date: "2026-12-08"
tags: ["sqlite", "offline-first", "local-first", "database", "self-hosted"]
draft: false
cover: "/img/screenshots/turso-database-logo.jpg"
---

Every offline-first app hits the same wall. The local SQLite database works beautifully until a second device exists, and then someone has to answer an uncomfortable question: *what happens when both devices write to the same row while offline?*

Most teams answer it by rebuilding their data layer around a sync service. That is usually unnecessary. Three mature projects let you keep SQLite as the application database and add synchronization underneath: **cr-sqlite**, **SQLSync**, and **libSQL embedded replicas**. They are not variations on one design — they represent three fundamentally different answers to conflict, and picking the wrong philosophy costs more than picking the wrong library.

## TL;DR: The 30-Second Verdict

- **cr-sqlite** if you need true multi-writer sync: any device can write any row while offline, and changes merge deterministically when peers reconnect. It turns ordinary tables into CRDTs.
- **SQLSync** if you want optimistic local writes but a single authoritative order. Mutations are replayed through a deterministic reducer on the server, so conflicts are prevented rather than merged.
- **libSQL embedded replicas** if you want a familiar primary-replica model: reads from a local file at local-disk speed, writes forwarded to one primary. Simplest mental model, least tolerance for offline writes.
- **None of them** if your app is fine with a request-response API and a cache. Adding sync infrastructure to a CRUD app with no offline requirement is pure cost.

## Head-to-Head Comparison (December 2026)

Repository data pulled 2026-12-08.

| Dimension | cr-sqlite | SQLSync | libSQL (embedded replicas) |
|---|---|---|---|
| GitHub stars | 3,841 | 2,923 | **17,522** |
| Core language | Rust (loadable extension) | Rust → WASM | Rust (SQLite fork) |
| License | MIT | Apache 2.0 | MIT |
| Last push | 2026-08-10 | 2025-11-19 | 2026-12-07 |
| Sync model | Multi-writer CRDT merge | Mutations + deterministic reducer | Primary → replica, writes forwarded |
| Conflict strategy | Merge (per-column, causal) | Prevent (single serial order) | Avoid (single writer) |
| Write while offline | ✅ Any peer | ✅ Locally, replayed later | ⚠️ Limited |
| Runs in browser | WASM build | ✅ Native WASM + web worker | WASM client, remote primary |
| Schema changes | Plain SQL DDL | Plain SQL DDL | Plain SQL DDL |
| Operational weight | Low (extension + your transport) | Medium (reducer service) | Medium (primary server) |
| Best fit | Collaborative local-first apps | Offline-capable web apps | Read-heavy apps, edge caches |

The stars column is misleading on its own. libSQL has five times cr-sqlite's stars largely because it is a SQLite fork with a hosted product behind it, not because embedded replicas are the right answer for every app.

## Three Different Answers To "Where Do Writes Go?"

This is the decision that determines everything else.

**cr-sqlite says: everywhere.** Every peer is a writer. Each column value carries a version and a site identifier, so the database can determine which write happened later in causal terms and keep both when they are concurrent. Convergence is guaranteed without a coordinator.

**SQLSync says: locally, then in one order.** The client applies a mutation optimistically, then ships the mutation — not the resulting rows — to a server. The server orders mutations and replays them through a reducer written in Rust and compiled to WASM. Because every client runs the same deterministic reducer over the same ordered mutations, all replicas converge without merge logic.

**libSQL says: one place.** A primary database accepts writes; replicas hold a local copy for fast reads and periodically sync. If you write from a replica, the client forwards the write to the primary. Convergence is trivial because there is only one writer.

Once you frame it that way, selection becomes obvious. Do you need concurrent offline edits from multiple devices to the same records? Then you need merge semantics. Do you need offline *actions* that can be replayed? Then a reducer is enough. Do you mainly need fast local reads? Then a replica is enough — and it is the cheapest of the three.

## cr-sqlite: CRDT Semantics Inside SQLite

cr-sqlite ships as a loadable SQLite extension. You keep writing SQL; you just tell it which tables should be conflict-free replicated relations.

```sql
-- Ordinary SQL DDL keeps working; the schema does not change
CREATE TABLE IF NOT EXISTS notes (
  id    TEXT PRIMARY KEY NOT NULL,
  title TEXT,
  body  TEXT
);

CREATE TABLE IF NOT EXISTS note_tags (
  note_id TEXT NOT NULL,
  tag     TEXT NOT NULL,
  PRIMARY KEY (note_id, tag)
);

-- Upgrade both tables into conflict-free replicated relations
SELECT crsql_as_crr('notes');
SELECT crsql_as_crr('note_tags');

-- Identify this peer
SELECT crsql_site_id();
```

Synchronization happens through the `crsql_changes` virtual table. Reading it gives you a changeset to ship; inserting into it applies a changeset from another peer.

```sql
-- Changes made locally since a known database version
SELECT "table", "pk", "cid", "val", "col_version", "db_version", "site_id", "cl", "seq"
FROM crsql_changes
WHERE db_version > 42 AND site_id = crsql_site_id();

-- Apply changes received from a peer
INSERT INTO crsql_changes
  ("table", "pk", "cid", "val", "col_version", "db_version", "site_id", "cl", "seq")
VALUES ('notes', 'n-1', 'title', 'Merged title', 3, 84, 'peer-b', 3, 7);
```

Two details matter operationally. The `cl` column is causal length — it lets the engine decide whether a row was deleted *after* a concurrent update, so deletes do not resurrect. And because merging is per column, two peers editing different columns of the same row both keep their work, which is exactly the behaviour users expect from a shared document.

The cost is metadata. Every CRR table carries extra bookkeeping columns and a change log that grows until you compact it. Schema migrations on a CRR require care: adding a column is easy, changing a primary key effectively means rebuilding the table and re-replicating. There is no server component at all — you provide transport (WebSocket, HTTP, a shared file), which is freedom and burden in equal measure.

**Verdict:** the strongest choice for genuinely collaborative, multi-device editing on SQLite, especially in mobile apps where each device must work offline for hours.

## SQLSync: Deterministic Reducers And Optimistic Reads

SQLSync's premise is that most apps do not need merge semantics — they need *ordering*. A to-do list, a chat thread, a task board: the operations are commutative enough that replaying them in one order produces the right result.

```bash
# The reducer is a Rust library compiled to WebAssembly
cargo init --lib reducer
cargo build --target wasm32-unknown-unknown --release

# Client bindings
npm install @orbitinghail/sqlsync-react @orbitinghail/sqlsync-worker
```

The reducer handles mutations as messages:

```rust
#[derive(serde::Deserialize)]
enum Mutation {
    InitSchema,
    AddMessage { id: String, msg: String },
}

async fn reducer(mutation: Vec<u8>) -> Result<(), ReducerError> {
    let mutation: Mutation = serde_json::from_slice(&mutation[..])?;
    match mutation {
        Mutation::InitSchema => { /* CREATE TABLE IF NOT EXISTS ... */ }
        Mutation::AddMessage { id, msg } => { /* INSERT INTO messages ... */ }
    }
    Ok(())
}
```

Clients read through reactive queries against a local SQLite database running in a shared web worker, and write by submitting mutations. The UI updates immediately (optimistic), then reconciles when the server confirms the mutation's position in the global order.

This design eliminates an entire class of bugs: there is no merge function to get wrong, no conflict UI to build, no "which version wins" product decision. The trade-off is that the reducer must be deterministic and written in Rust today — JavaScript reducers are on the roadmap, not in the box. The project's last push was November 2025, so confirm release cadence before betting a product on it.

**Verdict:** the cleanest model for offline-capable web apps whose writes are operations rather than arbitrary row edits. If your domain needs true concurrent edits of the same field, it is the wrong tool.

## libSQL Embedded Replicas: Primary-Replica Sync

libSQL is a SQLite fork with replication built in, and the embedded-replica pattern is its most practical feature: the app reads from a local file, and the file is kept in sync with a primary database.

```bash
npm install @libsql/client
```

```javascript
import { createClient } from '@libsql/client'

const client = createClient({
  url: 'file:local.db',                                   // local replica
  syncUrl: 'libsql://your-database.turso.io',             // primary
  authToken: process.env.TURSO_AUTH_TOKEN,
  syncInterval: 60,                                       // seconds
})

// Pull the latest frames from the primary
await client.sync()

// Reads hit the local file
const notes = await client.execute('SELECT id, title FROM notes ORDER BY id DESC LIMIT 20')

// Writes are forwarded to the primary
await client.execute({
  sql: 'INSERT INTO notes (id, title) VALUES (?, ?)',
  args: ['n-1', 'Draft'],
})

// Check replication progress if you need to reason about staleness
console.log(client.syncUrl())
```

This is not a CRDT and does not pretend to be. There is one writer, so there are no conflicts to resolve; staleness is bounded by `syncInterval`. For read-heavy applications — dashboards, catalogs, content apps, field tools that mostly read — it delivers the biggest win for the least architectural change: query latency measured in microseconds instead of network round trips.

The limitation is equally clear. Writes need connectivity to the primary, or they fail. If your product promise is "edit on a plane for six hours", embedded replicas alone will not keep it; you need either a queue in front of the write path or a CRDT-based layer.

Worth noting for 2026: the **Turso Database** project (the Rust rewrite of SQLite, 25,484 stars) is a separate engine from libSQL, and it is moving fast. If you are choosing a long-term SQLite engine, read both roadmaps before standardizing.

**Verdict:** pick it when reads dominate and one writer is acceptable. It is the least invasive sync layer of the three.

## Choosing By Failure Mode

| Failure you cannot tolerate | Pick | Why |
|---|---|---|
| Lost edits when two devices edit offline | **cr-sqlite** | Per-column merge with causal delete handling |
| Divergent state after replay | **SQLSync** | Deterministic reducer, single serial order |
| Slow list/detail screens on poor networks | **libSQL replicas** | Local reads, no round trip |
| Complex merge UI and conflict prompts | **SQLSync** | Conflicts are prevented, not surfaced |
| Writes that must work on a plane | **cr-sqlite** | Any peer is a writer |
| Operational simplicity above all | **libSQL replicas** | One primary, standard replication |
| Browser-only app with no server team | **cr-sqlite** (WASM) or **SQLSync** | Both run client-side |
| Existing SQLite schema, minimal change | **cr-sqlite** | Tables upgraded in place with one function call |

## Operational Pitfalls

**1. Change logs grow faster than your data.** cr-sqlite's change log and SQLSync's mutation log both accumulate. Set a retention policy and compact on a schedule, or a 20 MB database becomes a 400 MB one.

**2. `site_id` must be stable.** A new identifier on every launch makes causal comparison meaningless and inflates metadata. Persist it in local storage keyed to the install.

**3. Clock-based conflict resolution lies.** Do not replace version vectors with `updated_at` timestamps. Device clocks drift, and last-write-wins by wall clock silently discards legitimate edits.

**4. Migrations must be ordered and idempotent.** In a replicated system, migrations run on peers that may be several versions behind. Version your schema in a table, apply migrations forward only, and never assume all peers are on the same release.

**5. Replicas are not backups.** A corrupted local replica can sync corruption upstream if you allow writes from replicas. Keep independent snapshots of the primary.

**6. Test with three peers, not two.** Two-device tests pass on nearly every design. Three peers editing the same row while partitioned is where tombstone resurrection and ordering bugs appear.

If you are still choosing the deployment shape, our [self-hosted SQLite server comparison](../2026-06-17-self-hosted-sqlite-server-deployments-rqlite-litestream-mvsqlite-sqlite-web/) covers the network-facing side, the [embedded and browser database guide](../2026-11-03-postgres-in-the-browser-pglite-libsql-turso-postgres-wasm/) goes deeper on WASM persistence, and the [local-first sync engine breakdown](../2026-10-21-local-first-sync-engines-electricsql-powersync-triplit/) is the right next read if you are comparing query-level sync rather than SQLite replication.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "cr-sqlite vs SQLSync vs libSQL in 2026: Three Ways to Sync SQLite Without a Backend Rewrite",
  "description": "Comparing cr-sqlite, SQLSync, and libSQL embedded replicas for offline-first SQLite synchronization: CRDT merging versus deterministic reducers versus primary-replica replication, with real API examples.",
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

**Do I need a server to use cr-sqlite?**
No. cr-sqlite is an extension with no server component — you choose the transport. Most teams run a small relay to fan out changesets and persist them, but peer-to-peer or file-based sync also works for local networks.

**Can SQLSync handle two users editing the same field offline?**
It handles it by ordering: both mutations are replayed in a defined sequence, so the later mutation wins deterministically. There is no merge of concurrent values. If your users need both edits preserved, use a CRDT-based layer instead.

**Are libSQL embedded replicas read-only?**
Reads are local and fast. Writes are forwarded to the primary, so they require connectivity to it. Treat replicas as read-optimized copies, not independent writers.

**Which one works in the browser?**
All three have a browser story: cr-sqlite ships a WASM build, SQLSync is designed around WASM plus a shared web worker, and libSQL has a WASM client that talks to a remote primary. Browser persistence still depends on OPFS or IndexedDB durability.

**How large can the local database get?**
SQLite handles multi-gigabyte files, but sync cost scales with change volume, not database size. Snapshot-and-reseed is the standard answer when a replica's change history becomes disproportionate to its content.

**Which project is safest for a long-lived product?**
libSQL has the largest community and the most active release cadence. cr-sqlite is stable and focused but slower-moving. SQLSync is the most innovative and the least proven — evaluate its maintenance activity against your risk tolerance.

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
