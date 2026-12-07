---
title: "Air-Gapped Kubernetes in 2026: Zarf vs Hauler vs Harbor for Zero-Internet Deploys"
date: "2026-12-08"
tags: ["kubernetes", "airgap", "container-registry", "devops", "self-hosted"]
draft: false
cover: "/img/screenshots/harbor-airgap-cover.jpg"
description: "Zarf, Hauler and Harbor compared for air-gapped Kubernetes delivery in 2026 — real commands, storage math, signing workflows and the failure modes nobody warns you about."
---

Your cluster has no internet. No DNS to ghcr.io, no proxy, no "just curl the install script." Every container image, Helm chart, CRD and binary must arrive on a USB stick or through a one-way data diode — and it must arrive **signed, versioned and reproducible**, because the next time you can touch that cluster might be six months from now.

That constraint breaks most Kubernetes tooling. Helm needs a chart repo. Argo CD needs a Git remote. `docker pull` needs a registry. So teams fall back to shell scripts that `docker save` forty images into a tarball, and six months later nobody knows which tarball matches which release.

Three open-source projects exist specifically to kill those scripts: **Zarf**, **Hauler** and **Harbor**. They solve the same problem from three different directions — packaging, artifact logistics, and registry infrastructure — and picking the wrong one costs you weeks.

## TL;DR: Which One Do You Actually Need?

**If your unit of delivery is a working application stack** — "ship this app plus its database, its operator and its CRDs to a classified network" — use **Zarf**. It is the only one of the three that understands Kubernetes lifecycle, not just bytes.

**If you already have a registry and a GitOps pipeline** and only need a reliable way to move artifacts across the gap, use **Hauler**. It is a logistics tool: fetch, store, pack, serve.

**If you are building the registry itself** — one place where 40 teams push and pull, with scanning, replication and RBAC — use **Harbor**, and treat air-gap as a deployment mode rather than a product.

The honest summary: **Zarf is a deployment engine, Hauler is a moving van, Harbor is the warehouse.** Most real air-gapped programs end up running Zarf or Hauler in front of a Harbor instance, not choosing between them.

## The Comparison Table (Data Pulled December 8, 2026)

| Dimension | Zarf | Hauler | Harbor |
|---|---|---|---|
| GitHub | `zarf-dev/zarf` | `hauler-dev/hauler` | `goharbor/harbor` |
| Stars | **2,119** | **275** | **29,870** |
| Language | Go | Go | Go |
| Last push | 2026-12-07 | 2026-12-07 | 2026-12-07 |
| License | Apache-2.0 | Apache-2.0 | Apache-2.0 |
| Primary job | Package + deploy a full stack offline | Fetch, store and serve artifacts | Run a production OCI registry |
| Needs a cluster? | Yes (bootstraps its own services) | No | No (runs on Docker Compose or K8s) |
| Artifact types | Images, charts, manifests, raw files, repos | Images, charts, files, SBOMs, signatures | OCI images and OCI artifacts |
| Signing | Cosign keys, verify at deploy | Cosign, signatures kept with artifacts | Cosign/Notation, project-level policies |
| Web UI | Cluster status dashboard | None (fileserver + registry endpoints) | Full UI, RBAC, replication, scanning |
| Typical artifact size | 1–3 GB per package | Tens of GB per haul | Terabytes |
| Worst fit | Single-image pushes | App lifecycle orchestration | Teams without registry ops experience |

Notice the star counts. Harbor has 14× Zarf's following and 100× Hauler's. That is not a quality ranking — it is a reminder that **Harbor is infrastructure everyone runs, while Zarf and Hauler are niche tools for a niche problem.** Do not read popularity as fitness.

## Decision Matrix: Match the Tool to the Constraint

| Your situation | Pick | Why |
|---|---|---|
| Deploying an app to a classified/edge cluster with no registry | **Zarf** | One `zarf-package-*.tar.zst` file carries images, charts and CRDs; deploy is a single verified command |
| You have GitOps but the cluster cannot reach the internet | **Hauler** | `hauler store sync` mirrors exactly the artifacts your manifests reference, then serves them as a registry |
| 30 teams pushing images, need RBAC and scanning | **Harbor** | Projects, robot accounts, replication, Trivy scanning with `offline_scan` |
| Shipping quarterly releases to 200 branch offices | **Zarf** | Differential packages and `zarf package deploy` keep each site identical |
| Migrating a live registry between networks | **Hauler** | `hauler store copy` moves content with digests intact |
| Compliance requires a signature check before admission | **Hauler + Zarf** | Hauler verifies on load, Zarf verifies the package at deploy |

## Zarf — The Airgap-Native Package Manager

Zarf's pitch is that an offline deployment is a **package**, not a pile of tarballs. You build where there is internet, then ship one file.

![Zarf airgap package manager](/img/screenshots/zarf-airgap-logo.png "Zarf packages an entire Kubernetes stack into a single signed archive")

The real workflow from the official quickstart:

```bash
# On the connected build machine
zarf init                      # bootstrap the cluster-side services (in-cluster registry, git server)
zarf package create .          # produces zarf-package-<name>-<arch>-<version>.tar.zst
zarf package deploy oci://ghcr.io/zarf-dev/packages/dos-games:1.3.0 \
  --key=https://zarf.dev/cosign.pub --confirm

# On the disconnected cluster
zarf tools download-init       # cache the init package for the offline run
zarf init --confirm            # no network calls, no prompts
zarf package deploy ./zarf-package-myapp-amd64-1.4.0.tar.zst --confirm
```

Two details matter more than the commands.

**First, `zarf init` deploys infrastructure into your cluster**: an in-cluster registry and, optionally, a Git server. That is why Zarf works on a truly isolated cluster — after init, image pulls resolve to something inside the cluster. It also means Zarf is not a passive tool: it owns cluster state, so you must plan its upgrades like any other platform component.

**Second, `--key` is not decoration.** Zarf verifies package signatures with Cosign at deploy time. In an air-gapped environment this is your only integrity control, because nobody is watching a transparency log for you. Distribute the public key through a separate channel (printed, signed PDF, hardware token) or the signature proves nothing.

Zarf's sweet spot is **repeatable multi-site delivery**. A `zarf.yaml` that pins image digests, a chart version, and a set of manifests becomes a release artifact you can hand to a site technician who has never seen Kubernetes. The tradeoff is scope: Zarf wants to own the deployment, so retrofitting it onto an existing Argo CD workflow means duplicating state.

## Hauler — The Moving Van for OCI Artifacts

Hauler is the smallest of the three in scope and the easiest to reason about. It treats everything — images, charts, plain files — as **content**, groups content into **collections**, and serves the collection back out as a registry, a fileserver, or a single archive.

![Hauler artifact logistics](/img/screenshots/hauler-airgap-logo.png "Hauler stores images, charts and files as OCI artifacts with signatures attached")

A realistic haul, built from the documented command surface:

```bash
# On the connected side: declare content, then sync it into a local store
hauler store add image ghcr.io/myorg/api:1.4.0 --platform linux/amd64
hauler store add chart oci://ghcr.io/myorg/charts/api --version 1.4.0
hauler store add file ./manifests/crds.yaml
hauler store save --filename haul-1.4.0.tar.zst

# On the disconnected side: load it, then serve it
hauler store load --filename haul-1.4.0.tar.zst
hauler store serve registry          # serves the store as an OCI registry
hauler store serve fileserver        # serves raw files for config management
```

Hauler manifests are declarative and schema-validated, which is the feature that makes it survive audits:

```yaml
# yaml-language-server: $schema=https://hauler.dev/schemas/v1/hauler-manifest.json
apiVersion: content.hauler.cattle.io/v1
kind: Images
metadata:
  name: platform-images
spec:
  images:
    - name: ghcr.io/myorg/api:1.4.0
      platform: linux/amd64
```

Where Hauler wins is **surgical mirroring**. If your Argo CD application references eleven images, Hauler mirrors those eleven images plus their signatures, attestations and SBOMs — and fails the sync when a signature cannot be fetched. As of v2.1.0 that failure is the default instead of a silent skip, which is exactly the behavior you want in a regulated environment.

Two operational gotchas, both documented upstream. Hauler uses the OS temp directory when building archives, so a 40 GB haul needs 40 GB free in `/tmp` unless you set `--tempdir` or `HAULER_TEMP_DIR`. And `hauler store copy` requires `hauler login <registry-url>` **before** specifying a repository path — get that order wrong and the copy fails with an authentication error that looks like a permissions problem.

## Harbor — The Registry You Run Instead of the One You Rent

Harbor is a different category of tool: it is the registry itself, CNCF-graduated, and its air-gap story is "install it without internet" rather than "move artifacts across a gap."

Harbor ships an **offline installer** precisely for this. The template below is the real `make/harbor.yml.tmpl` structure with the noise stripped — these are the fields you actually edit:

```yaml
hostname: reg.internal.example.com
http:
  port: 80
https:
  port: 443
  certificate: /etc/harbor/certs/harbor.crt
  private_key: /etc/harbor/certs/harbor.key
harbor_admin_password: <change-me>
database:
  password: <change-me>
  max_idle_conns: 100
  max_open_conns: 900
  conn_max_lifetime: 5m
data_volume: /data
trivy:
  ignore_unfixed: false
  offline_scan: true
  security_check: vuln
log:
  level: info
  local:
    rotate_count: 50
    rotate_size: 200M
    location: /var/log/harbor
_version: 2.16.0
```

Deployment is deliberately boring:

```bash
tar xzvf harbor-offline-installer-v2.16.0.tgz
cd harbor
cp harbor.yml.tmpl harbor.yml       # edit hostname, certs, passwords
sudo ./install.sh --with-trivy      # renders compose files and starts services
```

Three things bit teams repeatedly in 2026 and are worth designing around:

