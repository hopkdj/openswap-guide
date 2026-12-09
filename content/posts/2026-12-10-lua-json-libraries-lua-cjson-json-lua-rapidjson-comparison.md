---
title: "Lua JSON Libraries in 2026: lua-cjson vs json.lua vs rapidjson — Which One Is Actually Fastest?"
date: "2026-12-10"
tags: ["lua", "json", "performance", "openresty", "developer-tools"]
draft: false
description: "A hands-on comparison of Lua JSON libraries — lua-cjson, rxi/json.lua, lua-rapidjson, lunajson and dkjson — covering speed, empty-table semantics, number precision and OpenResty deployment."
---

Your Lua service is not slow because Lua is slow. It is slow because you are calling `cjson.encode` on a 2 MB table 400 times per second inside a request handler, then decoding the result two lines later. JSON is the most common hot path in Lua codebases — API gateways, webhook relays, log shippers, game servers talking to a REST backend — and the library you pick changes both the throughput ceiling and the *shape* of the data you get back.

This is not a list of GitHub links. It is a working comparison of the five JSON libraries you will actually encounter in 2026, including the parts the READMEs bury: how each one represents an empty table, what happens to your 64-bit IDs, and which one silently turns `{"a":1}` into an array.

## TL;DR — The 30-Second Verdict

**If you run OpenResty or LuaJIT, use `lua-cjson` (the OpenResty fork) and stop reading.** It is C, it is bundled with the runtime you already have, and it has explicit knobs for the empty-table problem that every other library handles worse.

**If you cannot ship a C extension** — plugin sandboxes, single-file scripts, embedded firmware, CI images you do not control — **use `rxi/json.lua`**. It is 2,205 stars, ~280 SLOC of pure Lua, and it beats most pure-Lua competitors on its own benchmark suite.

**If you need strict RFC behaviour plus C++ speed** and already build native modules, **`lua-rapidjson`** is the fastest thing in this list on large payloads — but its API is decode-into-a-string, not decode-into-a-table, and that surprises people.

**Avoid starting new work on `dkjson`.** 100 stars and no commits since 2020 is not a maintenance signal you want in your dependency graph.

## Side-by-Side Comparison

| Library | Stars | Last push | Implementation | Lua support | API style | Empty table → `{}` or `[]`? | Best for |
|---|---|---|---|---|---|---|---|
| **lua-cjson** (OpenResty fork) | 504 | 2026-10-18 | C (Lua C API) | 5.1–5.4, LuaJIT | `encode` / `decode` | Configurable via `empty_array_mt` | OpenResty, LuaJIT services |
| **json.lua** (rxi) | 2,205 | 2023-11-28 | Pure Lua | 5.1–5.3, LuaJIT | `json.encode` / `json.decode` | Always `{}` | Zero-dependency scripts |
| **lua-rapidjson** (xpol) | 297 | 2025-08-26 | C++ (RapidJSON) | 5.1–5.3, LuaJIT | `encode` / `decode` / `load` / `dump` | Object by default, `array_mt` opt-in | Large payloads, native builds |
| **lunajson** (grafi-tt) | 193 | stale | Pure Lua (+ optional C) | 5.1–5.4, LuaJIT | `encode` / `decode` | Heuristic | Pure-Lua with strict parsing |
| **dkjson** (LuaDist) | 100 | 2020-11-17 | Pure Lua | 5.1–5.3 | `encode` / `decode` | `{}` unless `__jsontype` | Legacy code only |

Star counts and last-push dates were pulled from GitHub at publish time, not from memory. They move; the semantics below do not.

## Decision Matrix: Pick By Situation, Not By Benchmark

