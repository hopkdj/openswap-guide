---
title: "One Image, Two Architectures: Cross-Building Multi-Arch Containers in 2026 (buildx vs Native ARM Runners)"
date: "2026-12-13"
description: "How to publish container images that run on both amd64 and arm64: buildx with QEMU emulation, native ARM builders, and cross-compilation compared, with real Dockerfiles, build commands and a GitHub Actions workflow."
tags: ["docker", "containers", "arm64", "ci-cd", "buildx"]
draft: false
cover: "/img/screenshots/docker-multiplatform-build.jpg"
---

Your compose stack runs beautifully on your laptop. You deploy the same image to a Raspberry Pi or an Ampere VPS and get `exec format error` — the image manifest contains only `linux/amd64`, so the container runtime pulls the wrong binary and refuses to start it. If you build on an ARM box, the mirror image of the problem happens: your x86 colleagues cannot run what you published.

Multi-architecture images solve this by shipping one tag backed by a manifest list, with separate image layers per platform. The hard part is not the concept — it is choosing how to *build* the second architecture without waiting forty minutes for an emulated compile. There are four approaches, and they are not equally good.

## TL;DR: The 30-Second Verdict

**Compiled languages: cross-compile.** Use BuildKit's `BUILDPLATFORM` / `TARGETARCH` args and let the native compiler emit foreign binaries — no emulation, near-native speed. **Interpreted runtimes (Node, Python, PHP): use a native ARM builder or runner**, because there is no compiler to cross-target and QEMU will crawl. **QEMU emulation is the correct default only when you have nothing else** — it works everywhere in one command, and it is 5–20× slower. **Use a remote ARM builder over SSH** when you want one CI file for both platforms without paying for hosted ARM minutes.

| Approach | Speed on arm64 | Setup effort | Needs privileged container | Works for interpreted stacks | Best fit |
|---|---|---|---|---|---|
| buildx + QEMU binfmt | Slow (5–20×) | Low | Yes, once | Yes | Small images, occasional builds |
| Native ARM runner (CI) | Native | Low–medium | No | Yes | Teams with CI budget |
| Remote ARM builder over SSH | Native | Medium | No | Yes | Homelab with an always-on ARM box |
| Cross-compilation in Dockerfile | Near-native | Medium | No | No (needs a compiler) | Go, Rust, C/C++, Zig |

| Tool | Role | Stars / last push |
|---|---|---|
| docker/buildx | CLI plugin that drives multi-platform builds | 4,558★, 2026-12-11 |
| moby/buildkit | The build engine behind buildx | 10,480★, 2026-12-11 |
| tonistiigi/binfmt | Installs QEMU handlers for foreign architectures | 1,574★, 2026-10-09 |
| Docker Engine | Runtime and manifest handling | 72,379★, 2026-12-12 |
| Podman | Alternative CLI with `--platform` and `podman manifest` | 33,508★, 2026-12-13 |

![How a single tag resolves to per-platform image layers](/img/screenshots/docker-multiplatform-build.jpg "Docker's own documentation diagram: single-platform versus multi-platform image manifests")

## Decision Matrix

| Your situation | Pick | Why |
|---|---|---|
| Go or Rust service, CI minutes are limited | Cross-compile with `TARGETOS`/`TARGETARCH` | Compiler emits both binaries; only the final copy stage differs per platform |
| Node.js or Python app, need both platforms | Native ARM runner | No compiler, so emulation is pure overhead on every `npm ci` |
| Homelab with a Pi that is already on 24/7 | Remote builder over SSH | Free native arm64 builds; cache stays warm on your own disk |
| One-off image you will rebuild twice a year | buildx + QEMU | One command, no infrastructure; the slowness does not matter |
| Base image has no arm64 tag | Stop and fix the base image | No builder can produce a platform the base does not support |
| You need to check what you actually published | `docker buildx imagetools inspect` | Prints the real manifest list, not what you intended |

## 1. buildx + QEMU — the one-command baseline

QEMU user-mode emulation lets an x86 host execute arm64 binaries by translating instructions. BuildKit registers the handlers through a privileged container once, then runs `RUN` steps for the foreign platform transparently.

```bash
# One-time per host: register emulators for all supported architectures
docker run --privileged --rm tonistiigi/binfmt --install all

# Verify what the kernel can now execute
ls /proc/sys/fs/binfmt_misc/ | grep -i qemu

# Create a container-driver builder (required for multi-platform output)
docker buildx create --name multiplatform --driver docker-container --use
docker buildx inspect --bootstrap

# Build and push both architectures in one shot
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --tag ghcr.io/you/app:1.4.0 \
  --push .
```