- **`offline_scan: true` is not optional.** Without it, Trivy tries to refresh its vulnerability database from the internet on every scan. On an isolated network you get empty scan results that look like "no vulnerabilities found." Either enable offline scan with a pre-synced DB or turn scanning off loudly — never leave it silently broken.
- **The admin password lives in `harbor.yml`, not in the running container.** Change it there and re-run `./install.sh`, or rotate it through the API. Editing the database directly corrupts the core secret table.
- **Data volume growth is the real capacity risk.** `/data` holds blobs, the database and the job logs; `log.local.rotate_size: 200M` × `rotate_count: 50` is already 10 GB of log budget per component. Provision `/data` at 3× your expected image footprint and set a tag retention policy on day one.

Harbor is also the only one of the three with a **replication** engine, which changes the air-gap architecture entirely: run a Harbor instance in the connected network, replicate to the isolated instance over an approved link, and let the registry do the moving. If you already operate Harbor, read our [registry replication comparison](../2026-05-08-container-registry-replication-skopeo-vs-regsync-vs-harbor-guide/) before building a bespoke sync script.

## The Failure Modes Nobody Documents

**Certificates become the single point of failure.** Every air-gapped stack serves images over TLS with an internal CA, and every node must trust that CA. If the CA expires while the cluster is isolated, you cannot pull the image that would fix it. Store a CA bundle on physical media next to your Zarf/Hauler archives, and set a calendar reminder at 60 days before expiry.

**Digest pinning is the difference between reproducible and hopeful.** Tags are mutable. In an air-gapped environment nobody can diff your running image against upstream, so pin digests in `zarf.yaml` and in Hauler manifests, and record the digest in your release notes.

**Clock drift breaks signature verification.** Cosign and registry tokens both care about time. A cluster that boots after eight months offline with a dead CMOS battery will reject valid signatures. Enable NTP against an internal source before you enable admission policies.

**Storage math surprises people.** A 12-image application is not 12 × 400 MB. Layer deduplication across images of the same base saves 30–50% in a registry but **nothing** in `docker save` tarballs. This is the single biggest reason teams outgrow shell scripts and move to Hauler or Harbor.

**Upgrades need a rollback path that does not exist offline.** Zarf packages are self-contained, so keeping the previous `.tar.zst` on the same media is a real rollback plan. Helm releases pointing at an unreachable repo are not.

If you are still assembling the deployment layer around these tools, our guide to [Helm management with Helmfile, Flux and Argo CD](../2026-05-06-self-hosted-helm-management-helmfile-flux-argocd-guide/) covers how the connected-side pipeline should be structured, and the [registry proxy cache comparison](../2026-04-24-docker-registry-proxy-cache-distribution-harbor-zot-guide/) explains pull-through caching for semi-connected sites.

## Recommendation

Run **Zarf** if the deliverable is an application and the receiving side has no Kubernetes expertise — it produces the most foolproof artifact. Run **Hauler** if you have a working registry and pipeline and only need trustworthy transport; its signature-preserving store is the most honest mirror in the category. Run **Harbor** if the actual problem is registry operations at scale, and accept that its air-gap mode is an installer flag, not a delivery workflow.

Do not pick based on stars. Pick based on what your receiving site can execute on a bad day, with no internet, no vendor support and one technician on the phone.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Air-Gapped Kubernetes in 2026: Zarf vs Hauler vs Harbor for Zero-Internet Deploys",
  "description": "Zarf, Hauler and Harbor compared for air-gapped Kubernetes delivery in 2026 with real commands, storage math, signing workflows and operational failure modes.",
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

**What is the difference between air-gapped and offline deployment?**
Air-gapped means there is no network path at all — artifacts arrive on physical media or through a one-way transfer. Offline or semi-connected means the network exists but is restricted, slow or periodically available. Zarf handles both; Hauler is designed for the fully disconnected case; Harbor accepts replicated content whenever a link is available.

**Do I need a container registry inside an air-gapped cluster?**
Practically, yes. Kubernetes nodes pull images by reference, so something must answer that pull. Zarf solves it by deploying an in-cluster registry during `zarf init`. Hauler solves it with `hauler store serve registry`. Harbor is that registry. Without one, you are copying image tarballs onto every node and loading them manually.

**Can Harbor run fully air-gapped?**
Yes, using the offline installer and `trivy.offline_scan: true` with a pre-synced vulnerability database. You must also pre-load the Trivy DB and any external adapters, and use an internal CA, because Harbor's own components are pulled from the installer bundle rather than the internet.

**How do I verify that an artifact was not modified in transit?**
Sign it before it crosses the gap and verify after. Zarf verifies package signatures at deploy time via `--key`. Hauler keeps signatures, attestations and SBOMs attached to each artifact and fails the sync when verification fails. Harbor enforces signature policies at the project level through Cosign or Notation.

**What is the storage overhead of shipping images offline?**
Without registry layer deduplication, expect roughly the sum of your uncompressed layers — commonly 2–3× the size of a single running container's working set for a 10–15 image stack. Registries and Hauler's OCI store deduplicate shared base layers; plain `docker save` archives do not, which is why tarball workflows balloon past 20 GB quickly.

**Is Zarf or Hauler better for edge sites with poor connectivity?**
Zarf, in most cases. Its packages are single files with a declarative component model, so a site can be brought to an exact known state by one command, and the previous package doubles as a rollback. Hauler is the better choice when the edge sites already run their own registries and only need content delivered.

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
