---
title: "CSS Linting in 2026: Stylelint vs CSSLint vs CSSTree Validator — Which One Actually Catches Bugs?"
date: "2026-12-23"
tags: ["css", "linting", "frontend-tooling", "stylelint", "developer-tools"]
draft: false
cover: "/img/screenshots/stylelint-linter-output.jpg"
---

CSS is the only mainstream language where a typo fails **silently**. Write `pading: 12px` and nothing happens: the declaration is dropped during parsing, the page renders, and the bug lives in production until a user reports a misaligned button. There is no stack trace, no 500, no compiler error. A linter is the only thing standing between your stylesheet and a slow burial under dead declarations.

That is why CSS linting is still worth 10 minutes of setup in 2026 — but the tool landscape looks stranger than most developers expect. One actively maintained giant (11,585 stars), one 2011-era legend that still holds 4,808 stars while its last npm release dates back nearly a decade, and one spec-driven validator that catches a class of bugs the rule-based linters simply cannot see.

Here is how they actually differ, with real numbers pulled from GitHub on December 23, 2026.

## TL;DR: Quick Verdict

- **For day-to-day CSS, SCSS and CSS-in-JS linting: use Stylelint 18.** It has 150+ built-in rules, autofix, plugins, shareable configs and daily commits. Nothing else comes close.
- **For "is this declaration valid per the W3C spec?" checks: use csstree-validator** (or the `stylelint-csstree-validator` plugin). It validates property names and values against MDN-derived syntax definitions — that is a different job from enforcing conventions.
- **Do not start a new project on CSSLint in 2026.** The `csslint` package is at version 1.0.5, published in 2016; it predates custom properties, CSS nesting and container queries. Its 4,808 stars are a historical artifact, not a maintenance signal.
- **Run them together, not against each other.** Stylelint for conventions, CSSTree for correctness. They are complementary layers, and the plugin that fuses them is the single best upgrade you can make to a 2026 front-end pipeline.

## The Comparison Table (Live GitHub Data)

| | **Stylelint** | **CSSTree / csstree-validator** | **CSSLint** |
|---|---|---|---|
| GitHub repo | `stylelint/stylelint` | `csstree/csstree`, `csstree/validator` | `CSSLint/csslint` |
| Stars | **11,585** | 2,136 + 73 | 4,808 |
| Current release | **18.2.0** | css-tree 3.2.1 / csstree-validator 4.0.1 | 1.0.5 |
| Last commit | 2026-12-23 (daily) | 2026-09-16 | 2024-12-05 |
| License | MIT | MIT | "Other" |
| Approach | Rule-based, AST via PostCSS | Spec matching against MDN syntax data | Rule-based, own parser |
| Built-in rules | **150+** | N/A (validator, not linter) | ~35 legacy rules |
| Autofix | Yes (`--fix`) | No | No |
| Preprocessor support | SCSS, Sass, Less, SugarSS, HTML/Markdown/CSS-in-JS | Plain CSS only | Plain CSS only |
| Selector validation | Yes | No (not implemented yet) | Partial |
| Verdict | **Default choice** | **Add-on for spec checks** | **Legacy, migrate away** |

## Decision Matrix: What to Install in 2026

| Use case | Recommended tool | Why |
|---|---|---|
| Linting a modern CSS or SCSS codebase | Stylelint + `stylelint-config-standard` | 150+ rules, autofix, preprocessor syntaxes |
| Linting styles inside `.vue`, `.svelte`, `.tsx` | Stylelint with a custom syntax | PostCSS-based parsers for embedded CSS |
| Catching `pading:`-style typos and invalid values | csstree-validator or `stylelint-csstree-validator` | Validates against the spec, not a rule list |
| Passing lint in CI | Stylelint (`--formatter=github`) | Native formatters, exit codes, fast |
| Maintaining a 2010-era legacy stylesheet | CSSLint for triage, then migrate | Its rule set is frozen, but it still runs |
| Enforcing design-system conventions (units, naming) | Stylelint rules + plugins | Naming patterns and unit restrictions are rules, not spec checks |

