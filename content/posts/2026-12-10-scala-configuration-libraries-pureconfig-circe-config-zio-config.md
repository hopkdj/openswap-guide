---
title: "Scala Configuration in 2026: PureConfig vs circe-config vs ZIO Config — Stop Writing Loader Code"
date: "2026-12-10"
tags: ["scala", "configuration", "pureconfig", "zio", "circe", "developer-tools"]
draft: false
description: "PureConfig vs circe-config vs ZIO Config compared with real Scala code: HOCON decoding, sealed traits, env overrides, error reporting, and the version traps that break builds in 2026."
cover: "/img/screenshots/pureconfig-scala-cover.jpg"
---

Every Scala service eventually grows a file that nobody wants to own: the loader. Forty lines of `config.getString("db.host")`, a `.toInt`, a `Try`, a fallback, a hand-written match on a string that was supposed to be an enum. It compiles. It is also completely untyped — rename a field in your `case class` and the compiler stays silent while production breaks at 3 a.m.

The fix has existed for years: derive the loader from the type instead of writing it. Three libraries do this, with three different philosophies, and the choice between them is more consequential than most teams admit — because configuration code is the code you touch during incidents.

This is a hands-on comparison of **PureConfig**, **circe-config**, and **ZIO Config** in late 2026, with real dependency coordinates, real decoding code, and the pitfalls that cost actual hours.

## TL;DR: The Verdict

- **Use PureConfig** for a conventional Scala service — Akka, http4s, Play, plain `main`. It is the lowest-ceremony option, reads HOCON/JSON/`.properties`, and its derivation handles sealed traits and value classes out of the box. **1,540 stars, last push 2026-12-06, MPL-2.0.**
- **Use circe-config** if your service already decodes JSON with circe everywhere else. One decoder model for HTTP bodies and config files is genuinely less cognitive load — but accept that the library is small (**131 stars**) and its README still shows an older version than the current release.
- **Use ZIO Config** if you are on ZIO and want what the other two do not offer: composable sources, generated documentation, and a report telling you *where each value came from*. **243 stars, v4.1.3, Apache-2.0.**
- **Never** let any of them read a raw `Config` object deep inside business logic. Load once at the edge, pass a typed case class. All three libraries encourage this; only one of them makes it hard to cheat.

## Side-by-Side Comparison (Live Data, December 2026)

| Dimension | PureConfig | circe-config | ZIO Config |
|---|---|---|---|
| GitHub stars | **1,540** | 131 | 243 |
| Last push | 2026-12-06 | 2026-12-08 | 2026-12-09 |
| Latest release | `0.17.12` (per docs) | `v0.10.2` | `v4.1.3` |
| License | MPL-2.0 | Apache-2.0 | Apache-2.0 |
| Formats | HOCON, JSON, `.properties` | HOCON, JSON, `.properties` (via Typesafe Config) | anything with a provider: HOCON, JSON, YAML, env, CLI, maps |
| Decoder style | type-class derivation | circe `Decoder` derivation | `Config[A]` description + derivation |
| Sealed traits | automatic via `type` field | via circe's derived ADT decoding | built-in |
| Error messages | `ConfigReaderFailures` with origin path | circe `DecodingFailure` | structured `Config.Error` with source spans |
| Docs generation | no | no | **yes** |
| Provenance report | no | no | **yes** |
| Best fit | any Scala stack | circe-centric codebases | ZIO applications |

The star counts tell an honest story: PureConfig is the default choice by an order of magnitude, and the other two are specialized tools with smaller, more focused user bases. That is not a quality ranking — it is a maintenance-risk ranking.

## Decision Matrix

| Your situation | Choose | Reason |
|---|---|---|
| New service, no strong effect-system preference | **PureConfig** | One dependency, one import, derivation does the rest |
| Existing circe codebase with shared DTOs | **circe-config** | Same `Decoder` instances for HTTP and config |
| ZIO service with layered dependencies | **ZIO Config** | Sources compose; config is part of the environment |
| You must document every setting for ops | **ZIO Config** | Generated docs and provenance reports |
| Multi-format config (YAML + env + CLI flags) | **ZIO Config** | Providers are first-class and stackable |
| You need the smallest possible dependency surface | **circe-config** | Thin wrapper over Typesafe Config plus circe |
| Legacy Scala 2.12 code | **PureConfig** | Broadest cross-version support in the family |
| You want compile-time failure on missing keys | **PureConfig** or **ZIO Config** | Both surface errors at load with a typed result |

## PureConfig: The Boring Correct Answer

PureConfig's premise is stated plainly in its own README: you define *what* to load, and the library provides *how*. Derivation happens at compile time, so a misspelled field in your config becomes a typed `Left`, not a `NoSuchElementException`.

### Dependency

```scala
// Scala 2.13+
libraryDependencies += "com.github.pureconfig" %% "pureconfig" % "0.17.12"

// Scala 3 — note the different artifact name
libraryDependencies += "com.github.pureconfig" %% "pureconfig-core" % "0.17.12"
```

