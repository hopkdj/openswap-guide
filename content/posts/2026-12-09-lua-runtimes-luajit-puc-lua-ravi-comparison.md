---
title: "LuaJIT vs PUC Lua vs Ravi in 2026: Which Lua Runtime Should You Actually Embed?"
date: "2026-12-09"
tags: ["lua", "runtime", "performance", "embedded-scripting", "developer-tools"]
draft: false
cover: "/img/screenshots/lua-runtime.jpg"
---

Your game engine ships a scripting layer. Your reverse proxy runs policy code written by customers. Your network appliance exposes a plugin API. In all three cases you picked Lua — and then, quietly, you picked a *runtime*: the stock interpreter, LuaJIT, or something stranger like Ravi. That choice determines whether a hot loop costs 40 ms or 4 ms, whether you can bind C structs without writing glue code, and whether your plugin ABI survives the next five years.

Most teams inherit the decision from a two-line `Makefile` someone wrote in 2014 and never revisit it. That is a mistake. In 2026 the three main options have diverged sharply: **LuaJIT** is still the performance king but lives on Lua 5.1 semantics, **PUC Lua 5.4** is the compatibility baseline every library targets, and **Ravi** trades ubiquity for optional static typing and an LLVM backend. This guide is the comparison I wish existed when I had to embed a scripting layer into a packet-processing daemon and discovered, the hard way, that "Lua is Lua" is false.

## TL;DR: The 30-Second Verdict

**Embed LuaJIT** if raw throughput, low GC pauses, and a mature FFI matter more than language modernity — it is still the default choice for game engines, proxies, and appliances. **Embed PUC Lua 5.4** if you care about correctness, integers, `<close>`/`<const>` attributes, upstream support, and a 20-year compatibility promise; it is also the only runtime that behaves identically everywhere. **Choose Ravi** when your workload is numeric, you can annotate hot paths with types, and you want JIT *or* ahead-of-time compilation without abandoning the Lua language you already know.

Do not pick a runtime by benchmark alone. Pick it by **ABI risk**: LuaJIT freezes you to Lua 5.1-era C API semantics, and that is a one-way door for your plugin ecosystem.

## Runtime Comparison at a Glance

Star counts and last-commit dates pulled live from GitHub on 2026-12-09.

| Dimension | LuaJIT | PUC Lua (lua/lua) | Ravi |
|---|---|---|---|
| GitHub stars | **5,869** | **10,502** | **1,264** |
| Last push | 2026-11-28 | 2026-12-08 | 2026-11-27 |
| Language level | Lua 5.1 + selected 5.2 extensions | Lua 5.4 (full) | Lua 5.3 + type annotations |
| Execution model | Tracing JIT + interpreter fallback | Bytecode interpreter | LLVM JIT + AOT (`ravic`) + interpreter |
| FFI | Built in (`ffi` module), no glue code | Requires C modules | Via C modules |
| Integers | Doubles only (no 64-bit int subtype) | Native 64-bit integers | 64-bit integers |
| Optional static typing | No | No | **Yes** (`local x: integer`) |
| Architecture support | x86, x64, ARM, ARM64, PPC, MIPS | Any C99 target | x86-64, ARM64 (LLVM-dependent) |
| Install footprint | Small, single static lib | Tiny, ~30 source files | Larger (LLVM toolchain) |
| License | MIT | MIT | MIT |
| Upgrade risk | Frozen at 5.1 semantics | Upstream tracks new releases | Small community, slower cadence |

The star gap is not a popularity contest you should read naively: `lua/lua` is the canonical mirror the entire ecosystem vendors from, while LuaJIT's count reflects a project whose last *major* release cadence is deliberately glacial.

## Decision Matrix: Match the Runtime to the Job

| Your situation | Pick | Why |
|---|---|---|
| Game engine, plugin sandbox, config DSL with hot reload | **LuaJIT** | JIT warms up fast on hot loops; FFI lets you call engine C functions with zero bindings |
| Long-lived product where plugins must keep working for a decade | **PUC Lua 5.4** | Stable C API, integer semantics, upstream maintenance, no 5.1 freeze |
| Numeric kernels (signal processing, physics, scoring) written by non-C programmers | **Ravi** | Type annotations let LLVM generate real machine code for arithmetic loops |
| Shipping to exotic CPUs / embedded MIPS routers | **PUC Lua** | Only option with a portable C99 interpreter on every target |
| You need to *compile* a Lua program to a standalone binary | **Ravi** (`ravic`) or LuaJIT + static linking | AOT path is explicit in Ravi; LuaJIT requires extra work |
| Maximum ecosystem compatibility (rocks, docs, Stack Overflow answers) | **PUC Lua 5.4** first, LuaJIT second | 5.1-era answers dominate; 5.4 is the current target of new libraries |

## LuaJIT — Still the Fastest Thing With a Lua Parser

LuaJIT (5,869★, last push 2026-11-28) is Mike Pall's tracing JIT. It is not "Lua with a JIT bolted on" — it is a separate implementation with its own interpreter, its own allocator strategy, and a trace compiler that specializes aggressively on the paths your program actually takes.

