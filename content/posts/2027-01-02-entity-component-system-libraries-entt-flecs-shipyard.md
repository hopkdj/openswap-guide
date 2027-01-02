---
title: "EnTT vs Flecs vs Shipyard: Choosing an Entity Component System in 2027"
date: "2027-01-02"
tags: ["cpp", "rust", "gamedev", "ecs", "game-development"]
draft: false
cover: "/img/screenshots/flecs-explorer.jpg"
---

Your simulation has 40,000 entities, twelve component types, and a frame budget of 8 milliseconds. At that point the choice of an entity component system (ECS) is no longer an academic question about architecture purity — it decides how much time your team spends fighting the data model versus shipping content.

This comparison looks at the three libraries that dominate open source ECS work heading into 2027: **EnTT** (C++, 13,357 stars), **Flecs** (C99 core with a C++17 API, 8,932 stars), and **Shipyard** (Rust, 903 stars). All three are actively maintained — commits landed on December 26, 2026, January 1, 2027, and November 20, 2026 respectively — and all three are permissively licensed. They are not interchangeable, though, and picking the wrong one costs you months.

## TL;DR

- **Pick EnTT** if you ship C++ and want a header-only library that drops into an existing engine. It is the most widely deployed of the three (Mojang uses it in Minecraft, Esri in the ArcGIS Runtime SDKs) and it gives you sparse-set performance without owning your main loop.
- **Pick Flecs** if your world is data-driven: relationships between entities, prefabs, hierarchies, runtime-editable components, and a web-based Explorer you can open next to the running build. Its archetype storage is built for "millions of entities" claims and its C99 core means non-C++ teammates can read the API.
- **Pick Shipyard** if your project is Rust and you want EnTT-style sparse sets plus a scheduler that parallelizes systems for you. It is the smallest community of the three, so budget time for reading source code.

None of these are bad choices. Each is the right answer for a different kind of team.

## The Three Contenders at a Glance

| Library | Language | Stars (Jan 2027) | License | Latest release | Storage model | Standout feature |
|---|---|---|---|---|---|---|
| **EnTT** | C++20, header-only | 13,357 | MIT | v4.0.0 | Sparse sets, optional grouping | Signals, runtime reflection, execution graph (`entt::organizer`) |
| **Flecs** | C99 core, C++17 wrapper | 8,932 | MIT | v4.2.0 | Archetype / struct-of-arrays | Relationships, prefabs, hierarchies, query language, Explorer UI |
| **Shipyard** | Rust | 903 | MIT OR Apache-2.0 | 0.11.5 (crates.io) | Sparse sets with grouping | Derive-based components, parallel systems, workload tracing |

A note on methodology: every number above was pulled from the project's GitHub API or crates.io on January 2, 2027. Performance claims in this article come from each project's own documentation and from the storage model each library implements — I did not run a synthetic bake-off, and neither does any honest comparison without publishing its harness.

## Which One Fits Your Project?

| Your situation | Recommendation | Why |
|---|---|---|
| Existing C++ engine, you want to bolt ECS onto it | **EnTT** | Header-only, no build-system takeover, no opinionated world object |
| Simulation with lots of entity-to-entity links (inventory, factions, targeting) | **Flecs** | Relationships are first-class; EnTT models them as plain component arrays |
| You need to inspect and edit live state while the build runs | **Flecs** | Its Explorer talks to a running process over a socket or runs in the browser via WebAssembly |
| Rust codebase, systems should auto-parallelize | **Shipyard** | `World::run` schedules systems and splits workloads across threads by default |
| WebAssembly demo or browser sandbox | **Flecs** | The library runs in the browser with Emscripten without source changes |
| You need maximum ecosystem proof and third-party tutorials | **EnTT** | Largest user base of the three by a wide margin |
| Team is uncomfortable with C++ templates | **Flecs** | C99 API is plain functions and macros; the C++ layer is optional |

## EnTT: The Header-Only C++ Default

