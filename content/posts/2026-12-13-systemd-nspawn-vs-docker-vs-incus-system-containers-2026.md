---
title: "systemd-nspawn vs Docker vs Incus in 2026: System Containers Without the Daemon"
date: "2026-12-13"
tags: ["containers", "systemd", "virtualization", "self-hosting", "linux"]
draft: false
cover: "/img/screenshots/incus-console.jpg"
description: "systemd already ships a container runtime. Compare systemd-nspawn, Docker and Incus for OS-level containers: isolation, snapshots, networking, real commands and where each one breaks."
---

You need to run a small Debian service on a box that already runs Docker. You also want an SSH-reachable environment, a cron job, and the ability to `apt install` things — and Docker gives you none of that without fighting an init system inside a container. The pragmatic answer, in 2026, is that you probably do not need Docker for this: `systemd-nspawn` has been packaged on every mainstream distribution for a decade, boots a full OS in about a second, and is managed by the same `systemctl` you already use.

This comparison is not about "which is best." Docker, systemd-nspawn and Incus solve different problems — application packaging, lightweight OS virtualization, and fleet management respectively. Picking the wrong one costs you weeks.

## TL;DR — the verdict up front

- **You want a mini-server with its own init, users and package manager, managed by systemd:** use **systemd-nspawn**. No daemon, no registry, no YAML. `machinectl` is your interface.
- **You ship an application, need reproducible images, CI, and a registry:** use **Docker**. That is exactly what it is for.
- **You manage ten containers or need snapshots, live migration, an HTTP API or a web UI:** use **Incus**. It is the only one of the three with a real control plane.

The most common mistake is using Docker for the first case and systemd-nspawn for the second — both produce months of avoidable pain.

## Side-by-side comparison

| | systemd-nspawn | Docker / Podman | Incus |
|---|---|---|---|
| Project activity | systemd 17,117★, pushed 2026-12-12 | podman 33,504★, pushed 2026-12-12 | lxc/incus 6,892★, pushed 2026-12-12 |
| Isolation model | namespaces + optional user namespaces | namespaces + seccomp + capabilities | namespaces (LXC) or full VM via QEMU |
| Full init system inside | Yes — that is the point | Possible, discouraged | Yes, native |
| Image format | rootfs tarball or disk image | OCI image | image server (`images:` remote), any tarball |
| Management interface | `machinectl`, `.nspawn` files, systemd units | CLI + API + Compose | CLI + REST API + web UI |
| Snapshots / rollback | No (use btrfs/zfs underneath) | No | Yes, first-class |
| Live migration | No | No | Yes |
| Resource limits | cgroups v2 via slice/unit | cgroups v2 flags | `limits.cpu`, `limits.memory` |
| GPU / device passthrough | Bind mounts + `--bind` of `/dev/dri` | `--device` | `devices` config or full PCI passthrough with VMs |
| Daemon required | No | Yes (dockerd) | Yes (incusd) |
| Footprint | ~50 MB RAM for a small rootfs | ~100 MB+ for the daemon | ~150 MB+ for daemon plus storage pool |
| Learning curve | Low if you know systemd | Medium | Medium-high |
| Best at | OS-like services on one host | Application packaging | Multi-tenant container/VM fleets |

## Decision matrix

| Your job | Pick | Why |
|---|---|---|
| A long-lived Debian service with cron and SSH | nspawn | Full init, no extra daemon, boots in ~1s |
| Building and shipping a web app | Docker | OCI images, registries, compose, CI familiarity |
| Ten environments for ten customers | Incus | Projects, quotas, snapshots, API |
| Reproducing a bug on a clean Ubuntu | nspawn (or a VM) | `machinectl pull-tar` and boot, no image build |
| Needing a real kernel for eBPF or modules | Incus VM | Containers share the host kernel |
| Pinning an app to an exact library set | Docker | Immutable image, no drift |

## 1. systemd-nspawn: the runtime you already installed

`systemd-nspawn` starts a container from a directory that contains an OS filesystem. It can boot the machine's init, which means `systemctl`, `journalctl`, cron, and `apt` all behave normally.

Building one from a Debian/Ubuntu rootfs:

```bash
sudo mkdir -p /var/lib/machines/debian
sudo debootstrap --variant=minbase trixie /var/lib/machines/debian http://deb.debian.org/debian
sudo systemd-nspawn -D /var/lib/machines/debian --machine debian -b
```

