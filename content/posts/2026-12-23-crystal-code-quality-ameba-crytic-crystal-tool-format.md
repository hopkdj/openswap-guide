---
title: "Crystal Code Quality in 2026: Ameba vs Crytic vs the Built-In Formatter"
date: "2026-12-23"
tags: ["crystal", "linting", "static-analysis", "testing", "developer-tools"]
draft: false
cover: "/img/screenshots/ameba-linter-logo.jpg"
---

Crystal's compiler is famously strict: it catches nil bugs, type mismatches and missing methods before your binary exists. That safety net makes teams skip the next layer — linting, formatting and mutation testing — because "the compiler already checked it". Then the codebase reaches 40,000 lines and every pull request turns into a debate about naming, redundant `return`s, and whether that untested `||` should have been `&&`.

Crystal's quality tooling is small but unusually focused: **Ameba** (a linter modeled on RuboCop), **Crytic** (mutation testing), and the compiler's own `crystal tool format`. That is the entire toolkit — and knowing which of the three actually catches the bug class you care about is the difference between a green pipeline and a false sense of safety.

GitHub data below was pulled live on December 23, 2026.

## TL;DR: Quick Verdict

- **Run `crystal tool format --check` in CI. Today.** It is built into the compiler, costs nothing, and ends formatting debates permanently.
- **Use Ameba for everything stylistic and structural.** Version **1.7.1 shipped December 21, 2026** — two days before this article — with 574 stars, `--fix` autocorrection, `--explain`, and exit codes designed for CI.
- **Add Crytic only if you have a critical core and patience.** 72 stars, tag v10.0.0, and its own README warns it is "in a very early state of development" and slow. A single run in its own example took 14 minutes for 138 mutations.
- **Skip the "mutation testing everywhere" fantasy.** Run Crytic on one module at a time (`--subject`), enforce a minimum mutation score, and accept that Crystal's ecosystem is not Ruby's.

## The Comparison Table (Live GitHub Data)

| | **Ameba** | **Crytic** | **`crystal tool format`** |
|---|---|---|---|
| Repo | `crystal-ameba/ameba` | `hanneskaeufler/crytic` | `crystal-lang/crystal` |
| Stars | **574** | 72 | 20,549 (compiler repo) |
| Latest version | **1.7.1 (2026-12-21)** | v10.0.0 (tag) | ships with Crystal 1.22.3 (2026-11-13) |
| Last commit | 2026-12-22 | 2026-10-23 | 2026-12-22 |
| License | MIT | MIT | Apache-2.0 |
| What it checks | Style, lint, code smells | Test suite strength | Whitespace, syntax style |
| Autofix | Yes (`ameba --fix`) | No | Yes (in-place) |
| Config | `.ameba.yml` | CLI flags | none |
| CI exit codes | 0 / 1 / 2 / 255 | 0 with `--min-msi`, else non-zero | 0 / non-zero |
| Cost per run | ~400 ms for 107 files | Minutes to hours | Seconds |
| Verdict | **Mandatory** | Optional, targeted | **Mandatory** |

## Decision Matrix: What to Adopt First

| Your problem | Tool | Why |
|---|---|---|
| "Everyone formats differently" | `crystal tool format` | Zero config, compiler-adjacent, instant |
| "Review comments are all style nits" | Ameba | Lint rules with `--fix` for the mechanical ones |
| "Unused arguments and dead assignments keep landing" | Ameba | `Lint/UnusedArgument`, `Lint/UselessAssign` |
| "Our tests pass but the logic is wrong" | Crytic | Mutation testing measures whether tests actually assert |
| "We need a quality gate in CI" | All three, in that order | Fastest first, most expensive last |
| "We have a legacy shard with 300 warnings" | Ameba `--except` + `.ameba.yml` excludes | Burn down gradually |

## `crystal tool format`: The Free 30% of the Job

Every Crystal installation ships a formatter. That is not a side feature — it is why the language has no style arguments. Crystal's own compiler codebase is formatted by the same tool.

Use it in three ways:

```shell
# rewrite files in place
crystal tool format src spec

# fail instead of rewriting (CI mode)
crystal tool format --check src spec

# format a single file
crystal tool format src/blog/pages/archive.cr
```

