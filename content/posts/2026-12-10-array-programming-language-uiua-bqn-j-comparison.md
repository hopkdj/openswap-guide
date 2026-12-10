---
title: "Array Programming in 2026: Uiua vs BQN vs J — Which One Actually Rewires Your Brain?"
date: "2026-12-10"
tags: ["array-programming", "uiua", "bqn", "j-language", "developer-tools", "programming-languages"]
draft: false
description: "Uiua vs BQN vs J compared in 2026: real install steps, working code, performance characteristics, Unicode tooling pain, and which array language is worth your weekend."
cover: "/img/screenshots/bqn-array-language-cover.jpg"
---

Most code you write is scaffolding. A loop counter, an index, a bounds check, an accumulator — four lines of ceremony for one line of intent. Array languages delete the ceremony: the entire mean of a list is `+/ % #` in J, and the sum of the first hundred integers is `/+ ⇡ 100` in Uiua. No loop. No variable. No off-by-one.

That density is why this corner of programming refuses to die. It is also why people bounce off it in twenty minutes: the glyphs look like line noise, the parsers are right-to-left, and every tutorial starts with "first, install a special font."

This is a practical comparison of the three array languages you can actually adopt in 2026 — **Uiua**, **BQN**, and **J** — written for someone who already programs in Python, Go, or TypeScript and wants to know which one is worth learning, which one is worth shipping with, and which one will waste their weekend.

## TL;DR: The 30-Second Verdict

- **Pick Uiua** if you want the most modern tooling in the family: a `cargo install` away, built-in language server, glyphs that follow a consistent visual grammar, and a stack-based model that is genuinely fun to think in.
- **Pick BQN** if you want the cleanest *design* — a from-scratch rethink of APL's array model with a fast, low-dependency C implementation (CBQN) and a self-hosted compiler you can read.
- **Pick J** if you want the deepest idiom library and the most battle-tested implementation. J has been in continuous use since 1990 and its vocabulary of tacit one-liners is unmatched.
- **Do not pick Kona** in 2026 unless you are deliberately studying K's history. Its last upstream commit was June 2023; it is a museum piece, not a tool.

## The Comparison Table (Live Data, December 2026)

| Dimension | Uiua | BQN | J |
|---|---|---|---|
| GitHub stars | **2,227** (`uiua-lang/uiua`) | **1,090** (`mlochbaum/BQN`) | **748** (`jsoftware/jsource`) |
| Last upstream push | 2026-12-09 | 2026-11-28 | 2026-12-10 |
| Implementation language | Rust | BQN + C (CBQN bytecode VM) | C |
| Current release | 0.19.1 | rolling `master` | build96 |
| License | MIT | ISC | J source license |
| Install | `cargo install uiua -F full` | build CBQN, or online REPL | platform installer / source build |
| Editor support | built-in native LSP | backslash-escape input plugins | jconsole + JQt / JHS |
| Paradigm | stack-based, tacit | tacit, leading-axis arrays | tacit, forks and hooks |
| Unicode required | yes (glyphs) | yes (glyphs + double-struck) | mostly ASCII |
| Best for | teaching, prototyping, audio/image play | language design study, scripting | production math, long-lived idioms |

Two columns deserve emphasis because they decide your first day. **Uiua's Rust implementation** means the install path is the same one you use for any Rust CLI — no build system archaeology. **J's near-ASCII notation** means you can write it in any editor without installing a font, which is a bigger practical advantage than it sounds.

## Decision Matrix: Match the Tool to the Job

| Your situation | Recommended | Why |
|---|---|---|
| You have one weekend and want to feel something | **Uiua** | Fastest path from install to a working program; REPL on the website means zero setup |
| You are writing a throwaway data-cleaning script | **BQN** | Compact notation plus `bqn-libs` for JSON/CSV; CBQN starts instantly |
| You need statistical or financial one-liners | **J** | Tacit idioms like `+/ % #` and decades of accumulated vocabulary |
| You want to read a language implementation | **BQN** | Self-hosted compiler in `src/c.bqn` plus a small C runtime |
| You want a language to teach with | **Uiua** | Consistent glyph grammar and a visual stack model |
| You need to run on a locked-down machine with no Unicode input | **J** | ASCII primitives, single static binary |
| You want the biggest, most active community | **Uiua** | 2,227 stars and the most recent steady commit cadence of the three |

![Uiua logo](/img/screenshots/uiua-array-language.jpg "Uiua is a tacit, stack-based array language implemented in Rust")

## Uiua: The One That Feels Like a Language From 2026

Uiua is a tacit array language, which means functions are composed rather than called with named arguments. It is also stack-based: values flow onto a stack, and glyphs consume what is under them. The combination is unusual, and it produces the shortest code of the three.

### Install

The official README gives exactly two options — a prebuilt release for supported operating systems, or Cargo:

```bash
# Requires Rust >= 1.88
cargo install uiua -F full

# Linux build dependencies for the optional features
apt install libx11-dev libffi-dev
```

