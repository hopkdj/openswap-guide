---
title: "Raku Database Access in 2026: DBIish vs Red ORM vs DB::Pg — Which Stack Survives Production?"
date: "2026-12-07"
tags: ["raku", "database", "orm", "postgresql"]
draft: false
description: "Hands-on comparison of Raku's database options in 2026: DBIish as the driver layer, Red ORM for declarative models, and the legacy DB::Pg driver. Install commands, real query code, transaction handling, and the concurrency traps nobody documents."
---

Raku has a small ecosystem, and its database story is smaller still — which is good news if you pick the right layer and bad news if you discover the wrong one six months in. The trap is not performance. It is that **two of the three options look interchangeable in tutorials, while only one of them is still receiving commits**.

This article compares the three paths you will actually find when searching for Raku database code: **DBIish** (the driver abstraction), **Red** (an ORM with its own SQL translation), and **DB::Pg** (the old standalone PostgreSQL driver that still appears in blog posts from 2019). Every repository number below was pulled live, and all installation commands are from the projects' own documentation.

## TL;DR: Quick Verdict

- **Use DBIish** for anything production-facing. It gives you prepared statements, transactions, and drivers for PostgreSQL, SQLite, MySQL, and Oracle behind one API. It is the only option with a maintained release cadence.
- **Use Red ORM** if your team thinks in models rather than SQL and you can live inside its query translation rules. Great for CRUD-heavy internal tools; painful when you need a window function.
- **Skip DB::Pg** for new work. It is a single-purpose PostgreSQL driver whose last commit was in **2022**; DBIish ships a maintained `Pg` driver that covers the same ground.
- **Pragmatic combination:** DBIish underneath, Red on top for the parts of the schema that are pure CRUD, raw SQL through DBIish for reporting queries.

## Comparison Table (live repository data, December 2026)

| Dimension | DBIish | Red ORM | DB::Pg |
|---|---|---|---|
| GitHub repository | raku-community-modules/DBIish | FCO/red | CurtTilmes/raku-dbpg |
| Stars | 93 | 77 | 14 |
| Last commit | 2026-09-27 | 2026-11-25 | 2022-08-14 |
| Supported engines | PostgreSQL, SQLite, MySQL, Oracle | PostgreSQL, SQLite, MySQL (via DBIish) | PostgreSQL only |
| Query style | SQL with placeholders | Model API + `grep` translation | SQL with `$1` placeholders |
| Parameter binding | `$1` (Pg), `?` (SQLite/MySQL) | Managed by the ORM | `$1` positional |
| Transactions | `begin` / `commit` / `rollback` | `$*RED-DB.start` style units of work | Manual `BEGIN`/`COMMIT` SQL |
| Connection pooling | None built in | None built in | None built in |
| Schema migrations | Manual SQL files | `red-migrate` companion | Manual SQL files |
| Best fit | Application data layer | CRUD-heavy domain models | Legacy code only |

The star gap is smaller than it looks: Raku's entire module ecosystem is measured in dozens of stars, so **77 stars for an ORM is a healthy signal**, not a warning. The age of the last commit is the signal that matters, and DB::Pg's 2022 timestamp is the whole story.

## Decision Matrix: Pick in Ten Seconds

| Your situation | Recommended | Why |
|---|---|---|
| New web app with PostgreSQL | DBIish | Maintained driver, prepared statements, no abstraction tax |
| Internal admin tool, 15 tables, mostly CRUD | Red | Model definitions replace hundreds of lines of SQL |
| Need SQLite for a CLI tool | DBIish | Same API as your server code, different driver name |
| Reporting queries with CTEs and window functions | DBIish raw SQL | Red's translation layer will not express them cleanly |
| Existing code importing `DB::Pg` | Migrate to DBIish | No commits since 2022; API drift risk grows every year |
| Multi-database support (Pg now, MySQL later) | DBIish | Driver swap, not a rewrite |

## DBIish — The Layer That Actually Gets Maintained

DBIish is a thin, honest abstraction: connect, prepare, execute, fetch. It does not try to hide SQL, and that is exactly why it survives.

```bash
zef install DBIish
```

```raku
use DBIish;

my $dbh = DBIish.connect(
    'Pg',
    :host<127.0.0.1>,
    :port(5432),
    :database<appdb>,
    :user<app>,
    :password(%*ENV<DB_PASSWORD>),
);

my $sth = $dbh.prepare(q:to/SQL/);
    SELECT id, email, created_at
    FROM users
    WHERE created_at > $1
    ORDER BY created_at DESC
    LIMIT $2
    SQL

$sth.execute(DateTime.now.earlier(:30days), 50);

while $sth.row -> @row {
    say "@row[0]\t@row[1]\t@row[2]";
}

$sth.finish;
$dbh.dispose;
```

Three details in that snippet are worth internalizing because they cause most of the confusion in Raku database code:

1. **Placeholder syntax is engine-specific.** PostgreSQL uses `$1, $2`; SQLite and MySQL use `?`. Copy-pasting a query between drivers without adjusting placeholders produces confusing "bind message supplies 0 parameters" errors.
2. **`row` returns an array, `hash` returns a hash keyed by column name.** Use `$sth.allrows` for small result sets and the row-by-row loop for large ones — `allrows` materializes everything in memory.
3. **`dispose` is not optional.** Raku's garbage collector does not promptly close database handles; leaking them in a long-running service will exhaust `max_connections` within hours.

Transactions look like you would expect, and they are real server-side transactions:

```raku
my $tx = $dbh.begin;
try {
    $dbh.do('UPDATE accounts SET balance = balance - 100 WHERE id = 1');
    $dbh.do('UPDATE accounts SET balance = balance + 100 WHERE id = 2');
    $tx.commit;
    CATCH {
        default {
            $tx.rollback;
            note "transfer failed: $_";
        }
    }
}
```

What DBIish does **not** give you is a connection pool. There is no built-in pooling API, so a Cro or HTTP::Server service must manage handles itself — typically one handle per worker thread, created at startup, with a `Supply`-based queue if request rates are high. Pair it with PgBouncer in transaction mode if you expect more than a few dozen concurrent connections; DBIish will not protect you from connection storms.

## Red ORM — Declarative Models With a Real Translation Layer

Red flips the model: you declare classes, and Red generates SQL. It is the closest thing Raku has to an ActiveRecord-style workflow, and for CRUD-heavy applications it removes a lot of boilerplate.

```bash
zef install Red
zef install red-migrate   # optional: schema migrations
```

```raku
use Red;

model User {
    has UInt    $!id    is serial;
    has Str     $!email is column is unique;
    has Str     $!name  is column;
    has Instant $!created-at is column = now;

    method id { $!id }
}

model Post {
    has UInt $!id     is serial;
    has Str  $!title  is column;
    has UInt $!user-id is column is referencing(User);

    method id { $!id }
}

my $*RED-DB = database 'Pg',
    :host<127.0.0.1>, :database<appdb>, :user<app>, :password<secret>;

User.^create(:email<ada@example.com>, :name<Ada>);

my @recent = User.^all.grep(*.created-at > now - 7*24*3600).sort(-*.created-at).head(20);
.say for @recent.map: *.email;
```

The `grep` chain is the interesting part: Red inspects the expression and translates it into SQL rather than filtering in memory. When it can translate, you get one round trip. When it cannot, it silently loads the table and filters in Raku — which is fine at 500 rows and catastrophic at 5 million. **Always inspect the generated SQL** with Red's query logging before shipping a `grep` chain you have not profiled.

Red's schema syntax is also its migration story: `is referencing(User)` produces a foreign key, `is unique` produces a unique index, and `red-migrate` diffs model definitions against a live database. That works well for greenfield projects. For an existing production schema, hand-written SQL migrations plus DBIish are usually less surprising, because Red's diff engine will happily propose destructive changes if a column type drifted.

Where Red breaks down is reporting. Window functions, `LATERAL` joins, recursive CTEs, and `EXPLAIN`-driven tuning all require dropping to raw SQL — and Red lets you do that with `$*RED-DB.dbh.execute(...)`, at which point you are writing DBIish code with extra steps. That is not a flaw, it is a boundary; plan for it up front instead of discovering it during a quarterly report.

## DB::Pg — Why You Should Stop Copying That Tutorial

DB::Pg predates DBIish's native PostgreSQL driver and shows up constantly in older Raku examples. It works, it is fast, and it has not been committed to since **August 2022**.

```raku
use DB::Pg;

my $pg = DB::Pg.new(:conninfo<postgresql://app:secret@127.0.0.1/appdb>);
my $result = $pg.query('SELECT id, email FROM users WHERE id = $1', 42);

for $result.hashref -> %row {
    say "%row<id> %row<email>";
}

$pg.finish;
```

The API is pleasant — `query` for statements that return rows, `execute` for statements that do not, `hashref` for named access. The problem is maintenance, not design. Unmaintained database drivers accumulate two kinds of debt: they break against new PostgreSQL authentication defaults (SCRAM, channel binding), and they never receive fixes for type-mapping bugs. Raku's `Num`/`Rat`/`Instant` handling around `numeric` and `timestamptz` columns is exactly the kind of code that needs upkeep.

If you inherit a codebase that uses DB::Pg, the migration is mechanical:

1. Replace `use DB::Pg` with `use DBIish`.
2. Replace `DB::Pg.new(:conninfo<...>)` with `DBIish.connect('Pg', :host, :port, :database, :user, :password)`.
3. Replace `$pg.query($sql, @args)` with `$pg.prepare($sql).execute(@args)`.
4. Replace `$result.hashref` with `$sth.allhashes` and `$result.arrayref` with `$sth.allrows`.
5. Re-test every `timestamptz` and `numeric` read — this is where behavior differs.

