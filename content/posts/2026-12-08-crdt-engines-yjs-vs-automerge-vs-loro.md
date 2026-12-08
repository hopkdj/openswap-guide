---
title: "Yjs vs Automerge vs Loro in 2026: Which CRDT Engine Should You Actually Build On?"
date: "2026-12-08"
tags: ["crdt", "real-time-collaboration", "javascript", "rust", "developer-tools"]
draft: false
cover: "/img/screenshots/automerge-crdt-logo.jpg"
---

Open the same document in two browser tabs, type in both, and watch what happens. With a naive last-write-wins backend, one edit silently disappears, the cursor jumps, and the user who lost data assumes your product is broken. That single failure mode is why CRDTs moved from research papers into the default architecture of collaborative editors, offline-first apps, and local-first SaaS.

But "use a CRDT" is not an architecture decision — picking an *engine* is. Yjs, Automerge, and Loro all promise conflict-free merging, yet they disagree on almost everything that matters at scale: binary encoding, memory growth, rich-text semantics, move operations, language bindings, and how much history you can afford to keep. Choose wrong and you will discover it six months later when document load times cross two seconds.

## TL;DR: The 30-Second Verdict

- **Pick Yjs** if you are building a collaborative editor and want the shortest path to production: mature bindings for ProseMirror, CodeMirror, Monaco, and Quill, plus a large provider ecosystem.
- **Pick Automerge** if your data is a JSON document rather than a text buffer, and you want first-class history: branching, diffing, and "what changed between these two versions" as core API rather than bolt-ons.
- **Pick Loro** if you are optimizing for memory and load time at scale, need movable trees or list elements that keep their identity, or want Rust performance behind a WASM boundary.
- **Avoid all three** if your writes are single-writer or your users are never offline. A boring server with optimistic UI and a revision counter will cost you less in every dimension.

## Head-to-Head Comparison (2026 Data)

Star counts and activity below were pulled from each project's GitHub repository on 2026-12-08.

| Dimension | Yjs | Automerge | Loro |
|---|---|---|---|
| GitHub stars | **23,154** | 6,772 | 6,340 |
| Core language | JavaScript | Rust (JS/WASM bindings) | Rust (JS/WASM bindings) |
| License | MIT-style (MIT + Patent) | MIT | MIT |
| Last push | 2026-11-23 | 2026-12-07 | 2026-12-07 |
| Data model | Shared types (`Y.Text`, `Y.Array`, `Y.Map`) | JSON-like document with typed conflicts | JSON-like container + movable tree/list |
| Merge algorithm | YATA | Op-based JSON CRDT with columnar encoding | Fugue for text, plus movable list/tree |
| Rich text | Mature (Delta/ProseMirror bindings) | Supported, more DIY | Supported with text-style marks |
| Time travel | Snapshots you implement | Built-in history and change inspection | Built-in version history with frontiers |
| Movable list/tree | No native move (delete + insert) | No native move | **Yes** (`LoroList.move`, `LoroTree`) |
| Bindings | JS/TS, plus community ports | Rust, JS/WASM, Python (community) | Rust, JS/WASM, Swift, Python |
| Best fit | Editor products | Document-centric apps | Performance-sensitive apps |

Two rows deserve emphasis. **Movable collections** are the quiet killer feature: renaming or reordering a list item in Yjs or Automerge means delete-then-insert, which breaks any reference to that item, including comment anchors and selection ranges. **History** is the second: Yjs gives you snapshots, not semantic history; you build "who changed what" yourself.

## How Each Engine Merges Concurrent Edits

All three are operation-based CRDTs, but their internal representations diverge sharply.

**Yjs** implements YATA (Yet Another Transformation Approach). Every character or list element carries an origin reference to its left neighbour, and concurrent inserts at the same position are ordered by client ID. The representation is a doubly-linked list of items with tombstones. It is fast and battle-tested, but deleted content stays in the document until garbage collection runs, and each item still carries identifier metadata — which is why long-lived, heavily edited documents grow.

**Automerge** stores documents as an append-only log of changes, each change containing operations against object IDs. Its 2.x/3.x line compresses those changes into a columnar format, so loading a document means replaying a compressed change graph rather than parsing JavaScript objects. Because the log *is* the document, history is not extra work: `A.getHistory()` and `A.diff()` are first-class.

**Loro** is the newest of the three and takes the most aggressive approach to compactness. It implements Fugue for text (a sequence CRDT with better interleaving behaviour than YATA under pathological concurrent inserts), adds a genuine movable list and movable tree, and stores history as version frontiers with shallow snapshots. In practice, this means you can ask "give me the document as of this frontier" without keeping every intermediate change in memory.

