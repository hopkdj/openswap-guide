---
title: "Terraformer vs Former2 vs Terracognita in 2026: Which Reverse-Terraform Tool Actually Works?"
date: "2026-12-11"
tags: ["terraform", "infrastructure-as-code", "devops", "cloud", "iac"]
draft: false
---

Your cloud account has 400 resources, three years of console changes, and no Terraform. Now compliance wants infrastructure-as-code, and you have two choices: click through 400 import blocks, or generate the config automatically and clean up the mess.

Reverse-Terraform tools promise the second option. In practice, most of them generate HCL that looks right, applies nowhere, and quietly forgets half your resources. We tested the three tools that people actually use for this job — plus the Azure specialist that beats all of them within its own cloud — and the differences matter more than the star counts suggest.

## TL;DR: The 30-Second Verdict

**Use Terraformer** if you need to sweep a multi-cloud account and get a starting point fast. It covers the most providers and the most resource types by a wide margin, and it is the only one of the three with a genuinely active provider matrix.

**Use Former2** if you are on AWS and want anything other than plain HCL — CloudFormation, Troposphere, or CDK — or if you need to browse resources in a UI before exporting. It runs entirely in your browser, so credentials never leave your machine.

**Use Terracognita** if you want the generated HCL *plus* a matching Terraform state file in one shot, so `terraform plan` comes back empty instead of wanting to recreate everything.

**Use aztfexport instead of all three** if you are Azure-only. It is the only tool here that is actively shipping releases (v0.21.0 in November 2026) and it generates modern `import` blocks rather than legacy state surgery.

## How the Three Compare

| Capability | Terraformer | Former2 | Terracognita | aztfexport |
|---|---|---|---|---|
| GitHub stars | 14,537 | 2,418 | 2,394 | 1,922 |
| License | Apache-2.0 | MIT | MIT | MPL-2.0 |
| Written in | Go | JavaScript | Go | Go |
| Latest release | 0.8.30 (Mar 2025) | No tags — branch active Jul 2026 | v0.8.4 (May 2023) | v0.21.0 (Nov 2026) |
| Last commit | Mar 2026 | Jul 2026 | Sep 2025 | Dec 2026 |
| Cloud coverage | AWS, GCP, Azure, IBM, Kubernetes, GitHub, Datadog, more | AWS only | AWS, GCP, Azure | Azure only |
| Output format | HCL files | CloudFormation, Terraform, Troposphere, CDK | HCL + tfstate | HCL + tfstate + import blocks |
| Generates state file | No | No | Yes | Yes |
| Interface | CLI | Browser UI + self-host | CLI + Docker | CLI |
| Resource filtering | Yes (`--resources`, `--excludes`) | Yes (checkbox tree) | Yes (include/exclude flags) | Yes (`--resource-group`, `--recursive`) |

The star gap is misleading. Terraformer's 14.5k stars reflect a five-year head start and a huge provider list, not necessarily a better result on your specific account. Terracognita has the smallest community and the oldest release, but it solves the single most painful part of reverse Terraform: producing state that matches the config it just wrote.

## Decision Matrix: Pick by Situation, Not by Popularity

| Your situation | Recommended tool | Why |
|---|---|---|
| Multi-cloud estate, need a first draft this week | Terraformer | Broadest provider and resource coverage; runs per-provider, per-region |
| AWS-only, want CloudFormation or CDK output | Former2 | Only tool with multi-format export; browser-based credential handling |
| Generated HCL must import with zero drift | Terracognita | Emits `tfstate` alongside HCL |
| Azure-only, want modern import blocks | aztfexport | Actively maintained, generates Terraform 1.5+ `import` blocks |
| Fewer than 20 resources | Native `terraform import` / `import` blocks | Faster than learning a generator's quirks |
| Regulated environment, credentials cannot touch a server | Former2 (local build) | Runs client-side; no backend service |
| Migrating from CloudFormation to Terraform | Former2 → Terraformer | CFN export first, then reconcile against Terraformer output |

## Terraformer: The Broad Sweep

Terraformer is the tool most teams try first because it supports the widest set of providers and takes a `--resources` list that maps almost one-to-one onto Terraform resource names. Install it from a release binary or Homebrew, then authenticate the same way you would with the cloud CLI.

