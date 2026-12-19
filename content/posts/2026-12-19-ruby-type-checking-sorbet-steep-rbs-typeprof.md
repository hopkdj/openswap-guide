---
title: "Ruby Type Checking in 2026: Sorbet vs Steep vs RBS + TypeProf — Which One Fits Your Codebase?"
date: "2026-12-19"
tags: ["ruby", "type-checking", "sorbet", "steep", "rbs", "developer-tools"]
draft: false
cover: "/img/screenshots/sorbet-ruby-type-checker.jpg"
description: "Sorbet, Steep, RBS and TypeProf compared for real Ruby codebases: how each one gets its types, what it costs in CI, where metaprogramming breaks it, and a decision table for picking exactly one."
---

Your test suite is green, you deploy, and twenty minutes later `NoMethodError: undefined method 'total_cents' for nil` shows up for one customer whose cart row was created by a background job. Ruby will happily let you ship that. Static type checking is the only way to catch it before the deploy, and in 2026 there are four serious ways to add types to Ruby — but they are not four flavours of the same thing, and picking two of them is the most common way teams waste a quarter.

I looked at the four tools that actually matter: **Sorbet** (3,808 stars, Apache-2.0, last pushed 2026-12-19), **Steep** (1,490 stars, MIT, last pushed 2026-12-15), **RBS** (2,188 stars, RBS is now a Ruby-bundled gem, last pushed 2026-12-19) and **TypeProf** (836 stars, MIT, last pushed 2026-12-19). The star counts are small because Ruby type checking is a tooling problem, not a popularity contest — Sorbet is what Shopify runs on its main monolith, and RBS and TypeProf ship inside Ruby itself.

## Quick Verdict

- **Big Rails monolith and you want CI feedback in seconds?** Pick **Sorbet**. It is a standalone native binary: it never boots your application, it reads `# typed:` sigils per file so you can ratchet one directory at a time, and `sorbet-runtime` can enforce the same signatures at runtime in production.
- **You want signatures as the source of truth and a checker that speaks the standard language?** Pick **Steep**. Everything it checks is declared in RBS, the signature language that ships with Ruby, so the same files work with `rbs prototype` and the rest of the ecosystem.
- **You are publishing a gem and want other people to be able to type check against it?** Ship **RBS** signatures (`sig/` + `rbs collection`). That is a library-authoring decision, not a replacement for a checker.
- **Legacy codebase, no signatures, just want to see what the types probably are?** Run **TypeProf** once, read the inferred output, and do not put it in CI. It is explicitly experimental.
- **Trying to run Sorbet and Steep in the same repo?** Stop. RBI and RBS are different formats, and you will maintain the same knowledge twice. Pick one checker.

## The Four Tools Side by Side

| | Sorbet | Steep | RBS | TypeProf |
|---|---|---|---|---|
| What it is | Type checker + runtime library | Type checker | Signature language + CLI | Type-level interpreter |
| Written in | C++ | Ruby | Ruby | Ruby |
| Stars / license | 3,808 / Apache-2.0 | 1,490 / MIT | 2,188 / BSD-2-Clause | 836 / MIT |
| Last push | 2026-12-19 | 2026-12-15 | 2026-12-19 | 2026-12-19 |
| Signature format | RBI (`sig/`, gems via Tapioca) | RBS (`sig/`) | RBS | Infers RBS |
| Opt-in mechanism | `# typed:` sigil per file | Steepfile targets | n/a | n/a |
| Runtime enforcement | Yes (`sorbet-runtime`) | No | No | No |
| Needs the app booted | No | No | No | Loads code to infer |
| Ships with Ruby | No | No | Yes (bundled gem) | Yes (bundled gem) |
| Editor support | LSP (`srb tc --lsp`) | LSP (`steep langserver`) | n/a | VS Code extension |

## Use Case → Tool → Why

| Your situation | Use | Reason |
|---|---|---|
| 300k-line Rails app, 40 developers, CI budget matters | **Sorbet** | Native checker, per-file sigils let each team ratchet independently |
| Want argument errors to raise in production, not in tests | **Sorbet** | Only tool here with runtime signature enforcement |
| Greenfield gem, prefer Ruby-implemented tooling | **Steep** | Checks straight from RBS files, no RBI generation step |
| Publishing a library that others type check | **RBS** | `sig/` + `rbs collection` is the ecosystem-standard contract |
| Untangling a legacy app with zero type knowledge | **TypeProf** | Reads the code and prints inferred signatures you can paste into RBS |
| Small script, no team, no CI | nothing yet | Cost of adoption exceeds the bug class you are preventing |

## Sorbet: the ratchet that scales to a monolith

Sorbet's defining design choice is the **sigil**. Every Ruby file starts with a comment that sets its strictness: `# typed: false` (syntax only), `# typed: true` (check what you can, untyped code is allowed), `# typed: strict` (every method must have a `sig`), `# typed: strong` (no `T.untyped` at all). That single design detail is why Sorbet can be adopted in a codebase that already has a million lines: you do not fix the world, you raise the sigil in one file per pull request.

