---
title: "statig vs rust-fsm vs sm in 2026: Rust State Machine Crates Where One Is Dormant and One Is Hierarchical"
date: "2026-12-16"
description: "statig, rust-fsm and sm compared for Rust in 2026: real API code, crates.io download counts, the hierarchy and async features statig adds, and why the 1.9M-download sm crate has not shipped a release since 2019."
tags: ["rust", "state-machine", "architecture", "crates", "workflow"]
draft: false
cover: "/img/screenshots/rust-fsm-diagram.jpg"
---

Every nontrivial Rust service eventually contains a machine that someone wrote badly. Order ingestion: `Pending → Authorized → Captured → Refunded`, with three `if` statements deciding whether a refund is legal. Device provisioning: `Registered → Claimed → Provisioned → Revoked`. Write it as an enum and a `match`, and within a month you have a 400-line `fn handle(&mut self, event: &Event)` with a `todo!()` in one arm because nobody remembered what `Claimed → Revoked` should do.

Three crates promise to fix exactly this, and their download counts say a lot: **statig at 4.8 million downloads**, **sm at 1.97 million**, **rust-fsm at 1.65 million**. What the download counts do *not* say is that `sm` last shipped a release in **November 2019** and its repository has not been touched since December 2020. Choosing between them is therefore not a style argument — it is a maintenance question wearing a syntax argument's clothes.

## TL;DR — the verdict before the details

- **statig 0.4.1** when the machine has nested states or needs async handlers. It is the only one of the three with **hierarchical superstates**, the only one with async support, and it is still maintained (last push 2025-11-29). 816 stars, 4.8M downloads.
- **rust-fsm 0.8.0** when you want a declarative DSL plus generated documentation diagrams. The `state_machine!` macro emits a module with `State`, `Input`, `Output` enums and a runtime `StateMachine`; the optional `diagram` feature renders Mermaid into your rustdoc. 265 stars, last push 2025-07-21.
- **sm 0.9.0** only inside code that already depends on it. Its compile-time model is genuinely elegant — invalid transitions are compile errors because each state is a distinct type — but **no release since 2019** makes it a liability for new services.
- **Honest fourth option:** a 60-line `enum State` plus a `fn transition(state, event) -> Result<State, Error>` with a `match`. Testable, zero dependencies, and the compiler forces exhaustiveness. If your machine has fewer than eight states, this usually wins.

The pattern across the Rust ecosystem is now clear: the crate with the nicest DSL (`rust-fsm`) is not the most downloaded, and the most elegant type-level design (`sm`) is the one nobody maintains. That gap is the whole story.

## The Three-Way Comparison

| | **statig** | **rust-fsm** | **sm** |
|---|---|---|---|
| GitHub stars | **816** | 265 | 191 |
| Last push | 2025-11-29 | 2025-07-21 | **2020-12-10** |
| Latest release | 0.4.1 (2025-07-05) | 0.8.0 (2025-07-21) | 0.9.0 (2019-11-09) |
| crates.io downloads | 4,805,012 | 1,651,870 | 1,975,554 |
| Definition style | proc-macro attribute on `impl` | `state_machine!` DSL | `sm!` macro |
| Nested states / hierarchy | **yes (`#[superstate]`)** | no | no |
| Async handlers | **yes (`async` feature)** | no | no |
| Compile-time transition safety | partial (runtime `handle`) | runtime `consume` | **full** (typestate) |
| Generated types | `State` enum + machine wrapper | `State`/`Input`/`Output` enums + module | one type per state |
| Docs diagrams | no | optional Mermaid in rustdoc | no |
| Extra features | generics, context, introspection, actions | custom alphabet types, `dsl`/`std` features | five traits, zero-cost transitions |
| Maintenance risk | low | medium | **high (dormant)** |

## Decision Matrix: Pick in Ten Seconds

| Your situation | Use | Why |
|---|---|---|
| Order / payment lifecycle with sub-states (e.g. `Refunded` inside `Closed`) | **statig** | superstates are the feature, the other two cannot express them |
| Handlers must `.await` a DB call on transition | **statig** (async feature) | only crate with async handlers/actions |
| Want a readable declarative spec your PM can review | **rust-fsm** | the DSL is the documentation |
| Want Mermaid state diagrams inside your rustdoc | **rust-fsm** | `diagram` feature, non-default |
| Enforce at compile time that a refund cannot follow a refund | **sm** | each state is its own type; invalid transitions do not typecheck |
| Greenfield service in 2026, minimal dependencies | **hand-written enum + match** | zero risk, full exhaustiveness checking |
| Auditing an old codebase already using `sm` | keep it, wrap it | the types work fine; just don't expect fixes |

## statig: The Hierarchical One

statig is the most capable of the three and the one I would default to for new code. The defining feature is **superstates**: a state can inherit transitions from a parent, which is exactly how real business lifecycles behave. The README's Blinky example — a blinking LED that stops blinking when a button is pressed — shows the mechanism in 20 lines:

```rust
#[derive(Default)]
pub struct Blinky;

pub enum Event {
    TimerElapsed,
    ButtonPressed
}

#[state_machine(initial = "State::led_on()")]
impl Blinky {
    #[state(superstate = "blinking")]
    fn led_on(event: &Event) -> Outcome<State> {
        match event {
            Event::TimerElapsed => Transition(State::led_off()),
            _ => Super
        }
    }

    #[state(superstate = "blinking")]
    fn led_off(event: &Event) -> Outcome<State> {
        match event {
            Event::TimerElapsed => Transition(State::led_on()),
            _ => Super
        }
    }

    #[superstate]
    fn blinking(event: &Event) -> Outcome<State> {
        match event {
            Event::ButtonPressed => Transition(State::not_blinking()),
            _ => Super
        }
    }
}
```

Note the three possible returns from a handler: `Handled` (nothing changed), `Transition(next_state)`, and `Super` (delegate to the superstate). That single mechanism replaces what is otherwise a cross-product of states and transitions — `ButtonPressed` is declared once and applies to both LED states.

Driving the machine is three lines:

```rust
let mut state_machine = Blinky::default().state_machine();
state_machine.handle(&Event::TimerElapsed);
state_machine.handle(&Event::ButtonPressed);
```

statig also supports **async actions and handlers** behind the `async` feature, plus generics, a context type, introspection, and a no-macro mode. Version 0.4.x is pre-1.0, so expect breaking changes between minor versions — pin your exact version. Downloads: **4,805,012**. Repository: active, last push 2025-11-29.

The cost: the proc macro rewrites your `impl`, so IDE navigation into handlers is imperfect, and error messages inside the macro are harder to read than plain `match` errors.

## rust-fsm: The Declarative DSL

rust-fsm's selling point is that the machine is a *specification*, not code. The circuit breaker example from its README:

```rust
use rust_fsm::*;

state_machine! {
    #[derive(Debug)]
    #[repr(C)]
    /// A Circuit Breaker state machine.
    circuit_breaker(Closed)

    Closed(Unsuccessful) => Open [SetupTimer],
    Open(TimerTriggered) => HalfOpen,
    HalfOpen => {
        Successful => Closed,
        Unsuccessful => Open [SetupTimer]
    }
}
```

That macro expands to a module `circuit_breaker` containing an `Impl` struct that implements `StateMachineImpl`, plus `State`, `Input` and `Output` enums and a `StateMachine` type alias. Driving it:

```rust
let mut machine = circuit_breaker::StateMachine::new();

// Consume the `Successful` input. No state transition is performed.
let _ = machine.consume(&circuit_breaker::Input::Successful);

// Consume the `Unsuccessful` input. The machine moves to `Open`
// and returns the output produced by the transition (`SetupTimer`).
let output = machine.consume(&circuit_breaker::Input::Unsuccessful).unwrap();
```

Cargo, with the DSL feature explicitly enabled:

```toml
rust-fsm = { version = "0.8", default-features = false, features = ["dsl"] }
```

Two differentiators worth knowing. First, `consume()` returns `Result<&Output, TransitionImpossibleError>` — an invalid input is a **runtime** error you must handle, not a compile error. Second, the non-default `diagram` feature generates **Mermaid state diagrams straight into your rustdoc**, which is the closest thing any of these crates has to living documentation:

![rust-fsm rustdoc page with auto-generated circuit breaker state diagram](/img/screenshots/rust-fsm-diagram.jpg "The rust-fsm diagram feature rendering the README's circuit breaker into rustdoc")

The DSL supports custom alphabet types (your own `Input`/`Output`/`State` types via fully qualified paths), `#[derive(...)]` attributes on generated enums, and an explicit visibility for the generated module. Downloads: **1,651,870**; stars 265; last push 2025-07-21. Pre-1.0 at 0.8.0, so pin it.

## sm: Beautiful, Dormant, and Still Good

`sm` takes the most interesting approach of the three: **the state machine is a type**, and each transition consumes the machine and returns a new value of a *different type*. Invalid sequences are rejected by the compiler, not at runtime. Its `Lock` example:

```rust
extern crate sm;
use sm::sm;

sm! {
    Lock {
        InitialStates { Locked, Unlocked }

        TurnKey {
            Locked => Unlocked
            Unlocked => Locked
        }

        Break {
            Locked, Unlocked => Broken
        }
    }
}

fn main() {
    use Lock::*;
    let lock = Machine::new(Locked);
    let lock = lock.transition(TurnKey);

    assert_eq!(lock.state(), Unlocked);
    assert_eq!(lock.trigger().unwrap(), TurnKey);
}
```

Because `transition` takes `self` by value, you cannot hold two valid machines and you cannot forget to handle the new state — the old state's type no longer exists in the scope where it mattered. The crate exposes **five traits**, one optional `sm!` macro, and a zero-sized abstraction: transitions are erased at compile time, so the runtime cost is literally zero.