Two non-obvious constraints. First, `--load` cannot hold a multi-platform result — the local Docker image store accepts a single platform, so a multi-arch build must go to a registry (`--push`) or to an OCI layout directory (`--output type=oci,dest=./out`). Second, `--driver docker-container` is not optional: the default `docker` driver cannot produce manifest lists at all.

Then verify what you actually published:

```bash
docker buildx imagetools inspect ghcr.io/you/app:1.4.0
# Expected: one manifest entry per platform, each with its own digest
```

If only one platform appears, the build silently ignored the extra platform — usually because the base image lacks a tag for it, which BuildKit reports as a warning rather than a failure when the other platform succeeds.

## 2. Cross-compilation — the approach that scales

For compiled languages, emulation is unnecessary work. BuildKit exposes the build platform and the target platform as build args, so you compile on the native host and only assemble the final image per target.

```dockerfile
# syntax=docker/dockerfile:1.7
FROM --platform=$BUILDPLATFORM golang:1.24-alpine AS build
ARG TARGETOS
ARG TARGETARCH
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
# Native compiler, foreign output: no QEMU involved
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH \
    go build -trimpath -ldflags="-s -w" -o /out/app ./cmd/app

FROM alpine:3.21
RUN apk add --no-cache ca-certificates tzdata
COPY --from=build /out/app /usr/local/bin/app
USER 65532:65532
ENTRYPOINT ["/usr/local/bin/app"]
```

The one line that matters is `FROM --platform=$BUILDPLATFORM`. Without it, the compiler stage itself runs under emulation, which defeats the entire point. With it, a two-platform build of a moderate Go service finishes in roughly the same time as a single-platform build, plus the cost of two tiny final stages.

Rust needs a linker that can target the foreign architecture; `cargo-zigbuild` (which uses Zig as the cross-linker) is the least painful option, and `cross` is the alternative if you can afford its container-per-target overhead. C and C++ work the same way with a cross toolchain, and Zig's own `zig build -Dtarget=aarch64-linux-musl` needs no extra infrastructure at all.

## 3. Native ARM runners in CI — the honest default for interpreted stacks

If the image is mostly `npm ci`, `pip install` or `bundle install`, there is nothing to cross-compile and QEMU punishes you on every dependency. The fix is to build on real arm64 hardware. GitHub-hosted arm64 runners cost nothing extra for public repositories, and the workflow change is small.

```yaml
name: publish
on:
  push:
    tags: ["v*"]

jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-qemu-action@v3        # only needed for the emulated platform
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.ref_name }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

![Docker's documented build flow for CI-driven multi-platform publishing](/img/screenshots/docker-gha-build-flow.jpg "Execution flow of a CI builder publishing per-platform images to a registry")

The `cache-from: type=gha` line is what makes this tolerable: without a shared cache, every platform re-downloads every dependency on every push, and the arm64 job spends most of its time on network I/O. Note that the cache is stored per platform — a warm amd64 cache does nothing for the arm64 leg.

## 4. A remote ARM builder over SSH — free native builds from your own hardware

If you already run an ARM machine, you do not need hosted runners. buildx can attach it as a builder node over SSH, and every `--platform linux/arm64` build is then native.

```bash
# On the ARM host: docker must be reachable over SSH for your user
ssh pi@armbuilder 'docker info >/dev/null && echo ready'

# On the build host: create a builder that uses the remote node for arm64
docker buildx create --name hybrid --driver docker-container \
  --node arm64 --platform linux/arm64 ssh://pi@armbuilder

docker buildx create --name hybrid --append \
  --node amd64 --platform linux/amd64

docker buildx build --builder hybrid \
  --platform linux/amd64,linux/arm64 \
  -t ghcr.io/you/app:1.4.0 --push .
```

This is the best cost-to-benefit option for a homelab: native speed on both legs, no per-minute CI charges, and the build cache lives on your own disks. The trade-off is availability — if the Pi is rebooting, your release pipeline is down — so keep the QEMU path configured as a fallback for emergency builds.

## 5. Verifying and troubleshooting the result

```bash
# What platforms does the tag actually serve?
docker buildx imagetools inspect ghcr.io/you/app:1.4.0

# Does the arm64 variant contain the right binary architecture?
docker run --rm --platform linux/arm64 ghcr.io/you/app:1.4.0 file /usr/local/bin/app

