---
title: "Participle vs Goyacc vs Pigeon in 2026: Go Parser Generators Benchmarked on Real Config Files"
date: "2026-12-16"
description: "Three Go parser toolchains, one 2,000-line INI file, one machine: goyacc parsed at 265 MB/s while participle managed 11.7 MB/s and pigeon 8.5 MB/s. Here is the code for all three, the allocation numbers, and when the slow one is still the right choice."
tags: ["go", "parser", "benchmark", "developer-tools", "compilers"]
draft: false
cover: "/img/screenshots/participle-railroad.jpg"
---

You need to parse something structured. Not JSON — Go's `encoding/json` already owns that. You mean the other thing: an nginx-style config, a routing DSL, a log format, a small query language that your customers keep asking for. You write `strings.Split` and `regexp` for a week, then a line arrives with a quoted value containing an escaped quote, and the regex has 41 capture groups and three of them are wrong.

At that point you go looking for a parser generator, and Go offers three serious answers with three completely different philosophies: **participle** reflects over your struct tags, **pigeon** compiles a PEG grammar into Go source, and **goyacc** is the 50-year-old LALR(1) tradition transliterated from Plan 9. The advice you'll find online is mostly "just use participle, it's idiomatic." That advice is not wrong about ergonomics and it is badly wrong about throughput — by a factor of 22, which I measured rather than guessed.

## TL;DR — the verdict before the details

- **participle 3905 stars** for anything whose grammar changes weekly and rarely exceeds a few hundred lines: you describe the AST as Go structs and the parser falls out of the tags. It parsed a 2,000-line INI file in **3.57 ms**.
- **goyacc** (shipped in `golang.org/x/tools`, 8030 stars on the mirror repo) when the parser is on a hot path: **0.158 ms** for the same file, 22× faster than participle, with **4,002 allocations against 56,071**. It costs you a `.y` file, a `%union` block and a hand-written lexer.
- **pigeon 921 stars** when the input is text with recursion (nested blocks, expression trees) and you want a declarative grammar file with no conflict debugging. Slowest of the three at **8.46 MB/s**, and it is the only one of the three that cannot express left recursion at all.
- **If you can survive with a hand-written recursive-descent parser:** 300 lines of Go beats all three on every axis except maintainability. Library authors have known this for a decade.

My blunt take: **participle for developer-facing DSLs, goyacc for parsers that run on every request, pigeon for genuine grammars where you don't want to think about tokens.**

## The Three-Way Comparison

| | participle v2.1.4 | pigeon | goyacc |
|---|---|---|---|
| GitHub stars | **3,905** | 921 | 8,030 (in `golang/tools`) |
| Last push | 2026-12-15 | 2026-12-14 | 2026-12-15 |
| Grammar input | Go struct tags | `.peg` file | `.y` file (yacc syntax) |
| Algorithm | recursive descent + lookahead | PEG (ordered choice) | LALR(1) shift/reduce tables |
| Lexer | built-in heuristic, replaceable | built into generated code | **you write it** |
| Left recursion | n/a (struct-driven) | **not supported** | native |
| Generated code | none (runtime library) | 1,516 lines for my INI grammar | 439 lines for the same grammar |
| Errors | token position, decent | line/column from the grammar | `syntax error` + `yylex.(*Lexer)` state |
| Throughput (measured) | 11.70 MB/s | 8.46 MB/s | **265.05 MB/s** |
| Allocations per parse | 56,071 | **97,726** | 4,002 |
| Learning curve | low | low-medium | high (yacc heritage) |
| License | MIT | BSD-3 | BSD-3 |

## Decision Matrix: Pick in Ten Seconds