That artifact split is the first trap. Copy-pasting the Scala 2 line into a Scala 3 build gets you a confusing eviction warning rather than a compile error, because `pureconfig` still resolves — it just brings the wrong derivation macro.

### Types first, config second

```scala
import pureconfig._
import pureconfig.generic.auto._

case class Port(number: Int) extends AnyVal

sealed trait AuthMethod
case class Login(username: String, password: String) extends AuthMethod
case class Token(token: String) extends AuthMethod
case class PrivateKey(pkFile: java.io.File) extends AuthMethod

case class ServiceConf(
  host: String,
  port: Port,
  useHttps: Boolean,
  authMethods: List[AuthMethod]
)
```

```hocon
// src/main/resources/application.conf
host = "example.com"
port = 8080
use-https = true
auth-methods = [
  { type = "private-key", pk-file = "/home/user/myauthkey" },
  { type = "login", username = "pureconfig", password = "12345678" }
]
```

```scala
ConfigSource.default.load[ServiceConf]
// Right(ServiceConf("example.com", Port(8080), true,
//   List(PrivateKey(/home/user/myauthkey), Login("pureconfig", "12345678"))))
```

Three things just happened for free, and they are the reason PureConfig wins the default argument:

1. **`use-https` mapped to `useHttps`.** Kebab-case keys bind to camelCase fields without annotation.
2. **`Port` unwrapped from `Int`.** Value classes work without a custom reader.
3. **The sealed trait discriminated on `type`.** Adding a fourth auth method to the sealed hierarchy makes the config reader fail loudly at load time if the config still uses an unknown tag — exactly the behavior you want.

`ConfigReader.Result[A]` is just `Either[ConfigReaderFailures, A]`, so failure handling is ordinary Scala. `ConfigSource.default.load` uses Typesafe Config's standard lookup rules; `loadConfigFromFiles` takes an explicit ordered list where earlier files win — the clean way to implement `application.conf` plus a machine-local override.

## circe-config: One Decoder to Rule Both Paths

circe-config is a translator between HOCON/properties/JSON and circe's JSON AST. Its selling point is not features — it has almost none beyond decoding — but **decoder reuse**. If you already derive circe decoders for your API, using the same instances for configuration eliminates a whole class of "the API accepted it but the config loader didn't" bugs.

### Dependency

```scala
libraryDependencies += "io.circe" %% "circe-config" % "0.8.0"
```

The README example shows `0.8.0`; the current tagged release is **`v0.10.2`**. Check Maven Central before you pin — this is the clearest signal that the library is maintained at low intensity rather than actively developed.

### Decoding

```scala
import com.typesafe.config.{ConfigFactory, ConfigMemorySize}
import io.circe.generic.auto._
import io.circe.config.syntax._
import scala.concurrent.duration.FiniteDuration

case class ServerSettings(host: String, port: Int, timeout: FiniteDuration, maxUpload: ConfigMemorySize)
case class HttpSettings(server: ServerSettings, version: Option[Double])
case class AppSettings(http: HttpSettings)

import io.circe.config.parser

parser.decode[AppSettings]()
// Right(AppSettings(HttpSettings(ServerSettings(localhost,8080,5 seconds,ConfigMemorySize(5242880)),Some(1.1))))

parser.decodePath[ServerSettings]("http.server")
// Right(ServerSettings(localhost,8080,5 seconds,ConfigMemorySize(5242880)))

val config = ConfigFactory.load()
config.as[ServerSettings]("http.server")
```

Notice what circe-config does *not* need: no custom reader for `FiniteDuration`, no custom reader for `ConfigMemorySize`. Typesafe Config already parses `5 seconds` and `5MB` into those types, and circe's decoders take over from there.

Where it hurts: **error messages**. A circe `DecodingFailure` tells you a field was missing at a JSON path, but it does not carry the file-and-line origin that HOCON tracks internally. During an incident, "missing field `port` at `.http.server`" without "in application.conf, line 12" is a real difference in recovery time. The third option is the only one that closes that gap.

## ZIO Config: Configuration as a Described, Composable Value

ZIO Config takes the most architectural position of the three. It offloads parsing to other libraries and focuses entirely on being the *interface* to configuration data. From its README, one definition of your requirements gives you, for free: reading from any format, writing back out, composed sources with overrides, generated documentation, and a report of where each value came from.

### Real code (4.x API)

```scala
import zio.config._
import zio.{Config, ConfigProvider, Console, _}

final case class Prod(ldap: String, port: Int, dburl: Option[String])

object Prod {
  val prodConfig: Config[Prod] =
    (
      Config.string("LDAP") ++ Config.int("PORT") ++
        Config.string("DB_URL").optional
    ).to[Prod]
}
```

Reading it with a provider:

```scala
val configProvider: ConfigProvider =
  ConfigProvider.fromMap(Map("LDAP" -> "ldap", "PORT" -> "1999", "DB_URL" -> "ddd"))

read(Prod.prodConfig from configProvider)
```

And if you would rather derive than hand-write the description — including the kebab-case mapping that everyone needs:

```scala
import zio.config.magnolia.deriveConfig
import zio.config.typesafe.TypesafeConfigProvider

final case class MyConfig(accountId: String, awsRegion: String)

read(deriveConfig[MyConfig] from TypesafeConfigProvider.fromHoconString("""
  |{
  |  aws-region: us-east
  |  account-id: abcd
  |}
  |""".stripMargin))
```

Two properties make ZIO Config worth its extra concepts. **Sources compose**, so `config from envProvider orElse fileProvider` expresses precedence in code instead of in documentation. And **the description is data**, which is what enables the generated docs and the provenance report — the features you miss the moment you are debugging a production value that nobody can explain.

The cost is real: v4.x is a breaking change from v3, most tutorials online still show v3 imports, and the API vocabulary (`Config`, `ConfigProvider`, `read`) has to be learned before you can read anyone else's example. If your application is not already ZIO, do not adopt an effect system to get better config.

## Pitfalls That Cost Real Hours

**1. Kebab-case in HOCON, camelCase in Scala — verify it explicitly.** PureConfig and ZIO Config both map `use-https` to `useHttps`, but circe's derivation does not do this by default. Mixing libraries in one codebase produces silent `None`s for optional fields. Write one test that loads a fixture config and asserts the parsed case class — it catches this in seconds.

**2. Do not commit secrets to HOCON.** All three libraries happily read a plaintext password from `application.conf`. Use environment-variable substitution at the edge (`${?DB_PASSWORD}`), and treat the config file as non-secret. Config libraries are not secret managers.

**3. A sealed trait needs a discriminator, and adding a variant is a breaking change.** If `type = "private-key"` is in every deployment manifest, adding `ApiKey` to the sealed hierarchy requires a coordinated config change. Ship the new variant with a default first, then migrate.

**4. Watch for Scala 3 artifact drift.** PureConfig splits `pureconfig` and `pureconfig-core`; ZIO Config's 4.x modules were renamed; circe-config's latest tag is two minor versions past its README. Verify coordinates against the release page, not against a blog post — including this one.

**5. Optional fields hide typos.** `Option[String]` turns a misspelled key into `None`, and `None` often means "use the default", which means production silently runs with the wrong database URL. Where a value matters, make it required and fail at startup.

**6. Test the loader, not the file.** Load from an in-memory source — `ConfigSource.string` in PureConfig, `ConfigProvider.fromMap` in ZIO Config — and assert on the resulting case class. This turns a config incident into a unit test failure.

**7. Do not reload config at runtime unless you tested the reload path.** Hot reload is a feature of the file watcher, not of the decoder, and partially-applied state is worse than a restart.

## FAQ

### Which Scala config library should a new project use in 2026?

PureConfig, unless you have a specific reason not to. It has the largest user base, the broadest build-tool compatibility, and the least ceremony. Choose ZIO Config when you need composed sources, generated docs, or provenance. Choose circe-config when decoder reuse inside a circe codebase outweighs everything else.

### Is circe-config abandoned?

No, but it is maintained at low intensity — 131 stars, small release cadence, and a README example pinned to an older version than the current `v0.10.2`. Treat it as a stable thin adapter you may need to patch yourself, not as a library with a roadmap.

### Does PureConfig work with Scala 3?

Yes, through the separate `pureconfig-core` artifact. The Scala 3 derivation path differs from Scala 2's macro derivation, and the project maintains a dedicated guide for it. Using the Scala 2 artifact in a Scala 3 build resolves but behaves incorrectly.

### Can I use ZIO Config without adopting ZIO?

Technically yes — `Config` and `read` are usable in a plain application — but you lose the reason to be there. The generated docs and provenance reports are useful on their own, yet the learning curve only pays off if the rest of your stack is ZIO.

### How do I override config values in production?

Use the loader's precedence rules rather than editing files: PureConfig's `loadConfigFromFiles` with an explicit file order, Typesafe Config's environment substitution (`${?VAR}`), or ZIO Config's composed providers with `orElse`. Whichever you pick, write a test asserting the override actually wins — precedence bugs are the most common config incident.

### What about HOCON itself — is it still a good format?

It is pragmatic: comments, includes, substitution, and JSON compatibility. Its weakness is that substitution rules are subtle enough that teams disable half of them by convention. If your organization already standardizes on YAML or TOML, ZIO Config's providers let you keep that choice.

If you want to go deeper on the surrounding ecosystem, our [Scala JSON library comparison](../2026-07-14-scala-json-libraries-circe-playjson-sprayjson-argonaut/) explains the circe decoder machinery this article leans on, and the [cross-language configuration library comparison](../2026-06-21-application-configuration-libraries-viper-koanf-configrs-typesafe/) shows how JVM approaches differ from Go and Rust. Teams on the JVM but outside Scala should look at the [Kotlin configuration libraries guide](../2026-12-02-kotlin-configuration-libraries-hoplite-konf-typesafe-config/) for the same problem in a Kotlin idiom.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Scala Configuration in 2026: PureConfig vs circe-config vs ZIO Config — Stop Writing Loader Code",
  "description": "PureConfig vs circe-config vs ZIO Config compared with real Scala code: HOCON decoding, sealed traits, env overrides, error reporting, and the version traps that break builds in 2026.",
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