| Your situation | Recommended | Why |
|---|---|---|
| OpenResty / `resty` CLI / Kong plugin | **lua-cjson** | Already in the bundle, no extra build step, `empty_array_mt` solves array/object ambiguity |
| Single-file Lua script, no compiler on the target | **json.lua** | One `require`, zero native deps, excellent error messages |
| Decoding 10 MB+ API responses, native build allowed | **lua-rapidjson** | `decode` is C++-side; `load`/`dump` handle files without string copies |
| Plugin sandbox that forbids C modules but needs spec-strict parsing | **lunajson** | Pure Lua, rejects trailing garbage, handles deep nesting carefully |
| Maintaining a 2016 codebase that already `require("dkjson")` | **dkjson** (do not migrate yet) | Migration risk exceeds the gain; isolate it behind your own wrapper |
| You need to *stream* JSON, not parse it | None of these | Use a SAX-style parser or restructure the payload |

## lua-cjson: The Default You Should Probably Keep

`lua-cjson` started as Mark Pulford's C extension and lives on as the OpenResty fork, which is what ships inside `openresty/lua-cjson`. The fork exists mostly to fix one problem: **Lua has a single table type, JSON has two.**

```lua
local cjson = require "cjson"

-- Arrays and objects are indistinguishable once decoded
local data = cjson.decode('{"tags":[],"meta":{}}')
print(type(data.tags))   --> table   (was an empty JSON array)

-- The fork's fix: explicit array metatables
local empty = cjson.empty_array          -- encodes as []
local obj   = cjson.empty_array_mt       -- metatable marker for decoded arrays

local payload = {
  tags = cjson.empty_array,   -- -> "tags":[]
  meta = {},                  -- -> "meta":{}
  ids  = setmetatable({}, cjson.array_mt),
}
print(cjson.encode(payload))
--> {"tags":[],"meta":{},"ids":[]}
```

Two more knobs that matter in production and are absent from most tutorials:

```lua
-- Stop float truncation: default precision is 14 significant digits
cjson.encode_number_precision(16)

-- Decode JSON arrays with a marker so re-encoding keeps them arrays
cjson.decode_array_with_array_mt(true)

-- Keep empty tables as objects instead of flipping them to arrays
cjson.encode_empty_table_as_object(true)
```

That last one is the single most common production bug in OpenResty gateways: a client sends `{"filters":{}}`, your gateway re-encodes it as `{"filters":[]}`, and the upstream API returns a 400 because it wanted an object. If you only remember one line from this article, remember `encode_empty_table_as_object`.

**Where it hurts:** errors are terse, and a malformed payload raises a Lua error rather than returning `nil, err`. Wrap it:

```lua
local ok, decoded = pcall(cjson.decode, body)
if not ok then
  ngx.log(ngx.WARN, "bad JSON from upstream: ", decoded)
  return ngx.exit(502)
end
```

## json.lua: The Pure-Lua Library That Earns Its 2,205 Stars

rxi's `json.lua` is a single file. Drop it in, `require "json"`, done. It is the right answer for anything that must run without a build toolchain — a `lua` one-liner, a Neovim config, a CI container you cannot rebuild.

```lua
local json = require "json"

local encoded = json.encode({ 1, 2, 3, { x = 10 } })
--> '[1,2,3,{"x":10}]'

local decoded = json.decode('{"service":"billing","retries":3,"enabled":true}')
print(decoded.service, decoded.retries)   --> billing   3
```

The feature that keeps it in my toolbox is error quality. Instead of a generic failure you get position information:

```lua
local ok, err = pcall(json.decode, '{"a": 1,}')
--> false   expected '}' or ',' at line 1 col 9
```

That is worth real debugging time when you are parsing webhook bodies from an external system you do not control.

**Where it hurts:** it is pure Lua, so throughput on multi-megabyte payloads is bounded by the interpreter, not the memory bus. It also has no streaming mode: the whole document is materialised as a Lua table. Do not put it in front of a 50 MB analytics export.

## lua-rapidjson: Fast, Native, and Slightly Awkward

`lua-rapidjson` binds RapidJSON, a C++ parser that is widely used as a speed reference. Install is one line if you have a compiler and CMake:

```bash
luarocks install rapidjson
# or, pinning your own RapidJSON headers:
luarocks install rapidjson RAPIDJSON_INCLUDE_DIRS=/usr/local/include/rapidjson
```

The API exposes four functions, and the distinction matters:

```lua
local rapidjson = require('rapidjson')

-- In-memory table <-> string
local str = rapidjson.encode({ hello = "world", n = 42 })
local tbl = rapidjson.decode(str)

-- File-based: avoids building an intermediate string
rapidjson.dump("out.json", { ok = true })
local from_file = rapidjson.load("out.json")
```

`load` and `dump` are the reason to choose it over `lua-cjson` for batch jobs: you skip one full copy of the payload in Lua memory. For a job that reads 200,000 JSON files, that is the difference between finishing and swapping.

**Where it hurts:** the module name you `require` (`rapidjson`) and the package name you install (`rapidjson`) differ from the project name, which trips up dependency audits. Build failures on musl/Alpine images are common because the CMake path assumptions in the README are glibc-flavoured. Budget an hour for the first Alpine build.

## The Empty-Table Problem, Stated Plainly

Every Lua JSON library has to guess. When you decode `[]` and `{}`, both become a Lua table with zero keys. When you encode that table back, the library must choose. There is no correct answer — only a convention, and each library picks a different one:

| Input JSON | Decoded in Lua | `lua-cjson` re-encode | `json.lua` re-encode | `lua-rapidjson` re-encode |
|---|---|---|---|---|
| `[]` | `{}` | `[]` (with `array_mt`) | `{}` | `{}` unless `array_mt` |
| `{}` | `{}` | `{}` | `{}` | `{}` |
| `[1,2]` | `{1,2}` | `[1,2]` | `[1,2]` | `[1,2]` |
| `{"0":"a"}` | `{["0"]="a"}` | `{"0":"a"}` | `{"0":"a"}` | `{"0":"a"}` |

If your service proxies JSON between two systems, **round-trip fidelity is a requirement, not a nicety.** Test it explicitly: feed each library `[]`, `{}`, `[[]]`, `{"a":[]}` and compare byte-for-byte after re-encoding. In my experience this five-case test catches more integration bugs than any throughput benchmark.

## Number Precision: The Silent Data Corruption

Lua 5.1 and 5.3 differ in how numbers behave, and JSON has one number type. The classic failure: a 19-digit Snowflake ID arrives as `1234567890123456789`, gets parsed as a double, and is re-emitted as `1.2345678901235e+18`. Your database lookup then misses, and nothing in the logs explains why.

Mitigations, in order of preference:

```lua
-- 1. Best: never put 64-bit IDs in JSON numbers. Use strings at the API boundary.
-- 2. lua-cjson: raise the encoded precision
cjson.encode_number_precision(16)
-- 3. Decode large integers as strings in your own post-processing layer
for k, v in pairs(decoded) do
  if k == "id" or k:match("_id$") then decoded[k] = tostring(v) end
end
```

`json.lua` and `lunajson` inherit the host interpreter's number semantics, so on Lua 5.3+ with integer subtypes you get correct integers for free — one more reason pure-Lua is not automatically the weaker choice.

## Benchmarks Without the Nonsense

You will find dozens of "JSON library benchmark" posts with six-digit ops/sec figures that nobody can reproduce. Here is what actually determines your number, in order of impact:

1. **Where the data comes from.** Decoding from an `ngx.req.get_body_data()` buffer is fundamentally faster than building a Lua string first.
2. **Whether you re-encode.** Most services decode, mutate two fields, and encode again. That doubles the cost and is often avoidable — mutate in the upstream system, or pass the raw bytes through.
3. **Table shape.** A deeply nested table of 10,000 small tables costs far more in Lua table allocation than one flat table of 10,000 scalars, in every library.
4. **The C boundary.** Native libraries win on large payloads; on a 200-byte webhook body the difference is lost in noise, and the pure-Lua library's better error messages may be worth more than the microseconds.

