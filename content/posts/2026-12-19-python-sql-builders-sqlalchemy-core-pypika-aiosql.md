---
title: "SQLAlchemy Core vs PyPika vs aiosql in 2026: Which Python SQL Builder Should You Actually Use?"
date: "2026-12-19"
tags: ["python", "sql", "sqlalchemy", "pypika", "aiosql", "database"]
draft: false
description: "Three ways to write SQL from Python without an ORM: SQLAlchemy Core's typed expression language, PyPika's pure string builder, and aiosql's .sql-file code generator. Real code, dialect behaviour, parameterization and adoption costs compared."
---

String-concatenated SQL is still the most common way Python code talks to a database, and it is still how teams ship injection bugs: `f"SELECT * FROM users WHERE email = '{email}'"` survives code review because it looks readable. Full ORMs solve injection, then introduce their own problem — you cannot see the SQL that was generated, and the query you meant to write becomes a lazy-load storm. Between raw strings and a full ORM there is a third option: a **SQL builder**. In 2026 there are three credible ones for Python, and they are built on completely different philosophies.

**SQLAlchemy Core** (12,362 stars, MIT, last pushed 2026-12-17) treats SQL as a typed expression tree that knows about dialects. **PyPika** (2,928 stars, Apache-2.0, last pushed 2026-12-07) is a string builder: it produces SQL text and never opens a connection. **aiosql** (1,419 stars, last pushed 2026-11-22) goes the other direction — you write plain `.sql` files, and it generates callable Python functions from them. Same goal, three different bets about where the SQL should live.

## Quick Verdict

- **Default choice for an application that talks to one relational database?** **SQLAlchemy Core.** You get parameter binding by construction, dialect-aware compilation, and it is the same expression language that sits underneath SQLAlchemy's ORM if you later need it.
- **Generating SQL to hand to another tool, a report queue, or a warehouse client?** **PyPika.** No engine, no connection, no dependencies on your driver — `get_sql()` returns a string, and `Parameter`/`QmarkParameter` keeps values out of it.
- **Team already writes SQL well and wants the SQL to stay SQL?** **aiosql.** Queries live in `.sql` files with names, parameters and return-shape operators; Python gets typed-looking call sites and the database gets queries a DBA can review.
- **Need async with the least ceremony?** aiosql with `aiosqlite`/`asyncpg` is a thin wrapper over your driver's async interface; SQLAlchemy Core also does async via `create_async_engine`, at the cost of an extra concept layer.
- **Never** build production queries with `f-strings` or `%` formatting. All three tools exist to make that unnecessary.

## Side by Side

| | SQLAlchemy Core | PyPika | aiosql |
|---|---|---|---|
| Output | Executable statement object | SQL string | Generated Python functions |
| Executes queries | Yes (engine + DBAPI) | **No** | Yes (your driver) |
| Dialect awareness | Compiler per dialect | `Query` subclasses (`PostgreSQLQuery`, `MySQLQuery`, `SQLLiteQuery`) | Whatever your SQL and driver support |
| Parameter binding | Automatic (`:param` compiled per driver) | `Parameter`, `QmarkParameter`, `NamedParameter` | Named params in `.sql` files |
| Async support | `create_async_engine` | n/a (no execution) | `aiosqlite`, `asyncpg` adapters |
| Schema definitions | Yes (`MetaData`, `Table`, `Column`) | No | No |
| SQL lives in | Python code | Python code | `.sql` files |
| Learning curve | Steepest | Low | Low |
| Stars / license | 12,362 / MIT | 2,928 / Apache-2.0 | 1,419 / custom (see repo) |
| Last push | 2026-12-17 | 2026-12-07 | 2026-11-22 |

## Use Case → Tool → Why

| Situation | Pick | Reason |
|---|---|---|
| Web app with 40 queries and one Postgres | **SQLAlchemy Core** | Compiler catches dialect mistakes and binds parameters for you |
| Reporting service that emits SQL for another system | **PyPika** | Produces a string, no driver coupling |
| Analytics team that debugs queries in a SQL console | **aiosql** | The `.sql` file is the query — copy, paste, run it |
| Async FastAPI service over `asyncpg` | **aiosql** or Core async | aiosql for thinness, Core for schema + compiling |
| Huge dynamic filter builder (dozens of optional predicates) | **SQLAlchemy Core** | Statement objects compose with `if` without string surgery |
| One-off migration or ETL script | `sqlalchemy.text()` or plain cursor | Builder overhead is not repaid |

## SQLAlchemy Core: an expression tree that knows your dialect

Core is the part of SQLAlchemy people forget exists. You define tables with `MetaData` and `Table`, build statements with `select()`, and hand them to a connection. Nothing is lazy in the ORM sense: `conn.execute(stmt)` sends exactly the statement you built.

