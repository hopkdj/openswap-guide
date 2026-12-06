---
title: "Common Lisp Testing in 2026: FiveAM vs Rove vs Parachute"
date: "2026-12-06"
tags: ["common-lisp", "testing", "developer-tools", "lisp"]
draft: false
cover: "/img/screenshots/parachute-testing-card.jpg"
description: "FiveAM, Rove and Parachute compared for Common Lisp projects in 2026 — real test code, ASDF integration, CI exit codes and the maintenance traps of a small ecosystem."
---

Common Lisp has no blessed test framework. There is no `cargo test`, no `pytest`, no `go test` — just a handful of libraries that each solved the problem slightly differently between 2002 and 2020, and a community that quietly standardised on `asdf:test-op` as the only contract that matters.

That is actually good news. It means the choice is not about which framework a toolchain forces on you, but which **failure report** you want to read at 2am. FiveAM gives you a hierarchical suite with `is` assertions and a familiar xUnit feel. Rove gives you a modern, dependency-light runner with a spec reporter and threading. Parachute gives you dependency-aware tests that skip cascading failures instead of drowning you in them.

Here is how they differ in practice, with real code from each project's own documentation.

## TL;DR

- **Starting a new library in 2026, CI-first:** **Rove**. Actively developed, dependency-light, ASDF package-inferred-system support, and a binary runner that returns a usable exit code.
- **Existing codebase already on FiveAM, or you want maximum tutorial coverage:** **FiveAM**. 217 stars, stable since 2024, and the framework most Lisp books and blog posts use.
- **Complex test graphs where one failure should not produce forty:** **Parachute**. Its `:depends-on` logic — including `:and` / `:not` combinations — is unique in this space.
- **Do not start new work on Prove.** It is the predecessor of Rove, with no commits since **December 2019**.

## The comparison table

| | **FiveAM** | **Rove** | **Parachute** |
|---|---|---|---|
| Stars (Dec 2026) | 217 | 174 | 112 |
| Last commit | 2024-09-27 | 2026-10-07 | 2026-05-18 (GitHub mirror) |
| Licence | BSD-3-Clause | BSD-3-Clause | zlib |
| Primary repo | GitHub `sionescu/fiveam` | GitHub `fukamachi/rove` | **Codeberg** (moved Aug 2025) |
| Assertion style | `(is form)`, `(signals …)` | `(ok form)`, `(ng form)`, `(signals …)` | `(true …)`, `(is op expected form)`, `(of-type …)` |
| Test definition | `def-suite` + `in-suite` + `test` | `deftest` + `testing` | `define-test` with `:parent` |
| Test dependencies | No | No | **Yes** (`:depends-on`, `:and`, `:not`) |
| Setup/teardown | `:setup` / `:teardown` on suites | `setup` / `teardown` + before/after hooks | `:around`, fixtures via methods |
| Thread support | No | Yes | Not a documented feature |
| Standalone runner binary | No | **Yes** (`rove`) | No |
| Reporter choice | Default / dot | `spec`, `dot`, `none` | `quiet`, `interactive`, custom |
| CI exit code | Manual | Built into runner | `cl-user::*exit-on-test-failures*` |
| Documentation | Docstrings (`:it.bese.fiveam`) | Full README with API reference | Long README + extension docs |

## Decision matrix

| Situation | Pick | Reason |
|---|---|---|
| Brand-new library, tests run in CI | **Rove** | Binary runner, exit codes, active maintenance |
| Contributing to an existing Lisp project | **FiveAM** | Almost certainly what the project already uses |
| Integration tests where step 2 depends on step 1 | **Parachute** | First-class dependency graph |
| You want readable spec-style output locally | **Rove** `-r spec` | Best human-readable report of the three |
| You need `asdf:test-op` only, no runner | Any of the three | All three integrate with ASDF |
| Tests run inside a threaded server image | **Rove** | Explicit thread support |
| You want the smallest possible dependency tree | **Parachute** or **Rove** | Parachute is self-contained; Rove needs only UIOP + trivial-gray-streams |

## FiveAM — the one everyone already knows

FiveAM (package `:it.bese.fiveam`, nicknamed `5AM`) has been the default choice for two decades. Its model is hierarchical: suites contain tests, tests contain assertions.

```common-lisp
(defpackage :my-app/tests
  (:use :cl :it.bese.fiveam :my-app))
(in-package :my-app/tests)

(def-suite my-app-suite
  :description "Tests for the my-app core")

(in-suite my-app-suite)

(test addition
  (is (= 4 (+ 2 2)))
  (is (string= "abc" (concatenate 'string "a" "bc"))))

(test error-handling
  (signals simple-error
    (error "boom")))
```