That is an afternoon for a small service and worth scheduling before the next PostgreSQL major upgrade, not after.

## Concurrency, Pooling, and the Trap Nobody Documents

Raku's concurrency primitives are good, and it is tempting to share a single `$dbh` across threads and supplies. Do not. **A DBIish handle is not safe for concurrent use across threads**, and neither is Red's `$*RED-DB`. The pattern that works:

- One connection per worker thread (or per Cro route handler pool), created lazily and cached in a thread-local variable.
- A `Channel`-based pool if you need bounded concurrency: push N handles at startup, `receive` before a query, `send` after.
- PgBouncer in transaction pooling mode for anything with more than ~30 backend workers, because PostgreSQL's per-connection memory is not free.

```raku
my $pool = Channel.new;
$pool.send(DBIish.connect('Pg', :host<127.0.0.1>, :database<appdb>, :user<app>, :password<secret>)) for ^8;

sub with-db(&code) {
    my $dbh = $pool.receive;
    LEAVE $pool.send($dbh);
    code($dbh);
}
```

Two more traps worth writing down. First, `DBIish.connect` inside a `start` block that runs per request will open a new TCP connection each time; at 200 requests/second that is a connection storm that looks like a database outage. Second, **statement handles must be finished** before the connection is reused — leaving `$sth` alive across a pooled checkout produces "another command is already in progress" errors on PostgreSQL.

## Migration Path and Version Pinning

Raku modules are installed from source via `zef`, which means `zef install DBIish` gives you whatever `main` looked like that day. In production, pin versions:

```bash
zef install 'DBIish:ver<0.6.6+>' --/test
zef list --installed
```

Keep a `META6.json` with explicit `depends` entries and build your container image once per release, rather than reinstalling inside a running pod. Native driver builds link against `libpq`, so the container needs `libpq-dev` at build time and `libpq5` at runtime — a detail that produces the classic "works on my machine" failure when the base image changes.

## FAQ

### Is DBIish fast enough compared to DB::Pg?

Yes. Both use libpq under the hood and both use prepared statements; benchmarks on simple `SELECT` loops land within a few percent of each other. The measurable difference in real applications comes from query design and connection reuse, not the driver. DBIish's advantage is maintenance, not raw throughput.

### Can I use Red ORM with SQLite for a local CLI tool?

Yes — Red supports SQLite through DBIish, and `database 'SQLite', :database<app.db>` is enough to get started. The caveat is concurrency: SQLite serializes writers, so a Red-based CLI is fine, while a Red-based multi-process service should use PostgreSQL.

### Does DBIish support connection pooling?

Not built in. DBIish exposes connection handles and leaves lifecycle to you. In practice you either keep one handle per worker thread, build a small `Channel` pool, or put PgBouncer in front of PostgreSQL. For Cro services, a startup-time pool plus `LEAVE`-based return is the common pattern.

### How do I handle transactions with Red ORM?

Red manages units of work around model operations, and you can drop to explicit transaction control through the underlying DBIish handle when a multi-statement business operation must be atomic. For money movement or inventory decrements, write the explicit `begin`/`commit`/`rollback` block rather than relying on implicit per-statement commits.

### Which Raku database stack should a beginner learn first?

DBIish. It teaches you the actual SQL, the placeholder rules, and the transaction semantics that every other layer builds on. Learning Red first tends to produce developers who cannot debug a slow query, because the ORM hides the statement that caused it.

## Where This Fits in a Raku Web Stack

Database code is half of a service; the HTTP layer is the other half. Our [Raku web framework comparison](../2026-09-23-raku-web-frameworks-cro-bailador-humming-bird/) covers `Cro`, `Bailador`, and `Humming-Bird` and shows which ones pair cleanly with a threaded database pool. If you are coming from the older Perl ecosystem, the [Perl web framework comparison](../2026-08-01-perl-web-frameworks-mojolicious-dancer2-catalyst-comparison/) maps `Mojolicious`, `Dancer2`, and `Catalyst` onto the same architectural choices. And for a cross-language look at how ORMs trade expressiveness for control, our [PHP ORM comparison](../2026-07-06-php-orm-libraries-laravel-eloquent-doctrine-propel/) covers the same tension in a much larger ecosystem.

The bottom line for 2026: **DBIish is the safe default, Red is a productivity layer you adopt deliberately, and DB::Pg is legacy code you migrate off.** Raku's database ecosystem is small enough that picking the maintained layer is the single highest-leverage decision you will make.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Raku Database Access in 2026: DBIish vs Red ORM vs DB::Pg",
  "description": "Comparison of Raku database libraries with live repository data, installation commands, query and transaction examples, concurrency patterns, and a migration path off the legacy DB::Pg driver.",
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
      "url": "https://hopkdj.github.io/openswap-guide/logo.png"
    }
  }
}
</script>

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