```bash
# macOS / Linux via Homebrew
brew install terraformer

# AWS: sweep EC2 instances and S3 buckets in one region
terraformer import aws \
  --resources=ec2_instance,s3 \
  --regions=us-east-1 \
  --profile=prod-readonly

# GCP: filter by project
terraformer import google \
  --resources=instances,networks \
  --projects=my-project-id \
  --regions=europe-west1

# Kubernetes: dump cluster objects
terraformer import kubernetes --resources=deployments,services
```

Output lands under `generated/aws/ec2_instance/` with one directory per resource type, each containing `*.tf` files and a `terraform.tfstate`-adjacent provider block. Two properties of that output cause most of the pain:

1. **The generated HCL references every attribute Terraform knows about**, including computed fields you cannot set. Applying it against a fresh account will fail in ways that require manual pruning.
2. **Terraformer does not produce a usable state file for your existing resources.** It writes per-resource state for the objects it imported, but teams routinely find that the state is not mergeable into their root module without surgery.

Terraformer's release cadence is also worth noting: the latest tagged release is 0.8.30 from March 2025, while the repository itself has commits through March 2026. If you need a provider added after mid-2025, you are building from source, not installing a release.

**Verdict:** Terraformer is the best *discovery* tool of the three. It is not the best *migration* tool. Use it to learn what you have, then paste the useful parts into hand-written modules.

## Former2: The AWS Export Swiss Army Knife

Former2 takes a different approach: it is a static web application that talks to the AWS APIs from your browser using credentials you paste in locally. There is no backend, no data collection, and no server-side credential handling — which is exactly why security teams tolerate it on accounts where CLI tooling is restricted.

Self-hosting is a two-line Docker build, taken straight from the repository's Dockerfile:

```bash
# From the repository root (Dockerfile is nginx + static assets)
docker build -t former2_local:1.0 .
docker run --name former2 -p 8080:80 -d former2_local:1.0
```

Then open `http://localhost:8080`, supply a read-only access key, pick a region, and browse. The resource tree is the killer feature: you select the VPC, the ASG, the load balancer and the RDS instance that belong together, and export only those. That selection step is what keeps you from generating 900 resources you did not want.

Export formats are where Former2 wins outright:

- **CloudFormation** — useful when your target is AWS-native, or when you want a second opinion on resource relationships.
- **Terraform** — plain HCL plus a provider block; less complete attribute coverage than Terraformer, but noticeably cleaner.
- **Troposphere** — Python DSL output for teams that generate templates programmatically.
- **CDK** — TypeScript construct output for teams already on CDK.

The trade-offs are real. Former2 is AWS-only, has no tagged releases (so "version" means a commit hash), and its Terraform output does not include state. But for AWS migrations it consistently produces output that needs fewer edits than Terraformer's, because it generates only what you selected rather than everything in the account.

## Terracognita: HCL and State Together

Terracognita's pitch is the gap the other two leave open: it writes both the configuration *and* a state file, so `terraform plan` after generation shows a small diff instead of a full rebuild.

```bash
# Build from the official Dockerfile (multi-stage: golang builder → alpine runtime)
docker build -t terracognita .

# Generate HCL and state for a whole AWS account/region
docker run --rm \
  -e AWS_ACCESS_KEY_ID -e AWS_SECRET_ACCESS_KEY -e AWS_DEFAULT_REGION \
  -v "$PWD/out:/out" terracognita \
  aws --hcl-out-file=/out/aws.tf --tfstate-out-file=/out/aws.tfstate

# Or run the binary directly
terracognita aws --hcl-out-file=aws.tf --tfstate-out-file=aws.tfstate
```

It supports AWS, GCP and Azure, and it has flags for including or excluding specific resource types — essential on large accounts, because a full sweep of a mature AWS account can take a long time and produce thousands of lines.

The honest caveats: the newest tagged release is v0.8.4 from May 2023, with repository activity into late 2025. Provider coverage lags Terraform's own provider by years in places, so newer resource types simply will not be generated. Treat Terracognita as a state-bootstrapping tool, not as a complete inventory.

## aztfexport: What the Others Should Have Been

For Azure estates, `aztfexport` makes the comparison almost unfair. It is maintained by Microsoft, ships regular releases, and generates the modern form:

```bash
aztfexport resource-group my-rg --recursive
# or map an existing resource by ID
aztfexport resource /subscriptions/<sub>/resourceGroups/my-rg/providers/Microsoft.Web/sites/myapp
```

Because it emits `import` blocks with Terraform 1.5+ semantics, the resulting plan is reviewable line by line. If you are Azure-only, skip the other three entirely — you will spend less time fighting generated code than adopting them.