Under `# typed: strict`, a class looks like this:

```ruby
# typed: strict
# frozen_string_literal: true

class Invoice
  extend T::Sig

  sig { params(customer_id: Integer, amount_cents: Integer).void }
  def initialize(customer_id:, amount_cents:)
    @customer_id = T.let(customer_id, Integer)
    @amount_cents = T.let(amount_cents, Integer)
  end

  sig { returns(String) }
  def label
    "INV-#{@customer_id}:#{@amount_cents}"
  end
end
```

`T.let` is doing real work there: instance variables have no declaration syntax in Ruby, so `T.let` is where Sorbet pins down their types. Without it, an empty `@contacts = []` stays untyped and every method that reads it silently degrades to untyped checking.

The gems, straight from the project's install model:

```ruby
# Gemfile
gem "sorbet-runtime"
group :development, :test do
  gem "sorbet"
  gem "tapioca", require: false
end
```

```bash
bundle exec tapioca init        # creates sorbet/ + sig/ and pulls RBI for your gems
bundle exec tapioca gems        # regenerate RBI after a bundle update
bundle exec srb tc              # type check the whole project
bundle exec srb tc --lsp        # start the language server for your editor
```

**What it costs:** RBI files are generated, not hand-written, so gem upgrades need a `tapioca gems` refresh — if that step is missing from your workflow, everyone upgrades a gem and the signatures quietly go stale. And `sorbet-runtime` does not make your tests unnecessary; it raises at the moment bad data crosses a `sig`, which in a long-running job can be worse than a test-time failure if you have no handler.

## Steep: RBS first, diagnostics second

Steep is the checker built by Soutaro Matsumoto, who also wrote large parts of RBS. It assumes you **declare types in `.rbs` files** and then checks your Ruby against them. Setup is two commands:

```bash
gem install steep    # or: bundle add steep --group development
steep init           # generates a Steepfile
```

The generated `Steepfile` is deliberately small — this is the whole configuration for checking a `lib` directory:

```ruby
target :app do
  check "lib"
  signature "sig"
end
```

Gem signatures come from `rbs collection`, not from Steep itself:

```bash
rbs collection init
rbs collection install
```

Then `bundle exec steep check` produces diagnostics like this:

```text
lib/phone.rb:46:0: MethodDefinitionMissing: module=::Phone, method=self.countries (class Phone)
```

That message is the point of Steep: it tells you the signature promised a method that the Ruby code never defines. For metaprogrammed methods — `attr_reader`, `define_method`, DSL-generated class methods — Steep needs to be told the implementation is not written with `def`, using the `@dynamic` annotation that the project's README documents:

```ruby
class Person
  # @dynamic name, contacts
  attr_reader :name
  attr_reader :contacts

  def initialize(name:)
    @name = name
    @contacts = []
  end
end
```

**What it costs:** Steep is written in Ruby and runs inside your Ruby environment, so it is a different category of CI job from a native binary. Its accuracy is high on code covered by RBS, and it will insist on the RBS layer existing before it helps you at all. If your team will not write signatures, Steep is the wrong first choice — Sorbet's `# typed: true` at least starts helping without them.

## RBS: the signature language both checkers can share

RBS is the part of this ecosystem that outlives any single checker. It describes Ruby classes, methods, constants, unions, optionals, generics and blocks in a syntax that reads like Ruby's own documentation:

```rbs
module Billing
  class Invoice
    attr_reader customer_id: Integer
    attr_reader amount_cents: Integer

    def initialize: (customer_id: Integer, amount_cents: Integer) -> void
    def label: () -> String
    def apply_discount: (percent: Numeric) -> Integer
    def note: (String?) -> void
  end
end
```

It ships with Ruby as a bundled gem, so the CLI is already on any supported install:

```bash
rbs validate                    # check your signatures themselves are well formed
rbs prototype rb lib/billing/invoice.rb   # generate a first draft from Ruby code
rbs collection init
rbs collection install           # pull signatures declared by your gems
```

`rbs prototype rb` is the honest answer to "we have no signatures": it parses your Ruby and writes out a draft `sig/` tree you then correct by hand. Note that `attr_reader` and friends are declared in RBS as `attr_reader name: String`, which is exactly why Steep needs the `@dynamic` escape hatch for the Ruby side.

**What it costs:** RBS is not a checker. Running `rbs validate` proves your signature files are syntactically valid and internally consistent; it does not prove your Ruby code matches them. You still need Steep (or another RBS-aware checker) for that. RBS is a substrate, not a product.

## TypeProf: inference as a starting point, not a gate

TypeProf takes the opposite approach: read the Ruby code and **infer** the types, with no signatures required. It ships with Ruby, installs with a single gem command, and its README is explicit that it is an experimental type-level interpreter.