## Why CSS Needs a Linter at All (the Silent-Failure Problem)

A CSS parser is required by the specification to keep going: when it meets something invalid, it discards the minimum amount of content and continues. That tolerance is why the web is resilient — one broken declaration never takes down a page. It is also why CSS bugs are invisible at build time.

Four failure classes a linter catches that your browser will not tell you about:

1. **Unknown properties.** `pading`, `colr`, `flex-bais` — dropped silently. The layout still "works", just not the way you meant.
2. **Valid-but-invalid values.** `border: 1px super red` parses fine as tokens but matches no legal syntax, so the whole declaration is dropped.
3. **Duplicate and conflicting selectors.** Two blocks for `.card` in different files, where the later one wins by source order. No error, just confusing overrides.
4. **Convention drift.** Twelve fonts sizes, three shades of the same grey, `px` and `rem` mixed inside one component. Nobody "breaks" the page, but every future change gets harder.

Points 1 and 2 are *correctness* problems, and they belong to a spec validator. Points 3 and 4 are *convention* problems, and they belong to a rule-based linter. That single distinction explains why stylelint and CSSTree both exist and why replacing one with the other does not work.

## Stylelint: The Default Choice, Configured Properly

Stylelint's README is blunt about scale: **over 150 built-in rules**, more than **10,000 unit tests**, plugins, shareable configs, and automatic fixing. The project ships commits daily (last push: 2026-12-23), is MIT licensed, and — per its own README — is used by companies including Google and GitHub.

Node requirement for the 18.x line is strict: **`^22.22.2 || ^24.15.0 || >=26.0.0`**. If you are pinned to Node 20, you must stay on an older Stylelint major. This is the most common upgrade blocker in the wild.

### Setup

The interactive path is the fastest:

```shell
npm create stylelint@latest
```

Manual setup gives you the same result and is easier to review in a pull request:

```shell
npm add -D stylelint stylelint-config-standard
```

```js
// stylelint.config.mjs
/** @type {import('stylelint').Config} */
export default {
  extends: ["stylelint-config-standard"]
};
```

```shell
npx stylelint "**/*.css"
```

For SCSS, swap the shared config — it bundles both the postcss-scss custom syntax and the `stylelint-scss` plugin rules:

```shell
npm add -D stylelint stylelint-config-standard-scss
```

```js
// stylelint.config.mjs
/** @type {import('stylelint').Config} */
export default {
  extends: ["stylelint-config-standard-scss"]
};
```