`--check` is the flag that matters. It makes the formatter a pass/fail gate rather than a mutation of your working tree, which is exactly what CI needs:

```yaml
# .github/workflows/crystal.yml
name: crystal
on: [push, pull_request]
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: crystal-lang/install-crystal@v1
        with:
          crystal: latest
      - run: crystal tool format --check src spec
```

Your editor already does this on save, so the check almost never fails — and when it does, it fails on a contributor who forgot to format, which is the cheapest possible bug to catch.

What the formatter will **not** do: detect a redundant `return`, a shadowed variable, a useless assignment, or a method that has grown past 30 lines. Formatting is indentation and syntax layout, not semantics. That is Ameba's job.

## Ameba: The RuboCop of Crystal

Ameba calls itself "a static code analysis tool for the Crystal language" that "enforces a consistent Crystal code style, also catches code smells and wrong code constructs." Its inspirations listed in the README are RuboCop, Credo and Dogma — which tells you the design lineage, and its output format will feel familiar to anyone who has used RuboCop.

### Output

```
Inspecting 107 files

...............F.....................FF................................

src/ameba/formatter/flycheck_formatter.cr:6:37
[W] Lint/UnusedArgument: Unused argument `location`. If it's necessary, use `_` as an argument name to indicate that it won't be used.
> source.issues.each do |issue, location|
                                ^------^

src/ameba/formatter/base_formatter.cr:16:7 [Correctable]
[C] Style/RedundantReturn: Redundant `return` detected
> return size += issues.size
  ^------------------------^

Finished in 389.45 milliseconds
107 inspected, 3 failures
```

Three details from that real output are worth internalizing: rules are namespaced (`Lint/`, `Style/`), `[Correctable]` marks what `--fix` can repair, and the whole 107-file run took **389 ms**. Ameba is fast enough to run on every save.

### Install

```yaml
# shard.yml
development_dependencies:
  ameba:
    github: crystal-ameba/ameba
```

```shell
shards install
./bin/ameba
```

For a compiled binary (recommended in CI, since it avoids recompiling the linter each run):

```yaml
targets:
  ameba:
    main: lib/ameba/bin/ameba.cr
```

```shell
shards build ameba
./bin/ameba
```

There is also a Homebrew tap and an official container image:

```shell
brew tap crystal-ameba/ameba && brew install ameba

docker run -v $(pwd):/src ghcr.io/crystal-ameba/ameba
```

### Configuration that actually matters

Generate a baseline instead of hand-writing YAML:

```shell
ameba --gen-config
```

Then shape it. Sources are controlled globally, and the defaults (`**/*.cr`, `**/*.ecr`, excluding `lib`) are almost always right:

```yaml
# .ameba.yml
Globs:
  - "**/*.cr"
  - "**/*.ecr"

Excluded:
  - lib
  - src/legacy

# Burn down a noisy rule per-file instead of disabling it project-wide
Style/RedundantBegin:
  Excluded:
    - src/server/processor.cr
    - src/server/api.cr

# Kill a rule entirely only when you have decided it does not fit
Style/RedundantReturn:
  Enabled: false
```

Need a targeted run? The CLI has you covered:

```shell
ameba --only   Lint/Syntax        # one rule
ameba --only   Style,Lint         # whole groups
ameba --except Lint/Syntax        # everything but
```

### Three features that make it pleasant

**Autocorrection.** Correctable findings disappear in one pass:

```shell
ameba --fix
```

**Explain.** Paste the location from the report to get the reasoning:

```shell
ameba --explain src/ameba/formatter/base_formatter.cr:16:7
```

**Describe.** Full rule documentation from the terminal:

```shell
ameba --describe Lint/UselessAssign
```

### Exit codes are part of the API

| Code | Meaning |
|---|---|
| `0` | No issues left (including after `--fix` fixed everything) |
| `1` | Issues remain |
| `2` | A rule or correction raised an exception, or a correction looped |
| `255` | Run aborted (for example, invalid config) |

Code `2` is the interesting one: it means the linter itself failed, which is a different problem from "your code has style issues". CI should treat it as an infrastructure error, not a code review comment.

### Inline suppression is intentionally verbose