# Pull the arm64 layers on an amd64 host without running them
docker buildx imagetools create --dry-run ghcr.io/you/app:1.4.0
```

The most common silent failure is publishing a manifest that claims two platforms while both entries point at amd64 layers — this happens when `--platform` is dropped from an intermediate build in a pipeline. `file` inside the container is the cheapest possible proof: `ELF 64-bit LSB executable, ARM aarch64` is unambiguous.

## Pitfalls worth the read

- **`--load` cannot hold multiple platforms.** You need `--push` or an OCI output. A build that "succeeded" with `--load` published one platform and dropped the rest.
- **Forgetting `FROM --platform=$BUILDPLATFORM`.** Without it, the compiler stage runs under emulation and a ten-second Go build becomes several minutes.
- **Assuming every base image has an arm64 tag.** Alpine, Debian, distroless and most official images do; niche vendor images often do not. Check with `docker buildx imagetools inspect <base>` before writing the Dockerfile.
- **QEMU breaks on JIT and hand-written SIMD.** Node.js, .NET and some database engines can segfault under emulation. If arm64 fails only under QEMU and works on native hardware, this is the reason.
- **`arm/v7` is not `arm64`.** A Raspberry Pi running a 32-bit userland needs `linux/arm/v7`, and an arm64 image will not execute there. Add both platforms if you still support 32-bit Pis.
- **Provenance attestations can confuse older registries.** `--provenance=false` removes the extra manifest entries that some private registries and older pull clients mis-handle.
- **Caches are per platform.** A warm amd64 cache does nothing for arm64; use `mode=max` and expect the first arm64 build to be slow regardless of approach.

## Why build multi-arch at all

The container ecosystem has quietly become heterogeneous. A homelab now mixes x86 mini-PCs, ARM single-board computers and Ampere cloud instances; a single-architecture image turns every deployment into a "which machine can run this" negotiation. Publishing one tag with a manifest list removes that decision entirely — `docker pull` does the right thing on every host.

The build pipeline also becomes a forcing function for discipline: if your image only builds on one architecture, you will discover base-image drift, hardcoded binary downloads and `GOARCH` assumptions immediately rather than during a migration. For a deeper look at the runtime side of that choice — rootless daemons and non-root builders — see our [rootless container runtimes comparison](../2026-05-09-rootless-container-runtimes-docker-podman-containerd-guide/). If you are deciding where these images will run, the [ARM64 self-hosting options](../2026-11-08-arm64-self-hosting-raspberry-pi-5-hetzner-ampere-oracle-a1/) article covers the hardware economics, and the [image builder comparison](../2026-06-02-container-image-builders-kaniko-buildah-buildkit/) explains what BuildKit is doing under the hood.

## FAQ

**Do I need QEMU if I cross-compile?**
No. Cross-compilation produces foreign binaries with the native compiler, so no emulation is involved. QEMU is only needed when a `RUN` step must execute a foreign binary — for example `apt-get install` inside a `linux/arm64` stage, or any interpreted runtime installing dependencies.

**Why does my multi-platform build only publish one platform?**
The usual causes are using `--load` instead of `--push`, using the default `docker` driver instead of `docker-container`, or a base image that has no tag for the second platform. BuildKit logs a warning for the last case but still exits successfully for the platform that did build.

**Is `ubuntu-24.04-arm` free on GitHub Actions?**
For public repositories, ARM-hosted runners are available at no cost. Private repositories are billed like any other runner. Check your plan's current limits before moving a large matrix onto ARM runners.

**How much slower is QEMU really?**
For dependency installation and interpreted code, expect 5–20× slowdown depending on the workload; pure compute loops are often closer to 5×, while package managers with many small file operations are far worse. Compiled languages with cross-compilation avoid the penalty entirely.

**Can Podman do the same thing?**
Yes. `podman build --platform linux/amd64,linux/arm64` plus `podman manifest create` and `podman manifest push --all` produce an equivalent manifest list, and rootless Podman can use `podman build --arch` for cross-builds. The concepts map one-to-one; only the flags differ.

**Should I publish `linux/arm/v7` as well?**
Only if you still support 32-bit ARM userlands, which mostly means older Raspberry Pi OS installs. It doubles build time for a shrinking audience, so most projects now publish `amd64` and `arm64` only.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "One Image, Two Architectures: Cross-Building Multi-Arch Containers in 2026 (buildx vs Native ARM Runners)",
  "description": "How to publish container images that run on both amd64 and arm64: buildx with QEMU emulation, native ARM builders, and cross-compilation compared, with real Dockerfiles, build commands and a GitHub Actions workflow.",
  "datePublished": "2026-12-13",
  "dateModified": "2026-12-13",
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
