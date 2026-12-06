---
title: "Nim CLI Libraries in 2026: cligen vs argparse vs docopt.nim"
date: "2026-12-06"
tags: ["nim", "cli-tools", "developer-tools", "command-line"]
draft: false
cover: "/img/screenshots/cligen-help.jpg"
description: "A hands-on comparison of the three real Nim command-line libraries in 2026: cligen, argparse and docopt.nim — with working code, star counts and the traps nobody warns you about."
---

Nim's standard library ships `parseopt`, and for a ten-line script that is genuinely enough. The moment your tool grows a second subcommand, a `--dry-run` flag, a config file and a `--help` screen that users actually read, `parseopt` turns into two hundred lines of hand-rolled `case` statements — and every one of those lines is a bug waiting to happen when someone types `--out=file` instead of `--out file`.

That is why the Nim ecosystem converged on three libraries: **cligen**, **argparse** and **docopt.nim**. They are not three flavours of the same idea. They are three completely different philosophies about where the truth about your command line should live — in a proc signature, in a macro block, or in the help text itself.

## TL;DR

- **Pick `cligen`** if you want a working CLI in one line, generated from a proc signature, with shell completion and man pages essentially free. **584 stars, last commit December 2026, ISC licence.**
- **Pick `argparse`** if your tool has nested subcommands and you want compile-time typed option objects with explicit `flag` / `option` / `arg` declarations. **126 stars, last commit August 2024, MIT.**
- **Pick `docopt.nim` only** if you are porting an existing docopt script from Python or Ruby and you accept a codebase frozen since **September 2023**. **216 stars, MIT.**
- If your CLI is one command with two flags: skip all three and use `std/parseopt`. You will save yourself a dependency.

## The comparison table

| | **cligen** | **argparse** | **docopt.nim** |
|---|---|---|---|
| Stars (Dec 2026) | 584 | 126 | 216 |
| Last commit | 2026-12-01 | 2024-08-16 | 2023-09-18 |
| Licence | ISC | MIT | MIT |
| Parsing model | Proc signature + reflection | Macro DSL (`newParser`) | The usage string itself |
| Type safety | High (types come from params) | High (generated parser object) | Low (`Table[string, Value]`) |
| Subcommands | `dispatchMulti` | `command(...)` blocks, nestable | Via usage patterns |
| Generated `--help` | Automatic, table-formatted | Automatic, from declarations | Your own docstring |
| Shell completion | Yes (`complete -F _longopt`) | Manual | Manual |
| Man page generation | Yes (GNU `help2man`) | Manual | Manual |
| Learning curve | ~10 minutes | ~20 minutes | ~5 minutes if you know docopt |
| Maintenance status | Active | Quiet but stable | Frozen |

The star counts tell a story that the README files do not: cligen is where the Nim community actually lives, argparse is a well-designed library that never got a marketing push, and docopt.nim is a faithful port of an idea that peaked around 2016.

## cligen — the one-line CLI

cligen's insight is that a Nim proc signature already contains everything a CLI needs: parameter names, types and default values. So instead of describing your interface twice, you annotate the proc's doc comment and let reflection do the rest.

```nim
proc fun(foo = 1, bar = 2.0, baz = "x", verb = false, args: seq[string]): int =
  ## An API call doc comment
  result = 1
import cligen
dispatch fun
```

Compile that and `./fun --help` produces a real, aligned help table:

```
Usage:
  fun [optional-params] [args: string...]
An API call doc comment
Options:
  -h, --help                    print this cligen-erated help
  --help-syntax                 advanced: prepend,plurals,..
  -f=, --foo=    int     1      set foo
  -b=, --bar=    float   2.0    set bar
  --baz=         string  "x"    set baz
  -v, --verb     bool    false  set verb
```

![cligen-generated help output in a dark terminal theme](/img/screenshots/cligen-help.jpg "cligen generates aligned help tables and man pages from a proc signature")

Two details are worth more than they look. First, cligen accepts **any unambiguous prefix** of a long option, so `--verb` can be typed `--v` when nothing else starts with `v`. Second, long options are spelling-flexible: `--dry-run` and `--dryRun` are the same flag. That is deliberate — it mirrors Nim's own style-insensitive identifiers, and it removes a whole class of "unknown option" support tickets.

Subcommands come from `dispatchMulti`, which is the closest thing Nim has to `git`-style dispatch:

```nim
proc foo(myRequired: int, mynums: seq[int], foo = 1) = discard
  ## Some API call
proc bar(yippee: int, myFlts: seq[float], verb = false) = discard
  ## Some other API call
when isMainModule:
  import cligen
  dispatchMulti([foo, help = {"myRequired": "Need it!"}], [bar])
```