Two properties make it irreplaceable in production:

1. **The FFI.** You can declare C types inside Lua and call them directly, no `ffi.cdef`-free C shim, no SWIG, no bindings generator:

```lua
local ffi = require("ffi")

ffi.cdef[[
typedef struct { double x, y, z; } vec3;
double vec3_dot(vec3 a, vec3 b);
]]

local lib = ffi.load("./libvec.so")
local a = ffi.new("vec3", 1, 2, 3)
local b = ffi.new("vec3", 4, 5, 6)
print(lib.vec3_dot(a, b))   -- 32
```

That single feature is why proxies, game engines, and network appliances standardized on LuaJIT: policy code can touch C structs at native speed without a binding layer to maintain.

2. **Predictable warm-up on real workloads.** Tracing JITs behave badly on branch-heavy code, but LuaJIT's interpreter is fast enough that cold paths are not a disaster. In practice you get "fast immediately, faster after a few thousand iterations."

Build it from the official mirror:

```bash
git clone https://github.com/LuaJIT/LuaJIT.git
cd LuaJIT
make -j"$(nproc)"            # add XCFLAGS=-DLUAJIT_ENABLE_LUA52COMPAT for 5.2 bits
sudo make install            # installs luajit, libluajit-5.1.so, headers
```

**The cost you accept:** LuaJIT implements **Lua 5.1**. No native 64-bit integers, no `<close>` variables, no `<const>` attributes, no `goto` improvements from 5.2+, and `LUAJIT_ENABLE_LUA52COMPAT` only closes part of the gap. If your product promises "standard Lua", embedding LuaJIT is a compatibility debt you take on forever.

## PUC Lua 5.4 — The Boring Correct Choice

The official repository (10,502★, actively pushed) is the reference implementation. It is roughly 30 C files, has no dependencies, compiles on anything with a C99 compiler, and is the runtime every rock, tutorial, and language binding is tested against.

The 5.4 line brought the features that make Lua defensible as a *production* language rather than a scripting toy:

- **Real 64-bit integers** with separate float subtype and defined overflow/wrap semantics.
- **`<const>` and `<to-be-closed>` variable attributes** — deterministic cleanup without `pcall` gymnastics.
- **Generational garbage collection mode**, which cuts pause times in allocation-heavy workloads.

Build and install:

```bash
git clone https://github.com/lua/lua.git
cd lua
make linux            # or: make macosx / make posix / make guess
make test             # runs the official test suite
sudo make install INSTALL_TOP=/usr/local
```

Embedding is a five-call sequence that has not changed in fifteen years — which is exactly the point:

```c
lua_State *L = luaL_newstate();
luaL_openlibs(L);
if (luaL_dostring(L, "return 6 * 7") != LUA_OK) {
    fprintf(stderr, "%s\n", lua_tostring(L, -1));
}
printf("%lld\n", (long long)lua_tointeger(L, -1));
lua_close(L);
```

**The cost you accept:** no JIT. Numeric loops run at interpreter speed, typically several times slower than optimized native code. For policy scripts, config evaluation, and request routing that is fine. For per-packet processing it is not.

## Ravi — Types and LLVM for the Numeric Middle Ground

Ravi (1,264★, last push 2026-11-27) is Dibyendu Majumdar's Lua 5.3 dialect with **optional static typing**. You annotate variables, parameters, and returns; the JIT (and the `ravic` ahead-of-time compiler) uses those annotations to emit specialized machine code.

```lua
-- typed: LLVM can keep this in registers
local function norm2(a: number[], n: integer): number
   local s: number = 0.0
   for i: integer = 1, n do
      s = s + a[i] * a[i]
   end
   return s
end

-- untyped: falls back to dynamic semantics, exactly like Lua
local function norm2_dyn(a, n)
   local s = 0.0
   for i = 1, n do s = s + a[i] * a[i] end
   return s
end
```

Build it (CMake, LLVM required):

```bash
git clone https://github.com/dibyendumajumdar/ravi.git
cd ravi
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DLLVM_DIR="$(llvm-config --cmakedir)" ..
make -j"$(nproc)"
./ravi -v          # JIT interpreter
./ravic -O2 prog.lua   # ahead-of-time compile path
```

The appeal is narrow but real: you keep Lua syntax and the Lua C API, you gain typed arithmetic that closes much of the gap to C on array-heavy kernels, and you get an AOT option for shipping binaries. The trade-off is a small community, an LLVM build dependency (painful in minimal containers), and an architecture matrix limited to what LLVM targets you can ship.

## Benchmarks Without Self-Deception

Every runtime comparison you read — including the numbers in project READMEs — is guilty until proven otherwise. Tracing JITs look spectacular on `for i=1,1e8` arithmetic and mediocre on string-heavy, branchy, allocation-heavy code. Published claims from the projects themselves: LuaJIT's documentation describes order-of-magnitude speedups over the reference interpreter on compute-heavy benchmarks; Ravi's docs report C-like performance for typed numeric loops; PUC Lua makes no performance claims at all, which is the most honest position of the three.

