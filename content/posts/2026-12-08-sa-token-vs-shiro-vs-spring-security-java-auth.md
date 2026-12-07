---
title: "Sa-Token vs Apache Shiro vs Spring Security in 2026: Which Java Auth Stack Wins?"
date: "2026-12-08"
tags: ["java", "authentication", "authorization", "spring-security", "self-hosted"]
draft: false
description: "A hands-on 2026 comparison of Sa-Token, Apache Shiro and Spring Security: real code, session models, distributed auth pitfalls and a clear verdict for each use case."
---

Spring Security will make you read four hundred lines of filter-chain documentation before your first login works. Apache Shiro promises simplicity and then hands you a `ThreadContext` that quietly dies the moment you touch `@Async`. And Sa-Token — 19,130 stars, a fraction of the English-language coverage — claims you can do login, permissions, SSO and OAuth2 with one dependency and three annotations.

Only one of those three claims survives contact with a real production system in 2026. Let's find out which.

## TL;DR: The Verdict Up Front

**Spring Security 7** is the default for a reason: it is the only one of the three with a first-class, continuously maintained answer for OAuth2 login, resource-server JWT validation, method security and stateless APIs. Choose it unless you have a specific reason not to. The cost is a steep learning curve and API churn between majors.

**Sa-Token 1.46** is the fastest path from zero to working authentication in a Spring Boot CRUD application. Login, roles, permissions, kick-out and distributed sessions are one dependency and a handful of annotations. The cost is overwhelmingly Chinese-language documentation and a thinner English-speaking community.

**Apache Shiro 2.2** is the pragmatic choice only if you are already running it, or if you need its extremely flexible realm model for legacy directory integration. For new projects in 2026 it is the weakest of the three: fewer integrations, slower ecosystem movement, and a session-first design that fights modern stateless deployments.

## Comparison Table (Verified December 8, 2026)

| Dimension | Sa-Token | Apache Shiro | Spring Security |
|---|---|---|---|
| GitHub | `dromara/sa-token` | `apache/shiro` | `spring-projects/spring-security` |
| Stars | **19,130** | **4,468** | **9,677** |
| Current release | **1.46.0** | **2.2.0** (3.0.0 in alpha) | **7.0.9** (2026-11-20) |
| License | Apache-2.0 | Apache-2.0 | Apache-2.0 |
| Last push | 2026-12-07 | 2026-12-01 | 2026-12-03 |
| Mental model | Annotation-first, stateless tokens | Realm + Subject + session | Filter chain + SecurityContext |
| OAuth2 / OIDC client | Basic (SSO module) | Add-on / manual | **Full, first-class** |
| JWT resource server | Built-in modes | Manual | **Full, first-class** |
| Distributed sessions | Built-in (Redis adapter) | Requires session DAO work | Spring Session |
| Method security | `@SaCheckPermission` | `@RequiresPermissions` | `@PreAuthorize` |
| Docs language | Mostly Chinese | English | English |
| Learning curve | **Low** | Medium | **High** |
| Best fit | Spring Boot CRUD apps | Legacy / mixed stacks | Anything standards-heavy |

The star counts mislead in both directions. Sa-Token's 19,130 stars come largely from the Chinese Java ecosystem, where it is genuinely the default choice for admin systems — that is a real, well-maintained user base, not star inflation. Spring Security's 9,677 stars undersell it badly, because most of its users never star a framework that arrives by default in Spring Boot.

## Decision Matrix

| Your situation | Pick | Why |
|---|---|---|
| New Spring Boot app, session or token login, role checks | **Sa-Token** | Two annotations replace a filter chain; you ship this week |
| "Log in with Google / Okta / Entra ID" | **Spring Security** | OAuth2 client and resource-server support are complete and tested |
| Stateless API validating JWTs from an external issuer | **Spring Security** | `oauth2ResourceServer().jwt()` handles it in one line |
| Existing Shiro 1.x application that must be upgraded | **Shiro 2.2** | Migration path exists; rewrite risk is higher |
| Multi-tenant admin panel with kick-out, online users, mutual exclusion | **Sa-Token** | Built-in session APIs cover all of it |
| Strict compliance requirement for audited, widely deployed libraries | **Spring Security** | Largest deployment base, fastest CVE response |

## Spring Security 7 — Boring, Complete, Correct

