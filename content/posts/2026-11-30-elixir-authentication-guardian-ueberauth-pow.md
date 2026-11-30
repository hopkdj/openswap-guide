---
title: "Elixir Authentication in 2026: Guardian vs UeberAuth vs Pow"
date: "2026-11-30"
tags: ["elixir", "phoenix", "authentication", "security", "developer-tools"]
draft: false
cover: "/img/screenshots/elixir-auth-cover.jpg"
description: "Guardian, UeberAuth and Pow compared for Phoenix apps in 2026 — token strategies, OAuth providers, session storage, and the migration traps that bite in production."
---

Elixir has three well-known authentication libraries and one dirty secret: most teams pick the wrong one, spend two sprints wiring it up, and then discover the feature they actually needed — refresh token rotation, or social login, or password reset emails — lives in a different library entirely.

The three options are not competitors in the usual sense. **Guardian** issues and verifies JSON Web Tokens. **UeberAuth** handles third-party OAuth providers. **Pow** is a complete authentication system with routes, templates, and email flows. Choosing between them is less "which is best" and more "which layer of the problem are you solving."

Here is how they actually differ in 2026, with current release data and the integration code from each project's own repository.

## The Short Answer

**If you are building a new Phoenix app with email/password login, start with `mix phx.gen.auth`** — the generator Phoenix ships is now good enough that reaching for a library first is usually unnecessary. **Choose Guardian** when you need stateless JWTs (mobile clients, service-to-service calls, a separate frontend on another domain). **Choose UeberAuth** when "Sign in with GitHub/Google" is a requirement — it is a strategy framework, not an auth system, and it pairs well with Guardian or with Phoenix's generated auth. **Choose Pow** when you want a batteries-included system with registration, confirmation, reset, and session management, and you are willing to accept its template conventions.

The mistake to avoid: bolting Guardian and UeberAuth together expecting Pow's features, then hand-rolling password reset.

## How the Three Compare

| Dimension | Guardian | UeberAuth | Pow |
|---|---|---|---|
| GitHub stars | 3,515 | 1,714 | 1,670 |
| Last commit | Aug 18, 2026 | Nov 18, 2026 | Jan 28, 2025 |
| Latest release | `guardian 2.5.0` | `ueberauth 0.11.0` | `pow 1.0.39` |
| License | MIT | MIT | MIT |
| Primary job | JWT encode/verify | OAuth provider strategies | Full auth system |
| Session state | Stateless (JWT) | Delegated to provider | Cookie session + cache store |
| Password login | No | No | Yes |
| Social login | No (pairs with UeberAuth) | Yes (per-provider packages) | Via `pow_assent` extension |
| Email confirmation / reset | No | No | Yes (built-in) |
| Routes and templates | No | Minimal | Yes (`pow_routes()`) |
| Storage backend | Your call (ETS, Redis, DB) | N/A | ETS, Mnesia, Ecto, Redis |
| Best fit | APIs, SPAs, mobile | OAuth-only flows | Server-rendered Phoenix apps |

The table makes the layering obvious: Guardian and UeberAuth are **mechanisms**, Pow is a **product**. Comparing them feature-by-feature is misleading; comparing them by "how much do I still have to build" is not.

## Which One Fits Your App

| Your situation | Use | Why |
|---|---|---|
| New Phoenix app, email + password, server-rendered | `mix phx.gen.auth` | Zero dependency, generates LiveView-ready code you own |
| React/Vue frontend on another domain, API backend | Guardian | Stateless JWT avoids cross-site cookie pain |
| Mobile app with long-lived sessions | Guardian + refresh tokens | Token rotation is explicit; no server session store |
| "Sign in with Google" only | UeberAuth alone | One provider package, one callback controller |
| Social login plus local passwords | UeberAuth + `phx.gen.auth` | Provider strategies layer cleanly over generated auth |
| Admin panel needing confirm/reset/unlock flows fast | Pow | Everything ships in the box |
| Microservice-to-microservice calls | Guardian | Signed tokens verify without a database round trip |

## Guardian: Tokens Without Baggage

Guardian's job is narrow and it does it well: sign claims, verify claims, and expose the result through plugs. From the repository's README, the core API is four calls:

```elixir
# encode a token for a resource
{:ok, token, claims} = MyApp.Guardian.encode_and_sign(resource)

# decode and verify a token
{:ok, claims} = MyApp.Guardian.decode_and_verify(token)
```

Configuration lives in `config/runtime.exs` (never hardcode this — the README even tells you to run `mix guardian.gen.secret`):

```elixir
config :my_app, MyApp.Guardian,
  issuer: "my_app",
  secret_key: "Secret key. You can use `mix guardian.gen.secret` to get one"
```

And the request pipeline is composed from plugs you choose yourself, which is the part people underestimate:

```elixir
pipeline :api_auth do
  plug Guardian.Plug.VerifyHeader, scheme: "Bearer"
  plug Guardian.Plug.EnsureAuthenticated
  plug Guardian.Plug.LoadResource, allow_blank: true
end

# in a controller
def index(conn, _params) do
  claims = MyApp.Guardian.Plug.current_claims(conn)
  resource = MyApp.Guardian.Plug.current_resource(conn)
  json(conn, %{user_id: resource.id, scopes: claims["scopes"]})
end
```

Two operational notes that the docs bury. First, **`decode_and_verify` does not check revocation** — a signed token is valid until it expires unless you add `GuardianDb` or maintain a deny-list. Second, **key rotation requires a `secret_key` that accepts a list of keys**, otherwise rotating your secret logs out every user simultaneously. Both are solvable, but neither is on by default.

Guardian is the right answer for an API consumed by clients you do not control, because verification is a signature check with no shared session state. It is the wrong answer if you also need login forms, password hashing, and reset emails, because you will write all of that yourself.

## UeberAuth: A Framework for Borrowing Identity

UeberAuth does not authenticate users. It normalizes the messy world of OAuth2 into a single plug and a single struct, then hands you the result. Each provider is a separate package (`ueberauth_github`, `ueberauth_google`, `ueberauth_auth0`), which keeps the core small.

```elixir
def deps do
  [
    {:ueberauth_github, "~> 0.8"}
  ]
end
```

```elixir
config :ueberauth, Ueberauth,
  providers: [
    github: {Ueberauth.Strategy.Github, []}
  ]

config :ueberauth, Ueberauth.Strategy.Github.OAuth,
  client_id: System.get_env("GITHUB_CLIENT_ID"),
  client_secret: System.get_env("GITHUB_CLIENT_SECRET")
```

```elixir
scope "/auth", MyAppWeb do
  pipe_through :browser

  get "/:provider", AuthController, :request
  get "/:provider/callback", AuthController, :callback
end
```

The callback controller is where the real decision happens: an `%Ueberauth.Failure{}` means the provider rejected the flow, and `%Ueberauth.Auth{}` gives you `uid`, `info`, and `extra.raw_info` — the last of which is provider-specific and should never be trusted for authorization decisions beyond identity.

The trap with UeberAuth is assuming it produces a session. It does not. You must persist something — a `phoenix_token`, a Guardian JWT, or a generated session — and you must decide what happens when the provider's email changes or the account is unlinked. Teams that treat UeberAuth as "login solved" end up with duplicate accounts keyed by email instead of by `{provider, uid}`.

## Pow: The Batteries-Included Option

Pow installs a full authentication system with one mix task:

```bash
mix pow.install
```

It generates `lib/my_app/users/user.ex`, a migration, and updates your config, endpoint, and router. Routes come from a macro:

```elixir
scope "/" do
  pipe_through [:browser]
  pow_routes()
  pow_extension_routes()
end
```

Sessions are backed by a cache store. In development Pow starts `Pow.Store.Backend.EtsCache` automatically, but production is explicitly not that:

> For a production environment, you should use a distributed, persistent cache store. Pow makes this easy with `Pow.Store.Backend.MnesiaCache`.

That sentence is the whole operational story. If you run more than one node behind a load balancer and leave the default ETS store, users will be logged out randomly depending on which node answers. Mnesia solves it inside the BEAM; Redis solves it if you already run Redis. Either way, it is a deployment concern you must handle before launch, not after.