Rather than trust a blog table, run the harness against your own workload:

```lua
-- bench.lua — run with: luajit bench.lua / lua bench.lua / ravi bench.lua
local function now() return os.clock() end

local function workload(n)
   local acc = 0
   for i = 1, n do
      local x = i * 0.5
      if x % 3 == 0 then acc = acc + x else acc = acc - x * 0.25 end
   end
   return acc
end

for _, n in ipairs{1e5, 1e6, 1e7} do
   local t0 = now()
   local r = workload(n)
   print(string.format("n=%-9d %.1f ms  (%.6f)", n, (now() - t0) * 1000, r))
end
```

Measure four things, not one: **steady-state throughput**, **p99 latency after warm-up**, **peak RSS**, and **GC pause distribution**. LuaJIT usually wins the first two on compute loops; PUC Lua often wins peak RSS and predictability; Ravi wins only where types are present on the hot path.

## Migration and Coexistence Pitfalls

**You cannot port LuaJIT code to 5.4 by changing the interpreter.** The reverse is also true. Concretely:

- **Integers.** 5.1 has only doubles. Code that relies on `2^53` wraparound, `string.format("%d", x)` with huge values, or bitwise ops via `bit`/`bit32` will behave differently under 5.4's 64-bit integers. Audit every `math.floor`, modulo, and hash function.
- **`goto`, `<close>`, `<const>`.** Present in 5.4, absent in LuaJIT. If your plugin API exposes them, you have silently excluded LuaJIT.
- **FFI lock-in.** Once third-party plugins import `ffi`, adopting PUC Lua means rewriting every plugin. Treat the FFI as a public API surface, because it is one.
- **JIT-unfriendly patterns.** `pcall` in hot loops, megamorphic table access, and string concatenation in tight loops deoptimize traces. A LuaJIT migration that keeps interpreter-era code often delivers a fraction of the expected speedup.
- **Ravi type annotations are not portable.** A file containing `local x: integer` will not parse under PUC Lua or LuaJIT. Keep typed kernels in separate modules behind a feature check.

## Where the Runtime Fits in a Real Service Stack

A runtime is not the whole product. Once you have picked one, the surrounding layers decide whether the thing is operable: how you expose HTTP, how you talk to the database, how you test it. If you are building a service rather than a sandbox, our [Lua web framework comparison](../2026-09-28-lua-web-frameworks-lapis-lor-sailor-comparison/) covers Lapis, Lor and Sailor on top of exactly these runtimes. For the data layer, the [Lua database driver roundup](../2026-11-15-lua-database-drivers-luasql-pgmoon-lua-resty-mysql/) compares LuaSQL, pgmoon and lua-resty-mysql — note that pgmoon's coroutine-based socket handling behaves differently under LuaJIT's FFI than under the stock interpreter. And whatever you embed, the [Lua testing framework guide](../2026-09-05-lua-testing-frameworks-busted-luaunit-luassert-comparison/) explains how to run the same spec suite against multiple runtimes in CI, which is the only reliable way to catch 5.1-versus-5.4 semantic drift before your users do.

## FAQ

**Is LuaJIT still maintained in 2026?**
Yes. The repository shows commits through late November 2026, and the 2.1 branch remains a rolling release. Maintenance is conservative — fixes and architecture support arrive, but language-level features do not. Plan for Lua 5.1 semantics permanently.

**Can I use Lua 5.4 libraries on LuaJIT?**
Sometimes, if they are pure Lua and avoid 5.2+ syntax. Anything using native integers, `<close>`, or 5.4-only standard library functions will break. C modules must be compiled against the LuaJIT headers, not the 5.4 ones.

**Which runtime should I choose for an embedded device with 8 MB RAM?**
PUC Lua. It has the smallest and most portable interpreter, no JIT code cache, and no LLVM dependency. Strip the standard library modules you do not need and you can fit comfortably.

**Does Ravi replace LuaJIT for performance work?**
Only for typed numeric code. On string handling, table manipulation, and general scripting, Ravi behaves like an interpreter and LuaJIT remains far ahead. Ravi's advantage is the AOT path and readable typed kernels.

**How do I keep a plugin ABI stable across runtime upgrades?**
Expose a narrow C ABI of your own (a struct of function pointers) and let plugins talk to that instead of the raw `lua_State`. Then a runtime swap is your problem, not your plugin authors'.

**What about LuaJIT on ARM64 and Apple silicon?**
The 2.1 branch supports ARM64, including Apple silicon, and it is what most distributions ship. Verify your specific build flags — the interpreter-only build silently loses most of the performance argument.

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "LuaJIT vs PUC Lua vs Ravi in 2026: Which Lua Runtime Should You Actually Embed?",
  "description": "A practical comparison of LuaJIT, PUC Lua 5.4 and Ravi for embedded scripting: performance characteristics, FFI, integer semantics, build commands, and migration pitfalls.",
  "datePublished": "2026-12-09",
  "dateModified": "2026-12-09",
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