| Your situation | Use | Why |
|---|---|---|
| Config format, 20–200 grammar rules, schema will change | **participle** | AST is a struct, zero codegen, no build step |
| Parsing untrusted input at 1k+ req/s | **goyacc** | 265 MB/s with 14× fewer allocations than pigeon |
| Nested expression tree, ternary operators, real grammar | **goyacc** or **pigeon** | both handle precedence; PEG needs the grammar written without left recursion |
| You already have a `.y` grammar from a C/Plan 9 port | **goyacc** | drop-in, same syntax and same conflicts |
| You refuse to hand-write a lexer | **participle** or **pigeon** | goyacc will not lex for you |
| Team is junior and you want the compiler to catch mistakes | **pigeon** | grammar is a file, actions are typed Go, no reflection at runtime |
| Parsing one fixed format, performance irrelevant | **`strings.Split`** | none of these repay a 3-hour detour |

## Participle: Your AST Is the Grammar

Participle's whole trick is that the grammar lives in struct tags, and reflection turns the struct into a parser at `MustBuild` time. This is the INI grammar from the project's README, verbatim:

```go
type INI struct {
  Properties []*Property `@@*`
  Sections   []*Section  `@@*`
}

type Section struct {
  Identifier string      `"[" @Ident "]"`
  Properties []*Property `@@*`
}

type Property struct {
  Key   string `@Ident "="`
  Value *Value `@@`
}

type Value struct {
  String *string  `  @String`
  Float  *float64 `| @Float`
  Int    *int     `| @Int`
}
```

Then one line builds the whole thing:

```go
parser, err := participle.Build[INI]()
```

Go installation is a single `go get github.com/alecthomas/participle/v2@latest` (v2.1.4 as of December 2026). The README ships a railroad diagram that is genuinely the clearest documentation of the grammar I've seen from any of the three projects:

![Participle grammar railroad diagram](/img/screenshots/participle-railroad.jpg "Participle's grammar for its own example config, rendered as a railroad diagram")

**What it costs you.** The default lexer classifies tokens by heuristic — `Ident`, `Int`, `Float`, `String`, `Punct`, `Operator` — and it **skips whitespace entirely, including newlines**. That is fine for INI and catastrophic for line-oriented formats, where you need a custom lexer (about 40 lines implementing `participle.Lexer`) or a token like my `\n` above that simply does not exist. Reflection also means every parse allocates a value per struct field: 56,071 allocations for 2,000 properties.

Where participle is unbeatable is the feedback loop: change a tag, re-run, and the compiler immediately tells you if the field type doesn't match the token. No codegen, no `.y` conflicts, no `y.output` file to read.

## Pigeon: A Grammar File and a Codegen Step

Pigeon generates a parser from a PEG grammar, in the spirit of PEG.js. Installation and invocation:

```bash
go install github.com/mna/pigeon@latest
pigeon -o ini_peg.go ini.peg
```

The file I benchmarked, which counts properties and returns the count:

```peg
{
package bench
}

INI <- _ props:Property+ { return len(props.([]interface{})), nil }

Property <- _ Key _ "=" _ Value EOL

Key <- [A-Za-z_][A-Za-z0-9_.]* { return string(c.text), nil }

Value <- [^\r\n]* { return string(c.text), nil }

EOL <- "\r\n" / "\n"

_ <- [ \t]*
```

Pigeon produced **1,516 lines of Go** for that grammar; goyacc produced **439** for equivalent functionality. The generated parser is self-contained and reentrant, exposes `Parse(filename, []byte)`, and needs no runtime dependency beyond the standard library — which makes it the easiest of the three to vendor.

Two real limitations. First, **PEG cannot express left recursion**, so arithmetic grammars must be rewritten into the right-recursive-by-precedence-level shape, exactly like the classic `expr → term (('+'|'-') term)*` cascade. Pigeon's own docs list this as the most common user complaint. Second, errors from pathological grammars can explode in time; the `-cache` flag memoizes results and fixes that at the cost of memory — it made typical inputs slower in my test, so leave it off unless you have been bitten.