A practical consequence: **Yjs interleaving anomalies** are real for concurrent typing at the same offset — the classic "hello world" scrambling when two users type simultaneously. Fugue in Loro is specifically designed to reduce that class of anomaly, and Automerge's sequence handling sits somewhere between the two. If your users co-edit the same paragraph rather than the same document, test this before you commit.

## Yjs: The Ecosystem Play

Yjs wins on integration surface area. If you are embedding collaboration into an existing editor, the bindings already exist, and the provider ecosystem (WebSocket, WebRTC, IndexedDB persistence, and several self-hosted servers) is years ahead of the alternatives.

```bash
npm install yjs y-protocols lib0
```

A minimal document, with binary update exchange — the primitive every provider is built on:

```javascript
import * as Y from 'yjs'

const doc = new Y.Doc()
const text = doc.getText('content')

// Local edit
text.insert(0, 'Draft outline')

// Capture a binary update to ship to peers or persist
const update = Y.encodeStateAsUpdate(doc)

// Apply an update received from a peer
Y.applyUpdate(doc, update)

// Merge two divergent states without a server arbitrating
const merged = Y.mergeUpdates([updateA, updateB])
```

The catch is ownership. Yjs gives you the CRDT and expects you to own persistence, awareness (presence/cursors), authentication, and compaction. That is fine — it is a library, not a platform — but budget for it. Document size is the other catch: a `Y.Doc` that has absorbed months of edits carries a tombstone-heavy history unless you periodically snapshot and re-seed.

**Verdict:** choose Yjs when time-to-market and editor bindings dominate. Do not choose it because it has the most stars; stars reflect age, not fit.

## Automerge: The Version-Controlled Document

Automerge's mental model is closer to Git than to a text buffer. You load a document, apply changes, and save bytes. Every change carries actor and timestamp metadata, so the history is queryable.

```bash
npm install @automerge/automerge
```

```javascript
import * as A from '@automerge/automerge'

let doc = A.from({ title: 'Roadmap', items: [] })

doc = A.change(doc, d => {
  d.title = 'Roadmap 2026'
  d.items.push({ id: 'a1', text: 'Ship offline mode', done: false })
})

// Persist the entire document as compact binary
const bytes = A.save(doc)

// Rehydrate later, on any device
const restored = A.load(bytes)

// Inspect history rather than guessing what changed
const history = A.getHistory(restored)
console.log(history.length, 'changes recorded')
```

This is the engine to pick when the *document* is the product: contract drafts, configuration bundles, research notes, anything where "show me the state last Tuesday" is a user-facing feature rather than an engineering nicety. Automerge also handles conflicts explicitly — when two actors write the same property, the conflict set survives rather than one write silently winning, which is exactly what you want for merge review UIs.

The cost is ergonomics. Automerge's API is more verbose, the JavaScript bundle is heavier than Yjs's minimal core, and large documents need deliberate loading strategy (`A.loadIncremental` for streaming). Rust-first teams are comfortable here; front-end teams often are not.

## Loro: The Performance and Time-Travel Play

Loro is Rust-native with WASM bindings, and it is the only one of the three that treats *containers that move* as a primitive. That matters for kanban boards, nested outlines, and file trees, where an item's identity must survive reordering.

```bash
npm install loro-crdt
```

```javascript
import { LoroDoc } from 'loro-crdt'

const doc = new LoroDoc()
doc.setPeerId(1n)

const text = doc.getText('body')
text.insert(0, 'Release notes')
text.mark({ start: 0, end: 7 }, 'bold', true)

const list = doc.getMovableList('cards')
list.insert(0, 'design-review')

doc.commit()

// Incremental update for peers
const update = doc.export({ mode: 'update' })

// Full snapshot for cold storage
const snapshot = doc.export({ mode: 'snapshot' })

// Move an item without destroying its identity
list.move(0, 1)
doc.commit()
```

The version-frontier model is the part worth designing around. Instead of storing every change forever, you can take a shallow snapshot and still answer historical queries relative to a frontier. For a document that is edited daily for years, that is the difference between a 4 MB payload and a 400 KB one.

Two honest caveats. First, Loro's ecosystem is younger: fewer editor bindings, fewer third-party providers, and APIs that still move between minor versions. Second, Rust/WASM means debugging happens across a language boundary — stack traces are less friendly than pure JavaScript. Pin your versions and read the changelog before upgrading.

## Which One Should You Pick? Decision Matrix