EnTT is what most C++ teams reach for first, and with good reason: it is a single include (`<entt/entt.hpp>`) that gives you a registry, component pools, views, signals, and a small reflection system. There is no world object that owns your loop and no mandatory scheduler — you call `registry.view<>()` inside whatever update function you already have.

The canonical loop looks like this, taken from the project README and slightly trimmed:

```cpp
#include <entt/entt.hpp>

struct position { float x; float y; };
struct velocity { float dx; float dy; };

void update(entt::registry &registry, float dt) {
    auto view = registry.view<const position, velocity>();

    view.each([dt](const auto &pos, auto &vel) {
        vel.dx += pos.x * dt;
        vel.dy += pos.y * dt;
    });

    // range-for with structured bindings works too
    for (auto [entity, pos, vel] : view.each()) {
        // entity is the entt::entity handle
    }
}

int main() {
    entt::registry registry;

    const auto e = registry.create();
    registry.emplace<position>(e, 10.f, 20.f);
    registry.emplace<velocity>(e, 1.f, 2.f);

    update(registry, 1.f / 60.f);
    registry.destroy(e);
}
```

Integration is deliberately boring, which is the point:

```cmake
find_package(EnTT REQUIRED)
target_link_libraries(my_game PRIVATE EnTT::EnTT)
```

Two details matter when you plan adoption. **EnTT v4 requires a compiler that supports at least C++20**, and its own test suite expects CMake 3.28 or newer (3.28 is also the version at which the `FetchContent` behaviors most projects rely on stabilized). If you are still on C++17 and cannot move, you are stuck on the v3 series — a real constraint for studios with long-lived vendors SDKs. Second, EnTT deliberately does **not** ship a scheduler: `entt::organizer` builds a dependency graph and lets you execute it, but wiring threads is your job. That is freedom for engine programmers and extra work for gameplay programmers.

The library earns its popularity through breadth as much as speed: delegate/signal handling for event dispatch, `entt::resource_cache` for asset handles, a sparse-set based hash map, and non-intrusive reflection that makes serialization tractable.

## Flecs: A Data Model, Not Just a Registry

Flecs started from the same place as EnTT — a fast way to store components on entities — and then grew a data model on top. The **C99 core is zero-dependency**, which is why it compiles into embedded targets and browsers, and the C++17 API is a type-safe wrapper that avoids STL containers in its hot paths.

Here is the official C99 example, verbatim in structure:

```c
typedef struct {
  float x, y;
} Position, Velocity;

void Move(ecs_iter_t *it) {
  Position *p = ecs_field(it, Position, 0);
  Velocity *v = ecs_field(it, Velocity, 1);

  for (int i = 0; i < it->count; i++) {
    p[i].x += v[i].x;
    p[i].y += v[i].y;
  }
}

int main(int argc, char *argv[]) {
  ecs_world_t *ecs = ecs_init();

  ECS_COMPONENT(ecs, Position);
  ECS_COMPONENT(ecs, Velocity);

  ECS_SYSTEM(ecs, Move, EcsOnUpdate, Position, Velocity);

  ecs_entity_t e = ecs_insert(ecs,
    ecs_value(Position, {10, 20}),
    ecs_value(Velocity, {1, 2}));

  while (ecs_progress(ecs, 0)) { }
}
```

The C++ API reads closer to modern engine code:

```cpp
struct Position { float x, y; };
struct Velocity { float x, y; };

int main() {
  flecs::world ecs;

  ecs.system<Position, const Velocity>()
    .each([](Position& p, const Velocity& v) {
      p.x += v.x;
      p.y += v.y;
    });

  auto e = ecs.entity()
    .insert([](Position& p, Velocity& v) {
      p = {10, 20};
      v = {1, 2};
    });

  while (ecs.progress()) { }
}
```

What separates Flecs is everything around that loop. **Relationships** are components used as edges, so "Pilot likes Spaceship" is a triple you can query:

```cpp
struct Likes { };

auto spaceship = ecs.entity("Spaceship");
auto pilot = ecs.entity("Pilot").add<Likes>(spaceship);

// all entities that like the spaceship
auto likers = ecs.query_builder<const Likes>()
    .term(spaceship).build();

likers.each([](flecs::entity e, const Likes&) {
  // ...
});
```