```python
from sqlalchemy import Column, Integer, MetaData, String, Table, create_engine, select

metadata = MetaData()
users = Table(
    "users",
    metadata,
    Column("id", Integer, primary_key=True),
    Column("email", String(255), nullable=False),
    Column("plan", String(32), nullable=False),
)

engine = create_engine("postgresql+psycopg://app:secret@db:5432/app")
stmt = select(users.c.id, users.c.email).where(users.c.plan == "pro").limit(50)

with engine.connect() as conn:
    for row in conn.execute(stmt):
        print(row.id, row.email)
```

Two things happen that raw strings cannot give you. First, the value `"pro"` is **bound**, not interpolated — the driver receives the statement and the parameters separately, so the injection class disappears. Second, the statement is compiled by a dialect-specific compiler: the same `select()` produces double-quoted identifiers on Postgres and backticked identifiers on MySQL, and a limit clause that SQL Server will accept.

Composition is where Core earns its keep. Optional filters are just Python:

```python
stmt = select(users.c.id, users.c.email)
if plan:
    stmt = stmt.where(users.c.plan == plan)
if email_domain:
    stmt = stmt.where(users.c.email.endswith(email_domain))
stmt = stmt.order_by(users.c.id.desc())
```

When you want the SQL text — for a `EXPLAIN`, a slow-query log, or a code review — compile it:

```python
from sqlalchemy.dialects import postgresql

print(stmt.compile(dialect=postgresql.dialect(), compile_kwargs={"literal_binds": True}))
```

**What it costs:** concepts. `MetaData`, `Table`, `Column`, `select`, `execute` and a result object is a stack of names to learn before your first query, and if your tables are defined in an ORM you now have two definitions of the same schema unless you point Core at the ORM's `metadata`. It is still far less machinery than a full ORM, but it is not zero.

## PyPika: SQL text without the database

PyPika never executes anything. That is the whole design: `Query` objects build a syntax tree, `get_sql()` renders it, and you pass the string to whatever driver or warehouse client you already use.

```python
from pypika import Order, Query, Table

customers = Table("customers")
q = (
    Query.from_(customers)
    .select(customers.id, customers.fname, customers.lname)
    .where(customers.id > 100)
    .orderby(customers.id, order=Order.desc)
)
print(q.get_sql())
# SELECT "id","fname","lname" FROM "customers" WHERE "id">100 ORDER BY "id" DESC
```

Because it is string-only, the features you would expect from a query library are all present without an engine: joins, subqueries, unions, window functions, `CASE`, and dialect subclasses for features that only exist in one database:

```python
from pypika import MySQLQuery, Table

customers = Table("customers")
q = (
    MySQLQuery.into(customers)
    .insert(1, "Jane", "Doe", "jane@example.com")
    .on_duplicate_key_ignore()
)
```

`on_duplicate_key_ignore` exists only on `MySQLQuery`; the same chain on a plain `Query` would render SQL that MySQL rejects. That is the trade-off of a string builder with dialect subclasses: it gives you access to vendor syntax, and it relies on you to pick the right class.

The catch is parameterization: a builder that renders a string will happily render your values into it. PyPika's answer is `Parameter` and the dialect-specific parameter classes:

```python
from pypika import QmarkParameter, Query, Table

customers = Table("customers")
q = Query.from_(customers).select("*").where(customers.status == "active")

parameter = QmarkParameter()
sql = q.get_sql(parameter=parameter)
params = parameter.get_parameters()
# SELECT * FROM "customers" WHERE "status"=?
# ['active']
```

Use the parameter objects, not literal values, whenever user input is involved. `get_sql()` with literal values is perfectly fine for a report generator or a migration script ticking a flag, and a data leak everywhere else.

**What it costs:** no execution, no schema, no type information about your rows. You own the connection, the cursor, the transaction and the error handling — PyPika just makes the SQL. It also means you can generate SQL that is syntactically valid and semantically wrong for your dialect unless you pick the right query class.

## aiosql: the SQL file is the query

aiosql inverts the model. Queries live in `.sql` files, each with a name, optional parameter declarations and an optional return-shape operator. A loader turns the file into an object whose methods are your queries.

```sql
-- name: get_all_greetings()
-- Get all the greetings in the database
select greeting_id, greeting
  from greetings
 order by 1;

-- name: get_user_by_username(username)^
-- Get a user from the database using a named parameter
select user_id, username, name
  from users
 where username = :username;
```

The trailing `^` is aiosql's "select one" operator: it returns the first row, or `None` when there is no row, instead of a list of length one. The other operators follow the same idea — no operator returns every row, `$` returns the first value of the first row (for counts and IDs), and `!` is used for statements where you want the affected-row count.

Loading the file is one call, and the driver adapter determines sync or async:

```python
import aiosql
import sqlite3

queries = aiosql.from_path("greetings.sql", "sqlite3")

with sqlite3.connect("greetings.db") as conn:
    user = queries.get_user_by_username(conn, username="willvaughn")
    for _, greeting in queries.get_all_greetings(conn):
        print(f"{greeting}, {user[2]}!")
```

Switch the adapter and the same file becomes async:

```python
import aiosql
import aiosqlite

queries = aiosql.from_path("greetings.sql", "aiosqlite")

async def main():
    async with aiosqlite.connect("greetings.db") as conn:
        user = await queries.get_user_by_username(conn, username="willvaughn")
        async for _, greeting in queries.get_all_greetings(conn):
            print(f"{greeting}, {user[2]}!")
```

**What it costs:** dynamic query shapes are awkward. If a screen has nine optional filters, you either write the variants as separate named queries or build SQL fragments — and the moment you interpolate a fragment, the safety properties stop being automatic. Returned rows are driver tuples, not typed objects, so you still write the mapping code yourself. And the `.sql` file must be shipped alongside your package (or loaded at import time), which is one more packaging detail to get right.

## Where Each One Breaks in Production

**1. Literal interpolation sneaks back in.** SQLAlchemy Core will bind `"pro"`, but `select(...).where(users.c.email == email)` is safe while `sqlalchemy.text(f"...")` is not. PyPika is safe only if you use parameter objects. aiosql is safe only if all values arrive as named parameters. One `text()` or one `get_sql()` with user data undoes the entire argument.

**2. Dialect features are not portable.** PyPika's `on_duplicate_key_update` only exists on `MySQLQuery`; `Query` renders ANSI-ish SQL. Core compiles per dialect but still requires you to choose the right construct (`insert().on_conflict_do_update()` is Postgres/SQLite, not MySQL). Decide which databases you actually support before you invest in builder-specific syntax.

**3. Row shapes are your problem in all three.** Core returns `Row` objects you index or unpack; PyPika returns nothing; aiosql returns driver tuples. If you need typed records, you are writing that layer — or using the ORM, which is a different trade-off covered in our [Python ORM comparison](../2026-07-01-python-orm-libraries-sqlalchemy-peewee-tortoise-ponyorm-sqlmodel/).

**4. Schema changes need a migration tool, not a builder.** None of these three manages migrations. Pair your builder with Alembic or an equivalent, as laid out in the [Python database migration library guide](../2026-07-03-python-database-migration-libraries-alembic-flask-migrate-django-yoyo/).

**5. Async is decided by the driver.** aiosql with `aiosqlite`/`asyncpg` and Core's `create_async_engine` both work, but the connection, transaction and pooling semantics belong to the driver. If you are building the service layer around it, the [Python async web framework comparison](../2026-08-10-python-async-web-frameworks-aiohttp-starlette-sanic/) covers which of these stacks pair well with which servers.

**6. Do not build SQL strings for identifiers from user input.** Table and column names cannot be bound parameters in any database. If a feature lets users pick a sort column, validate it against an allow-list before it reaches any builder — Core, PyPika and aiosql all accept a `Table`/identifier object built from whatever you pass.

## FAQ

**Is SQLAlchemy Core the same thing as the SQLAlchemy ORM?**
No. Core is the schema metadata, the SQL expression language and the engine/connection layer; the ORM is a mapping layer on top of it. You can use Core alone, use the ORM alone, or use the ORM and drop to Core for hot queries — they share the same `MetaData` and the same engine.

**Can PyPika execute a query for me?**
No, by design. `get_sql()` returns a string; you pass it to `psycopg`, `sqlite3`, a warehouse client or a query queue. If you want execution plus dialect compilation, that is SQLAlchemy Core's job.

**When should I use aiosql instead of an ORM?**
When your team already writes good SQL and wants to keep reviewing it as SQL. aiosql keeps the query in a `.sql` file with named parameters and a declared return shape, which is easier to audit than an ORM chain and easier to paste into a database console while debugging.

**Does aiosql work with async drivers?**
Yes. `aiosql.from_path("queries.sql", "aiosqlite")` and the `asyncpg` adapter produce awaitable query methods; the same `.sql` file works with a synchronous adapter like `sqlite3` or `psycopg` without changes.

**How do I stop SQLAlchemy Core from inlining my values?**
Do not pass `literal_binds` except when you are printing SQL for debugging. Normal execution binds parameters automatically, which is what you want; `compile_kwargs={"literal_binds": True}` is a display convenience, not a query path.

**Which one is fastest?**
PyPika does the least work (string building, no connection), so it wins any benchmark that excludes the database. Once you include the round trip, the builder is noise: driver, network and indexes dominate. Choose on correctness and maintainability, not on microseconds of Python time.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "SQLAlchemy Core vs PyPika vs aiosql in 2026: Which Python SQL Builder Should You Actually Use?",
  "description": "Comparison of three Python SQL builders without an ORM: SQLAlchemy Core's dialect-aware expression language, PyPika's string-only query builder with parameter objects, and aiosql's .sql-file code generator with async support.",
  "datePublished": "2026-12-19",
  "dateModified": "2026-12-19",
  "author": { "@type": "Organization", "name": "OpenSwap Guide" },
  "publisher": {
    "@type": "Organization",
    "name": "OpenSwap Guide",
    "logo": { "@type": "ImageObject", "url": "https://hopkdj.github.io/openswap-guide/logo.png" }
  }
}
</script>

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