For images you do not want to build yourself, pull a rootfs tarball straight into the machines directory:

```bash
sudo machinectl pull-tar --verify=signature \
  https://cdimage.debian.org/images/.../debian-trixie-rootfs.tar.xz debian
sudo machinectl start debian
sudo machinectl shell debian        # login without SSH
machinectl list                     # running machines, IPs, OS
```

Register it as a boot-time service and configure mounts and networking declaratively:

```ini
# /etc/systemd/nspawn/debian.nspawn
[Exec]
Boot=yes
Capability=CAP_NET_ADMIN

[Files]
Bind=/srv/data:/srv/data
BindReadOnly=/etc/localtime:/etc/localtime

[Network]
Zone=containers
Port=tcp:8080:80
```

```bash
sudo systemctl enable --now systemd-nspawn@debian.service
sudo journalctl -M debian -f          # the container's own journal, from the host
```

The `Zone=` setting is the neat part: machines in the same zone get a private bridge with DHCP and DNS handled by systemd-networkd, and `Port=tcp:8080:80` publishes a port without touching `iptables`. No compose file, no daemon, no image registry.

Where it breaks: there is **no image ecosystem** (you build or pull tarballs), **no snapshot or migration story** (put the machines directory on btrfs or ZFS and snapshot underneath), and it is **systemd-only** — on an Alpine or Devuan host with OpenRC, `machinectl` does not exist.

There is also `systemd-portable`, which wraps a service plus its filesystem into a portable image attachable to any host with `portablectl attach`. It is genuinely useful for shipping an internal daemon, and almost nobody knows it exists.

## 2. Docker: still the right tool for applications

Nothing here is an argument against Docker for application packaging. An OCI image pins your app, its runtime, and its libraries in an artifact you can sign, scan, and reproduce anywhere.

```yaml
services:
  app:
    image: ghcr.io/example/app:1.4.2
    init: true
    read_only: true
    tmpfs: ["/tmp"]
    security_opt: ["no-new-privileges:true"]
    cap_drop: ["ALL"]
    ports: ["8080:8080"]
    restart: unless-stopped
```

The problems start when you use it as a poor man's VM: stuffing `systemd`, `sshd`, cron, and a database into one image, mounting the Docker socket into containers, or assuming the container is a security boundary because it says "container." Containers share the host kernel, so a kernel privilege-escalation bug is a host compromise; `no-new-privileges` and `cap_drop: ALL` are the cheap mitigations, not optional hardening.

Docker also requires a daemon running as root with a very large blast radius. Rootless mode helps, but if you are already running systemd, `systemd-nspawn` gives you comparable isolation without the daemon.

## 3. Incus: the control plane

Incus (a fork of LXD, 6,892★ and moving fast) is the option when containers stop being a hobby. It manages storage pools, profiles, projects, snapshots, and both containers and VMs behind one API.

```bash
# install (Ubuntu)
sudo snap install incus --channel=latest/stable
sudo incus admin init --minimal

# launch a container from the image server
incus launch images:debian/13 web

# limits, without editing any file
incus config set web limits.cpu 2
incus config set web limits.memory 2GiB

# snapshots and rollback
incus snapshot create web pre-upgrade
incus restore web pre-upgrade

# a VM with its own kernel, same CLI
incus launch images:debian/13 db --vm
incus list
```

The web UI is built in (`incus config set core.https_address :8443`, then browse to the address and trust the certificate), which is what makes it viable for a small team rather than a single operator.

What you pay for that: a daemon, a storage pool decision you cannot easily reverse (ZFS and btrfs give you snapshots, `dir` does not), and a concept count — projects, profiles, remotes, pools — that takes an afternoon to absorb. The Incus UI screenshot used as this article's cover is from the official repository, and it is representative of how much surface area you get.

## How to measure the difference yourself

Do not take boot-time claims from any article, including this one. Measure on your own hardware:

```bash
# nspawn boot time
time sudo machinectl start debian

# container memory overhead, all three
systemd-cgtop -m --iterations=1
docker stats --no-stream
incus list --format csv -c nfm
```