Now `./cmd foo -m1` and `./cmd bar --yippee=3 1.5 2.5` both work, each with its own help screen.

The part that keeps cligen in production is its escape hatch. When a type is not natively convertible, you do not fight the library — you define `argParse` and `argHelp` overloads in dispatch scope:

```nim
import std/times
proc foo(i = 42, d = now()): void = echo d

when isMainModule:
  import cligen/argcvt, cligen
  proc argParse(dst: var DateTime, dfl: DateTime, a: var ArgcvtParams): bool =
    try: dst = times.parse(a.val, "yyyyMMdd")
    except TimeParseError:
      echo "bad DateTime: ", a.val; return false
    return true

  proc argHelp(dfl: DateTime, a: var ArgcvtParams): seq[string] =
    @[a.argKeys, "DateTime", getDateStr(dfl)]

  dispatch foo, help = {"i": "favorite number", "d": "birthday"}
```

That means `--d=20261206` parses into a `DateTime`, with `--help` documenting the expected format. No other option here gives you that with six lines of code.

**Install:** `nimble install cligen`, or clone the repo and compile with `nim c --path:whereYouClonedTo myProgram.nim`.

## argparse — typed subcommands, declared explicitly

argparse takes the opposite stance: nothing is inferred, everything is declared. `newParser` is a macro that builds a parser type at compile time, so `opts.output` is a real `string`, not a string lookup that can fail at runtime.

```nim
import argparse

var p = newParser:
  flag("-a", "--apple")
  flag("-b", help = "Show a banana")
  option("-o", "--output", help = "Output to this file")
  command("somecommand"):
    arg("name")
    arg("others", nargs = -1)
    run:
      echo opts.name
      echo opts.parentOpts.output

try:
  p.run(@["--apple", "-o=foo", "somecommand", "myname", "thing1", "thing2"])
except UsageError:
  stderr.writeLine getCurrentExceptionMsg()
  quit(1)
```

Two things happen here that matter architecturally. The `run:` block executes only when the `somecommand` subcommand is selected, and inside it `opts.parentOpts` reaches back to the top-level parser — so nested options stay typed and scoped instead of being flattened into one global dictionary.

If you want to keep control of the process, `parse` instead of `run` returns the options object and lets you handle `ShortCircuit` (which is what `--help` raises) yourself:

```nim
try:
  var opts = p.parse(@["--apple", "-o=foo", "hi"])
  assert opts.apple == true
  assert opts.output == "foo"
  assert opts.name == "hi"
except ShortCircuit as err:
  if err.flag == "argparse_help":
    echo err.help
    quit(1)
except UsageError:
  stderr.writeLine getCurrentExceptionMsg()
  quit(1)
```

The cost is verbosity: every option is declared twice — once as a `flag`/`option` and once implicitly in the help string. For a three-subcommand internal tool that footprint is fine. For a script with two flags it is pure ceremony.

## docopt.nim — the help text *is* the parser

docopt inverts the whole problem: you write the help message, and the library parses it to build the parser. If the invocation does not match the usage pattern, it fails with that same text.

```nim
let doc = """
Naval Fate.

Usage:
  naval_fate ship new <name>...
  naval_fate ship <name> move <x> <y> [--speed=<kn>]
  naval_fate ship shoot <x> <y>
  naval_fate mine (set|remove) <x> <y> [--moored | --drifting]
  naval_fate (-h | --help)
  naval_fate --version

Options:
  -h --help     Show this screen.
  --version     Show version.
  --speed=<kn>  Speed in knots [default: 10].
  --moored      Moored (anchored) mine.
  --drifting    Drifting mine.
"""

import strutils
import docopt

let args = docopt(doc, version = "Naval Fate 2.0")

if args["move"]:
  echo "Moving ship $# to ($#, $#) at $# kn".format(
    args["<name>"], args["<x>"], args["<y>"], args["--speed"])
```

It is genuinely elegant, and for tools whose interface is defined by a spec document it is the fastest way to guarantee help text and behaviour never drift apart. The return value is a `Table[string, Value]`, which is also the catch: `args["<x>"]` is a `Value`, so you write `parseFloat($args["<x>"])` everywhere, and a typo in a key fails at runtime rather than compile time.

The hard limit is maintenance. The last commit is **September 2023**, three years behind cligen. It still compiles and works, but it will not track Nim 2.x changes forever, and there is no upstream to send a patch to with any expectation of a release.

## Which one for which job

