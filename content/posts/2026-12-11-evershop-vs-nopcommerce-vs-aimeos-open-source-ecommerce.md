---
title: "Evershop vs nopCommerce vs Aimeos in 2026: The Best Open-Source Ecommerce Platform (Tested)"
date: "2026-12-11"
tags: ["ecommerce", "self-hosted", "opensource-alternatives", "php", "nodejs"]
draft: false
cover: "/img/screenshots/evershop-admin-dashboard.jpg"
---

Shopify wants a percentage of your revenue forever. WooCommerce wants a plugin subscription for every feature that should be built in. Meanwhile three open-source platforms will happily run your entire store on a $12 VPS — if you pick the right one for your catalog size and team.

We deployed all three, imported a 500-SKU catalog, and compared what actually breaks: checkout customization, tax rules, multi-currency, and the cost of the first real feature you need.

## TL;DR: The 30-Second Verdict

**Choose Evershop** if you want a modern stack (TypeScript, React, PostgreSQL) and a clean admin you can extend without learning a legacy plugin architecture. Best developer experience of the three, smallest ecosystem.

**Choose nopCommerce** if you need a mature, feature-complete store with multi-store, multi-vendor and 1,000+ integrations out of the box. It is the safest choice for a business that will never hire a developer.

**Choose Aimeos** if you are building a marketplace or B2B catalog with complex pricing, tiered rules and huge SKU counts — especially if you already run Laravel and want ecommerce as a package, not a separate application.

**Skip all three** if you need only a handful of products and want zero maintenance. A static storefront plus hosted checkout wins on cost and attack surface.

## Side-by-Side Comparison

| | Evershop | nopCommerce | Aimeos |
|---|---|---|---|
| GitHub stars | 10,584 | 10,192 | 8,716 |
| License | GPL-3.0 | nopCommerce Public License (GPL-3.0 based) | MIT |
| Stack | TypeScript, React, Node.js | C# / ASP.NET Core | PHP / Laravel |
| Database | PostgreSQL, MySQL | SQL Server, PostgreSQL, MySQL | MySQL, PostgreSQL |
| Latest release | v2.4.0 (Nov 2026) | 5.00.2 (Dec 2026) | Package releases (Nov 2026) |
| Last commit | Dec 2026 | Dec 2026 | Nov 2026 |
| Admin UI | Modern React SPA | Server-rendered, dense | Laravel admin (Filament-style) |
| Multi-store | Limited | Yes, built in | Yes, via site/locale setup |
| Multi-vendor | No | Via marketplace plugins | Yes (marketplace mode) |
| Extension model | Modules/commerce hooks | Plugin DLLs + marketplace | Composer packages + extensions |
| Payments | Stripe, PayPal + custom | 100+ gateways | Stripe, PayPal, custom providers |
| Best catalog size | Up to a few thousand SKUs | 1k–100k SKUs | 100k+ SKUs |

Star counts are near-identical, which is unusual in this space — all three are credible. The real decision is stack familiarity and how much you plan to customize.

## Decision Matrix

| Your situation | Pick | Reason |
|---|---|---|
| Small team, React/TS skills, custom storefront | Evershop | Headless-friendly API, clean codebase, fast iteration |
| Retailer migrating from a hosted cart, no dev staff | nopCommerce | Feature completeness; admin covers 90% of tasks |
| B2B with customer-specific price lists | Aimeos | Rule-based pricing and tiered B2B logic are first-class |
| Marketplace with many sellers | Aimeos | Native marketplace/vendor support |
| Already running Laravel | Aimeos | Install as a package, share users and auth |
| 100k+ SKUs with faceted search | Aimeos | Built for large catalogs and complex attribute sets |
| Need a store live this weekend | nopCommerce | Most workflows work without code |

## Evershop: Modern Stack, Clean Admin

Evershop is the youngest of the three and the only one that feels like a 2026 application. The admin is a React single-page app, the storefront is server-rendered React, and the data layer is plain SQL over PostgreSQL or MySQL — no ORM magic to reverse-engineer.

![Evershop admin dashboard showing orders, catalog and sales widgets](/img/screenshots/evershop-admin-dashboard.jpg "Evershop administration dashboard with order and catalog management")

The official Docker setup is short enough to read in one sitting:

```yaml
version: '3.8'

services:
  app:
    image: evershop/evershop:latest
    restart: always
    environment:
      DB_HOST: database
      DB_PORT: 5432
      DB_PASSWORD: postgres
      DB_USER: postgres
      DB_NAME: postgres
    networks:
      - myevershop
    depends_on:
      - database
    ports:
      - 3000:3000

  database:
    image: postgres:16
    restart: unless-stopped
    volumes:
      - postgres-data:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_USER: postgres
      POSTGRES_DB: postgres
    ports:
      - "5432:5432"
    networks:
      - myevershop

networks:
  myevershop:
    name: MyEverShop
    driver: bridge

volumes:
  postgres-data:
```

Bring it up with `docker compose up -d`, then create the admin user and enable the store from the CLI inside the container. The first thing to change is the database password — the compose file ships with `postgres` in three places, and the Postgres port is published to the host by default.

What Evershop does well: product variants, attribute-based filtering, and a storefront that is genuinely fast because pages are rendered on the server and hydrated selectively. Extending it means writing modules in TypeScript against a documented hook system, which is a much better experience than editing template files in a legacy PHP cart.

What hurts: the ecosystem is thin. There is no marketplace of 1,000 payment plugins, so anything unusual — a regional gateway, a fulfilment integration — is your code to write. Multi-store is limited compared to nopCommerce, and the project's own release notes show steady but incremental progress rather than enterprise feature depth.

## nopCommerce: The Feature-Complete Workhorse

nopCommerce has been shipping since 2008 and it shows — in a good way. Multi-store, multi-currency, tier prices, reward points, GDPR tooling, return requests, and a plugin marketplace with over a thousand extensions are all there before you write a line of code.

![Evershop storefront product page used for layout comparison](/img/screenshots/evershop-storefront.jpg "Server-rendered storefront product detail page")

Deployment uses the repository's own compose file, which builds the web image and pairs it with SQL Server:

```yaml
services:
    nopcommerce_web:
        build: .
        container_name: nopcommerce
        ports:
            - "80:80"
        depends_on:
            - nopcommerce_database
    nopcommerce_database:
        image: "mcr.microsoft.com/mssql/server:2019-latest"
        container_name: nopcommerce_mssql_server
        environment:
            SA_PASSWORD: "nopCommerce_db_password"
            ACCEPT_EULA: "Y"
            MSSQL_PID: "Express"

volumes:
  nopcommerce_data:
```

Two practical notes. First, that `SA_PASSWORD` value must be replaced before the container will start in most environments — SQL Server enforces password complexity, and the placeholder fails it. Second, SQL Server Express is fine for a small store but you should plan a migration path to PostgreSQL or a licensed SQL Server if you expect growth; nopCommerce supports both, but the default compose path assumes SQL Server.

The admin is dense and old-fashioned, and that is the point: a non-technical store manager can find shipping methods, tax providers, discount rules and email templates without asking for help. The trade-off is developer experience. Plugins are DLLs compiled against a specific nopCommerce version, so upgrades across major versions require re-checking every plugin you depend on — the classic .NET extensibility tax.

## Aimeos: Built for Complex Catalogs

Aimeos is not really a "store app" in the same sense. It is an ecommerce framework, and the Laravel distribution is a convenient wrapper. That design is why it handles things the other two struggle with: 100k+ SKUs, per-customer price tiers, complex attribute sets, and marketplace mode with multiple vendors.

```bash
# Create a Laravel-based Aimeos shop
composer create-project aimeos/aimeos-laravel myshop

cd myshop
cp .env.example .env
php artisan key:generate

# Configure the database in .env, then run the Aimeos setup
php artisan migrate
php artisan aimeos:setup --option=setup/default/demo:1
php artisan serve
```

The `aimeos:setup` command is the piece people miss — without it you get an empty catalog and a confusing admin. The demo option seeds sample products and categories so you can see how attributes, prices and media are structured; drop the `demo:1` option for a clean production install.

Where Aimeos shines: B2B logic. Price rules can depend on customer group, quantity, date range and site, and the catalog supports arbitrary attribute dimensions without schema changes. Multi-vendor marketplace support is native rather than bolted on, which is why it is the only one of the three that fits a real marketplace without plugins.

Where it hurts: complexity. There are more concepts to learn (sites, locales, attribute types, plugin chains) and the documentation assumes you are comfortable in Laravel. Frontend is your responsibility — Aimeos gives you a working Blade/Jinja-style storefront, but most teams replace it.

