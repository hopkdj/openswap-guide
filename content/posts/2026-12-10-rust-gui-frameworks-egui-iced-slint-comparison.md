---
title: "Rust GUI in 2026: egui vs Iced vs Slint — Which One Actually Ships a Desktop App?"
date: "2026-12-10"
tags: ["rust", "gui", "egui", "iced", "slint", "desktop-apps", "developer-tools"]
draft: false
description: "egui vs Iced vs Slint compared in 2026 with real code: immediate-mode vs Elm vs declarative markup, licensing traps, repaint cost, platform support, and which toolkit to bet your desktop app on."
cover: "/img/screenshots/egui-rust-gui-cover.jpg"
---

Rust's promise for desktop software is simple: one binary, no runtime, no garbage collector pauses, no installer drama. The part nobody puts on the landing page is that the toolkit you choose decides whether you ship in three weeks or spend three months fighting a framework that renders differently than it lays out.

In 2026 three toolkits dominate the conversation, and they are not variations on a theme — they are three different theories of what a GUI is. **egui** treats the frame as the unit of truth. **Iced** treats state transitions as the unit of truth. **Slint** treats a declarative markup file as the unit of truth, and compiles it ahead of time.

This comparison is written for someone who has a real app to ship: a tool, an internal dashboard, a cross-platform utility, or a device UI.

![egui is an immediate-mode GUI library for Rust](/img/screenshots/egui-rust-gui-cover.jpg "egui renders every frame from scratch, which is why it is so fast to iterate with")

## TL;DR: Pick by Shape of App, Not by Stars

- **egui** — pick it for tools, debuggers, inspectors, internal dashboards, and anything where *you* are the primary user. Immediate mode makes iteration absurdly fast, and `eframe` compiles the same code to desktop and WebAssembly. **32,759 stars, Apache-2.0, last push 2026-12-08.**
- **Iced** — pick it when you want an Elm-style architecture with explicit messages and a clean `update`/`view` split, and you expect the app to grow for years with multiple contributors. **32,252 stars, MIT, last push 2026-12-09.**
- **Slint** — pick it when a designer owns the UI, or when the target is an embedded panel with constrained memory, or when you need the same interface from Rust, C++, JavaScript, and Python. **24,922 stars, last push 2026-12-10** — but read the license section before you commit.
- If you only need a terminal interface, stop here and read about [Rust TUI frameworks](../2026-08-26-rust-tui-frameworks-ratatui-cursive-crossterm-comparison/) instead. If you want a web front end wrapped in a native shell, the [Tauri vs Wails vs Neutralino comparison](../2026-08-01-electron-alternatives-tauri-wails-neutralinojs-comparison/) is the relevant decision.

## The Comparison Table (Live Data, December 2026)

| Dimension | egui | Iced | Slint |
|---|---|---|---|
| GitHub stars | **32,759** | **32,252** | **24,922** |
| Last push | 2026-12-08 | 2026-12-09 | 2026-12-10 |
| License | Apache-2.0 | MIT | GPL / royalty-free / commercial (custom) |
| Model | immediate mode | retained, Elm architecture | declarative markup, compiled ahead of time |
| UI defined in | Rust code | Rust code (`view` returns widgets) | `.slint` files + generated bindings |
| Rendering | `glow` (OpenGL) or `wgpu` via `eframe` | `wgpu` | own renderer with backend abstraction |
| Desktop | yes | yes | yes |
| Web / Wasm | yes (`eframe`) | yes | yes |
| Mobile | experimental | experimental | yes (embedded and mobile targets) |
| Embedded / MCU | no | no | **yes** |
| Language bindings | Rust only | Rust only | Rust, C++, JavaScript, Python |
| Design tooling | none (code-first) | none (code-first) | `slint-viewer`, SlintPad, editor live preview |
| Accessibility | AccessKit on Windows/macOS via `eframe` | in progress | in progress |
| Learning curve | low | medium | low for markup, medium for the binding layer |

The numbers are close enough that popularity is not a tiebreaker. The license column and the "UI defined in" column are the ones that decide real projects.

## Decision Matrix

| Your situation | Choose | Why |
|---|---|---|
| Internal tool, one developer, needs to exist next week | **egui** | Zero architecture ceremony; state lives in a struct, UI is a function of it |
| Devtool plugin or inspector panel | **egui** | Immediate mode is built for "show me everything about this object right now" |
| Long-lived app with several contributors | **Iced** | Messages and `update` give you reviewable, testable state transitions |
| A designer hands you a mockup | **Slint** | `.slint` markup maps to design files far better than imperative Rust |
| Embedded Linux panel, low memory | **Slint** | Designed for constrained targets; the other two are not |
| Same UI from Rust and C++ teams | **Slint** | Multi-language bindings are the core feature |
| Closed-source commercial desktop app | **egui** or **Iced** | Both are permissive; Slint's default licensing needs a commercial agreement |
| Charts and plots inside a control panel | **egui** | The ecosystem of immediate-mode plotting widgets is the richest |
| You want the smallest dependency tree | **Iced** or **Slint** | `eframe` pulls in `winit`, `image`, graphics, and clipboard crates |

