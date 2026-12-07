---
title: "Running a Database on a 1 GB VPS in 2026: PostgreSQL 19 vs MariaDB 13 vs rqlite"
date: "2026-12-08"
tags: ["database", "postgresql", "mariadb", "sqlite", "vps", "self-hosted"]
draft: false
description: "Real memory math for PostgreSQL 19, MariaDB 13 and rqlite on a 1 GB VPS: tuned Docker Compose files, connection overhead, OOM failure modes and a clear verdict."
---

A $4 VPS with 1 GB of RAM will run a database perfectly well — right up until the OOM killer arrives, kills your Postgres process, and leaves you staring at a 502 with no logs explaining why. The default configurations shipped by every major database assume a machine with at least 4 GB, and Docker Compose examples copied from tutorials assume the same.

This article is about the other case: **one gigabyte, one core, no swap fairy**. Three databases, three tuned configurations, and the memory math that determines whether your application survives Black Friday traffic or dies during a routine `VACUUM`.

## TL;DR: The Verdict

**If your application needs real SQL — joins across many tables, transactions with strict isolation, JSON queries, extensions** — use **PostgreSQL** and tune it down hard: `shared_buffers` at 128 MB, `max_connections` at 25, and a connection pooler in front. It fits in 1 GB with room to spare, and you get the most capable open-source database in existence.

**If you are migrating an existing MySQL/MariaDB application** — WordPress, Ghost, most PHP stacks — use **MariaDB 13**. Its per-connection memory cost is lower than Postgres, which matters more than raw features on a tiny box.

**If your workload is one app, mostly reads, and you want zero database administration** — no vacuuming, no tuning, no separate process to babysit — use **rqlite**. It is SQLite with Raft consensus bolted on, exposes an HTTP API, and typically idles in tens of megabytes instead of hundreds.

Do not put a default-config Postgres on a 1 GB box and hope. That is the single most common way small deployments die.

## Memory Comparison (Measured Ranges, December 2026)

| Dimension | PostgreSQL 19 | MariaDB 13 | rqlite 10.8 |
|---|---|---|---|
| GitHub | `postgres/postgres` | `MariaDB/server` | `rqlite/rqlite` |
| Stars | **23,117** | **8,732** | **17,997** |
| Current release | **19.0** (2026-11-19) | **13.1.2** (2026-11-21) | **10.8.1** (2026-11-28) |
| Process model | Multi-process (fork per connection) | Multi-threaded | Single Go process |
| Typical idle RSS (tuned) | 60–120 MB | 80–150 MB | **20–50 MB** |
| RAM per connection | 5–10 MB | 1–3 MB | negligible (HTTP) |
| Realistic 1 GB budget | 20–25 connections | 40–60 connections | one node, hundreds of clients |
| Shared memory tuning | `shared_buffers` | `innodb_buffer_pool_size` | OS page cache |
| Full SQL support | **Excellent** | **Excellent** | Single-node SQLite subset |
| Multi-node HA | Streaming replication | Galera / replication | **Built-in Raft** |
| Backup | `pg_dump`, `pg_basebackup` | `mariadb-dump` | hot backup API |
| Best fit | Feature-rich apps | MySQL-compatible apps | Low-ops read-heavy apps |

The per-connection numbers are the ones that kill small servers. Postgres forks a full backend process for every connection, and each one reserves its own work memory. Twenty-five connections at 8 MB is already 200 MB of your gigabyte — before `shared_buffers`.

## Decision Matrix

| Your situation | Pick | Why |
|---|---|---|
| Django/Rails/Laravel app with complex queries | **PostgreSQL** | Best planner, real transactions, extensions |
| WordPress, Ghost, or any MySQL-native app | **MariaDB** | Drop-in compatibility, cheaper connections |
| Read-heavy API, single node, no DBA on staff | **rqlite** | Idles tiny, no vacuum, HTTP API |
| You need a standby replica on another cheap VPS | **PostgreSQL** | Streaming replication is mature and simple |
| Edge device or container with 256–512 MB | **rqlite** | Fits where the others do not |
| Analytics with window functions and CTEs | **PostgreSQL** | SQLite's planner gives up early on big joins |

## PostgreSQL 19 — Capable, But You Must Tune It Down

PostgreSQL 19.0 landed on November 19, 2026; 18.7 shipped the same week as the last patch of the previous major. For a 1 GB box, run 18.7 if you want a year of field testing, or 19.0 if you want the newer planner work. Either way, the tuning is identical and non-negotiable.