Spring Security 7 removed the last of the deprecated configuration surface. `antMatchers`, `and()`, and the `WebSecurityConfigurerAdapter` inheritance model are gone, so any tutorial older than 2024 will not compile. The current shape is a bean that returns a `SecurityFilterChain`:

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(rs -> rs.jwt(Customizer.withDefaults()));
        return http.build();
    }
}
```

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

That single `oauth2ResourceServer().jwt()` line is the whole reason to pick Spring Security in 2026. It fetches the issuer's JWKS, validates signature, expiry and audience, maps scopes to authorities, and rejects malformed tokens — behavior that teams otherwise hand-roll badly. Our guide to [self-hosted OIDC providers](../2026-04-25-dex-vs-kanidm-vs-rauthy-self-hosted-oidc-sso-guide-2026/) covers the issuer side of that contract.

What Spring Security costs you: **configuration archaeology**. There are typically three or four ways to express the same rule, and only one is idiomatic for your version. Method security adds another layer — `@PreAuthorize("hasAuthority('orders:write')")` evaluates against the `SecurityContext`, which is populated by the filter chain, which depends on the session policy you set two files away. When authorization fails unexpectedly, the debugging path runs through at least four abstractions.

## Sa-Token 1.46 — The Fastest Path to Working Auth

Sa-Token's design bet is that most applications need exactly the same six things — login, logout, role check, permission check, session inspection, kick-out — and that all six should be one line each.

```xml
<!-- Sa-Token 权限认证, docs: https://sa-token.com -->
<dependency>
  <groupId>cn.dev33</groupId>
  <artifactId>sa-token-spring-boot-starter</artifactId>
  <version>1.46.0</version>
</dependency>
```

```java
@RestController
public class UserController {

    @PostMapping("/login")
    public String login(@RequestParam long id) {
        StpUtil.login(id);                       // creates the token and writes it to the response
        return StpUtil.getTokenValue();
    }

    @SaCheckLogin
    @GetMapping("/me")
    public Object me() {
        return StpUtil.getSession().get("profile");
    }

    @SaCheckPermission("user:add")
    @PostMapping("/users")
    public void addUser() { /* only reachable with that permission */ }

    @SaCheckRole("admin")
    @DeleteMapping("/users/{id}")
    public void deleteUser(@PathVariable long id) {
        StpUtil.kickout(id);                     // force-logout the target user
    }
}
```

Permissions are granted through the `StpInterface` implementation, and the session model is configurable in `application.yml`:

```yaml
sa-token:
  token-name: satoken          # header / cookie name
  timeout: 2592000             # token validity, seconds (30 days)
  active-timeout: -1           # idle timeout, -1 disables it
  is-concurrent: true          # allow multiple simultaneous logins
  is-share: false              # issue a new token per login
  token-style: uuid
  is-log: false
```

Three things Sa-Token gets right that surprise people coming from Spring Security:

**Distributed sessions are a dependency, not a project.** Adding `sa-token-redis-jackson` moves token state into Redis without touching your code. In Spring Security the equivalent is Spring Session plus a `SecurityContextRepository` decision plus serialization configuration.

**Kick-out and online-user queries are first-class.** `StpUtil.kickout(id)`, `StpUtil.getTokenValueListByLoginId(id)`, `StpUtil.searchTokenValue(...)` exist because admin panels need them. In Spring Security, forcing a logout across nodes requires a session registry or your own revocation list.

**The annotation model matches how teams actually think.** `@SaCheckPermission("order:refund")` reads exactly like the requirement document, and there is no filter ordering to reason about.

The honest downsides: documentation is Chinese-first (multi-language READMEs exist, the deep docs do not), most Stack Overflow answers are in Chinese, and the framework's SSO and OAuth2 modules are less battle-tested than Spring's. If your team cannot read Chinese and cannot read source code, budget extra time.

## Apache Shiro 2.2 — The Legacy Workhorse

Shiro's model is elegant on paper: a `Subject` is the current user, a `Realm` is where identities come from, and a filter chain decides what is protected.

```java
@Configuration
public class ShiroConfig {

    @Bean
    public ShiroFilterChainDefinition shiroFilterChainDefinition() {
        DefaultShiroFilterChainDefinition chain = new DefaultShiroFilterChainDefinition();
        chain.addPathDefinition("/actuator/health", "anon");
        chain.addPathDefinition("/api/admin/**", "authc, roles[admin]");
        chain.addPathDefinition("/api/**", "authc");
        return chain;
    }