## egui: Immediate Mode, Immediate Progress

egui inverts the usual GUI bargain. There is no widget tree you mutate. Every frame, you call functions that both *describe* and *draw* the UI, reading your application state directly:

```rust
ui.heading("My egui Application");
ui.horizontal(|ui| {
    ui.label("Your name: ");
    ui.text_edit_singleline(&mut name);
});
ui.add(egui::Slider::new(&mut age, 0..=120).text("age"));
if ui.button("Increment").clicked() {
    age += 1;
}
ui.label(format!("Hello '{name}', age {age}"));
ui.image(egui::include_image!("ferris.png"));
```

That is the entire mental model. No `setText`, no signal wiring, no `Rc<RefCell<>>` gymnastics to get a callback to update a label. Because the frame reads state directly, a label is never stale — a class of bug simply does not exist.

`eframe` is the official application shell, and it handles the boring parts: windowing through `winit`, rendering through `glow` or `wgpu`, clipboard, and the same code compiling to desktop or WebAssembly. That is why the egui web demo runs in a browser with no rewrite.

### Where egui wins

- **Iteration speed.** Add a slider in one line. This is why internal tools and devtool GUIs gravitate to it.
- **No retained state to corrupt.** There is no tree to desync from your model.
- **Permissive license.** Apache-2.0, no commercial conversation required.
- **Accessibility is not ignored.** Optional AccessKit support is enabled by default in `eframe`, providing native accessibility APIs on Windows and macOS; other platforms get an experimental built-in screen reader.

### Where egui loses

- **It redraws.** Immediate mode means the frame is cheap to write and not always cheap to run. An idle egui app still needs a repaint policy — request repaints when state changes rather than spinning at full rate, or your laptop fan will tell you about it.
- **Dependency weight.** `eframe` pulls `winit`, `image`, graphics crates, clipboard crates, and more. If you care about a 4 MB binary, this is not the toolkit for it.
- **Text-heavy layout is fiddly.** Paragraph reflow, rich text editing, and complex table layouts take more work than in retained-mode toolkits.
- **Rust only.** No C++ or Python consumers.

## Iced: The Elm Architecture, in Rust

Iced makes you name things. State is a struct, changes are messages, and the UI is a pure function of state:

```rust
use iced::widget::{button, column, text, Widget};

impl Counter {
    pub fn view(&self) -> impl Widget<Message> {
        column![
            button("+").on_press(Message::Increment),
            text(self.value).size(50),
            button("-").on_press(Message::Decrement),
        ]
    }
}
```

Messages are handled in one place:

```rust
impl Counter {
    pub fn update(&mut self, message: Message) {
        match message {
            Message::Increment => {
                self.value += 1;
            }
            Message::Decrement => {
                self.value -= 1;
            }
        }
    }
}
```

And the entry point is a single line:

```rust
fn main() -> iced::Result {
    iced::run(Counter::update, Counter::view)
}
```

The payoff is architectural, not cosmetic. `update` is a pure-ish function from `(state, message)` to `state`, which means you can unit-test application logic without instantiating a window. In a team, that is worth more than any widget.

### Where Iced wins

- **Reviewable architecture.** A pull request that adds a message and a branch in `update` is easy to reason about.
- **MIT license.** The least restrictive option of the three.
- **Clean separation** between layout (`view`), state transitions (`update`), and effects.
- **Native renderer on `wgpu`**, with no OpenGL legacy path to debug.

### Where Iced loses

- **Boilerplate scales with features.** Every interaction needs a message variant; large apps accumulate long `match` blocks unless you decompose aggressively.
- **The API has moved.** Tutorials written against the older `Application` trait do not match the current `iced::run(update, view)` entry point. Check the version before copying code.
- **Widget coverage is good but not exhaustive.** You will write custom widgets for specialized controls, and custom widget plumbing is the least pleasant part of the ecosystem.

![Slint uses declarative markup compiled ahead of time](/img/screenshots/slint-rust-gui.jpg "Slint separates the interface description from application logic and generates bindings")

## Slint: Markup That Compiles

Slint takes the opposite bet from the other two: the interface should not be written in a general-purpose programming language at all. You write `.slint` files, and they are compiled ahead of time into native code.

```slint
export component HelloWorld inherits Window {
    width: 400px;
    height: 400px;

    Text {
        y: parent.width / 2;
        x: parent.x + 200px;
        text: "Hello, world";
        color: blue;
    }
}
```