The `full` feature set turns on audio, webcam, and window output. If you only need the interpreter, `cargo install uiua` skips those and their system dependencies. Nix users get a flake: `nix develop && cargo run repl`.

### Working code

Uiua's range primitive is `⇡`, and `/` is reduce:

```uiua
/+ ⇡ 100
# 4950
```

That is the sum of 0 through 99. Arithmetic is prefix-style and takes its arguments off the stack:

```uiua
× 3 4
# 12
```

Because it is stack-based, reading a Uiua line means tracking shape, not parentheses. The payoff is combinators: `⊞` builds a table by applying a function to every pair of elements, so a multiplication table is genuinely four glyphs. The cost is that a line of Uiua is unreadable until you have memorized roughly twenty glyphs — and there is no way around that, only through it.

### What Uiua gets right

- **Tooling is not an afterthought.** The native interpreter ships a built-in language server, so editor integration is a config line, not a community project.
- **The glyphs follow a grammar.** Superscript variants modify behavior consistently, which means new primitives are guessable rather than memorized.
- **Rust all the way down.** Cross-compilation, `cargo` distribution, and static-ish binaries behave the way you expect in 2026.

### What Uiua gets wrong

- **Version churn.** At 0.19.x, breaking changes still land. Pin the version in any script you intend to keep.
- **Small ecosystem.** You will write your own CSV parser before you find a library for it.
- **The stack is invisible in prose.** Code review of Uiua is genuinely hard — the reader must simulate the stack, and there is no annotation convention that fixes it.

## BQN: The Cleanest Redesign of the APL Idea

BQN ("Big Questions Notation") is what happens when someone studies APL for a decade and then rebuilds it with the irregularities removed. Its README is unusually honest about what it is: a stable, consistent array language with a **low-dependency C implementation using bytecode compilation**, available as CBQN.

### Install

There is no `cargo install` moment here. You build CBQN (the C implementation) or use the online REPL at `mlochbaum.github.io/BQN`. For scripting, the `#!` line works:

```bash
#!/usr/bin/env bqn
```

```bqn
#! /usr/bin/env bqn
diff ← -´ "Aa"
```

The `-´` here is subtraction folded over the character list, giving `¯32` — the constant distance between a lowercase letter and its uppercase form, because characters are Unicode code points and arithmetic on them is numeric.

### Working code

Fold with `´` is the workhorse:

```bqn
+´ 1‿2‿3
# 6
```

Reshape is `⥊`, and `∘` inside a shape means "computed length":

```bqn
hw ← <˘ 2‿∘ ⥊ "helloworld"
```

That produces a 2×5 character array. Then, because BQN has an "under" modifier, you can transform a selected part in place:

```bqn
hw case.Upper⌾(⊑¨)↩
```

`⌾(⊑¨)` reads as "under first-of-each" — apply the change to the first element of every row, leave everything else alone. This is the single best idea in the language: **modifiers compose in a way that keeps the shape of the data visible in the code**.

### What BQN gets right

- **The array model is coherent.** Based arrays eliminate the "wait, is this a scalar or a one-element list" surprise that eats hours in older APL dialects.
- **The implementation is small.** CBQN compiles to bytecode and has very few dependencies, which makes it pleasant to embed.
- **A real snippet library exists.** BQNcrate is a searchable collection of solved problems — the closest thing the family has to Stack Overflow.
- **Honest performance claims.** The project states CBQN beats the fastest array languages much of the time, but not always. That is the most trustworthy sentence in this entire comparison.

### What BQN gets wrong

- **Font pain is real.** BQN uses double-struck characters (`𝕨`, `𝕩`) that require two bytes in UTF-16 and break rendering in some Windows terminals. You will install BQN386 or accept fallback-font ugliness.
- **No package manager yet.** `bqn-libs` is a git repository, not a registry.
- **Documentation is a wiki of essays.** Excellent if you want to understand *why*; slow if you want an answer in thirty seconds.

## J: The Incumbent That Still Wins Arguments

J is the direct descendant of APL's notation, implemented in C, and it has been shipping since 1990. Where Uiua and BQN ask "what should an array language look like now," J answers "what has worked for thirty-five years."

### Install

J ships platform installers from jsoftware.com, and `jsource` on GitHub is the engine source mirror. Once installed, `jconsole` is the scripting entry point and JQt/JHS provide IDE and browser front ends. The base system includes a package manager for addons.

### Working code

J's insert adverb `/` takes a verb and folds it:

```j
+/ i. 100
NB. 4950
```

`i.` is iota — the integers from 0 to n-1. Forks are where J becomes its own thing:

```j
(+/ % #) 1 2 3 4
NB. 2.5
```

Read that as "sum divided-by tally, applied to the list" — a mean in nine characters, with no named arguments and no intermediate variables. Once forks click, a surprising amount of statistics becomes one-liners:

```j
(+/ % #) 4 8 15 16 23 42
NB. 18
```

### What J gets right

- **The idiom library is enormous.** Decades of tacit solutions exist for statistics, finance, string processing, and combinatorics.
- **ASCII notation.** No font. No input method. Your CI pipeline and your editor both just work.
- **Stability.** Code written in 2005 still runs; this is not true of any 0.19.x language.

