---
title: "Julia Statistics in 2026: StatsBase.jl vs Distributions.jl vs GLM.jl"
date: "2026-12-06"
tags: ["julia", "statistics", "data-science", "developer-tools"]
draft: false
cover: "/img/screenshots/julia-distributions-card.jpg"
description: "StatsBase.jl, Distributions.jl and GLM.jl compared with real code, star counts and the dependency traps that bite when you install one and expect the other."
---

Every week someone installs `Distributions` in a fresh Julia environment, types `lm(y ~ x, data)` and gets a `MethodError`. The package is installed, the docs looked right, and nothing works. The reason is structural: Julia's statistics stack is deliberately split into three packages with three different jobs, and the function you want usually lives in one you did not install.

`StatsBase.jl` gives you the summary statistics and weights machinery. `Distributions.jl` gives you probability distributions and maximum-likelihood fitting. `GLM.jl` gives you regression models with R-style formulas. They share a common vocabulary — the `weights` types in `GLM` are literally `StatsBase` types — but none of them re-exports the other.

This guide covers what each package actually does in 2026, how they interlock, and where the sharp edges are.

## TL;DR

- **Summarising a column** — mean, std, skewness, histograms, `countmap`: **StatsBase.jl** (615 stars, last commit November 2026).
- **Working with a probability distribution** or fitting one to data: **Distributions.jl** (1,205 stars, November 2026).
- **Fitting a regression** — linear, logistic, Poisson, negative binomial: **GLM.jl** (637 stars, September 2026).
- Real projects install all three. The split is not redundant; it is what keeps `Distributions` free of a formula parser and `GLM` free of 200 distribution types.
- **Do not** reach for `GLM` to get a t-test or a histogram, and **do not** reach for `Distributions` to get a regression. Both mistakes are common and both produce confusing errors.

## The comparison table

| | **StatsBase.jl** | **Distributions.jl** | **GLM.jl** |
|---|---|---|---|
| Stars (Dec 2026) | 615 | 1,205 | 637 |
| Last commit | 2026-11-19 | 2026-11-27 | 2026-09-19 |
| Licence | MIT | MIT | MIT |
| Core job | Summary statistics, counts, sampling, weights | Distribution objects, pdf/cdf, MLE fitting | Formula-based regression |
| Key entry points | `mean_and_std`, `countmap`, `fit(Histogram, …)`, `sample` | `Normal(0,1)`, `pdf`, `cdf`, `rand`, `fit` | `lm`, `glm`, `negbin`, `@formula` |
| Depends on | Light (SortingAlgorithms, etc.) | StatsBase, PDMats, SpecialFunctions | Distributions, StatsBase, StatsModels |
| Typical user | Analyst cleaning a table | Modeller specifying a likelihood | Statistician fitting a model |
| Replaces | Parts of R's `base`/`summary` | R's `stats` distributions | R's `lm`/`glm` |

The dependency direction matters: `GLM` depends on `Distributions`, which depends on `StatsBase`. You cannot have `GLM` without the other two already in your manifest — which is exactly why the reverse assumption (installing `Distributions` and expecting `lm`) fails.

## StatsBase.jl — the statistics you use every day

`StatsBase` is the package you reach for *before* you model anything. Its job is the boring, high-frequency work: counting, summarising, binning, resampling and weighting.

```julia
using StatsBase

responses = ["yes", "no", "yes", "yes", "maybe", "no"]
countmap(responses)
# Dict{String, Int64} with 3 entries:
#   "maybe" => 1
#   "no"    => 2
#   "yes"   => 3
```

Histograms are a single call, and the result is a real `Histogram` object you can index rather than a plot you have to reverse-engineer:

```julia
data = randn(10_000)
h = fit(Histogram, data, -4:0.5:4)
sum(h.weights)   # 10000 — nothing was silently dropped
```

The function worth knowing about is `mean_and_std`, because it computes both moments in one pass instead of two:

```julia
x = randn(1_000)
m, s = mean_and_std(x)              # corrected (sample) std by default
m2, s2 = mean_and_std(x; corrected=false)   # population std
```

That one-pass detail is not cosmetic. On a 50-million-row column, `mean(x)` followed by `std(x)` walks the array twice and allocates an intermediate; `mean_and_std` walks it once. Same answer, half the memory traffic.

The other thing `StatsBase` owns is **weights**. It defines four semantically distinct weight types, and the distinction is not academic:

| Weight type | Constructor | Means |
|---|---|---|
| Analytic | `aweights(w)` | Reliability / inverse-variance weights, usually 0-1 |
| Frequency | `fweights(w)` | "This row was observed w times" |
| Probability | `pweights(w)` | Inverse sampling probability, for survey correction |
| Unit | `uweights(n)` | All ones — equivalent to unweighted |

Picking `fweights` when you meant `pweights` silently changes your standard errors without changing your point estimates — the worst kind of bug, because the coefficients look right. `GLM` accepts all four, and the choice propagates straight into the covariance matrix.