![Stylelint's official example output](/img/screenshots/stylelint-linter-output.jpg "Stylelint CLI output flagging invalid declarations in a stylesheet")

### The rules that pay for themselves

`stylelint-config-standard` is a good baseline, but the rules that actually stop production incidents are the opinionated ones you add on top:

```js
// stylelint.config.mjs — a pragmatic production config
/** @type {import('stylelint').Config} */
export default {
  extends: ["stylelint-config-standard-scss"],
  rules: {
    // catch typos in custom properties, the #1 silent killer
    "custom-property-no-missing-var-function": true,
    // stop specificity wars before they start
    "selector-max-id": 0,
    "max-nesting-depth": 2,
    // enforce a single unit system
    "unit-allowed-list": ["rem", "em", "px", "%", "vw", "vh", "s", "ms", "fr", "deg"],
    // no dead code
    "declaration-block-no-duplicate-properties": true,
    "no-descending-specificity": true
  },
  overrides: [
    {
      files: ["**/*.scss"],
      rules: { "at-rule-no-unknown": null }
    }
  ]
};
```

Two of those deserve attention. `declaration-block-no-duplicate-properties` catches the classic copy-paste bug where an older value sits above a newer one and both survive (only one is applied — the later). `no-descending-specificity` is the rule that explains your "why is this override not working?" afternoons; enabling it in a mature codebase produces a long list, which is exactly the point — you can suppress per directory with `overrides` and burn the list down gradually.

### Autofix and Prettier

Stylelint fixes what is safely fixable:

```shell
npx stylelint "src/**/*.{css,scss}" --fix
```

Run it **before** Prettier, not after. Prettier will reformat the same declarations and undo nothing, but if you run `--fix` after Prettier in a pre-commit hook, the formatting pass re-triggers on the changed files and the hook runs twice. The README itself frames the tools as complementary: linters and pretty printers solve different problems, and the sane order is lint-fix, then format.

## Where Stylelint Stops: Spec Validation with CSSTree

Stylelint's value checks are rule-based and selective. It does not systematically answer "does this value match the grammar defined for this property in the CSS specifications?"

That is exactly what CSSTree does. CSSTree is a parser, walker, generator and **lexer** built on top of `mdn/data` plus vendor and legacy syntax extensions. The lexer matches declarations against the syntax definitions for each property, which is how `csstree-validator` reports things like:

```
SyntaxError [SyntaxReferenceError]: Unknown property `pading`
SyntaxError [SyntaxMatchError]: Invalid value for `border` property
  syntax: <line-width> || <line-style> || <color>
   value: 1px super red
  ------------^
```

That second error is the one rule-based linters routinely miss: `super` is a valid-looking identifier, but it matches neither a line style nor a color, so the browser throws the entire `border` declaration away.

### Using it

```shell
npm install csstree-validator
```

```js
// validate.mjs
import { validateFile, reporters } from 'csstree-validator';

const result = validateFile('./path/to/style.css');
reporters.console(result);
```

For CI, keep it as a separate step from stylelint so a spec regression and a style-convention regression fail with different messages. The tool has one documented blind spot worth remembering: **selector syntax matching is not implemented yet** in CSSTree, so `csstree-validator` cannot tell you that `.a >> .b` is malformed. Stylelint's parser catches that case instead — another argument for running both.

### The better option: fuse them

The cleanest integration is the official `stylelint-csstree-validator` plugin, which turns spec validation into ordinary stylelint findings:

```shell
npm add -D stylelint-csstree-validator
```

```js
// stylelint.config.mjs
/** @type {import('stylelint').Config} */
export default {
  extends: ["stylelint-config-standard"],
  plugins: ["stylelint-csstree-validator"],
  rules: {
    "csstree/validator": true
  }
};
```

Now a single `npx stylelint "**/*.css"` run enforces conventions, spec validity and syntax in one pass, with one exit code, in one CI step. In practice this is the configuration most teams should ship.

## CSSLint: The 2011 Legend You Should Not Start With

CSSLint was released in **June 2011** by Nicholas C. Zakas and Nicole Sullivan at the Velocity conference. It was the first serious CSS static analysis tool and it earned its stars honestly — 4,808 of them.

The problem is that nothing about it has moved with the language. The npm package sits at **1.0.5**, published in 2016. The repository's last commit is December 2024, which is maintenance-adjacent activity rather than active development. Its rule set targets the concerns of an IE6-era web: float counts, redundant vendor prefixes, "don't use too many font sizes". It has no autofix, no custom syntax pipeline, no ESM-first API, and no awareness of custom properties, `@container`, `:has()`, cascade layers or nesting.

If you have a legacy stylesheet, running it still works and is harmless:

```shell
npx csslint legacy.css
```

Treat its output as a triage list and nothing more. Do not add it to a new project, and do not let its star count convince a reviewer that it is the safe default. Stars measure 2011 enthusiasm; the npm publish date measures maintenance.

## Wiring It Into CI

```yaml
# .github/workflows/css.yml
name: css
on: [push, pull_request]
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
      - run: npm ci
      - run: npx stylelint "src/**/*.{css,scss}" --formatter=github
      - run: npx csstree-validator src/styles/
```

`--formatter=github` emits workflow annotations, so violations show up on the changed lines of the pull request instead of buried in a log. Node 24 is a safe target for Stylelint 18 (`^22.22.2 || ^24.15.0 || >=26.0.0`).

## Pitfalls and Migration Notes

- **Do not upgrade Stylelint blindly on Node 20.** Version 18 requires Node `^22.22.2 || ^24.15.0 || >=26.0.0`. Check your CI image's Node version before bumping.
- **`stylelint-config-standard` and Stylelint majors move together.** Standard config 41.1.0 pairs with the 18.x line; mixing a stale config with a new core produces confusing "unknown rule" errors.
- **Set `at-rule-no-unknown: null` for preprocessors.** Without it, `@use`, `@include` and `@mixin` flood the output and people start ignoring the linter entirely — the real failure mode.
- **Never lint generated or vendored CSS.** Add `ignoreFiles: ["**/dist/**", "**/vendor/**", "**/node_modules/**"]`. A linter that reports 4,000 findings on a build artifact trains the team to ignore it.
- **Turn on specificity rules late, not never.** `selector-max-id` and `max-nesting-depth` are cheap wins on new code and painful on legacy code. Use `overrides` per directory rather than disabling them globally.
- **`csstree-validator` will flag vendor-specific values** that were never in `mdn/data`. Scope it to your own source directories and, if you must, keep a small allowlist rather than dropping the check.
- **Do not delete `stylelint-disable` comments without reading them.** Most mark genuine exceptions (third-party overrides, print styles). Migrating them to `overrides` blocks with a comment is the durable fix; deleting them reintroduces the noise.

For related reading, see our [PostCSS vs Sass vs Lightning CSS build pipeline comparison](../2026-08-11-postcss-sass-lightningcss-css-build-pipeline-comparison/) and the broader [linter and formatter roundup covering ESLint, Prettier, Ruff and RuboCop](../2026-06-20-code-linter-formatter-tools-eslint-prettier-ruff-black-rubocop/). If you are assembling the rest of the pipeline, our [Tailwind vs UnoCSS vs Open Props comparison](../2026-08-10-tailwind-vs-unocss-vs-open-props-css-frameworks-guide/) covers the layer above.

## FAQ

**Is Stylelint still actively maintained in 2026?**
Yes. The repository receives commits daily (last push 2026-12-23), the current release is 18.2.0, and the project ships 150+ built-in rules with over 10,000 unit tests. It is MIT licensed and used by companies including Google and GitHub.

**Can Stylelint validate CSS property values against the specification?**
Only partially. Stylelint's checks are rule-based and selective. For systematic "does this value match the property's grammar" validation, pair it with `csstree-validator` or the official `stylelint-csstree-validator` plugin, which uses MDN-derived syntax definitions.

**Does Stylelint support SCSS, Less and CSS inside JavaScript?**
Yes, through shared community configs and custom syntaxes. `stylelint-config-standard-scss` bundles the `postcss-scss` syntax plus `stylelint-scss` rules; other custom syntaxes handle Less, SugarSS, HTML, Markdown, Vue and CSS-in-JS template literals.

**Is CSSLint dead?**
Effectively, for new work. The npm package is at 1.0.5, published in 2016, and the repository's last commit was December 2024. It predates custom properties, nesting and container queries, so its rule set cannot reason about modern CSS. It still runs on legacy code, but migrate to Stylelint.

**Do I still need Prettier if I use Stylelint?**
Yes. Stylelint is a linter: it finds invalid or disallowed patterns. Prettier is a formatter: it rewrites whitespace and syntax. They are complementary. Run `stylelint --fix` first, then Prettier.

**Can csstree-validator check selectors?**
No. CSSTree does not implement selector syntax matching yet, so `csstree-validator` cannot detect malformed selectors. Stylelint's parser covers that case.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "CSS Linting in 2026: Stylelint vs CSSLint vs CSSTree Validator — Which One Actually Catches Bugs?",
  "description": "A 2026 comparison of Stylelint 18, CSSLint and csstree-validator for CSS linting: real GitHub statistics, configuration examples, CI integration and migration pitfalls.",
  "datePublished": "2026-12-23",
  "dateModified": "2026-12-23",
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