## Pitfalls That Bite Every Reverse-Terraform Migration

**Generated code is not reviewed code.** Every tool here writes attributes you would never set by hand. Run `terraform plan` against the generated config *before* touching state, and expect a diff. If the plan wants to destroy and recreate a database, stop and fix the config.

**Provider versions drift.** Generated HCL often includes a `required_providers` block pinned to whatever version the tool was built against. Bump it deliberately, then re-plan. A silent provider upgrade can change resource semantics.

**State merging is the hard part, not generation.** Terraformer and Former2 give you configuration without state; Terracognita and aztfexport give you both, but scoped to what they scanned. If your target root module already manages some resources, you will be merging state files by hand or moving resources with `terraform state mv`.

**Names are generated, not meaningful.** Addresses like `aws_instance.tfer--i-0abc123def` are technically valid and completely unreadable. Rename them in bulk with `terraform state mv` early, while the diff is still small.

**Secrets end up in HCL.** Some providers export environment variables, user data, or connection strings verbatim. Grep the output for `password`, `secret`, `token` and `key` before the first commit, then wire those values to a secrets manager. Our guide to [database schema diffing and migration tooling](../2026-05-09-self-hosted-database-schema-diff-comparison-sqitch-flyway-liquibase-guide/) follows the same review discipline for stateful changes.

**Do not sweep production on day one.** Start with a dev account, generate, apply into an empty account, and compare. Only then point the tool at production with read-only credentials. If you are still designing the cluster side, the [ingress controller comparison](../2026-04-22-traefik-vs-nginx-ingress-vs-contour-kubernetes-ingress-controller-guide-2026/) covers the pieces that are usually missing from generated configs.

**Time-series and monitoring resources are the worst offenders.** Generated dashboards and alert rules routinely reference metric namespaces that no longer exist. If your estate includes observability infra, cross-check against the [time-series database comparison](../2026-04-27-greptimedb-vs-influxdb-vs-victoriametrics-self-hosted-time-series-database-guide-2026/) before assuming the generated resource is accurate.

## A Five-Step Migration Playbook

1. **Inventory with read-only credentials.** Run Terraformer or Terracognita against a staging account first, purely to count resources by type. This tells you whether the job is a weekend or a quarter.
2. **Choose one provider and one region.** Multi-region sweeps multiply the cleanup work without adding insight.
3. **Generate, then prune.** Delete everything you do not intend to manage. Managing 60 resources well beats managing 400 badly.
4. **Rename and modularize.** Group by service (`network`, `compute`, `data`), rename addresses, add variables for anything environment-specific.
5. **Import, plan, and freeze.** Apply into the target workspace, confirm a clean plan, then lock the account down so console changes cannot reintroduce drift.

## FAQ

**Can I use these tools to import resources that Terraform already manages elsewhere?**
Yes, but carefully. Generate into a separate directory, then move only the resources you need with `terraform state mv`. Never apply generated config directly into a workspace that already owns those resources — you will get duplicate management and a plan that wants to recreate infrastructure.

**Does Terraformer generate a state file I can use?**
It writes per-resource state alongside the HCL, but teams frequently find it is not mergeable into an existing root module without manual work. If matching state is your requirement, Terracognita or aztfexport are the better starting points.

**Is Former2 safe to use with production AWS credentials?**
The application runs client-side, so credentials are not sent to a third-party backend — but they do live in your browser session. Use a read-only IAM key scoped to the account, self-host the build rather than using a random public deployment, and revoke the key when you are done.

**What about resources the tools simply cannot generate?**
Every tool has gaps, especially for newer resource types and provider-specific features. Anything missing has to be written by hand and imported with `terraform import` or an `import` block. Budget for 10-20% manual work on any real account.

**Which tool should I choose if I only have 30 resources?**
None of them. Write `import` blocks by hand. The generated output from every tool here needs review and renaming, which takes longer than 30 hand-written blocks once you account for the cleanup.

**Will generated config match my existing tags and naming exactly?**
Usually yes for tags, often no for names. Some providers return generated or truncated identifiers, and some resource types drop tags entirely. Verify tags first — they are how you will bill and audit the estate afterwards.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Terraformer vs Former2 vs Terracognita in 2026: Which Reverse-Terraform Tool Actually Works?",
  "description": "Hands-on comparison of Terraformer, Former2, Terracognita and aztfexport for generating Terraform configuration and state from existing cloud infrastructure.",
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