**Install:** `import Pkg; Pkg.add("StatsBase")`

## Distributions.jl — distributions as first-class objects

`Distributions` turns probability distributions into values you can pass around. That sounds trivial until you have written the same inverse-CDF sampling loop in three languages.

```julia
using Distributions

d = Normal(0, 1)
rand(d, 5)          # 5 samples
pdf(d, 1.96)        # density at 1.96
cdf(d, 1.96)        # ≈ 0.975
quantile(d, 0.975)  # ≈ 1.96
mean(d), var(d)     # moments without integration
```

![Distributions.jl official logo](/img/screenshots/julia-distributions-card.jpg "Distributions.jl provides distribution objects, sampling and maximum-likelihood fitting")

Because distributions are objects, composition works: truncation, censoring, mixtures and products are all types, not special cases in your own code. A truncated normal is `truncated(Normal(0,1), -1, 1)` — and `rand`, `pdf` and `cdf` all keep working on it.

Fitting uses the same `fit` verb as `StatsBase`, dispatched on the distribution type:

```julia
using Distributions

samples = rand(Exponential(2.0), 1_000)
d̂ = fit(Exponential, samples)
# Exponential distribution
# rate λ = 1.98...

fit(Cauchy{Float32}, collect(-4:4))
# Cauchy distribution
# Parameters:
#   μ = 0.0
#   σ = 2.0
```

Note the second example: passing `Cauchy{Float32}` works, but the type parameter is ignored — the returned object is `Cauchy{Float64}`. The docs are explicit about this, and it matters if you were relying on the fit to preserve precision for downstream GPU work.

Where `Distributions` earns its 1,205 stars is the family coverage: univariate continuous and discrete, multivariate (`MvNormal`, `Dirichlet`, `Multinomial`), plus the functions you would otherwise hand-roll — `logpdf` for numerical stability, `logcdf`, `ccdf`, `entropy`, `kurtosis`, `mgf`.

The trap: `fit(Normal, x)` is maximum likelihood and returns `Normal(μ̂, σ̂)` using the **MLE** variance (divide by n), not the sample variance (divide by n−1). If you compare that σ̂ against `std(x)` from `StatsBase`, they will differ slightly, and the difference grows as your sample shrinks. Neither is wrong; they answer different questions.

**Install:** `import Pkg; Pkg.add("Distributions")`

## GLM.jl — R-style formulas, Julia-speed fits

`GLM` is the package people expect to be called "statistics". It provides `lm` for linear models and `glm` for everything in the exponential family, both driven by `StatsModels` formulas.

```julia
using GLM, DataFrames, CategoricalArrays

data = DataFrame(y = rand(100), x = categorical(repeat([1, 2, 3, 4], 25)))

lm(@formula(y ~ x), data)
# LinearModel
# y ~ 1 + x
# Coefficients:
# ───────────────────────────────────────────────────────────
#                   Coef.  Std. Error      t  Pr(>|t|)   Lower 95%  Upper 95%
# (Intercept)   0.490985    0.0564176   8.70    <1e-13   0.378997    0.602973
# x: 2          0.0527655   0.0797865   0.66    0.5100  -0.105609    0.21114
# x: 3          0.0955446   0.0797865   1.20    0.2341  -0.0628303   0.25392
# x: 4         -0.032673    0.0797865  -0.41    0.6831  -0.191048    0.125702
# ───────────────────────────────────────────────────────────
```

Non-numeric columns and `CategoricalVector`s are dummy-coded automatically, and an intercept is included by default. If you want a different coding scheme you pass it explicitly:

```julia
lm(@formula(y ~ x), data, contrasts = Dict(:x => DummyCoding()))
```

Generalised models take a family and a link:

```julia
glm(@formula(am ~ hp + wt), mtcars, Binomial(), LogitLink())
glm(@formula(count ~ treatment), df, Poisson(), LogLink())
```

Available families include `Bernoulli`, `Binomial`, `Gamma`, `Geometric`, `Normal`, `Poisson`, `InverseGaussian` and `NegativeBinomial(θ)`. Links include `LogitLink`, `ProbitLink`, `CloglogLink`, `CauchitLink`, `LogLink`, `IdentityLink`, `InverseLink` and `PowerLink`.

The weighted-estimation API is where the three packages visibly meet — `GLM` takes `StatsBase` weight types directly:

```julia
using StatsBase
m = lm(@formula(y ~ x), data, weights = aweights(data.weights))
```

For negative binomial you have a real choice to make. `glm(..., NegativeBinomial(θ), LogLink())` requires θ to be **fixed in advance**, because the negative binomial only belongs to the exponential family when θ is known. If you want θ estimated from the data, you must use `negbin(formula, data, LogLink())` instead. Passing `NegativeBinomial` to `glm` without a θ is one of the most common errors in this ecosystem.

**Install:** `import Pkg; Pkg.add("GLM")`

## Decision matrix

