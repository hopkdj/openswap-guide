---
title: "Erlang SQL Clients in 2026: epgsql vs mysql-otp vs pgo — Which Should You Actually Ship?"
date: "2026-12-07"
tags: ["erlang", "postgresql", "mysql", "database", "self-hosted"]
draft: false
description: "epgsql, mysql-otp and pgo compared for Erlang/OTP services in 2026: connection pooling, transactions, prepared statements, licensing and the OTP supervision patterns that keep a database layer alive."
---

# Erlang SQL Clients in 2026: epgsql vs mysql-otp vs pgo — Which Should You Actually Ship?

Erlang's pitch is ten thousand lightweight processes and supervision trees that heal themselves. Then a team connects to PostgreSQL with a library that has **no pool**, opens a raw socket per request, and the same service falls over at 300 concurrent users. The runtime was never the problem — the data layer was.

Three clients cover almost every Erlang service in production today: **epgsql** for PostgreSQL, **mysql-otp** for MySQL and MariaDB, and **pgo** when you want the pool built in. Every number below was pulled from GitHub in December 2026.

## TL;DR — The Quick Verdict

- **PostgreSQL, and you want control plus the widest ecosystem?** Use **epgsql** (449★, BSD-3-Clause). It is the client every other Erlang Postgres tool wraps, and poolboy integrates with it cleanly.
- **MySQL or MariaDB?** Use **mysql-otp** (377★, LGPL-3.0). It is the only serious option, and it is genuinely good — Mnesia-style nested transactions with automatic deadlock retry are a feature Postgres users envy.
- **PostgreSQL, and you do not want to assemble a pool yourself?** Use **pgo** (110★, Apache-2.0). Small community, but the pool, checkout semantics and transaction mode are already solved.

One line: **epgsql for Postgres primitives, mysql-otp for MySQL, pgo when the pool is the product.**

## Side-by-Side Comparison

| Dimension | epgsql | mysql-otp | pgo |
|---|---|---|---|
| GitHub stars | **449** | 377 | 110 |
| Last push | 2026-08-16 | 2026-11-11 | 2026-09-10 |
| License | BSD-3-Clause | **LGPL-3.0** | Apache-2.0 |
| Target | PostgreSQL | MySQL / MariaDB | PostgreSQL |
| Process model | Plain connection process | One `gen_server` per connection | Pooled connections with checkout |
| Built-in pooling | No (pair with poolboy) | No (compatible with poolboy) | **Yes, plus transaction mode** |
| Transactions | `epgsql:with_transaction/2` | `mysql:transaction/2,3` with savepoints | `pgo:transaction/1,2,3` |
| Prepared statements | Yes, named + unnamed | Yes, cached unnamed | Yes, through the pool |
| Async API | Yes (`epgsqla`, `epgsqli`) | No (synchronous) | No (synchronous) |
| TLS/SSL options | Full `ssl` option passthrough | Full `ssl` option passthrough | Passthrough via pool config |
| Best fit | Postgres, maximal control | MySQL/MariaDB | Postgres with managed pooling |

The license column matters more than the star column. **LGPL-3.0** on mysql-otp is fine for services you host yourself, but if you distribute a closed-source product that links it, talk to legal before you ship.

## Scenario Decision Matrix

| Your situation | Pick | Reason |
|---|---|---|
| Postgres, existing poolboy setup | **epgsql** | Drop-in, no new pool to learn |
| Postgres, greenfield service | **pgo** | Pool + checkout + transaction mode out of the box |
| MySQL 8 or MariaDB 11 | **mysql-otp** | Native binary protocol, nested transactions, deadlock retry |
| You need `COPY`, `LISTEN/NOTIFY`, or server-side cursors | **epgsql** | Exposes the raw protocol features directly |
| Thousands of short queries, want automatic checkout | **pgo** | Transaction-mode pooling is the whole point |
| Mixed Postgres and MySQL backends | **epgsql + mysql-otp** | Same supervision shape, different drivers |

## epgsql — The Postgres Primitive Everyone Wraps

epgsql is deliberately low-level. A connection is a process you start, and every call is a message to it:

```erlang
{ok, C} = epgsql:connect(#{
    host     => "db.internal",
    username => "app",
    password => "secret",
    database => "appdb",
    port     => 5432,
    ssl      => required,
    timeout  => 5000
}),

%% Simple query — no parameters, multiple statements allowed
{ok, _Cols, _Rows} = epgsql:squery(C, "SET statement_timeout = '5s'"),

%% Extended query — parameterised, safe against injection
{ok, _Cols2, Rows} = epgsql:equery(
    C, "SELECT id, email FROM users WHERE created_at > $1 LIMIT $2", [Cutoff, 100]
),

ok = epgsql:close(C).
```