| Your situation | Use | Why |
|---|---|---|
| Internal script, 1 command, 2-5 flags | `std/parseopt` | Zero dependencies, zero abstraction |
| Public CLI people will `--help` on | **cligen** | Aligned help, prefix matching, man page + completion |
| `git`-style tool with 5+ subcommands | **cligen** `dispatchMulti` | Sub-dispatchers with per-command help |
| Options must be typed objects with validation | **argparse** | Compile-time parser, `UsageError` on bad input |
| Nested subcommands with shared parent options | **argparse** | `opts.parentOpts` scoping |
| Porting a Python/Ruby docopt tool | **docopt.nim** | Same usage-string syntax, minimal rewrite |
| Interface is specified by a written contract | **docopt.nim** | The contract is executable |

## Traps, migrations and performance notes

**1. `dispatch` runs `quit()` for you.** cligen's `dispatch` exits the process on `--help` and on usage errors. If you are writing a library that also has a CLI entry point, wrap it in `when isMainModule:` — the cligen README calls this out explicitly to "preserve ability to `import api`/call from Nim".

**2. Required parameters are the ones without defaults.** In cligen, `proc fun(myRequired: float, mynums: seq[int], foo = 1)` makes `--myRequired` mandatory and `mynums` the trailing variadic sequence. Developers coming from argparse expect positional order; cligen expects option syntax for anything with a name.

**3. Trailing variadics eat negative numbers.** `./fun --myRequired=2.0 1 2 " -3" -- -4` — that quoting and the `--` separator are not paranoia, they are how cligen disambiguates a negative value from a flag.

**4. argparse's `run:` block is convenient and contagious.** If you put logic inside `run:`, testing that logic requires constructing argv. Prefer `parse` plus a plain function so the parsing layer stays thin.

**5. docopt key spelling is load-bearing.** Long options win over short ones in the returned table, and keys are spelled exactly as written in the docstring. Renaming `--speed` in the help text silently renames your dictionary key.

**6. Startup cost is a non-issue, but binary size is measurable.** All three generate code at compile time; there is no runtime parsing library to load. cligen's reflection is compile-time, so a cligen binary starts as fast as a `parseopt` binary — the difference is a few KB of generated help formatting code, not milliseconds.

**7. Do not mix two libraries in one binary.** cligen and argparse both want to own `--help`, exit codes and `quit()` behaviour. Pick one and route everything through it.

## FAQ

**Is cligen still maintained in 2026?**
Yes. The repository received commits in December 2026 and it is the most actively developed of the three. It is also used by a number of Nim tools as their CLI layer, so breakage tends to get noticed quickly.

**Can argparse handle nested subcommands?**
Yes. `command("name"):` blocks nest, and inside a nested block `opts.parentOpts` gives you the outer parser's options. This is the main reason to choose argparse over cligen for complex tools.

**Why would anyone use docopt.nim when it has not been updated since 2023?**
Because the code still works and the model is unbeatable for spec-driven interfaces. Use it when you are porting existing docopt tooling, not when starting a greenfield project that needs to track Nim releases for the next five years.

**Do these libraries work with Nim 2.x?**
cligen and argparse both build cleanly with current Nim 2.x releases. docopt.nim works but has no active maintainer, so treat any future language change as your problem to patch.

**Which produces the best `--help` output?**
cligen, by a wide margin. It generates aligned columns, colourised output and optional man pages through `help2man`, and its prefix matching means users rarely need to look at the help at all.

**Can I get shell completion without writing it by hand?**
Only with cligen. Its generated help table is compatible with bash's `complete -F _longopt`, zsh's `compdef _gnu_generic` and `help2man`, which means completion and documentation come from the same source of truth.

## Related reading

If you are building Nim services rather than CLIs, our [Nim web frameworks comparison](../2026-07-25-nim-web-frameworks-jester-prologue-httpbeast-mofuw/) covers Jester, Prologue and httpbeast with real benchmarks. For build and dependency management around these libraries, see the [Nim toolchain guide](../2026-10-25-nim-toolchain-nimble-choosenim-atlas-comparison/). And if you like compile-time interface generation as a pattern, the [Zig CLI argument parsing comparison](../2026-11-14-zig-cli-argument-parsing-zig-clap-yazap-zig-args/) shows how the same problem is solved one language over.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Nim CLI Libraries in 2026: cligen vs argparse vs docopt.nim",
  "description": "A hands-on comparison of the three real Nim command-line libraries in 2026: cligen, argparse and docopt.nim, with working code and maintenance data.",
  "datePublished": "2026-12-06",
  "dateModified": "2026-12-06",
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