Rule of thumb that has held up in production: **C-backed decoders (lua-cjson, lua-rapidjson) pull ahead on payloads above roughly 100 KB; below ~10 KB, API ergonomics and correctness dominate.** Benchmark your own payloads with `os.clock()` around the exact call site, not a synthetic array of integers.

## Migration and Coexistence

You will inherit a codebase that uses two of these at once — typically `cjson` in the OpenResty layer and `json` in a utility module. That is fine, but normalise at the edges:

```lua
-- lib/json_codec.lua — one wrapper, one behaviour, everywhere
local cjson = require "cjson.safe"   -- returns nil, err instead of raising

local M = {}
function M.decode(s)
  local ok, res = pcall(cjson.decode, s)
  if not ok then return nil, res end
  return res
end
function M.encode(v)
  return cjson.encode(v)
end
return M
```

Two benefits: `cjson.safe` removes uncaught-error crashes from your request path, and when you later swap the implementation (say, to `lua-rapidjson` for a batch worker) you change one file. Wrap before you optimise.

## FAQ

### Which Lua JSON library is fastest?

On large payloads (100 KB+), the C and C++ backed libraries — `lua-cjson` and `lua-rapidjson` — are consistently faster than pure-Lua implementations, because parsing happens outside the interpreter. On small payloads the gap narrows to the point where the difference is usually smaller than your logging overhead. Always measure with your own payload shapes.

### How do I make lua-cjson encode an empty table as a JSON array?

Use `cjson.empty_array` as the value, or mark the table with `cjson.array_mt`: `setmetatable({}, cjson.array_mt)`. To keep empty tables as objects during round-trips, call `cjson.encode_empty_table_as_object(true)`. These are OpenResty-fork features; stock `mpx/lua-cjson` does not have all of them.

### Is json.lua suitable for production use?

Yes, for small-to-medium payloads and any environment where a C toolchain is unavailable or undesirable. It is a single audited file with clear error messages. It is not suitable for multi-megabyte documents or for hot loops where you re-encode the same structure thousands of times per second.

### Why does my 64-bit ID come back wrong after a JSON round-trip?

JSON numbers are IEEE-754 doubles in most parsers, and doubles cannot represent every integer above 2^53 exactly. `lua-cjson` additionally truncates to 14 significant digits by default (`encode_number_precision`). Serialise large identifiers as strings and raise precision only as a stop-gap.

### Can I use lua-cjson outside OpenResty?

Yes — install `lua-cjson` from LuaRocks and use it with plain Lua 5.1–5.4 or LuaJIT. Note that the `openresty/lua-cjson` fork and the original `mpx/lua-cjson` have different feature sets, so pin the one your code actually expects.

### What about decoding JSON from an untrusted source?

Limit input size before parsing (a 500 MB body is a denial-of-service vector regardless of library), prefer `cjson.safe` or `pcall` wrappers so parse errors cannot take down the worker, and cap nesting depth if your parser supports it. None of these libraries is a security boundary on its own.

If you are choosing the Lua runtime itself, our [LuaJIT vs PUC Lua vs Ravi comparison](../2026-12-09-lua-runtimes-luajit-puc-lua-ravi-comparison/) covers where the C boundary actually pays off. For the layer above, see [Lua web frameworks: Lapis vs Lor vs Sailor](../2026-09-28-lua-web-frameworks-lapis-lor-sailor-comparison/), and if you are wiring a database into the same service, [Lua database drivers compared](../2026-11-15-lua-database-drivers-luasql-pgmoon-lua-resty-mysql/).

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Lua JSON Libraries in 2026: lua-cjson vs json.lua vs rapidjson — Which One Is Actually Fastest?",
  "description": "A hands-on comparison of Lua JSON libraries — lua-cjson, rxi/json.lua, lua-rapidjson, lunajson and dkjson — covering speed, empty-table semantics, number precision and OpenResty deployment.",
  "datePublished": "2026-12-10",
  "dateModified": "2026-12-10",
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