## django-oscar: The Fourth Option Worth Knowing

If your team is Python-first, django-oscar (6,640 stars, BSD-3, v4.2.1) deserves a look before you switch stacks. It is domain-driven and highly customizable, with excellent support for catalogue structure and partner/stockrecord models. It is less turnkey than nopCommerce and less performance-oriented out of the box than Evershop, but Django developers ship faster in it than in any PHP or .NET cart.

## Pitfalls Nobody Mentions Until Launch

**Payment compliance is on you.** Self-hosting a cart means the checkout page — and often the whole server — falls inside PCI DSS scope. Use a hosted payment field or redirect flow from Stripe or a similar provider so card data never touches your server. Pair this with our [self-hosted payment gateway comparison](../2026-04-29-self-hosted-payment-gateways-hyperswitch-btcpay-server-guide/) when you need on-premise processing.

**Tax rules are the migration killer.** EU VAT, US sales tax nexus and digital-goods rules all behave differently across these platforms. Test a full order cycle per tax region before launch: cart → invoice → refund. Most "the totals are wrong" bugs are tax-provider configuration, not platform bugs.

**License obligations differ more than the marketing suggests.** Evershop is GPL-3.0, nopCommerce uses a GPL-3.0-based public license, Aimeos core is MIT. If you modify and distribute the store, GPL obligations apply. Running it for your own business is fine in all three cases, but check before you build a SaaS on top.

**Catalog imports are where projects stall.** Plan for a real ETL step: products, variants, attributes, media, stock and price lists rarely map one-to-one. Export from your old cart, normalize SKUs, then import into a staging instance and diff the counts before going live.

**Invoicing and accounting are not included at invoice-grade quality.** Legal numbering, credit notes and VAT breakdowns are usually the first custom work. Our [self-hosted invoicing comparison](../invoice-ninja-akaunting-crater-self-hosted-invoicing-guide/) covers the options that integrate cleanly.

**Do not forget the physical store.** If you also sell in person, keep inventory in one system. The [open-source POS comparison](../2026-06-05-self-hosted-pos-systems-ospos-odoo-erpnext-guide/) explains how to avoid the classic "sold in shop, still in stock online" problem.

## FAQ

**Can these platforms handle 10,000 products?**
Yes. Evershop and nopCommerce are comfortable at that size with proper indexing and a page cache; Aimeos handles far larger catalogs natively. Above 50,000 SKUs, invest in faceted search (Meilisearch or Elasticsearch) rather than relying on database queries.

**Which one has the best mobile storefront out of the box?**
nopCommerce ships a responsive theme that works without customization. Evershop's server-rendered React storefront is faster but more opinionated in layout. Aimeos requires the most frontend work, since its default templates are a starting point rather than a finished design.

**Do I need Redis or a queue for a small store?**
Not initially. Add Redis for sessions and caching once you exceed a few hundred concurrent visitors, and add a queue only when you introduce background jobs such as invoice generation or stock syncs.

**How hard is upgrading between major versions?**
nopCommerce major upgrades are the most involved because plugins bind to versions. Evershop upgrades are usually a container tag bump plus module checks. Aimeos upgrades depend on whether you forked core packages — pin versions in `composer.json` and upgrade deliberately.

**Can I run these on a single 2 GB VPS?**
Evershop with PostgreSQL fits comfortably in 2 GB for a small catalog. Aimeos (Laravel + PHP-FPM + MySQL) also fits with tuning. nopCommerce is the heaviest because ASP.NET Core plus SQL Server wants at least 4 GB in practice — SQL Server Express alone is memory-hungry.

**Do they support multi-currency and translated storefronts?**
All three support multiple currencies and locales. nopCommerce has the most complete multi-store implementation; Aimeos is the most flexible for per-site pricing; Evershop covers the basics and expects custom work for complex regional pricing.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Evershop vs nopCommerce vs Aimeos in 2026: The Best Open-Source Ecommerce Platform (Tested)",
  "description": "Deployment-tested comparison of Evershop, nopCommerce and Aimeos for self-hosted ecommerce, including Docker Compose configs, stack choices and migration pitfalls.",
  "datePublished": "2026-12-11",
  "dateModified": "2026-12-11",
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