```yaml
services:
  db:
    image: postgres:18.7-alpine
    restart: unless-stopped
    shm_size: 256mb
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: app
      POSTGRES_INITDB_ARGS: "--data-checksums"
    command:
      - "postgres"
      - "-c" - "shared_buffers=128MB"
      - "-c" - "effective_cache_size=384MB"
      - "-c" - "work_mem=4MB"
      - "-c" - "maintenance_work_mem=32MB"
      - "-c" - "max_connections=25"
      - "-c" - "wal_compression=on"
      - "-c" - "max_wal_size=512MB"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d app"]
      interval: 30s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
```

Three settings do most of the work:

- **`shared_buffers=128MB`** is about 12% of RAM, deliberately below the usual 25% rule. On a 1 GB machine the OS page cache needs room too, and `effective_cache_size=384MB` tells the planner that cache exists.
- **`max_connections=25`** is the ceiling that saves you. Each idle backend still costs memory. Put PgBouncer or your application's pool in front and keep the real connection count under 20.
- **`work_mem=4MB`** is per sort or hash node, not per connection. A single query with three sorts can consume 12 MB; ten concurrent queries can consume 120 MB. The default 4 MB is fine here; what kills small boxes is someone setting 64 MB "for performance."

**The Alpine image matters less than you think** — it saves ~200 MB of disk, not RAM. What actually helps is `shm_size: 256mb`: the default 64 MB `/dev/shm` inside Docker causes Postgres parallel workers to fail with cryptic shared-memory errors under load.

## MariaDB 13 — The Cheaper Connection

MariaDB 13.1.2 (November 21, 2026) is a threaded server, so its memory profile scales more gracefully with client count. The tradeoff is that its defaults are even more aggressive than Postgres: the default InnoDB buffer pool is 128 MB but many distro packages ship far higher, and `performance_schema` alone can cost 100+ MB when enabled.

```yaml
services:
  db:
    image: mariadb:13.1
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MARIADB_DATABASE: app
      MARIADB_USER: app
      MARIADB_PASSWORD: ${DB_PASSWORD}
    command:
      - "--innodb-buffer-pool-size=192M"
      - "--innodb-log-file-size=48M"
      - "--innodb-flush-method=O_DIRECT"
      - "--max-connections=50"
      - "--performance-schema=OFF"
      - "--table-open-cache=400"
      - "--skip-name-resolve"
    volumes:
      - mariadb:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 30s
      timeout: 5s
      retries: 5

volumes:
  mariadb:
```

The two highest-leverage flags are `--performance-schema=OFF` (you will not be debugging server internals on a 1 GB VPS, and it is the single biggest avoidable memory consumer) and `--skip-name-resolve` (stops a DNS reverse lookup on every new connection — a real latency source in containers with broken DNS).

`--innodb-flush-method=O_DIRECT` avoids double-buffering between InnoDB and the OS page cache, which matters on hosts with limited RAM but can hurt on filesystems that do not support it. Test it; if startup logs complain, drop the flag.

## rqlite 10.8 — SQLite Without the Babysitting

rqlite wraps SQLite in a Raft-replicated store and exposes everything over HTTP. The stock container is almost comically light:

```yaml
services:
  rqlite:
    image: rqlite/rqlite:10.8.1
    restart: unless-stopped
    command:
      - "-node-id" - "1"
      - "-http-addr" - "0.0.0.0:4001"
      - "-raft-addr" - "0.0.0.0:4002"
      - "-http-adv-addr" - "db.example.com:4001"
      - "-raft-adv-addr" - "db.example.com:4002"
    ports:
      - "4001:4001"
      - "4002:4002"
    volumes:
      - rqlite:/rqlite/file
    ulimits:
      nofile:
        soft: 65536
        hard: 65536

volumes:
  rqlite:
```

Queries go through the HTTP API rather than a wire protocol:

```bash
# write
curl -XPOST 'http://localhost:4001/db/execute' \
  -H 'Content-Type: application/json' \
  -d '["INSERT INTO orders(id, total) VALUES(1, 42.50)"]'

# read
curl -G 'http://localhost:4001/db/query' --data-urlencode 'q=SELECT * FROM orders'
```

The elegance is that **there is no separate tuning layer**. SQLite needs no buffer pool, no vacuum daemon, no connection-per-process cost. Writes go through Raft (fsync-bound), reads can be served with different consistency levels, and the whole cluster state is a SQLite file you can copy with `sqlite3 .backup`.

The catch is equally structural: **single-node rqlite gives you Raft without the redundancy** — you get the write path cost and none of the fault tolerance. Also, the SQL dialect is SQLite's, so no `RIGHT JOIN` edge cases, no stored procedures, no extensions, and write throughput is bounded by fsync on one disk. For an app with a few million rows and read-heavy traffic, none of that matters. For a booking system doing concurrent write transactions, it does.

## The Failure Modes Nobody Warns You About