### What J gets wrong

- **Right-to-left evaluation with no precedence** is the single biggest source of bugs for newcomers. `2 * 3 + 4` is 14, not 10, and no amount of warning makes that intuitive on day one.
- **Tooling feels older.** The IDE is functional, not delightful. Editor integration is nowhere near Uiua's built-in server.
- **Community is small and quiet.** Answers exist; they are just not on the first page of search results.
- **The naming is hostile.** J's documentation assumes you already read APL literature.

## Pitfalls Nobody Warns You About

**1. Unicode input will cost you a day.** Both Uiua and BQN need a keyboard-mapping strategy. Budget the time up front: install the input method, test it in your terminal, and only then start the tutorial. J skips this entire problem.

**2. Do not benchmark by feel.** All three languages are fast enough that your bottleneck will be something else — usually file parsing. BQN's own documentation is explicit that its performance lead is conditional. Measure your actual workload:

```bash
# crude but decisive: 20 runs of the same expression
time (for i in $(seq 20); do jconsole -js '+/ i. 1000000' >/dev/null; done)
```

**3. Shape bugs do not throw exceptions.** In array languages, a rank error often produces a plausible wrong answer rather than a crash. Print shapes constantly — `⥊` in BQN, `$` in J — instead of trusting your mental model.

**4. Copy-paste from web pages breaks glyphs.** HTML entities and font substitution silently corrupt primitives. Re-type critical lines.

**5. Kona is not a starting point.** It has 1,418 stars and looks like the friendly open-source K, but its last commit was June 2023. If you want K semantics, study it; do not build on it.

**6. Stack order, not operator precedence, is Uiua's trap.** In a stack language, `× 3 4` and `4 × 3` are not the same program. Write one expression per line while learning, and let the REPL tell you the stack state.

## Which One Should You Actually Learn?

Learn **Uiua** if your goal is to become a better programmer this month. It installs in one command, it has the best tooling, and its stack-plus-array model forces you to think about data flow rather than variable mutation — a transferable skill even if you never ship Uiua.

Learn **BQN** if your goal is to understand array programming properly. It is the cleanest expression of the idea, the implementation is small enough to read, and the "under" modifier will change how you think about updating nested data.

Learn **J** if your goal is to get work done today on a machine you do not control, or if you want the largest existing vocabulary of tacit idioms. It is the least fashionable choice and the most pragmatic one.

What you should not do is learn all three at once. The notations are similar enough to interfere and different enough to confuse. Pick one, spend two weeks, then evaluate.

If you enjoy this kind of deep-dive into unusual runtimes, our [Scheme implementation comparison](../2026-09-13-scheme-implementations-racket-chez-guile-comparison/) covers the same "many implementations, one idea" problem from the Lisp side, and the [Prolog engine comparison](../2026-09-13-prolog-engines-swi-prolog-scryer-trealla-comparison/) is a good next stop for declarative thinking. For a stack-based language with a very different lineage, see our [Forth implementations guide](../2026-09-14-forth-implementations-gforth-pforth-zeptoforth-guide/).

## FAQ

### Is array programming still relevant in 2026?

Yes, but not as a general-purpose application language. Its real homes are quantitative analysis, prototyping, and education. The ideas — whole-array operations, rank polymorphism, tacit composition — have leaked into pandas, Polars, NumPy, and even SQL. Learning an array language makes those tools less magical.

### Which array language is easiest for a Python developer?

Uiua. The install is a single Cargo command, the website REPL requires nothing, and the error messages point at stack state rather than at parse rules. BQN's notation is cleaner in the abstract but its documentation assumes more patience.

### Do I need a special keyboard to write Uiua or BQN?

You need an input method, not a special keyboard. BQN's online REPL supports backslash-escape input (type `\` then `z` to get `⥊`), and editor plugins ship similar mappings for both languages. Install that before the tutorial, or you will spend your first hour typing Unicode by hex code.

### Is J faster than BQN?

It depends on the operation and the shape of your data. Both are C implementations with decades of tuning; BQN's CBQN compiles to bytecode while J has a mature interpreter with optimized primitives. The only defensible answer is to benchmark your specific workload on your specific machine.

### Can I use these languages for production services?

You can, and BQN in particular is designed for scripting and single-CPU number crunching. But the ecosystem gap is real: no mature HTTP frameworks, thin database drivers, and very few people who can review the code. Use them for computation behind a conventional service boundary, not for the service itself.

### What happened to APL and K?

Dyalog APL is alive and commercially supported, and the K family lives on through kdb+ in finance. Both are fine tools with licensing models that make them a different conversation. The three languages here are the ones you can install, read, and modify without a sales call.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Array Programming in 2026: Uiua vs BQN vs J — Which One Actually Rewires Your Brain?",
  "description": "Uiua vs BQN vs J compared in 2026: real install steps, working code, performance characteristics, Unicode tooling pain, and which array language is worth your weekend.",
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