Run it from the REPL:

```common-lisp
(run! 'my-app-suite)
```

`run!` prints a summary and returns a boolean, which is the catch: **there is no exit code unless you write one**. In CI you end up with a wrapper like:

```common-lisp
(uiop:quit (if (fiveam:run! 'my-app-suite) 0 1))
```

FiveAM's strengths are coverage and familiarity — the `is` / `signals` vocabulary appears in most Lisp tutorials, so onboarding is close to zero. Its `:setup` and `:teardown` slots on `def-suite` handle the common fixture cases.

The weakness is momentum. The last commit is **September 2024**, the README is four lines pointing at docstrings, and there is no runner binary, no reporter selection and no dependency graph. For a stable library that is fine — the API has not needed to change — but "stable" and "abandoned" look identical from the outside, and you should plan accordingly.

**Install:** `(ql:quickload :fiveam)`

## Rove — the modern default

Rove is explicitly positioned as the successor to Prove, written by the same author (fukamachi) with fewer dependencies and better ASDF behaviour. It depends only on `trivial-gray-streams` and `UIOP`.

```common-lisp
(defpackage jsonrpc/tests/request
  (:use :cl :rove :jsonrpc/request))
(in-package :jsonrpc/tests/request)

(deftest parse-message-test
  (testing "invalid message"
    (ok (signals (parse-message "xxx") 'jsonrpc-parse-error)
        "Parse error")))
```

Assertions are explicit about intent:

```common-lisp
(ok (= a 10))        ; passes → ✓ Expect (= A 10) to be true.
(ok (= a 0))         ; fails  → × Expect (= A 0) to be true.
(ng (= a 10))        ; fails  → expects the form to be false
(ok (signals (raise-error-form)))
```

The part that makes Rove the 2026 default is the runner. Install it as a binary and point it at files:

```bash
ros install rove
rove tests/request.lisp
rove -r spec tests/request.lisp
```

`-r spec` produces nested, human-readable output; the process exit code reflects failures, which means CI needs no Lisp wrapper at all. That single feature removes the most common reason people wrote bespoke test harnesses.

Rove also supports ASDF **package-inferred-system** layouts (one file per package, no central `defsystem :components` list), thread-safe test execution, and `setup` / `teardown` plus before/after hooks.

The one warning is in the README itself: the project describes itself as **BETA quality** and says the API is likely to change. In practice the changes have been additive and the last commit is **October 2026**, but if you are pinning a decade-long dependency, read the changelog before upgrading.

**Install:** `(ql:quickload :rove)` or `ros install rove`

## Parachute — dependency-aware tests

![Parachute official logo](/img/screenshots/parachute-testing-card.jpg "Parachute organises tests in a hierarchy with explicit dependencies between them")

Parachute starts from a different premise: a test suite is a **graph**, not a list. Tests declare what they depend on, and if a dependency fails, dependents are skipped rather than reported as failures.

```common-lisp
(define-test numbers
  (of-type integer 5)
  (true (numberp 2/3))
  (false (numberp :keyword))
  (is-values (values 0 "1")
    (= 0)
    (equal "1")))

(define-test equality
  :depends-on (numbers)
  (is = 0 1))          ; deliberately bogus

(define-test arithmetic
  :depends-on (equality)
  (is = 5 (+ 2 3)))     ; skipped when equality fails
```

Dependencies can be composed logically, which is where Parachute leaves the other two behind:

```common-lisp
(define-test unexpected-failure-backup-test
  :depends-on (:and equality (:not arithmetic))
  (of-type number (+ 2 3)))
```

Hierarchy is separate from dependency, and a test can be a child of a suite:

```common-lisp
(define-test suite)
(define-test test-a :parent suite)
(define-test (suite test-b))     ; shorthand form
```

Reports are selectable at run time — `quiet` for CI logs, `interactive` for stepping through failures in the REPL:

```common-lisp
(test 'arithmetic)
(test 'arithmetic :report 'quiet)
(test 'arithmetic :report 'interactive)
```

The ASDF integration is the most explicit of the three, and it is the pattern to copy if you want `asdf:test-system` to actually fail the build:

```common-lisp
(defsystem "my-app/test"
  :depends-on ("my-app" "parachute")
  :in-order-to ((asdf:test-op (asdf:test-op :my-app/test)))
  :perform (asdf:test-op (op c)
             (uiop:symbol-call :parachute :test :my-app/tests)))
```

For CI exit codes, set `cl-user::*exit-on-test-failures*` to `T` before invoking `test`, which makes any invocation behave like `test-toplevel`.

There is one practical trap you must know about: **the GitHub repository is a tombstone.** In August 2025 the author moved the project to Codeberg and the GitHub README now says the mirror will not receive further updates. The GitHub API still reports a 2026 push, which is misleading — treat Codeberg as the source of truth, and do not file issues on GitHub.

**Install:** `(ql:quickload :parachute)`

## The traps nobody documents

**1. `asdf:test-op` succeeds by default.** ASDF considers a system tested unless the `perform` method signals. If your framework only prints a report, `asdf:test-system` returns success even with failing tests. Every one of these three needs an explicit exit-code path.

**2. Prove is not Rove's alias.** Both are by fukamachi, both use `deftest`, and the assertion names differ. Mixing them in one system produces confusing dispatch errors. Prove's last commit is **December 2019** — migrate rather than pin.

**3. FiveAM's `in-suite` is dynamic.** `(in-suite my-suite)` changes the current suite for subsequent `test` forms in that file. Load order matters, and loading files out of order silently attaches tests to the wrong suite.

**4. Parachute's `:depends-on` hides real failures.** That is the point — but if you read a green CI run without checking the skip count, you can ship a suite where 30 tests never executed. Always assert the number of skipped tests in CI.

**5. Rove's spec reporter is a runner flag, not a library setting.** `rove -r spec` works; calling `(rove:run ...)` from the REPL does not accept the same option shape. Script your CI around the binary, not the API, unless you have read the source.

**6. Quicklisp is not a package manager.** All three install through Quicklisp, which distributes monthly snapshots. Version pinning means pinning the dist date, not the library version. For reproducible CI, vendor the dist or use Qlot.

**7. Thread support is not portability.** Rove's thread support works on SBCL and CCL; on smaller implementations, tests that spawn threads may behave differently. If you test concurrent code, run CI on the implementation you ship.

## FAQ

**Which testing framework should a new Common Lisp project use in 2026?**
Rove. It has the only standalone runner with a real exit code, it is actively maintained, and it supports modern ASDF package-inferred-system layouts. FiveAM remains the safest choice if you are joining an existing codebase.

**Is FiveAM abandoned?**
Not abandoned, but quiet: the last commit was September 2024 and documentation lives in docstrings. The API is stable enough that this rarely matters, but expect to write your own CI wrapper and reporter.

**Why was Parachute moved off GitHub?**
The author moved the project to Codeberg in August 2025 and stated the GitHub repository would no longer receive updates or accept issues. Fetch it from Codeberg; the GitHub mirror is a redirect with a stale commit date.

**Can I run these tests inside a running Lisp image?**
Yes for all three — they are libraries first. FiveAM and Parachute are typically driven from the REPL; Rove works both as a library and through its `rove` binary.

**How do I make failing tests fail my CI pipeline?**
Rove: use the `rove` binary, which exits non-zero on failure. FiveAM: wrap `(run! 'suite)` in `(uiop:quit (if … 0 1))`. Parachute: bind `cl-user::*exit-on-test-failures*` to `T` before calling `test`.

**Do these frameworks support test fixtures and database setup?**
FiveAM has `:setup` and `:teardown` on suites. Rove has `setup`/`teardown` plus before/after hooks. Parachute uses `:around` and method-based fixtures, which is more flexible but requires understanding its generic function protocol.

## Related reading

If you are wiring a Lisp service around these tests, our [Common Lisp web stack comparison](../2026-09-11-common-lisp-web-stack-hunchentoot-caveman-clack/) covers Hunchentoot, Caveman2 and Clack. For a Scheme perspective on the same problem, see the [CHICKEN Scheme web stack guide](../2026-11-05-chicken-scheme-web-stack-spiffy-awful-intarweb-2026/). And if you are evaluating small-ecosystem tooling more broadly, the [Raku web frameworks comparison](../2026-09-23-raku-web-frameworks-cro-bailador-humming-bird/) follows the same evaluation method.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Common Lisp Testing in 2026: FiveAM vs Rove vs Parachute",
  "description": "FiveAM, Rove and Parachute compared for Common Lisp projects in 2026 — real test code, ASDF integration, CI exit codes and maintenance traps.",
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