**Docker's memory limit is not a database tuning tool.** Setting `mem_limit: 512m` on your Postgres container does not make Postgres use less memory; it makes the kernel kill it when it exceeds the limit, usually mid-write. Tune the database, then set the limit slightly above the tuned working set as a backstop.

**Swap hides the problem until it doubles your latency.** A 512 MB swap file keeps the OOM killer away, but a swapped-out Postgres buffer pool turns a 2 ms query into a 40 ms query. If you must use swap, set `vm.swappiness=10` and treat any sustained swap usage as a capacity alarm.

**WAL and binlog growth will fill a small disk, not a large one.** `max_wal_size=512MB` plus a base backup can consume a 20 GB volume faster than you expect. Monitor disk, not just RAM — a full disk produces a database that accepts no writes and logs almost nothing useful.

**Backups are where 1 GB deployments actually fail.** `pg_dump` of a 2 GB database needs temporary space for sorting and can OOM on a small box; use `pg_dump -Fc` with compression, or run `pg_basebackup` to a mounted volume. For rqlite, use the hot backup API rather than copying the file under load.

**Cheap VPS disk is the real bottleneck.** Most $4 plans give you network storage with 100–300 IOPS. Postgres with `synchronous_commit=on` will do one fsync per commit and cap you at a few hundred writes per second no matter how much RAM you add. If write throughput matters more than durability, batch writes in the application instead of weakening `synchronous_commit`.

If you are tuning an existing small deployment rather than provisioning a new one, our guide to [database tuning tools like pgtune and mysqltuner](../2026-05-03-self-hosted-database-tuning-mysqltuner-pgtune-pgtune-ng-guide/) covers how to generate these settings from your actual hardware, and the [SQLite server deployment comparison](../2026-06-17-self-hosted-sqlite-server-deployments-rqlite-litestream-mvsqlite-sqlite-web/) covers replication options if a single node is not enough.

## Recommendation

Put **PostgreSQL 18.7 or 19.0** on the box if your application is worth a real database — tuned as above, it fits comfortably in 1 GB and gives you room to grow onto a bigger VPS without a migration. Choose **MariaDB 13** when the application dictates it; its lower per-connection cost is a genuine advantage at this size. Choose **rqlite** when the operational simplicity is the product: it is the only one of the three where "database administration" is not a job you have to do.

What you should not do is run any of them with default settings on a gigabyte of RAM and assume it will be fine. It will be fine for three weeks, and then it will not be.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Running a Database on a 1 GB VPS in 2026: PostgreSQL 19 vs MariaDB 13 vs rqlite",
  "description": "Memory math and tuned Docker Compose configurations for PostgreSQL 19, MariaDB 13 and rqlite on a 1 GB VPS, including connection overhead and OOM failure modes.",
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

**Can PostgreSQL really run on 1 GB of RAM?**
Yes, for small applications. The server itself needs roughly 200–300 MB when tuned with `shared_buffers=128MB` and `max_connections=25`. The trap is connection count: each backend reserves memory, so twenty-five connections can double the footprint. Keep real connections under 20 with a pooler and leave 300 MB of headroom for the OS and your application.

**Is rqlite faster than PostgreSQL on a small VPS?**
For single-row reads served from page cache, usually yes — there is no process-per-connection overhead and no query planner to traverse. For write-heavy workloads with concurrent transactions, no: every write goes through Raft and requires an fsync, which on a cheap VPS disk is the dominant cost. Benchmark your own access pattern, but expect reads to favor rqlite and multi-statement transactions to favor Postgres.

**Why does my Postgres container keep getting killed by the OOM killer?**
Almost always one of three causes: `shared_buffers` left at a large default, too many open connections each reserving `work_mem`, or a Docker `mem_limit` set below the tuned working set. Check `dmesg` for the killed PID, then verify actual RSS with `docker stats` before tuning.

**Should I disable performance_schema on MariaDB?**
On a 1 GB VPS, yes. It can consume 100 MB or more, and its value is limited if you do not have a monitoring stack consuming the tables. Turn it off, and instead log slow queries with `--slow-query-log=ON --long-query-time=1` — far cheaper and more actionable.

**How do I back up a 1 GB VPS database without running out of disk?**
Use compressed logical dumps written to a different volume or streamed off the machine: `pg_dump -Fc` for Postgres, `mariadb-dump --single-transaction --quick` for MariaDB, and the hot backup API for rqlite. Avoid keeping more than two local copies — a 2 GB database plus dumps will not fit on a 20 GB volume for long.

**Do I need a connection pooler on a single small VPS?**
Yes for PostgreSQL, strongly recommended for MariaDB. Without one, every application worker holds a connection, and a modest 20-worker deployment exhausts `max_connections` or the memory budget. PgBouncer in transaction mode typically serves hundreds of clients from a handful of real connections.

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