On typical hardware, a minimal nspawn Debian rootfs reaches a login prompt in roughly a second and idles far below a comparable VM, because there is no kernel to boot. Docker adds a daemon plus per-container overhead. Incus containers are close to nspawn; Incus VMs pay full kernel boot cost.

## Pitfalls worth the read

1. **nspawn needs matching systemd.** Running a newer systemd inside an older host container mostly works, but cgroup delegation and `systemd-oomd` behave unpredictably. Keep container and host within one major release when you can.
2. **User namespaces are not on by default.** Add `--private-users=pick --private-users-ownership=auto` (or `PrivateUsers=` in the `.nspawn` file) if you want idmapping; without it, root in the container is root on the host.
3. **`machinectl` requires host systemd.** It talks over D-Bus. On non-systemd hosts, drive `systemd-nspawn` directly and lose the niceties.
4. **Zone networking is easy to misconfigure.** All machines in a zone share a bridge and a subnet; if you need fixed addresses, assign them inside the container with systemd-networkd rather than fighting the zone DHCP.
5. **Incus storage is a one-way door.** Pick ZFS or btrfs up front if you want snapshots. Converting a `dir` pool later means recreating instances.
6. **Port publishing differs everywhere.** nspawn uses `Port=` in the `.nspawn` file or a host reverse proxy; Docker uses `ports:`; Incus uses `incus config device add <name> proxy8080 proxy listen=tcp:0.0.0.0:8080 connect=tcp:127.0.0.1:80`. Assuming they behave the same wastes an evening.
7. **Nested containers need capabilities.** Running Docker inside nspawn or Incus requires `CAP_SYS_ADMIN` and often a different storage driver (`vfs` or `fuse-overlayfs`). It works, but the performance is not what you expect.

## Why self-host with OS containers at all?

Because most self-hosted services are not twelve-factor applications — they are Debian packages with config files, cron jobs, and a package manager. Wrapping those in an OCI image means rebuilding the image every time a dependency updates, or accepting an unpatched base layer. An OS container lets you run `apt upgrade` on your normal patch schedule while keeping the service isolated from the host's users and filesystem. It is the least glamorous option in this comparison and, for a homelab or a small production box, frequently the correct one.

For related reading, see our [Incus vs LXD vs Podman comparison](../2026-04-24-incus-vs-lxd-vs-podman-self-hosted-container-virtualization-guide-2026/), the [OCI runtime comparison of crun, runc and youki](../2026-05-09-oci-container-runtimes-crun-runc-youki-guide/), and the [container isolation guide covering sysbox, Firecracker and gVisor](../2026-05-14-container-runtime-isolation-sysbox-firecracker-gvisor-guide/).

![Incus web UI console, official screenshot from the lxc/incus repository](/img/screenshots/incus-console.jpg "Incus instance console in the built-in web UI")

## FAQ

**Is systemd-nspawn a real container runtime or just a wrapper?**
It is a real container runtime built on Linux namespaces, cgroups, and optionally user namespaces. It is simpler than Docker by design: no image format, no daemon, no registry.

**Can I run Docker inside systemd-nspawn?**
Yes, with `CAP_SYS_ADMIN` and a storage driver that works on the container's filesystem (`vfs` or `fuse-overlayfs`). Expect noticeable I/O overhead.

**Does Incus replace Docker?**
Only partially. Incus runs OS containers and VMs; it does not consume OCI images the way Docker does. Many teams run both — Incus for machines, Docker inside them for applications.

**Which one has the best security isolation?**
Neither container option isolates the kernel. Incus VMs (`--vm`) do, at the cost of a full boot. For hostile workloads, a VM or a microVM is the honest answer.

**Do I need btrfs or ZFS for snapshots?**
For Incus, effectively yes. For nspawn, snapshots are a filesystem feature, not a runtime feature — put `/var/lib/machines` on a snapshot-capable filesystem.

**Can nspawn containers start at boot without Docker?**
Yes. `systemctl enable systemd-nspawn@<name>.service` (plus a `.nspawn` file for configuration) is the entire setup, and `journalctl -M <name>` reads the container's journal from the host.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "systemd-nspawn vs Docker vs Incus in 2026: System Containers Without the Daemon",
  "description": "A practical comparison of systemd-nspawn, Docker and Incus for OS-level containers: isolation models, snapshots, networking, real configs, performance measurement and failure modes.",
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