Properties, bindings, and hierarchy live in the markup; the business logic connects from Rust, C++, JavaScript, or Python. The tooling is the differentiator: `slint-viewer` renders a `.slint` file directly, SlintPad is an online editor, and editor extensions give live preview while you type — a workflow that feels like front-end development rather than systems programming.

Because the markup is compiled, expressions are evaluated with generated code rather than interpreted at runtime, which is how Slint reaches embedded targets that the other two cannot address.

### Where Slint wins

- **Designer-friendly.** A `.slint` file is reviewable by someone who does not write Rust.
- **Multi-language.** The same interface serves Rust, C++, JavaScript, and Python teams.
- **Embedded and mobile targets**, including microcontrollers.
- **Live preview tooling** that shortens the design loop dramatically.

### Where Slint wins less

- **Licensing requires a decision.** The default is a copyleft-style arrangement with royalty-free and commercial options; for a closed-source product you need to resolve this before you build a business on it. This is the single most important line in this article.
- **You maintain two languages.** Markup plus Rust, with a generated binding layer between them. For small tools that overhead is not worth it.
- **Smaller ecosystem** than egui's immediate-mode widget collection, especially for charts and data-dense views.

## Pitfalls That Will Bite You

**1. Read the license before the tutorial.** Slint's licensing model is not Apache-2.0 or MIT. If your product is closed source, price the commercial option early — retrofitting a license decision after launch is expensive.

**2. Immediate mode has a repaint cost.** egui apps that spin at display refresh rate will drain a battery. Use repaint requests tied to state changes, and measure idle CPU with `htop` before shipping.

**3. Copy code against the version you actually have.** Iced's example in its own README uses `iced::run(Counter::update, Counter::view)`; most blog posts still show the older `Application` trait. egui and Slint have also had breaking releases. Pin versions and read the changelog.

**4. CJK and emoji need font work.** All three require you to bundle fonts for non-Latin scripts; system font fallback on Linux is inconsistent across distributions. Ship the font, not a hope.

**5. Accessibility is a work in progress everywhere.** egui's AccessKit support covers Windows and macOS through `eframe`; Iced and Slint are still filling gaps. If accessibility compliance is a requirement, budget for real testing on each target platform.

**6. HiDPI and Wayland are still where bugs live.** Test at 125% and 150% scaling on both X11 and Wayland before you call a release done.

**7. Do not pick a toolkit for its benchmark.** All three render a settings dialog faster than your users can perceive. Pick for iteration speed, architecture, license, and target platform — in that order.

## FAQ

### Which Rust GUI toolkit is best for beginners in 2026?

egui. You can have a working window with a slider in about twenty lines, and there is no architecture to learn first. Iced is the better second toolkit because its message/update model teaches you how to structure a growing application.

### Is egui suitable for production desktop apps?

Yes, for a specific class of app: tools, dashboards, inspectors, and utilities where fast iteration matters more than pixel-perfect native styling. It is less suitable when you need a large team, complex text editing, or strict platform look-and-feel.

### Can I use Slint in a closed-source commercial product?

Only with the appropriate license. Slint offers royalty-free and commercial licensing alongside its copyleft option, and the terms are not the same as MIT or Apache-2.0. Decide before you build, not after.

### Iced or egui for a long-lived application?

Iced. Its explicit state transitions survive team growth and code review better than immediate-mode UI code. Choose egui if the app is a tool that you personally iterate on daily and the UI is mostly "show this value, let me tweak that parameter".

### Do any of these run on mobile or embedded devices?

Slint targets embedded and mobile explicitly and is the only one of the three designed for microcontroller-class hardware. egui and Iced both have experimental mobile support and reasonable WebAssembly support, but neither is aimed at embedded panels.

### How big are the binaries?

It depends far more on your dependency choices than on the toolkit. `eframe` pulls in windowing, image, graphics, and clipboard crates, so egui apps tend to start larger; Iced and Slint apps can be trimmed more aggressively. Measure with `cargo bloat` rather than trusting a blog number — including this one.

If you are still deciding between a native toolkit and a web-wrapped shell, our [Tauri vs Wails vs Neutralino comparison](../2026-08-01-electron-alternatives-tauri-wails-neutralinojs-comparison/) covers the alternative path in detail, and the [Rust web framework comparison](../2026-07-13-rust-web-frameworks-actix-web-rocket-axum/) is the right next read if your "desktop app" turns out to need a server component.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Rust GUI in 2026: egui vs Iced vs Slint — Which One Actually Ships a Desktop App?",
  "description": "egui vs Iced vs Slint compared in 2026 with real code: immediate-mode vs Elm vs declarative markup, licensing traps, repaint cost, platform support, and which toolkit to bet your desktop app on.",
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
