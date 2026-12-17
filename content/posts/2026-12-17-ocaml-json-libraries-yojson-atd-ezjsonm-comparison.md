---
title: "OCaml JSON in 2026: Yojson vs ATD vs Ezjsonm — Pick the Right One"
date: "2026-12-17"
tags: ["ocaml", "json", "libraries", "serialization"]
draft: false
description: "OCaml has three real answers to JSON: Yojson (hand-written decoders), ATD (schema-first code generation across languages) and Ezjsonm (a thin, script-friendly wrapper over Jsonm). Here is how they differ in type safety, dependency weight and maintenance, with real code from each repository."
---

# OCaml JSON in 2026: Yojson vs ATD vs Ezjsonm — Pick the Right One

Every OCaml service eventually hits the same wall: the language that catches a missing `match` case at compile time hands you JSON as an untyped tree of `` `Assoc `` and `` `String `` values, and suddenly your type system is on the honor system. The three libraries that solve this — **Yojson**, **ATD** and **Ezjsonm** — take almost opposite approaches to the same problem, and picking the wrong one costs you weeks of decoder boilerplate or a code generator you cannot debug.

Here is the state of all three as of December 2026, with current repository data and code taken from each project's own documentation.

## TL;DR: The 2026 Verdict

- **Building an OCaml service or CLI that reads JSON from an external API? → Yojson + `ppx_deriving_yojson`.** It is the de facto standard, parses JSON5, and one PPX line generates both directions of the converter.
- **Sharing a wire format between OCaml and TypeScript/Python/Java at the same time? → ATD.** One `.atd` schema emits serializers for OCaml, TypeScript, Python, Java, C++, Scala and D, and `atddiff` will tell you when a schema change breaks compatibility.
- **Writing a one-off script, a build helper, or a tool that reads a config blob? → Ezjsonm.** 50 lines of convenience over the streaming `Jsonm` decoder, zero ceremony, and you accept that a typo in a field name becomes a runtime exception.

If your team is small and the JSON is yours on both ends, Yojson is the default answer. ATD earns its setup cost the moment a second language touches the same payload.

## The Three Libraries Side by Side

| | **Yojson** | **ATD (atdgen)** | **Ezjsonm** |
|---|---|---|---|
| Latest release | **v1.4.1** | **v1.12.0** | **v1.3.0** |
| GitHub stars | **372** | **357** | **40** |
| Last commit | 2026-10-07 | 2026-10-23 | 2025-04-28 |
| Core idea | Untyped tree + PPX-derived converters | Schema-first code generation | Ergonomic wrapper over `Jsonm` |
| Type safety | Derived per type, checked at conversion | Generated from schema, validated | None — dynamic lookups |
| Code generation | Via `ppx_deriving_yojson` / `ppx_yojson_conv` | `atdgen`, `atdpy`, `atdts`, `atdj`, `atdcpp`, `atds`, `atdd` | None |
| Cross-language | No | **Yes — 8 targets** | No |
| Streaming parser | Separate (`jsonm`) | Separate (`jsonm`) | Built on `Jsonm` |
| JSON5 input | Yes | No | No |
| License | BSD-3-Clause | Custom text in repo (no SPDX file) | Custom text in repo (no SPDX file) |
| Install | `opam install yojson` | `opam install atdgen` | `opam install ezjsonm` |

The star counts are close between Yojson and ATD for a reason: they are complements more than competitors. ATD's own documentation recommends Yojson as the runtime representation for its generated OCaml code — `atdgen -j` emits converters that build and consume `Yojson.Safe.t`. In other words, choosing ATD does not remove Yojson from your dependency tree.

## Deciding in Ten Seconds

| Your situation | Use | Why |
|---|---|---|
| REST API client, types defined in OCaml | **Yojson** | One `[@@deriving yojson]` per type; no build step |
| Same JSON contract consumed by a TypeScript frontend | **ATD** | Single source of truth, `atdts` keeps both sides in sync |
| Large public schema you do not control | **ATD** | Optional vs nullable fields are explicit in the schema, and `atddiff` catches breaking changes |
| Throwaway script reading a config file | **Ezjsonm** | `Ezjsonm.from_channel` + `find`, done in one line |
| You need to parse a 500 MB JSON dump | **Jsonm** directly | All three materialize a tree; `Jsonm` streams |
| You want JSON5 (comments, trailing commas) | **Yojson** | `Yojson.Safe.from_string` accepts the JSON5 superset |

## Yojson: The Default That Everyone Already Has

Yojson parses JSON and JSON5 into a nested OCaml variant (`Yojson.Safe.t`), and its README example is the entire learning curve:

```ocaml
let json_string = {|
  {"number" : 42,
   "string" : "yes",
   "list": ["for", "sure", 42]}|}

let json = Yojson.Safe.from_string json_string
(* val json : Yojson.Safe.t *)

let () = Format.printf "Parsed to %a" Yojson.Safe.pp json
```