    @Bean
    public Realm realm(DataSource ds) {
        JdbcRealm realm = new JdbcRealm();
        realm.setDataSource(ds);
        realm.setPermissionsLookupEnabled(true);
        return realm;
    }
}
```

```java
@RequiresPermissions("user:add")
public void addUser(User user) { /* ... */ }
```

Shiro 2.2.0 is a maintenance-grade release: it dropped the long-deprecated `SecurityManager` internals and moved to modern Java baselines, but the conceptual model has not changed in a decade. That stability is genuinely valuable in regulated environments where a framework upgrade means a re-audit.

Where Shiro hurts in 2026 is everything modern. There is no idiomatic stateless JWT story — you write a custom `AuthenticatingFilter`, wire token parsing, and manage revocation yourself. There is no OAuth2 client. Async request handling requires explicit `ThreadContext` propagation, and forgetting it produces the classic bug where authorization silently passes or fails depending on which thread pool served the request. Its 4,468 stars and slower release cadence reflect a project that is maintained, not advancing.

Pick Shiro if you are already on it. Do not pick it for a greenfield service.

## The Pitfalls That Decide the Outcome

**Session fixation is a real bug, not a checkbox.** Sa-Token and Shiro both default to issuing a token at login; if you accept a client-supplied token identifier before authentication, you have created a fixation vector. Verify the login endpoint always rotates the token, and that logout invalidates it server-side.

**Thread-local context does not survive async work.** Both Spring Security's `SecurityContextHolder` and Shiro's `ThreadContext` are thread-bound by default. In Spring Security 6+, `SecurityContextHolderFilter` propagates correctly for `@Async` only if you configure `DelegatingSecurityContextExecutor`. In Shiro, you call `ThreadContext.bind()` manually. Sa-Token sidesteps this because the token travels in the request, not the thread.

**Permission checks that hit the database on every request will page you at 3 a.m.** Cache the resolved permission set per user with a short TTL, and invalidate on role change. All three frameworks let you plug this in; none of them do it for you.

**Stateless does not mean "no revocation."** A JWT that expires in 24 hours cannot be revoked without a denylist. If your product needs kick-out or forced logout — and admin panels always do — either keep server-side sessions (Sa-Token's default) or build a revocation store and check it. Spring Security's `oauth2ResourceServer` validates signatures, not intent.

**Upgrading across majors is a project, not a version bump.** Spring Security 7 removed configuration APIs that were standard in 5.x; Shiro 2.x changed packaging; Sa-Token renamed several config keys between 1.3x and 1.4x. Pin the major version deliberately and read the migration guide before touching `pom.xml`.

If you are deciding where authentication lives in your architecture — in the application or in a dedicated identity provider — our [self-hosted auth platform comparison](../2026-05-10-self-hosted-open-source-auth-logto-supertokens-ory-kratos-guide/) and the [lightweight SSO comparison](../2026-04-21-casdoor-vs-zitadel-vs-authentik-lightweight-sso-guide-2026/) cover the externalization tradeoff in more depth.

## Recommendation

For a new Spring Boot application that only needs session login and role checks, **Sa-Token 1.46 will save you a week** and its built-in kick-out and online-user APIs are genuinely better than the alternatives. For anything involving external identity providers, standards compliance, or token validation at the edge, **Spring Security 7** is not just the safe answer — it is the only answer that does not require you to write security-critical code yourself. **Shiro 2.2** stays where it already is.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Sa-Token vs Apache Shiro vs Spring Security in 2026: Which Java Auth Stack Wins?",
  "description": "Hands-on 2026 comparison of Sa-Token 1.46, Apache Shiro 2.2 and Spring Security 7 for Java authentication and authorization, with real code and production pitfalls.",
  "datePublished": "2026-12-08",
  "dateModified": "2026-12-08",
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

## FAQ

**Is Sa-Token production-ready outside China?**
Yes. It is Apache-2.0 licensed, actively maintained (last push December 7, 2026), with 19,130 stars and a large production base among Chinese enterprise applications. The practical limitation is documentation depth in English, not code quality. Teams that can read source code adapt quickly; teams that rely on blog posts will struggle.

**Can Shiro validate JWT tokens out of the box?**
No. Shiro 2.2 has no idiomatic JWT resource-server support — you implement an `AuthenticatingFilter` that parses and validates the token, then populate the `Subject` yourself. That is roughly 150 lines of security-sensitive code you now own, which is precisely the work Spring Security's `oauth2ResourceServer().jwt()` eliminates.

**Which framework handles distributed sessions best?**
Sa-Token, by a wide margin, because Redis-backed sessions are a drop-in dependency and the online-user and kick-out APIs work across nodes immediately. Spring Security requires Spring Session plus deliberate configuration, and Shiro requires a custom session DAO.

**Spring Security 7 or 6 — does the upgrade break existing config?**
Yes, if your configuration predates Spring Security 6. `WebSecurityConfigurerAdapter`, `antMatchers`, and `and()` chaining were removed. The migration is mechanical but touches every configuration class, so plan it as scheduled work rather than an incidental dependency bump.

**Do I need a separate identity provider if I use one of these?**
Not necessarily. All three are authorization frameworks that can own credentials, but only Spring Security has complete OIDC/OAuth2 client support for delegating to Keycloak, Authentik or a cloud provider. If you want social login, corporate SSO, or a single identity across a dozen services, pair Spring Security with a dedicated provider rather than building federation yourself.

**How do I migrate from Shiro to Spring Security without a rewrite?**
Run both filter chains in parallel behind a feature flag: keep Shiro protecting legacy endpoints while new controllers use Spring Security's `SecurityFilterChain`. Share sessions through a common token store rather than trying to bridge the two `Subject` models, and migrate endpoint-by-endpoint over one or two release cycles.

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