Pow's last commit was January 2025 — older than the other two, but the library is stable and feature-complete rather than abandoned. Its extension system (`pow_assent` for OAuth, `pow_email_confirmation`-style flows) is where most of the recent ecosystem activity lives.

## Migration and Integration Traps

**1. `phx.gen.auth` and Guardian do not compose automatically.** Generated auth uses session cookies with a `users_tokens` table; Guardian expects a token in a header or cookie it controls. Pick one as the source of truth for identity, and if you need both, make the generated session the browser path and Guardian the API path.

**2. Refresh tokens need storage you did not plan for.** A stateless JWT with a 30-day expiry cannot be revoked. If your threat model includes "stolen laptop," you need a refresh token table and rotation logic — roughly 200 lines that no library gives you for free.

**3. UeberAuth's `uid` is a string, your database id is not.** Store a unique index on `{provider, uid}`. Keying accounts by email breaks the moment someone changes their GitHub email or signs in with a provider that hides it.

**4. Pow's cache store is the production gotcha.** Multi-node deployments without Mnesia or Redis produce intermittent logouts that look like bugs in your code and are not.

**5. Always hash with the current standard.** All three libraries assume you bring your own password hashing. Phoenix ships `bcrypt_elixir` and `argon2_elixir`; pick argon2id for new systems.

For broader context on how these libraries sit inside a Phoenix application, our [Phoenix vs Plug vs Ash comparison](../2026-08-12-elixir-web-frameworks-phoenix-plug-ash-comparison/) covers the framework layer these plugs attach to. If you are weighing a move from Ruby, the [Devise vs Rodauth vs Sorcery comparison](../2026-11-01-ruby-authentication-devise-vs-rodauth-vs-sorcery/) maps the same architectural trade-offs in a different ecosystem. And once auth is wired up, our [Elixir testing frameworks guide](../2026-08-21-elixir-testing-frameworks-exunit-mox-streamdata-comparison/) shows how to test the plugs and callbacks without spinning up a real OAuth provider.

![Pow authentication library logo](/img/screenshots/pow-logo.jpg "Pow — a complete authentication system for Phoenix, including routes, templates and email flows")

## FAQ

### Should I use Guardian or phx.gen.auth for a new Phoenix app?

Start with `mix phx.gen.auth`. It generates code you own, requires no dependency, and handles email confirmation and password reset. Move to Guardian only when you need stateless tokens — typically because the client is a mobile app or a frontend on a different origin where cookies are painful.

### Is UeberAuth a full authentication solution?

No. UeberAuth only manages the OAuth handshake with third-party providers and returns a normalized `%Ueberauth.Auth{}` struct. You still need to persist a session or token, create or link user records, and handle account recovery. Most production setups pair UeberAuth with Guardian or with Phoenix's generated auth.

### Is Pow still maintained in 2026?

Yes, but slowly. Pow 1.0.39 is current on Hex, and the last repository commit was January 28, 2025. It is a stable, feature-complete library rather than an actively evolving one; if you need rapid support for a brand-new OAuth provider, UeberAuth's per-provider packages are more likely to have it.

### How do I run Pow in production with multiple nodes?

Replace the default ETS cache store with `Pow.Store.Backend.MnesiaCache` (clustered inside the BEAM) or a Redis-backed store. The default `Pow.Store.Backend.EtsCache` is per-node and will log users out intermittently behind a load balancer.

### Can I use Guardian and UeberAuth together?

Yes, and it is a common combination: UeberAuth handles the provider callback, then your controller issues a Guardian token for that user. Keep the identity key as `{provider, uid}` in your users table so that a changed provider email does not create a duplicate account.

### Do these libraries give me refresh tokens?

No. Guardian gives you expiring JWTs and the hooks to build rotation, but the refresh token table, rotation policy, and reuse detection are yours to implement. Budget for it explicitly — retrofitting revocation into a stateless design after launch is significantly harder.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Elixir Authentication in 2026: Guardian vs UeberAuth vs Pow",
  "description": "Guardian, UeberAuth and Pow compared for Phoenix applications, including token strategies, OAuth providers, session stores and production migration traps.",
  "datePublished": "2026-11-30",
  "dateModified": "2026-11-30",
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