Prefabs, hierarchies (child-of is built in), runtime component definitions, unit annotations, and a JSON serializer come standard. The repository claims 13,000+ tests in CI and a code base that builds in under five seconds — the latter matters more than it sounds when you are iterating on template-heavy code.

Flecs also ships **Explorer**, a browser-based inspector that connects to your running application. It is not a mockup — the screenshot below is the real thing, running Flecs 4.1 in WebAssembly with a live entity tree on the left and the component inspector on the right:

![Flecs Explorer showing an entity hierarchy and component inspector](/img/screenshots/flecs-explorer.jpg "Flecs Explorer inspecting a running entity component system")

Build integration is a plain subdirectory add:

```cmake
add_subdirectory(external/flecs)
target_link_libraries(my_game PRIVATE flecs)
```

## Shipyard: Rust's Sparse-Set Answer

Shipyard is the smallest of the three and the most interesting Rust option for people who like EnTT's model. Its author says so directly in the README: **Shipyard borrows EnTT's core data structure (the sparse set) and grouping model**, then adds a Rust-safe API and a workload scheduler.

```rust
use shipyard::{Component, IntoIter, View, ViewMut, World};

#[derive(Component)]
struct Position { x: f32, y: f32 }

#[derive(Component)]
struct Velocity { dx: f32, dy: f32 }

fn movement(mut positions: ViewMut<Position>, velocities: View<Velocity>) {
    for (pos, vel) in (&mut positions, &velocities).iter() {
        pos.x += vel.dx;
        pos.y += vel.dy;
    }
}

fn main() {
    let mut world = World::new();
    world.add_entity((
        Position { x: 0.0, y: 0.0 },
        Velocity { dx: 1.0, dy: 2.0 },
    ));
    world.run(movement);
}
```

Add it with cargo:

```toml
[dependencies]
shipyard = { version = "0.11", features = ["parallel", "proc", "serde1"] }
```

Default features include `parallel` (workload threading and parallel iterators), `proc` (the `Component` derive), and `std`. Optional ones worth knowing: `extended_tuple` raises tuple arity from 10 to 32 at the cost of roughly 4x build time, `thread_local` supports non-`Send` components, and `tracing` reports workload and system execution for profiling.

The trade-off is community size. 903 stars means fewer Stack Overflow answers, fewer third-party crates that integrate with it, and a higher chance you are reading the source to understand an error. If your team is comfortable there, Shipyard's API is markedly more ergonomic than hand-rolling a scheduler around a bare ECS. If not, the Rust ecosystem's default answer is `bevy_ecs`, which drags in Bevy's plugin model — see our [Rust game engine comparison](../2026-09-11-rust-game-engines-bevy-fyrox-macroquad/) for how that trade plays out.

## Storage Models: Why Sparse Sets and Archetypes Diverge

You cannot evaluate these libraries on API alone, because their performance envelope is set by data layout.

**Sparse sets (EnTT, Shipyard).** Each component type keeps a dense array of values plus a sparse array mapping entity index to slot. Lookup and removal are O(1) with no table migration, so adding a component to one entity in a million-entity world is cheap. Iteration over a view touches one dense array per component and skips entities missing a component. The cost shows up when you iterate many components: you are interleaving several arrays of different orderings.

**Archetypes (Flecs).** Entities with identical component sets live in the same table, stored struct-of-arrays. Iterating a query walks whole tables sequentially, which is the fastest possible pattern for CPU caches. The cost is structural change: adding or removing a component moves the entity to another table, so mutation is more expensive than in a sparse set, and a codebase that creates a unique component signature per entity type ends up with hundreds of sparsely populated tables.

Practical consequence: if your entities change shape constantly (loot, status effects, power-ups), sparse sets absorb that cheaply. If your world reaches a steady state and you tick millions of rows per frame, archetypes reward you. Both libraries let you group or reorder storage to narrow the gap — EnTT exposes component grouping, Shipyard exposes grouping, Flecs orders tables by query.