Prepared statements are where epgsql pays for itself under load — parse once, execute many:

```erlang
{ok, Stmt} = epgsql:parse(C, "get_user", "SELECT id, email FROM users WHERE id = $1", []),
{ok, _Cols, [_Row]} = epgsql:prepared_query(C, Stmt, [42]).
```

There is also a full asynchronous surface (`epgsqla` and `epgsqli`) that lets you pipeline queries without blocking the caller. That is rare in database drivers outside Erlang, and it is the reason high-throughput Erlang services stay on epgsql.

**The catch:** epgsql gives you no pool. You build one with poolboy:

```erlang
%% supervisor child spec for a 10-connection pool
PoolArgs = [{name, {local, pg_pool}},
            {worker_module, my_pg_worker},
            {size, 10},
            {max_overflow, 20}],
ChildSpec = poolboy:child_spec(pg_pool, PoolArgs, [ConnOpts]).
```

And you must remember `epgsql:close/1`. A leaked connection is a live PostgreSQL backend consuming memory until the server's `idle_in_transaction_session_timeout` reaps it.

## mysql-otp — Transactions Done Right

mysql-otp wraps every connection in a `gen_server`, which makes it fit OTP supervision like it was written inside OTP — because it was:

```erlang
{ok, Pid} = mysql:start_link([
    {host, "db.internal"},
    {user, "app"},
    {password, "secret"},
    {database, "appdb"},
    {ssl, [{server_name_indication, "db.internal"},
           {cacertfile, "/etc/ssl/certs/ca.pem"}]},
    {query_timeout, 5000}
]),

{ok, _Cols, _Rows} = mysql:query(Pid, <<"SELECT id, email FROM users WHERE id = ?">>, [42]),

ok = mysql:query(Pid, "INSERT INTO events (kind, payload) VALUES (?, ?)",
                 [<<"order.created">>, Payload]),

LastId = mysql:insert_id(Pid),
Affected = mysql:affected_rows(Pid).
```

The transaction API is the standout. It mirrors Mnesia semantics, nests via SQL savepoints, and **retries automatically on deadlock**:

```erlang
Result = mysql:transaction(Pid, fun() ->
    {ok, _, _} = mysql:query(Pid, "UPDATE accounts SET balance = balance - ? WHERE id = ?", [100, 1]),
    {ok, _, _} = mysql:query(Pid, "UPDATE accounts SET balance = balance + ? WHERE id = ?", [100, 2]),
    ok
end),
```

**The catch:** automatic retries mean your transaction body can execute more than once. Never put non-idempotent side effects (sending mail, charging a card, publishing to a queue) inside the closure. Write to an outbox table inside the transaction and let a worker publish after commit.

One more: `mysql-otp` is **synchronous**. Under load, callers queue in the connection's mailbox, so pool size and `query_timeout` are your two knobs. Set both explicitly.

## pgo — The Pool Is the Product

pgo packages a PostgreSQL client and a pool with transaction-mode checkout, which is the pattern most high-concurrency services actually want:

```erlang
{ok, _Pid} = pgo:start_pool(main, #{
    size        => 10,
    pool_mode   => transaction,   %% connection returned after each transaction
    host        => "db.internal",
    database    => "appdb",
    user        => "app",
    password    => "secret"
}),

{ok, _Cols, Rows} = pgo:query("SELECT id, email FROM users WHERE id = $1", [42]),

{ok, _} = pgo:transaction(fun() ->
    {ok, _, _} = pgo:query("UPDATE accounts SET balance = balance - $1 WHERE id = $2", [100, 1]),
    {ok, _, _} = pgo:query("UPDATE accounts SET balance = balance + $1 WHERE id = $2", [100, 2]),
    ok
end).
```

With `pool_mode => transaction`, a connection is checked out for the duration of one transaction and returned immediately — so 10 connections can serve thousands of short-lived callers. This is the behaviour you would otherwise get from PgBouncer.

**The catch:** pgo's community is small — 110 stars, one primary maintainer. That is fine for a library whose API surface is stable, but it means you should read the source before depending on exotic features. For plain Postgres access behind a pool, it is the least code you can write.

## Running the Data Layer Self-Hosted

A minimal Postgres plus service stack — the pool size math is the important part:

```yaml
services:
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    command: >
      postgres -c max_connections=200
               -c idle_in_transaction_session_timeout=30s
               -c statement_timeout=10s
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 5s
      retries: 10

  pgbouncer:
    image: edoburu/pgbouncer:latest
    environment:
      DB_HOST: db
      DB_USER: app
      DB_PASSWORD: secret
      POOL_MODE: transaction
      MAX_CLIENT_CONN: 2000
      DEFAULT_POOL_SIZE: 20
    ports: ["6432:5432"]
    depends_on:
      db:
        condition: service_healthy

volumes:
  pgdata:
```

Two rules keep this stable:

1. **Budget connections as `nodes × pool_size ≤ max_connections × 0.8`.** Four Erlang nodes with a pool of 20 need 80 backends; add migration tools and monitoring and you are at 100. PgBouncer in transaction mode lets you keep the client pool small and the server pool smaller.
2. **Always set `statement_timeout` and `idle_in_transaction_session_timeout` server-side.** An Erlang process that crashes mid-transaction leaves the backend open; the second setting is what saves you.

Supervise the data layer like any other OTP child — one supervisor per pool, `one_for_one`, and let process crashes be normal:

```erlang
init([]) ->
    Children = [
        #{id => pg_pool, start => {pgo, start_link, [main, PoolOpts]},
          restart => permanent, shutdown => 5000, type => supervisor}
    ],
    {ok, {{one_for_one, 5, 10}, Children}}.
```

## Pitfalls That Bite in Production

**1. Pool size as a status symbol.** A pool of 100 does not make the database faster; it makes every query slower by thrashing the server's cache. Start at 10-20 per node and measure.

**2. Prepared statements and PgBouncer in transaction mode.** Named prepared statements can break when connections are shared. Use unnamed statements, or set `max_prepared_transactions` and PgBouncer's prepared-statement support deliberately.

**3. Retried transactions with side effects.** Covered above — mysql-otp retries on deadlock, so keep closures pure and write to an outbox.

**4. Binary versus string parameters.** epgsql distinguishes text and binary encodings; passing a string where `bytea` is expected yields a confusing type error rather than a stack trace you can act on. Be explicit with `{bytea, Bin}`.

**5. TLS that is not verifying anything.** `{ssl, true}` is not the same as certificate verification. Set `server_name_indication` and `cacertfile`, or you have encryption without authentication.

**6. Timeouts in the wrong layer.** A 5 s `statement_timeout` with a 60 s client timeout means the database gives up and the client waits 55 s for a result that will never come. Make the client timeout shorter than the server timeout.

For how these clients fit into the wider concurrency model, see our [Erlang/OTP concurrency guide](../2026-10-29-erlang-otp-concurrency-gen-server-gen-statem-poolboy-gproc/). If your data layer needs distributed state instead of SQL, the [Mnesia vs Ra vs Khepri comparison](../2026-09-19-erlang-distributed-state-mnesia-ra-khepri-partisan-comparison/) is the place to start, and shipping any of this to production is covered in the [release engineering guide](../2026-09-20-erlang-elixir-release-engineering-rebar3-relx-mix-releases/).

## FAQ

**Is epgsql or pgo faster?**
Raw epgsql has less overhead per query, but the difference is small next to network and query planning. pgo's transaction-mode pooling usually wins in aggregate because it keeps fewer server backends busy.

**Can I use epgsql without poolboy?**
Yes — you can hold one connection per process in a supervisor, but that scales badly. For anything beyond a script, wrap it in poolboy or use pgo.

**Does mysql-otp support MariaDB?**
Yes. It speaks the MySQL protocol, which MariaDB implements; the project explicitly targets MySQL and MariaDB.

**Is LGPL-3.0 a problem for a commercial service?**
For a service you run yourself, generally no — you are not distributing the library. If you ship an on-premises binary to customers, review the linking obligations with legal before shipping.

**How many connections should an Erlang node keep open?**
Start with 10-20 per pool and watch Postgres `pg_stat_activity`. If queries wait on checkout rather than on the database, raise the pool; if the database is CPU-bound, raise PgBouncer's pool instead of the client pool.

**Can these clients stream large result sets?**
epgsql can, through server-side cursors and its async API. mysql-otp and pgo return full result sets, so for large exports page your queries with `LIMIT`/`OFFSET` or keyset pagination.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Erlang SQL Clients in 2026: epgsql vs mysql-otp vs pgo — Which Should You Actually Ship?",
  "description": "A 2026 comparison of Erlang database clients epgsql, mysql-otp and pgo, covering pooling, transactions, prepared statements, licensing and self-hosted Postgres deployment with PgBouncer.",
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