And then the maintenance picture: **1,975,554 downloads**, 191 stars, **last release 0.9.0 in November 2019, last commit December 2020**. It is not broken, it is not deprecated, and it still compiles on modern Rust for most use cases, but nobody is fixing edge cases. For a new 2026 service, adopting a crate with a six-year release gap to model your payment lifecycle is how you end up maintaining a fork.

## The Pitfalls Nobody Writes Down

**Hierarchy can hide a transition.** In statig, a `Super` arm that silently falls through to a superstate means pressing a button during a timer callback does something you did not read in that function. Write tests that drive the machine through every event from every state; `#[state_machine]` will not do it for you.

**`consume` errors are runtime errors.** In rust-fsm, `TransitionImpossibleError` arrives at the call site. If you `.unwrap()` it, a malformed webhook literally panics your handler. Map it into your domain error enum and return a 409.

**Hyphen versus underscore in the crate name.** The crate is `rust-fsm` on crates.io but the import path is `rust_fsm::*`. Auto-import will find it; copying a snippet from a blog that says `use rustfsm` will not compile.

**`sm` needs ownership, not `&mut self`.** The typestate model means `transition()` consumes the value. Code that passes `&mut Machine` around (typical for any machine stored in a struct field) needs `Option<Machine>` plus `take()`/`replace()`, which is the ergonomic tax of compile-time guarantees.

**Pre-1.0 crates break in minor releases.** statig at 0.4.1 and rust-fsm at 0.8.0 are both pre-1.0 with a documented history of breaking API changes in `0.x` bumps. Pin exact versions (`=0.4.1`) or vendor.

**Don't reach for a machine at all.** If there are three states and one guard condition, an enum and a `match` is 15 lines and the compiler checks exhaustiveness. Libraries pay off somewhere around state five, event three, and the first time someone asks "can a refunded order be shipped again?"

## Where This Fits Among Other State Machine Stacks

The state machine pattern is the same problem in every ecosystem, and the trade-offs differ sharply by language. Our [Java state machine comparison](../2026-12-03-java-state-machine-libraries-spring-statemachine-squirrel-stateless4j/) shows a trio where two of three libraries are abandoned — the same maintenance trap as `sm`, but worse. For the Go equivalent, the [Go state machine libraries guide](../2026-07-23-go-state-machine-libraries-looplab-fsm-stateless-gofsm/) covers `looplab/fsm`, `stateless` and `gofsm`. And if your machine describes UI or workflow screens rather than business state, the [JavaScript state machine comparison with XState and SML](../2026-06-21-state-machine-libraries-xstate-sml-transitions/) is the better starting point, because XState's `transition` and `xstate/fsm` split mirrors exactly the statig-versus-rust-fsm ergonomics debate in Rust.

## FAQ

**Which Rust state machine crate has the best maintenance record in 2026?**
statig. It has the most recent push (2025-11-29), the most downloads (4.8M), and the largest feature set. rust-fsm is second with a 2025-07-21 push. `sm` has had no release since 2019.

**Can statig handle async database calls inside a transition?**
Yes, with the `async` feature enabled, handlers and actions can be `async`. The other two crates have no async support at all.

**What is a superstate and do I need one?**
A superstate groups states and holds transitions shared by all of them. In the Blinky example, `ButtonPressed` is defined once on `blinking` instead of once per LED state. If your lifecycle has sub-states (for example `Retrying` and `Degraded` inside `Authorized`), you want statig.

**How does rust-fsm validate transitions?**
At runtime. `consume()` returns a `Result`, and an input that has no transition from the current state yields `TransitionImpossibleError`. The alternative is `sm`, where invalid transitions fail to typecheck.

**Is `sm` safe to use in 2026?**
Mechanically yes — it compiles, has no unsafe-heavy code, and its typestate model is sound. Strategically no if you want bug fixes: the last release was 2019 and the last commit 2020. Wrap it behind your own `enum` and keep the option of replacing it.

**Do these crates work no_std or embedded?**
`sm` is the lightest (zero-sized, no alloc) and has been used in embedded contexts. rust-fsm can be built with `default-features = false` and only `dsl`. statig depends on `Default` and a proc macro, which some embedded toolchains handle poorly.

**How do I generate a state diagram from my Rust machine?**
With rust-fsm's non-default `diagram` feature, which emits Mermaid blocks into your rustdoc. For statig and `sm` there is no built-in export — write the diagram by hand or generate it from the transition table in a test.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "statig vs rust-fsm vs sm in 2026: Rust State Machine Crates Where One Is Dormant and One Is Hierarchical",
  "description": "statig, rust-fsm and sm compared for Rust: hierarchical states and async in statig, the state_machine! DSL and Mermaid docs in rust-fsm, typestate safety in the dormant sm crate, with real code and download counts.",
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