```bash
gem install typeprof
typeprof --init                  # writes typeprof.conf.jsonc for the editor integration
typeprof lib/billing/invoice.rb  # print inferred signatures for a file
```

The output is an RBS sketch that you can paste into `sig/`. That makes TypeProf a genuinely useful migration tool: run it across a directory, look at where the inference is confident, and use those files as the seed for RBS before turning on Steep. The `--init` command plus the VS Code extension gives you inline inferred types while reading unfamiliar code, which is its own kind of value.

**What it costs:** It is experimental, it has to load the code it analyses, and inference cannot tell you what the code *should* accept — only what it currently does. Do not build a CI gate on TypeProf. Use it to bootstrap signatures, then delete it from your pipeline.

## The Pitfalls That Decide Whether Adoption Survives

**1. Pick one checker, not two.** Sorbet speaks RBI; Steep speaks RBS. They are different formats with different generation pipelines (Tapioca vs `rbs collection`). Teams that run both end up writing signatures twice and disabling whichever one is noisier that week.

**2. Do not start at `# typed: strict`.** Sorbet's ratchet exists precisely because strict-at-once fails on any Rails app. Start with `# typed: true`, raise the sigil in new files by default (a CI check on `git diff` enforces that), and let old files follow.

**3. `T.untyped` is where types go to die.** Tapioca generates `T.untyped` for anything it cannot infer from a gem. Every `T.untyped` in a method signature disables checking for the values flowing through it. Treat each one as a to-do, not a permanent answer.

**4. Metaprogramming is the false-positive engine.** ActiveRecord scopes, `delegate`, `define_method`, `method_missing` and DSLs that generate class methods all produce errors that are technically true and practically noise. Sorbet handles most of this through generated RBI; Steep handles it with `@dynamic` and RBS that declares the generated methods. Budget time for the first week of whack-a-mole.

**5. A generated signature tree needs a regeneration step in CI.** If `tapioca gems` (Sorbet) or `rbs collection install` (Steep) is not in your workflow, a gem upgrade makes the checker lie. Add it to the same job as `bundle install`.

**6. Runtime sigs are not a substitute for tests.** Sorbet's `sig` blocks can raise `TypeError` in production. That is a great safety net, and a terrible primary strategy: it moves the failure from your test suite to your customer's request.

## Where This Fits Your Stack

Type checking is one layer of a Ruby stack that has several. If you are still choosing the pieces around it, our [Ruby ORM comparison](../2026-07-30-ruby-orm-libraries-activerecord-sequel-rom-rb/) covers where ActiveRecord's dynamic finders fight your signatures hardest, the [Ruby HTTP client comparison](../2026-08-15-ruby-http-clients-faraday-httparty-http-rb-comparison/) shows what typed request objects look like in practice, and the [Ruby testing framework guide](../2026-07-06-ruby-testing-frameworks-rspec-minitest-capybara/) explains what Steep and Sorbet do *not* catch. If your server process is still undecided, the [Puma vs Passenger vs Unicorn comparison](../2026-09-08-ruby-app-servers-puma-passenger-unicorn-comparison/) has the deployment trade-offs.

## FAQ

**Do I need RBS if I use Sorbet?**
No. Sorbet reads RBI files in `sig/` and generates gem signatures with Tapioca. RBS is the format Steep and TypeProf share and the one that ships with Ruby; you only need it if you are using an RBS-based checker or publishing signatures for other people.

**Can Sorbet and Steep run in the same repository?**
Technically you can invoke both binaries, and Steep's own documentation notes `rbs prototype` can emit RBI from an existing signature. In practice you would be maintaining two signature sets for the same methods, so choose one checker for enforcement and keep the other out of CI.

**Is TypeProf stable enough to gate a pull request?**
No. Its own README calls it an experimental type-level interpreter, and inference describes current behaviour rather than intended contracts. Use it to bootstrap RBS and for editor hints, not as a blocking check.

**Does `# typed: strict` work with ActiveRecord?**
Only after Tapioca has generated the gem's RBI, which is what declares dynamic finders, scopes and attribute methods. Without generated RBI, strict mode reports hundreds of missing methods in a Rails model that is perfectly valid at runtime.

**How long does adoption realistically take?**
With Sorbet you can have a single directory checked and enforced in an afternoon, then ratchet file by file; the slow part is eliminating `T.untyped` from the signatures you rely on. With Steep, the slow part is writing the first `sig/` tree — that step is why `rbs prototype rb` exists.

**Which one has the better editor experience?**
Sorbet's language server (`srb tc --lsp`) and Steep's (`steep langserver`) both give inline errors and go-to-definition. TypeProf's value in the editor is different: it shows you inferred types while you read code that has no signatures at all.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Ruby Type Checking in 2026: Sorbet vs Steep vs RBS + TypeProf — Which One Fits Your Codebase?",
  "description": "A practical comparison of Sorbet, Steep, RBS and TypeProf for Ruby: how each tool gets its types, setup commands, where metaprogramming breaks it, and a decision table for choosing exactly one.",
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