Whatever you choose, you will eventually need a physics layer with its own solver and body storage; our [physics engine comparison](../2026-06-25-physics-simulation-engines-bullet3-box2d-jolt-physics/) covers how Bullet, Box2D, and Jolt model that, and the [game engine build server guide](../2026-06-07-self-hosted-game-engine-build-servers-godot-bevy-defold-ci-cd-guide/) is the companion piece for keeping the pipeline that compiles all of this fast.

## Pitfalls Worth Knowing Before You Commit

1. **Structural changes inside iteration.** Creating or destroying entities while a view is live invalidates iterators. EnTT expects you to collect entities first and destroy later (or use its signals/collectors); Flecs defers commands inside systems; Shipyard enforces borrow rules at the type level and will simply refuse to compile the naive version. Porting code that works in one library, unchanged, into another is where the bugs come from.
2. **Entity handles are not stable across destruction.** `entt::entity` packs index and version bits, so a destroyed handle is invalid rather than dangling — but you must check `registry.valid()`. `flecs::entity` carries a generation too. Never cache raw pointers into component storage unless you explicitly enabled pointer stability.
3. **Archetype/table explosion.** A component type that is only ever instantiated with one value (an "is-boss" flag) should be a zero-size tag. If you encode that distinction in the component's type instead, you multiply tables.
4. **Build times.** EnTT is header-only and template-heavy; a translation unit that includes `<entt/entt.hpp>` and instantiates many views is not free to compile. Shipyard's `extended_tuple` feature costs about 4x build time. Flecs advertises sub-5-second builds, and that is measured on the library itself, not on your code.
5. **Version jumps.** EnTT v4 dropped C++17 support and wants C++20. If you pin dependencies loosely you will discover this during a CI run rather than during design.
6. **Serialization is where ECS designs bite.** Flecs has reflection and JSON out of the box; EnTT needs you to supply reflection or hand-written serializers; Shipyard has a `serde1` feature. Plan snapshot/load before you have 300 component types.

## FAQ

**Is EnTT really used in production games?**
Yes. The project README lists Minecraft (Mojang) and the ArcGIS Runtime SDKs (Esri) among its users, and the library's GitHub topics page collects more. 13,357 stars and commits in the last week of December 2026 make it the most actively social proofed option here.

**Can Flecs run without C++?**
Yes. The core is a zero-dependency C99 library; the C++17 API is a wrapper. Mixed C/C++ projects, embedded targets, and WebAssembly builds are all documented use cases, and the Explorer runs in the browser through Emscripten.

**Shipyard vs Bevy ECS — which should a Rust team choose?**
If you are already using Bevy for rendering and windowing, use `bevy_ecs` and stop thinking about it. Choose Shipyard when you want a standalone ECS with an explicit world and scheduler, without adopting Bevy's plugin architecture and release cadence.

**Do I need a scheduler?**
Not necessarily, but almost every team ends up writing one. EnTT intentionally omits a threaded scheduler and provides `entt::organizer` for the graph; Flecs ships a lockless multi-core scheduler; Shipyard's `World::run` parallelizes systems by default. If you do not want to own that code, weight this heavily.

**Which is fastest?**
Nobody credible answers this without publishing a harness, and the three projects run benchmarks that favor their own data layout. Reason about your access pattern instead: rarely-changing signatures and huge sequential scans favor Flecs's archetypes; constant structural churn favors EnTT's and Shipyard's sparse sets. Then measure with your own entity counts.

**Are these libraries only for games?**
No. They are general-purpose ways to store heterogeneous data with runtime-composed types — simulation, robotics, digital twins, and agent-based modeling all use the pattern. The constraint is not the domain, it is whether your data fits "entities with optional components".

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "EnTT vs Flecs vs Shipyard: Choosing an Entity Component System in 2027",
  "description": "A practical comparison of EnTT, Flecs, and Shipyard — storage models, real GitHub activity, code examples, and a decision matrix for picking an entity component system in 2027.",
  "datePublished": "2027-01-02",
  "dateModified": "2027-01-02",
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