| Task | Use | Why |
|---|---|---|
| Mean, std, skewness, kurtosis of a column | `StatsBase` | One-pass, weighted-aware |
| Frequency table of a categorical column | `StatsBase.countmap` | Handles `missing` via `skipmissing` |
| Bin continuous data | `StatsBase.fit(Histogram, …)` | Returns an indexable object |
| Bootstrap / weighted resampling | `StatsBase.sample` | Weighted sampling without replacement included |
| Draw from a distribution | `Distributions.rand` | Vectorised, RNG-explicit |
| Density or tail probability | `Distributions.pdf` / `cdf` | `logpdf` variants for stability |
| Fit a distribution to data | `Distributions.fit` | MLE with sensible defaults |
| Linear regression | `GLM.lm` | Handles categorical coding for you |
| Logistic / Poisson regression | `GLM.glm` with family + link | Full coefficient table with standard errors |
| Negative binomial with estimated θ | `GLM.negbin` | Not expressible through `glm` |
| Survey-weighted regression | `GLM` + `pweights` | Correct standard errors, not just weighted means |

## Traps that cost real debugging time

**1. `lm` is not in `Distributions`.** The dependency chain runs `GLM → Distributions → StatsBase`, never the other way. If `lm` is undefined, you installed the wrong package.

**2. `fit` means two different things.** `StatsBase.fit(Histogram, x)` bins data. `Distributions.fit(Normal, x)` estimates parameters. Same verb, different dispatch, no warning if you pass the wrong first argument.

**3. MLE variance ≠ sample variance.** `fit(Normal, x).σ` divides by n; `std(x)` divides by n−1. On small samples the gap is visible. Decide which one your downstream code expects.

**4. Missing values do not disappear.** `GLM` drops rows with `missing` silently — which is convenient until your n changes and you did not notice. `countmap` needs `skipmissing(x)` explicitly.

**5. Weights change the standard errors, not the story.** `fweights` and `pweights` give the same coefficients but different covariance matrices. If your p-values look implausible, check the weight type before you check the model.

**6. `CategoricalVector` versus plain integers.** An integer column is treated as continuous, so `@formula(y ~ x)` with `x = 1,2,3,4` fits one slope, not four group means. Wrap in `categorical()` unless you truly want a trend.

**7. Formula syntax is a macro, not a string.** `@formula(y ~ x)` is parsed at compile time. Building formulas in a loop requires `term()` and `FormulaTerm`, not string interpolation.

**8. Do not put `Distributions` in a hot inner loop for scalar calls.** `pdf(Normal(0,1), x)` constructs a distribution object per call. Hoist `d = Normal(0,1)` outside the loop; the compiler often handles it, but not always across function boundaries.

## FAQ

**Do I need all three packages?**
For regression work, yes — `GLM` pulls in the other two as dependencies anyway. For pure summary statistics on a table, `StatsBase` alone is enough.

**Is Distributions.jl fast enough for production simulation?**
Yes for vectorised work: `rand(d, n)` samples in bulk and `logpdf` is allocation-light. The performance trap is scalar calls in tight loops, where constructing the distribution object dominates.

**Why does `glm` reject `NegativeBinomial()` without a parameter?**
Because the negative binomial is only in the exponential family when the shape parameter θ is fixed. Use `negbin(formula, data, link)` when you want θ estimated.

**Can GLM handle mixed models or random effects?**
No. `GLM` covers fixed-effects linear and generalised linear models. Mixed-effects models need `MixedModels.jl`, which is a separate package with its own fitting engine.

**What is the difference between `fit(Normal, x)` and `fit_mle(Normal, x)`?**
`fit` picks a reasonable method — usually MLE — while `fit_mle` forces maximum likelihood explicitly. For most distributions they return the same object; `fit` is the portable call.

**Does StatsBase work with DataFrames columns directly?**
Yes. Its functions accept any `AbstractArray`, and a `DataFrame` column is one. For grouped operations you will want `groupby` + `combine` from DataFrames, with StatsBase functions inside.

## Related reading

If you are still choosing your data structures, our [Julia DataFrames comparison](../2026-10-16-julia-dataframes-tidierdata-dataframesmeta-comparison/) covers DataFrames.jl, TidierData.jl and DataFramesMeta.jl. For test coverage of statistical code, see the [Julia testing frameworks guide](../2026-10-20-julia-testing-test-retest-testitemrunner-comparison/). And for wiring structured logs into a modelling pipeline, the [Julia logging comparison](../2026-11-14-julia-logging-loggingextras-memento-stdlib-comparison/) covers LoggingExtras, Memento and the standard library.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Julia Statistics in 2026: StatsBase.jl vs Distributions.jl vs GLM.jl",
  "description": "StatsBase.jl, Distributions.jl and GLM.jl compared with real code, star counts and the dependency traps that bite when you install one and expect the other.",
  "datePublished": "2026-12-06",
  "dateModified": "2026-12-06",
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
