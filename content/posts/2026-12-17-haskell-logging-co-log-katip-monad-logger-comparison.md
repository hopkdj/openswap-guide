---
title: "Haskell Logging in 2026: co-log vs Katip vs monad-logger Compared"
date: "2026-12-17"
tags: ["haskell", "logging", "libraries", "observability"]
draft: false
description: "Three Haskell logging frameworks, three philosophies: co-log's composable LogAction, Katip's structured namespaces and scribes, and monad-logger's monad-transformer simplicity. Compared with real code, dependency counts and maintenance data from December 2026."
---

# Haskell Logging in 2026: co-log vs Katip vs monad-logger Compared

Haskell's logging situation is quietly absurd: the three libraries that matter are all maintained, all small, and **completely incompatible with one another** — `co-log` has 16 build-depends, Katip has 23, and monad-logger has 18, yet none of them shares a `LogAction` type. Pick wrong and you will be refactoring function signatures across every module that logs.

The good news is that the choice is mostly about one question: do you want **structured context** (Katip), **composable log actions** (co-log), or **just log in a monad transformer and move on** (monad-logger)? Here is the 2026 picture with real repository data and code from each project.

## TL;DR: The 2026 Verdict

- **Shipping a service that needs queryable, structured logs? → Katip.** Key-value contexts, namespaces, per-scribe severity and verbosity, and a documented Elasticsearch backend. You pay for it with 23 dependencies and a heavier API.
- **Want composable logging that fits an effect system, with a base-only core? → co-log.** `co-log-core` depends only on `base`, `LogAction` is a contravariant function, and `co-log-polysemy` plugs into effect stacks. Current release v0.7.0.1 with commits through December 2026.
- **Inherited a Yesod codebase or want the shortest path to `logInfoN "started"`? → monad-logger.** 18 dependencies, built on fast-logger, and Template Haskell helpers that stamp source locations. Simplest API, smallest star count (39).

If your application already uses `polysemy` or `effectful`, choose co-log. If you need to ship logs into Elasticsearch and filter per sink, choose Katip. If you just want to log lines today, monad-logger.

## The Three Libraries Side by Side

| | **co-log** | **Katip** | **monad-logger** |
|---|---|---|---|
| GitHub stars | **265** | **216** | **39** |
| Latest release | **v0.7.0.1** | **0.4.0.0** | **0.3.40** |
| Last commit | 2026-12-15 | 2025-09-03 | 2025-03-10 |
| Direct dependencies | **16** (`co-log-core`: `base` only) | **23** | **18** |
| Model | `LogAction m msg`, contravariant | Severity + verbosity, namespaces, scribes | `MonadLogger` transformer, TH locations |
| Structured context | Via message type | **Yes — `ToJSON` payloads, namespaces** | No (message is `Text`) |
| Backends | `co-log-core` actions, rotation module | **Scribes**, incl. `katip-elasticsearch` | fast-logger (stdout, stderr, file) |
| License | **MPL-2.0** | BSD-3-Clause | MIT |
| Effect-system bridge | `co-log-polysemy` | Monad typeclass | Any `MonadIO` |

Two secondary data points worth knowing: Katip's README claims production use "since 2015" and "hundreds of millions of messages" logged to files and Elasticsearch. And monad-logger's stdout and file runners are built on **fast-logger** (`kazu-yamamoto/logger`, 163 stars, last touched 2026-11-24), which is where its buffering and rotation behaviour comes from.

## Choosing in Ten Seconds

| Your situation | Use | Why |
|---|---|---|
| Service logs must be searchable by field | **Katip** | Structured `LogContexts` with `ToJSON` payloads |
| Polysemy/effectful stack | **co-log** (or `co-log-polysemy`) | Composes as an effect, core has one dependency |
| Yesod app or a quick CLI | **monad-logger** | One import, `runStdoutLoggingT`, done |
| You want to swap sinks at runtime | **Katip** | Scribes can be registered and unregistered live |
| Corporate policy allows MPL but not long dep trees | **co-log** | 16 deps total; core is `base`-only |
| You need source file and line on every message | **monad-logger** | Template Haskell splices capture the call site |

## co-log: Logging as a Composable Function

co-log's premise is that logging is a function `msg -> m ()`, wrapped in a `LogAction` newtype, which makes it a `Contravariant` functor. That sounds academic until you need to drop a field, reformat messages, or fan out to two sinks — those become ordinary function composition rather than framework configuration.

The README tutorial is honest about the migration cost. It starts with a function that calls `putStrLn`, then refactors it:

```haskell
processLinesLog :: (WithLog env Message m, MonadIO m) => m ()
processLinesLog = do
    line <- liftIO TextIO.getLine
    case Text.length line of
        0 -> do
            logWarning "Empty input"
            processLinesLog
        n -> do
            logDebug "Correct line"
            logInfo $ "Line length: " <> Text.pack (show n)
```

and runs it by building one action out of two:

```haskell
main :: IO ()
main = do
    let action = cmap fmtMessage logTextStdout
    usingLoggerT action processLinesLog
```

`cmap` adapts the message type, `fmtMessage` renders a `Message` to text, and `logTextStdout` is the sink. The `WithLog env Message m` constraint is the catch: **your functions must be polymorphic in `m`**. Retrofitting logging into code that is hard-wired to `IO` means changing type signatures across the call graph — the README lists this explicitly as step one of the refactor.

The pay-off is portability. The library family is split so the core stays tiny:

- `co-log-core` — the `LogAction` type and general idea, depends only on `base`
- `co-log` — ready-made actions, message formatting, `Colog.Rotation` for file rotation, `Colog.Pure` for pure logging
- `co-log-polysemy` — the same core as a Polysemy effect

Licensing is the one thing to check before adopting: co-log is **MPL-2.0**, a file-level copyleft. Linking against it is fine; modifying its files obliges you to publish those files.

## Katip: Structured Logs, Namespaces and Scribes

Katip is the only one of the three that treats a log line as a **record**. Its README's feature list is essentially the design document: key-value data as JSON objects, a typeclass for log payloads, automatic capture of host, PID, thread ID, module and line location, plus environment and system name, and per-scribe verbosity and severity filtering.

A trimmed version of the repository's `katip/examples/example.hs` shows the plumbing:

```haskell
main :: IO ()
main = do
  handleScribe <- mkHandleScribe ColorIfTerminal stdout (permitItem InfoS) V2
  let mkLogEnv = registerScribe "stdout" handleScribe defaultScribeSettings
                   =<< initLogEnv "MyApp" "production"
  bracket mkLogEnv closeScribes $ \le -> do
    let s = MyState mempty mempty le
    runStack s $ do
      $(logTM) InfoS "Started"
      katipAddNamespace "confrabulation" $
        katipAddContext (ConfrabLogCTX 42) $ do
          $(logTM) DebugS "Widget run with extra namespace and context"
      $(logTM) InfoS "Namespace and context are back to normal"
      katipNoLogging $
        $(logTM) DebugS "You'll never see this message"
```

The concepts map cleanly onto operations concerns:

- **Scribes** are sinks. `mkHandleScribe` with `ColorIfTerminal` and `permitItem InfoS` means "colourise on a terminal, drop everything below `InfoS`". `registerScribe` and `unregisterScribe` let you hot-swap sinks; `closeScribes` is blocking and flushes.
- **Verbosity (`V0`–`V3`)** controls how much of the structured payload a given scribe receives — you can log rich context everywhere and let the file scribe keep only the basics.
- **Namespaces** are hierarchical (`main.confrabulation`), which is how you get per-subsystem log routing without a global config file.
- **Context** is any `ToJSON` type with a `LogItem` instance; it merges with the context above it as you enter deeper blocks.

`katipAddContext` is the feature that sells the library: the payload is typed Haskell, and the JSON output is generated from it, so a field cannot be misspelled in a format string. The cost is ceremony — the example's context type alone needs `ToJSON`, `ToObject` and `LogItem` instances — plus 23 dependencies, including `aeson`, `resourcet`, `unliftio`-adjacent machinery and `microlens`.

## monad-logger: The Transformer You Already Understand

monad-logger is the smallest idea of the three: a `MonadLogger` class, a `LoggingT` transformer, and a set of convenience runners. Its README is one line — "A monad transformer approach for logging" — plus a note that it provides Template Haskell functions for source locations. Usage is what you would guess:

```haskell
{-# LANGUAGE OverloadedStrings #-}
import Control.Monad.Logger

main :: IO ()
main = runStdoutLoggingT $ do
  logInfoN "worker started"
  logWarnN "queue depth above threshold"
```

Two API families exist, and mixing them is the usual source of confusing output:

- `logInfoN`, `logWarnN`, `logErrorN` (and `logInfoNS` with a source tag) log plain text with **no location** — the `N` stands for "no location".
- `$(logInfo) "message"` is a Template Haskell splice that captures the **file and line of the call site**. Same for `logDebug`, `logWarn`, `logError`.

Runners are batteries-included: `runStdoutLoggingT`, `runStderrLoggingT` and `runFileLoggingT "app.log"` all delegate to fast-logger, which gives you its locking and buffering. The dependency list is 18 packages including `conduit`, `conduit-extra`, `resourcet`, `stm-chans` and `lifted-base` — noticeably heavier than the "transformer" framing suggests, because the file runner is built on a conduit pipeline.