```crystal
# ameba:disable Style/LargeNumbers
time = Time.epoch(1483859302)

time = Time.epoch(1483859302) # ameba:disable Style/LargeNumbers, Lint/UselessAssign
time = Time.epoch(1483859302) # ameba:disable Style, Lint
```

Group-level disabling is possible, but the verbosity is a feature: `# ameba:disable Lint` on a line is a visible smell in review, and reviewers will ask for it.

### Editor and CI integrations

Ameba ships an official language server (`ameba-ls`), plus extensions for VS Code, Vim, Emacs, Sublime, Zed, Codacy and an official GitHub Action. In practice: install `ameba-ls` for inline squiggles and use the GitHub Action for the gate.

## Crytic: Mutation Testing, With Honest Limitations

Linting proves your code matches conventions. It never proves your tests check anything. Mutation testing closes that gap: Crytic applies small, compilable changes to your source, runs the suite, and reports which changes the tests *didn't* notice. Surviving mutants mean untested behavior.

![Crytic's official project illustration from its repository](/img/screenshots/crytic-mutation-testing-illustration.jpg "Crytic mutation testing — searching for defects your test suite did not catch")

### Setup

```yaml
# shard.yml
development_dependencies:
  crytic:
    github: hanneskaeufler/crytic
    version: ~> 10
```

```shell
shards install
./bin/crytic test
```

With no arguments, Crytic mutates everything matching `src/**/*.cr` and runs `spec/**/*_spec.cr`. Its README is direct about the consequences: "Depending on the size of your project and the duration of a full `crystal spec`, this might take quite a bit of time."

### Run it on one file, not the project

```shell
./bin/crytic test --subject src/blog/pages/archive.cr \
  spec/blog_spec.cr spec/blog/pages/archive_spec.cr
```

`--subject` limits mutation to one file, and the positional arguments replace the full suite with just the specs that matter. This is the difference between a 14-minute experiment and a workable pull-request check.

### Reading the report

```
✅ Original test suite passed.
Running 138 mutations.

    ❌ AndOrSwap
        in source.cr:26:7
        The following change didn't fail the test-suite:
                     def ==(other : Chunk)
            -        ((type == other.type) && (range_a == other.range_a)) && (range_b == other.range_b)
            +        ((type == other.type) && (range_a == other.range_a)) || (range_b == other.range_b)

Finished in 14:02 minutes:
138 mutations, 85 covered, 36 uncovered, 0 errored, 17 timeout. Mutation Score Indicator (MSI): 73.91%
```

That single surviving mutant is the perfect illustration of the technique's value: a boolean `&&` flipped to `||` compiles, runs, and passes an entire test suite — meaning no spec ever exercised the case where one range matches and the other does not. No linter on earth finds that. Only a mutation run does.

Three caveats, all from the project's own documentation:

1. **"Crytic is in a very early state of development. It is not very clever, making it slow as well."** Plan for minutes per file, not seconds.
2. **17 timeouts out of 138** in that example. Timeouts usually mean an infinite loop introduced by the mutation — useful signal, but it inflates wall time.
3. **Coverage is the ceiling.** 36 of 138 mutants were in uncovered code. Crytic cannot fix untested code; it just measures it. Pair it with a coverage report (`crystal spec` plus your coverage tooling) so you know whether a surviving mutant is a missing assertion or a missing spec.

### Gating on a score

```shell
./bin/crytic test --subject src/core/pricing.cr spec/core/pricing_spec.cr \
  --min-msi 70 --reporters Console,ConsoleFileSummary
```

`--min-msi` sets the Mutation Score Indicator threshold below which the run exits non-zero; `--reporters` chooses output formats (Console, Stryker, ConsoleFileSummary). The current MSI is the number to trend over time — pick a floor just under today's value and ratchet it up, rather than demanding 90% on day one.

## The Pipeline in Practice

Order matters: cheapest checks first, so contributors get fast feedback.

```yaml
# .github/workflows/crystal.yml
name: crystal
on: [push, pull_request]
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: crystal-lang/install-crystal@v1
        with:
          crystal: latest

      # 1. formatting (seconds)
      - run: crystal tool format --check src spec

      # 2. linting (sub-second for typical projects)
      - run: shards build ameba
      - run: ./bin/ameba

      # 3. tests
      - run: crystal spec
```

Crytic does **not** belong in this file on every push. Run it nightly on one module at a time, or as a manual `workflow_dispatch` job, and track the MSI per module. If you gate a pull request on mutation testing, contributors will learn to bypass it.

## Pitfalls That Wasted Real Hours

- **`shards install` rewrites `lib/`.** Running Ameba without `Excluded: lib` yields thousands of findings from dependencies. The default config excludes it — don't hand-roll the globs without that line.
- **`--fix` and your own formatter are not the same tool.** Run `ameba --fix`, then `crystal tool format`, then commit. If you run them in the other order, the formatter rewrites what the fixer touched and the diff surprises you.
- **`--except` hides drift.** Suppressing a whole group (`--except Style`) in CI is how a linter becomes theater. Prefer per-rule `Excluded` entries in `.ameba.yml` with a comment explaining why.
- **Exit code 2 is not a lint failure.** A rule raising an exception means the linter broke. Fail the job, but don't ask the author to "fix their code".
- **`.ecr` templates are linted too.** The default globs include `**/*.ecr`, which is right — but template files often need entry-level exclusions to avoid noise on generated markup.
- **Crytic without a fast spec suite is unusable.** A full `crystal spec` of 30 seconds multiplied by 138 mutants is over an hour. Always scope with `--subject` and specific spec files.
- **Mutants are not bugs.** A surviving mutant says "your tests don't distinguish these two behaviors" — sometimes because the distinction is irrelevant. Don't chase 100% MSI; chase the mutants in your critical path.
- **Crystal's ecosystem is small.** Ameba has 574 stars and Crytic 72. That means fewer integrations and slower issue turnaround than the Ruby or Go equivalents. Budget for that, and pin versions in `shard.yml` so a tag change never lands mid-sprint.

For the surrounding Crystal stack, we have already compared [Crystal testing frameworks: spec vs Spectator vs minitest](../2026-11-16-crystal-testing-frameworks-spec-spectator-minitest-comparison/), [Crystal CLI frameworks: Athena vs Admiral vs Clim](../2026-12-05-crystal-cli-frameworks-athena-admiral-clim/), and [Crystal web frameworks: Kemal vs Lucky vs Amber](../2026-08-31-crystal-web-frameworks-kemal-lucky-amber-comparison/).

## FAQ

**Is Ameba actively maintained in 2026?**
Yes. Version 1.7.1 was released on December 21, 2026, the repository had a commit on December 22, 2026, and the project is MIT licensed with 574 stars. It ships `--fix` autocorrection, `--explain`, `--describe` and an official language server.

**Does Crystal's compiler already catch everything a linter would?**
No. The compiler enforces types and nil safety, but it does not care about redundant `return`s, unused arguments, useless assignments, or long methods. Ameba's README describes it as catching "code smells and wrong code constructs" — a different category from type errors.

**What does `crystal tool format --check` do?**
It checks whether the files match the canonical Crystal formatting without rewriting them, exiting non-zero when they do not. It is the CI-safe variant of `crystal tool format`.

**Is Crytic production-ready?**
Its own README says it is "in a very early state of development", "not very clever" and slow. It works — v10.0.0 exists and it produces useful mutation reports — but it should be scoped with `--subject`, run on a schedule rather than on every push, and treated as a measurement tool.

**What is a good Mutation Score Indicator?**
There is no universal number. Start by measuring your current MSI on a critical module (one real example from Crytic's documentation: 73.91% over 138 mutations, with 36 uncovered), then set `--min-msi` just below that value and ratchet upward. Chasing 100% is not worth the runtime.

**Can I use Ameba and Crytic together?**
Yes, and they answer different questions. Ameba asks "does this code follow conventions?"; Crytic asks "do the tests detect changes to this behavior?". Formatting, linting, tests and mutation testing are four separate gates, ordered from cheapest to most expensive.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Crystal Code Quality in 2026: Ameba vs Crytic vs the Built-In Formatter",
  "description": "A 2026 comparison of Crystal code quality tooling: Ameba 1.7.1 linting, Crytic v10 mutation testing and crystal tool format, with live GitHub statistics, configuration examples and CI integration.",
  "datePublished": "2026-12-23",
  "dateModified": "2026-12-23",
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