| Your situation | Recommended engine | Why |
|---|---|---|
| Collaborative rich-text editor (ProseMirror, CodeMirror, Quill) | **Yjs** | Bindings exist today; providers are mature |
| JSON documents with audit trail and branching | **Automerge** | History and conflict inspection are core APIs |
| Kanban, outliner, file tree with reordering | **Loro** | Movable list/tree preserves item identity |
| Offline-first mobile app with long-lived docs | **Loro** or **Automerge** | Compact history, frontier-based snapshots |
| Prototype in one afternoon | **Yjs** | Smallest API surface, most tutorials |
| Regulated environment needing full change provenance | **Automerge** | Change log with actor metadata, explicit conflicts |
| Bundle-size-sensitive web client | **Yjs** | Smallest core, tree-shakeable |

## Real-World Pitfalls Nobody Warns You About

**1. Tombstones are not free.** Every delete in a CRDT leaves metadata behind. A document edited 200 times a day for a year will not be the same size as its visible content. Plan a compaction job — snapshot, re-create a fresh document, and archive the old binary — before your users notice load times.

**2. Client IDs must be stable and unique.** Yjs, Automerge, and Loro all rely on actor identity to break ties. Generating a fresh ID on every page load is a classic bug: it inflates metadata and can produce duplicate-insert anomalies. Persist the ID per device or per authenticated user.

**3. Undo is not a CRDT primitive.** Local undo must undo *your* operations, not the merged document. Every engine requires you to track your own operation ranges; naive "revert to previous state" implementations will delete a collaborator's work.

**4. Wire updates are not documents.** `encodeStateAsUpdate` output is a delta, not a snapshot. Storing only deltas without periodic full snapshots means a cold start has to replay the entire history — and a single lost delta corrupts the timeline.

**5. Schema migration is your job.** None of the three will migrate a `Y.Map` or JSON document to a new shape for you. Version your document schema in a root field and write forward migrations that run on load, not lazily during editing.

**6. Test with adversarial concurrency.** Two clients, offline, both editing the same paragraph and the same list, then reconnecting, is the test that finds real bugs. Single-user smoke tests pass on every engine and prove nothing.

## Self-Hosting the Sync Layer

The engine is only half the system. You still need a relay that authenticates users, persists updates, and fans out awareness messages. The common self-hosted pattern is a small WebSocket service that keeps one binary document per room and appends updates to object storage.

For Yjs, the well-trodden path is a Hocuspocus or y-websocket server. For Automerge, `automerge-repo` with a storage adapter. For Loro, the official examples ship a WebSocket relay you can adapt. Whatever you choose, keep the relay stateless with respect to business logic: it should authenticate, persist bytes, and broadcast — nothing else.

If you are still deciding how the sync tier fits together, our [CRDT sync server comparison](../2026-05-10-self-hosted-crdt-sync-servers-hocuspocus-automerge-electric-sql-guide/) covers the server side, and the [local-first sync engine breakdown](../2026-10-21-local-first-sync-engines-electricsql-powersync-triplit/) explains where query-based sync differs from document sync. For teams weighing a database-level approach instead of a document engine, the [real-time database comparison](../2026-06-17-self-hosted-real-time-databases-rethinkdb-gundb-rxdb/) is the relevant starting point.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Yjs vs Automerge vs Loro in 2026: Which CRDT Engine Should You Actually Build On?",
  "description": "A hands-on comparison of Yjs, Automerge, and Loro CRDT engines in 2026: data models, merge algorithms, movable collections, history, memory footprint, and code examples for each.",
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

**Is Yjs still the safest choice in 2026?**
For editor integrations, yes. It has the most bindings, the most tutorials, and the longest production track record. "Safest" here means lowest integration risk, not best performance or smallest payload.

**Can I switch CRDT engines later without rewriting my app?**
Not cheaply. The document model leaks into your UI code: how you observe changes, how you map selections, how you persist updates. Treat the engine choice as a one-way door and prototype with real user flows before committing.

**Do CRDTs replace my database?**
No. A CRDT is a data structure with merge semantics; it still needs durable storage. In practice you store binary snapshots plus incremental updates in object storage or a database, and rebuild the in-memory document on load.

**How do I keep documents from growing forever?**
Snapshot and re-seed on a schedule, keep a bounded history window, and monitor encoded size per document as a product metric. If a document's binary size grows faster than its content, you have a compaction problem, not a storage problem.

**Which engine handles concurrent text typing best?**
Loro's Fugue implementation is specifically designed to avoid the interleaving artefacts that YATA can produce when two users type at the same offset. Yjs is still perfectly usable for most editing patterns — but if co-editing the same paragraph is your core use case, benchmark the exact scenario.

**Are these usable without a JavaScript front end?**
Yes. All three have Rust cores or Rust implementations, and Loro and Automerge expose Python and Swift bindings. Yjs's centre of gravity is JavaScript, so non-JS clients usually talk to a relay service instead of embedding the engine.

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