Where monad-logger wins is integration: it is the logging layer Yesod uses, so a Yesod project gets consistent `logInfoN` output without adding a framework. Where it loses is structure — messages are `Text`, so you cannot filter logs by tenant, user or request ID at the sink, and there is no concept of a namespace.

## Pitfalls: What Actually Bites

- **Budget for the signature refactor in co-log.** The `WithLog` constraint must appear in every function that logs. Code written directly against `IO` needs its types rewritten before the first log line compiles; the project's own tutorial walks through this because nobody escapes it.
- **Katip's severity and verbosity are different axes.** Severity (`DebugS`…`EmergencyS`) is attached to the message; verbosity (`V0`…`V3`) is a per-scribe filter on how much of the payload is included. Using `permitItem` with a low severity on a verbose scribe is the usual way to accidentally silence your own debugging.
- **Forgetting `closeScribes` loses the tail of the log.** Scribes buffer. `bracket mkLogEnv closeScribes` is not decoration — without it, the last messages before shutdown can disappear.
- **`logInfoN` and `$(logInfo)` look interchangeable and are not.** Pick one convention per codebase; a codebase with both produces logs where some lines have locations and some do not.
- **MPL-2.0 is not MIT.** co-log's licence permits use in proprietary software but requires that modifications to co-log's own files be published. If that is a problem for your legal review, Katip (BSD-3) or monad-logger (MIT) are the alternatives.
- **None of these libraries publishes comparative benchmarks.** Fast logging claims are marketing until measured on your message shapes. If throughput matters, benchmark with your real payload size — and remember fast-logger's buffered path is what monad-logger uses under the hood, while co-log's `logTextStdout` writes through an action you choose.

## FAQ

**Which Haskell logging library should a new project use in 2026?**
If logs need to be queried by field — tenant, request ID, module — use Katip. If the project uses an effect system such as Polysemy, use co-log. For a straightforward service where you want structured output later, monad-logger is the quickest start but the hardest to retrofit structure into.

**Is co-log still maintained?**
Yes. The repository shows release v0.7.0.1 and commits through December 2026, and the family includes `co-log-core`, `co-log-polysemy` and benchmarks. Its licensing (MPL-2.0) is a more common adoption blocker than maintenance.

**How do I get file and line numbers in monad-logger?**
Use the Template Haskell splices — `$(logInfo) "message"` — instead of `logInfoN`. The splice captures the call site at compile time; the `N` variants log without a location.

**Can Katip write to Elasticsearch?**
Yes, through the `katip-elasticsearch` backend in the same repository, which uses `bloodhound`. The scribe abstraction is designed for exactly this: you can register several scribes, give each its own severity and verbosity, and swap them at runtime.

**What does Katip's verbosity actually do?**
It filters the structured payload per scribe. Each `LogItem` instance declares which keys are permitted at each verbosity via `payloadKeys`, so a file scribe at `V1` can record much less than an Elasticsearch scribe at `V3` for the same message.

**Do any of these work without Template Haskell?**
Katip's convenience functions have non-TH variants, monad-logger's `N` functions do not use TH, and co-log's core has no TH dependency at all. TH is used for source locations (monad-logger, Katip) and for deriving instances, not for the logging mechanism itself.

## Where Logging Sits in a Haskell Service

Logging is the layer that touches everything else. In an effect-system codebase, `co-log-polysemy` is the natural fit — our [Haskell effect systems comparison](../2026-09-19-haskell-effect-systems-effectful-polysemy-fused-effects-mtl/) covers how `polysemy`, `effectful` and `mtl` structure those stacks, and logging is usually the first effect you add. If you are picking log formats with a team used to another language, the trade-offs are the same as in [Python logging libraries](../2026-07-01-python-logging-libraries-loguru-structlog-logbook-jsonlogger-picologging/), where structured context versus plain text is the same fork in the road. And when those logs leave the process, they usually carry JSON — the choices for encoding them are covered in [Haskell serialization libraries](../2026-10-25-haskell-serialization-aeson-cassava-cborg-serialise/).

The summary worth remembering: **Katip for structured, queryable logs; co-log for composable actions and effect systems; monad-logger for the shortest working path.** All three are maintained, all three will log your messages — the decision is about what you want to do with the log line five minutes after it is written.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Haskell Logging in 2026: co-log vs Katip vs monad-logger Compared",
  "description": "co-log, Katip and monad-logger compared with real code, dependency counts, licence details and maintenance data: which Haskell logging framework fits structured logs, effect systems or simple services.",
  "datePublished": "2026-12-17",
  "dateModified": "2026-12-17",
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