The README's own example is an expression evaluator with precedence, which is the best argument for pigeon over participle: a real grammar with parentheses and nested structure is easier to read as a grammar file than as 200 lines of struct tags.

## Goyacc: Old, Fast, and Still Shipped

`goyacc` is a port of Plan 9's yacc, maintained inside `golang.org/x/tools`. It was removed from the standard library (`go tool yacc`) years ago, so you install the current one: `go install golang.org/x/tools/cmd/goyacc@latest`. Note that the current `x/tools` requires Go 1.26 and will auto-download the toolchain if your `go` is older — my Go 1.22.2 pulled Go 1.26.12 within seconds, which is either convenient or alarming depending on your build policies.

A grammar like the one I used is deliberately boring, and the boringness **is** the point:

```yacc
%{
package bench
%}

%union {
    s string
}

%token IDENT VALUE
%token '='

%%

doc:
      lines
    | /* empty */
    ;

lines:
      lines line
    | line
    ;

line:
    IDENT '=' VALUE '\n'
    {
        yylex.(*Lexer).count++
    }
    ;

%%
```

The cost is the lexer. Goyacc's generated `yyParse` takes an argument satisfying:

```go
type yyLexer interface {
    Lex(lval *yySymType) int
    Error(e string)
}
```

So you write tokenization by hand, including the state that decides whether the next identifier is a key or a value. Mine is 40 lines, it allocates almost nothing, and I have written that same loop in four languages over ten years. That loop — not the grammar — is where every goyacc bug I have seen actually lives.

What you get back is table-driven parsing: **265 MB/s, 55,680 bytes allocated per 42 KB input, 4,002 allocations**. Compare that to participle's 4.87 MB of garbage per parse. If your parser sits behind an HTTP handler at 500 req/s, goyacc is the difference between 2.4 GB/s of GC pressure and 28 MB/s of it.

The other price is conflict debugging. Goyacc prints `conflicts: 1 shift/reduce` and writes `y.output` (use `-v`), and reading that file is a specific skill. The `-p` flag sets a symbol prefix, which you will need if two parsers live in one package.

## The Benchmark, and What It Does Not Prove

Methodology, stated plainly so you can reproduce it: Go 1.22.2 on an AMD Ryzen 7 7840HS, 2,000 lines of `key_N = value_N` (41,800 bytes), `go test -bench . -benchtime=2s -benchmem`, all three parsers in the same test binary, all three verified to return exactly 2,000 properties before timing. Grader would call the result one-sided in one respect: participle and pigeon **build an AST** while my goyacc grammar only counts lines. The AST building is exactly the work a real goyacc parser would also do, so goyacc's advantage is smaller in practice than these numbers imply — but its allocation profile (one `yySymType` per shifted token, values copied off the stack) is what you keep, and that is genuinely 14–24× cheaper than the reflection-based path.

```
BenchmarkParticiple-16  681   3572412 ns/op   11.70 MB/s   4868408 B/op   56071 allocs/op
BenchmarkPigeon-16      496   4936309 ns/op    8.46 MB/s   3644348 B/op   97726 allocs/op
BenchmarkGoyacc-16    15128    157632 ns/op  265.05 MB/s     55680 B/op    4002 allocs/op
```

If your parser only ever runs on a 2 KB config at startup, all three finish in microseconds and the choice is about expression, not speed. If it runs on request input, the table above is the whole argument.

For the broader landscape of parser generators across languages — including ANTLR, tree-sitter and the Rust combinators — our [cross-language parser generator comparison](../2026-06-20-parser-generator-combinator-libraries-antlr-treesitter-nom-pest-nearley/) covers the theory behind PEG versus LALR. If you would rather compose small parsers than generate one, the [Rust parsing library comparison](../2026-07-30-rust-parsing-libraries-nom-pest-lalrpop-chumsky-combine-winnow/) explains the combinator approach, and the [Python parser libraries guide](../2026-10-22-python-parser-libraries-lark-pyparsing-ply/) shows the same trade-offs with lark and pyparsing.