Working with the raw tree is where projects go wrong. Hand-written accessors such as `member`, `to_string` and `to_int` raise exceptions on a shape mismatch, so a typo in a field name survives until that field is read at runtime. The fix is to derive converters per type with `ppx_deriving_yojson`:

```ocaml
type endpoint = {
  host : string;
  port : int;
  tls : bool;
} [@@deriving yojson]

let load path =
  let json = Yojson.Safe.from_file path in
  endpoint_of_yojson json
```

`endpoint_of_yojson` returns a `(endpoint, string) result` — a parse failure gives you a message, not an exception, which is exactly what you want at a service boundary. The generated code recurses through every field, so adding a field to the record without a default is a compile error rather than a silent `None`.

Two practical notes on Yojson that its README buries:

1. **Use `Yojson.Safe`, not `Basic` or `Unsafe`.** The `Safe` module rejects malformed input and handles arbitrary-precision integers via the `Intlit` variant instead of silently overflowing; the older `Basic` and `Unsafe` variants exist for legacy code. Since version 2.0 the maintainers have consolidated around `Safe`.
2. **Very large integers are not `int`.** They arrive as `` `Intlit "123456789012345678901234567890" ``. If you decode into an `int` field, the generated converter will fail on values outside OCaml's 63-bit range; use `int64` or `string` for identifiers from third-party systems.

Yojson is maintained by volunteers under BSD-3-Clause, with the repository last touched in October 2026 and the 1.4.x line still shipping. For a JSON layer that sits in every service you own, the dependency footprint is small and the PPX ecosystem around it is the largest in OCaml.

## ATD: Schema First, Language Second

ATD (Adaptable Type Definitions) inverts the model: you write the schema once, then generate code for the languages that need it. A schema file looks like this:

```atd
type endpoint = {
  host : string;
  ?port : int option;
  ~tls : bool option;
}
```

The `?` and `~` prefixes are the part worth learning, because they encode two different kinds of "optional" that OCaml's type system alone cannot express in JSON:

- `?port : int option` — **missing or present**. Omit the field when it is `None`; accept a missing field when parsing.
- `~tls : bool option` — **nullable**. Always emit the field, writing `null` for `None`.

Mixing these up is the single most common source of interop bugs with third-party APIs, and ATD forcing you to write one or the other is the main reason teams adopt it.

Generation is a two-step build command:

```bash
opam install atdgen
atdgen -t api.atd        # OCaml type definitions -> api_t.ml / api_t.mli
atdgen -j -j-std api.atd # JSON converters (Yojson-compatible) -> api_j.ml
```

You then call generated entry points that follow the module naming convention:

```ocaml
let cfg = Api_j.endpoint_of_string body in
let out = Api_j.string_of_endpoint cfg in
```

The payoff is the target list. The same `.atd` file drives `atdts` for TypeScript, `atdpy` for Python, `atdj` for Java, `atdcpp` and `atdd`, plus `atds` for Scala. `atdml` (a modern OCaml backend) is listed in the README as coming soon, with `atdgen` covering OCaml and Melange today. Two extra tools matter in a monorepo:

- `atdcat -jsonschema api.atd` exports JSON Schema, useful for validating fixtures in CI.
- `atddiff old.atd new.atd` reports incompatibilities between two revisions of a schema — a cheap, deterministic contract check to run in a pull request job.

The trade-off is honest: ATD is a code generator with a schema language of its own, and debugging the generated `.ml` files is not pleasant if you skip a step in the build. Its license is a custom text rather than a standard SPDX-identified file, so check the repository license before adopting it in a corporate setting.

## Ezjsonm: Convenience Wrapped Around Jsonm

Ezjsonm describes itself as "an easy interface on top of the Jsonm library" — a version that goes to and from plain strings and drops the signal-based API for the common case. The README example, run against a downloaded JSON file:

```ocaml
# #require "ezjsonm";;
# let json = Ezjsonm.from_channel (open_in "4.json");;
# Ezjsonm.(get_string (find json ["codes"; "418"; "summary"]));;
- : string = "I'm a teapot"
```

That `find json ["codes"; "418"; "summary"]` path lookup is why the library exists: for scripts that need to pull three fields out of a payload, writing a variant match over `` `Assoc `` is noise. The value type is a polymorphic variant (`` `String ``, `` `Assoc ``, `` `List ``, `` `Float ``, `` `Bool ``, `` `Null ``), and `Ezjsonm.to_string` re-serializes it:

```ocaml
let payload =
  `Assoc [
    ("host", `String "localhost");
    ("port", `Int 5432);
    ("tls", `Bool false);
  ]
in
Ezjsonm.to_string payload
```

The convenience has a price. `get_string` and friends are partial functions: a missing key or a wrong type raises rather than returning a result, so this library belongs in scripts and build helpers, not at your API boundary. Version 1.3.0, released in 2025, is the current line; with 40 stars and no commits since April 2025, treat it as stable-but-quiet. It is, however, still the shortest path from A to B when "B" is a number printed to a terminal.

## Pitfalls Nobody Puts in the README

- **Do not build `Yojson.Safe.t` by hand in application code.** Constructing `` `Assoc`` lists manually is how null-handling diverges between the encoding path and the decoding path. Derive converters and let the PPX own both directions.
- **`Intlit` will bite you on 64-bit identifiers.** Snowflake IDs, Discord IDs and large business keys do not fit in an OCaml `int`. Decode them as `string` or `int64`, never `int`.
- **ATD's optional-vs-nullable distinction must match the remote schema exactly.** If a server omits a `null`-able field and your schema says `~field`, parsing fails; if the server sends `null` for a `?field`, parsing can fail too. Write one test fixture per field shape.
- **Round-trip tests catch more than unit tests.** For any derived converter, assert `endpoint_of_yojson (Yojson.Safe.from_string (Yojson.Safe.to_string x)) = Ok x` over a few generated bodies. This single property catches most schema drift.
- **Streaming is a separate library, not a flag.** `Jsonm` decodes JSON as a sequence of items instead of materializing a tree; if your process dies on a 300 MB document, none of the three libraries is the fix — reach for `Jsonm` (Yojson's README lists it as the streaming alternative).
- **JSON5 acceptance can hide broken fixtures.** Yojson parsing comments and trailing commas means a test fixture that is invalid JSON can still pass. If a payload comes from a third party, validate it with a strict parser in CI.

## FAQ

**Which JSON library should a new OCaml project use in 2026?**
Use Yojson with `ppx_deriving_yojson` unless a schema is shared with a non-OCaml service. It has the largest ecosystem, handles JSON5, and the derived converters return results instead of raising. Reach for ATD when a second language consumes the same contract.

**Does ATD replace Yojson?**
No. The OCaml backend of ATD generates converters that produce and consume `Yojson.Safe.t`, so Yojson remains a runtime dependency. ATD replaces your hand-written decoders and your schema documentation, not the JSON representation.

**Is Ezjsonm fast enough for production services?**
Speed is not the issue for typical payloads — the issue is its API. Lookups return values directly and raise exceptions on mismatch, so every field read is an unchecked assumption. That is acceptable in scripts and tooling; use derived converters at a boundary you do not control.

**How do I parse a JSON file too large to fit in memory?**
Use `Jsonm` directly, which decodes incrementally as a sequence of items. Yojson, ATD's generated converters and Ezjsonm all build an in-memory tree, so their memory use scales with the document size.

**Can I read Go-like snake_case or camelCase fields without renaming my record fields?**
With `ppx_deriving_yojson`, add an attribute per field (`[@key "snake_case"]`), or with Jane Street's `ppx_yojson_conv` use its naming conventions. ATD handles the same problem at the schema level, where you can annotate each field with a JSON name, which is cleaner when several languages read the same payload.

**What is the license risk with ATD and Ezjsonm?**
Both ship custom license text rather than an SPDX-identified standard file, so automated license scanners report them as "other". Read the actual `LICENSE` before shipping in a company with policy on dependencies; Yojson (BSD-3-Clause) has no such ambiguity.

## Where This Fits in a Real OCaml Stack

JSON is one layer of a service, and the surrounding choices constrain it. If you generate CLI entry points with Cmdliner or Core.Command, the pattern in our [OCaml CLI framework comparison](../2026-11-15-ocaml-cli-frameworks-cmdliner-arg-core-command/) pairs naturally with a Yojson config loader. On the network side, the HTTP clients covered in [OCaml HTTP clients: Cohttp, Ezcurl, Piaf and OCurl](../2026-12-06-ocaml-http-clients-cohttp-ezcurl-piaf-ocurl/) each hand you a response body as bytes, which is exactly the input Yojson or ATD expects. And if you also maintain a Haskell service, the same trade-offs reappear there — see [Haskell serialization libraries](../2026-10-25-haskell-serialization-aeson-cassava-cborg-serialise/) for the parallel story with Aeson, Cassava and CBOR.

The short version: **Yojson is the safe default, ATD is the multi-language contract tool, Ezjsonm is a scripting convenience.** Picking ATD when you only speak OCaml adds a build step for nothing; picking Ezjsonm for an API boundary trades compile-time safety for a one-line lookup, and you will pay for that trade at 3 a.m. when a field arrives as `null` instead of being absent.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "OCaml JSON in 2026: Yojson vs ATD vs Ezjsonm — Pick the Right One",
  "description": "A practical comparison of the three OCaml JSON libraries: Yojson with derived converters, ATD's schema-first code generation across eight languages, and Ezjsonm's script-friendly wrapper over Jsonm.",
  "datePublished": "2026-12-17",
  "dateModified": "2026-12-17",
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