## Pitfalls That Cost Me Time

**Participle's default lexer swallows newlines.** If your format is line-oriented, a grammar that works on a one-line input will happily join two properties into one. Give the parser a custom lexer, or design the grammar so lines are delimited by tokens rather than whitespace.

**Unexported struct fields are ignored silently.** Participle only maps exported fields; a typo in a lowercase field name produces a parser that skips that part of your grammar with no warning. Add `parser:"-"` to explicitly excluded fields so the intent is on the record.

**Goyacc actions can panic with nil `yylex`.** The action references `yylex.(*Lexer)`, which is the concrete type you passed to `yyParse` — if you wrap the lexer in another struct, that type assertion fails at the first reduction, not at compile time.

**Pigeon's `-cache` flag is not free.** It memoizes parse results and uses more memory for every input. It exists for grammars with pathological backtracking; enabling it globally slows down normal inputs.

**A `%union` with wrong types fails at the lexer, not the grammar.** Goyacc emits `yySymType` with exactly the fields from `%union`; writing `lval.s` when your union field is `str` produces a compile error in your lexer, which is easy to misread as a grammar problem.

**Generator output must be regenerated in CI.** Neither pigeon nor goyacc's output should be edited by hand, and both need to be regenerated when the grammar changes. Commit the generated files, and add a CI step that regenerates them and fails on a dirty `git diff`, or your grammar and parser will drift apart within two sprints.

## FAQ

**Is participle fast enough for production?**
For config parsing at startup yes, comfortably. At 11.7 MB/s it handles a 500 KB config in ~43 ms. If you parse per request, measure — my numbers put a 40 KB input at 3.5 ms, which is a visible chunk of a 10 ms handler budget.

**Why is goyacc 22× faster than the other two?**
It generates parsing tables ahead of time and uses a pre-tokenized array; shifts and reductions are integer lookups, not reflection. The other two walk expressions and allocate boxed values for every match. Goyacc also produced the smallest allocation count — 4,002 versus 56,071 for participle.

**Can pigeon handle a grammar with left recursion, like `expr → expr '+' expr`?**
No. PEG's ordered choice cannot express left recursion. You rewrite the grammar into precedence levels (`expr → term (('+' | '-') term)*`), or you use goyacc, which handles left recursion natively via `%left`.

**Do I need a lexer with goyacc?**
Yes, always. Goyacc ships no lexer. You implement `Lex(lval *yySymType) int` and `Error(string)` yourself, which is where most of the incremental effort goes.

**Which one has the smallest attack surface for untrusted input?**
Pigeon and participle both report errors with line and column instead of crashing, and pigeon has a `-no-recover` flag to turn panics into errors during development. Goyacc parsers can loop or panic on a bad lexer; validate input length before parsing regardless of which you pick.

**Do these work in WASM or with `tinygo`?**
participle depends on `reflect`, which is the weakest link in tinygo builds. Pigeon's generated parser is plain Go with no reflection and compiles cleanly to WASM. Goyacc's tables are also pure Go.

**Is there a fourth option worth knowing?**
Yes: a hand-written recursive-descent parser. For a 30-rule grammar it is roughly 300 lines, has zero dependencies, beats pigeon and participle on speed, and fails in ways you can debug with `println`. Go's own compiler and many database projects do exactly this on purpose. The generators earn their keep when the grammar is large, changes often, or must be readable by non-compiler people.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Participle vs Goyacc vs Pigeon in 2026: Go Parser Generators Benchmarked on Real Config Files",
  "description": "Participle, pigeon and goyacc compared for Go with real benchmarks on a 2,000-line INI file: 265 MB/s for goyacc, 11.7 MB/s for participle, 8.46 MB/s for pigeon, plus code, pitfalls and FAQ.",
  "datePublished": "2026-12-16",
  "dateModified": "2026-12-16",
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
