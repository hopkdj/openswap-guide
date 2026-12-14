---
title: "Mount Propagation in 2026: Why Your Bind Mount Shows Up Empty (rprivate vs rslave vs rshared)"
date: "2026-12-15"
description: "You mounted the NFS share on the host, it appears in the container — and then it doesn't. A practical guide to Linux mount propagation: the six modes, what Docker's rprivate default really does, the Kubernetes mountPropagation field, and the exact commands to make host-side mounts visible inside a running container."
tags: ["docker", "kubernetes", "linux", "storage", "self-hosted"]
draft: false
cover: "/img/screenshots/moby-logo.jpg"
---

The backup share is mounted at `/mnt/backup` on the host. You bind-mounted `/mnt/backup` into the container at start time and it worked for weeks. Then the mount was remounted after a network blip, and now `ls /data` inside the container is empty while `df -h` on the host shows the share mounted and healthy. Nothing is broken. The container has its own **mount table**, frozen at the moment the bind was created, and nothing told the kernel to forward the new mount into it.

That forwarding mechanism is mount propagation, and it is one of the few Linux features where the *default* is the bug: both Docker and Kubernetes default to not propagating anything.

## TL;DR

- **Default is `rprivate` everywhere.** Docker defaults bind mounts to `rprivate`; Kubernetes defaults `mountPropagation` to `None`, which the docs define as equivalent to `rprivate`.
- **Host → container (the common case): use `rslave` / `HostToContainer`.** You get new mounts under the bind point, you do not leak container mounts back to the host.
- **Container → host (CSI drivers, plugins, nested mounts): `rshared` / `Bidirectional`** — requires a privileged container and the host mount to be shared first. It can damage the host; treat it as a root-equivalent privilege.
- **`-v` cannot set propagation.** Docker only accepts it through `--mount type=bind,...,bind-propagation=rslave` or the Compose long form.
- **The host side must be shared already.** Propagation only works if the source mount lives in a shared peer group: `mount --make-rshared /mnt/backup` (or `--make-rslave`). Otherwise the options are silently inert.
- **Docker Desktop does not support this at all** — the docs say so outright. Linux hosts only.

## The Six Modes, in One Table

Propagation is a property of a mount point, in a **pair** of directions (events from the peer group into this mount, and events from this mount back out), plus recursion into nested mounts. That gives six combinations; the `r` prefix means recursive.

| Mode | Host mount appears in container? | Container mount appears on host? | Kubernetes equivalent | Typical use |
|---|---|---|---|---|
| `private` | No | No | `None` | Isolated bind, nothing changes underneath |
| `rprivate` (default) | No | No | `None` | Same, including all nested mounts |
| `slave` | Yes | No | — | One-way visibility, no recursion |
| `rslave` | Yes | No | `HostToContainer` | **Host mounts NFS/disk after container start** |
| `shared` | Yes | Yes | — | Two-way, no recursion |
| `rshared` | Yes | Yes | `Bidirectional` | CSI/FlexVolume drivers, nested mounts |

One refinement: shared/slave propagation only takes effect when the **source** mount is itself in a shared peer group. A bind mount of a `private` filesystem can be labelled `rshared` and it will still propagate nothing, because there is no peer group to replicate into. That is why the host-side command matters as much as the container flag.

## What the Kernel Is Actually Doing

Every mount belongs to a **peer group**. Mounts in the same peer group are replicas: when a new mount is created under one member, the kernel clones it under every other member whose propagation allows it. Bind mounts are a common way to create replicas — which is exactly why "I bound a directory in" is the situation where propagation suddenly matters.

You can inspect and change peer groups directly, without any container runtime in the picture:

```bash
# Is this mount shared, and how far does it propagate?
findmnt -o TARGET,PROPAGATION /mnt/backup
# TARGET      PROPAGATION
# /mnt/backup private,relatime

# Put it in a shared peer group so replicas see future mounts
sudo mount --make-rshared /mnt/backup

# One-directional: replicas see host mounts, host does not see theirs
sudo mount --make-rslave /mnt/backup

# Undo (and this is the default)
sudo mount --make-rprivate /mnt/backup
```

The kernel documentation for this lives in `Documentation/filesystems/sharedsubtree.txt` and has not changed semantically in years; the container runtimes are just wrappers around `mount(2)` with `MS_SHARED`, `MS_SLAVE`, `MS_PRIVATE` and their `REC` counterparts.

## Docker: `rprivate` by Default, and `-v` Can't Change It

Docker documents the default plainly: *"Bind propagation defaults to `rprivate` for both bind mounts and volumes. It is only configurable for bind mounts, and only on Linux host machines."* The legacy `-v` flag has no slot for it — you need the structured `--mount` form:

```bash
# Host mounts /mnt/backup after this container starts -> the container sees it
docker run -d --name backup-agent \
  --mount type=bind,src=/mnt/backup,dst=/data,bind-propagation=rslave \
  backup-agent:latest

# Make the host side shared too (do this once, or via a systemd oneshot)
sudo mount --make-rshared /mnt/backup
```

The same thing in Compose long syntax (the short `- /host:/container` form cannot express it):

```yaml
services:
  backup-agent:
    image: backup-agent:latest
    volumes:
      - type: bind
        source: /mnt/backup
        target: /data
        bind:
          propagation: rslave
          create_host_path: false
```

Three operational notes that save an afternoon:

- **The source must exist.** `create_host_path: false` turns Docker's silent `mkdir` into an error instead of an empty directory you debug for an hour.
- **Compose short syntax silently ignores propagation** — there is no field for it, so nothing warns you.
- **`rshared` on the container side needs the host mount shared first**, and on a rootless/desktop setup the option may be accepted while doing nothing.

Docker's own docs also flag the two environments where none of this applies: **Docker Desktop** (any host OS) and non-Linux hosts.

## Kubernetes: `None`, `HostToContainer`, `Bidirectional`

Kubernetes exposes the same three choices through `volumeMounts[*].mountPropagation`:

| Value | Kernel equivalent | Behaviour |
|---|---|---|
| `None` (default) | `rprivate` | No mounts flow in or out |
| `HostToContainer` | `rslave` | Mounts created on the host under this path appear in the container |
| `Bidirectional` | `rshared` | Both directions, **privileged containers only** |

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-agent
spec:
  containers:
    - name: agent
      image: registry.example.com/node-agent:1.4.0
      securityContext:
        privileged: true          # required for Bidirectional
      volumeMounts:
        - name: host-mnt
          mountPath: /mnt/host
          mountPropagation: HostToContainer
  volumes:
    - name: host-mnt
      hostPath:
        path: /mnt
        type: Directory
```

Read the Kubernetes caution before reaching for the middle row for everything: *"Mount propagation is a low-level feature that does not work consistently on all volume types. The Kubernetes project recommends only using mount propagation with `hostPath` or memory-backed `emptyDir` volumes."* The tracking issue is [kubernetes#95049](https://github.com/kubernetes/kubernetes/issues/95049). In practice: PVCs backed by CSI drivers, `configMap`, `secret` and `projected` volumes are the wrong place to expect propagation — and if you are writing the CSI driver itself, you are the one who needs `Bidirectional`.

One more asymmetry worth knowing: if a runtime cannot honour `rprivate` (for example when the mount source contains the Docker daemon's own root, `/var/lib/docker`), the container runtime interface is allowed to fall back to `rslave`. That is documented behaviour, not a bug — but it means "my container can see host mounts and I never asked for it" has a legitimate explanation.

## Make the Host Side Shared, and Make It Survive a Reboot

The container flag is half the configuration. The other half lives on the host, and it resets on every remount — which is exactly why this breaks "suddenly, after a network blip": the NFS share was remounted, the shared peer group was gone, and the container's `rslave` bind had nothing to replicate.

A reboot-proof way to re-apply it with systemd, without hand-editing fstab:

```ini
# /etc/systemd/system/backup-share-shared.service
[Unit]
Description=Mark /mnt/backup as a shared mount subtree
RequiresMountsFor=/mnt/backup
After=local-fs.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/bin/findmnt --mountpoint /mnt/backup
ExecStart=/usr/bin/mount --make-rshared /mnt/backup

[Install]
WantedBy=multi-user.target
```

`RequiresMountsFor=` is the part that people forget: it orders this unit after the mount and pulls the mount in if it is missing. Without it, the oneshot runs at boot before the share is mounted, succeeds against the bare directory, and the container silently gets an unshared bind again.

If the container starts before the mount appears, `HostToContainer`/`rslave` still saves you — that is the whole point. The container's `/data` goes from empty to populated the moment the host mounts the share underneath it, with no restart.

## Verify It Instead of Trusting It

Two commands prove the state, one inside and one outside:

```bash
# Outside: what the host thinks this mount is
findmnt -o TARGET,PROPAGATION /mnt/backup

# Inside: what the container's own mount table contains
docker exec backup-agent findmnt -o TARGET,PROPAGATION /data
# for Kubernetes (find the container id on the node):
# nsenter -t "$(crictl inspect -o go-template --template '{{.info.pid}}' <id>)" -m findmnt -o TARGET,PROPAGATION /mnt/host
```

Then do the live test, because a `rslave` mount that is actually `rprivate` looks identical in a static listing:

```bash
# 1. Create a throwaway mount on the host under the shared path
sudo mkdir -p /mnt/backup/probe && sudo mount -t tmpfs -o size=1m tmpfs /mnt/backup/probe

# 2. Inside the container, it should now be visible
docker exec backup-agent ls /mnt/backup_in_container/probe

# 3. Clean up from the host
sudo umount /mnt/backup/probe
```

If step 2 prints a directory listing, propagation works. If it returns "No such file or directory" while step 1 succeeded, one of these is true: the host side is not shared (`findmnt` will show `private`), the container was created with `-v` instead of `--mount`, or you are on Docker Desktop.

## Pitfalls That Cost People Real Time

- **Propagation forwards *mounts*, not file contents.** A bind of `/mnt/backup` to `/data` shares the live filesystem; a new file appears immediately without any propagation flag. What does not appear is a *new mount point* underneath it. Most confused bug reports are this distinction.
- **`-v host:container` silently drops everything.** No warning, no error — propagation just stays `rprivate`. Switch to `--mount type=bind` and diff the output.
- **Docker Desktop and non-Linux hosts ignore it.** The docs are explicit: "Mount propagation doesn't work with Docker Desktop."
- **A remounted filesystem loses its shared peer group.** NFS reconnect, `systemctl restart` of the mount unit, or a failover to a standby storage node all reset propagation to the filesystem's default. Re-run `mount --make-rshared` (the oneshot unit above) or the container goes stale again.
- **`rshared` inside a container is a host-level privilege.** With `rshared` the container can create mounts that appear on the host. That is why Kubernetes limits `Bidirectional` to privileged containers and warns it "can damage the host operating system". Never hand it to a workload you would not run as root.
- **`HostToContainer` does not expose container mounts to other pods.** If you need two pods to share a mount created by a third, you need `Bidirectional` on the party doing the mounting and `HostToContainer` on the ones consuming it, on a shared `hostPath`.
- **Stale propagation in a long-lived pod.** `HostToContainer` only sees mounts created *after* the volumeMount was set up. If a CSI driver mounted before the pod started, you see it at start (it is in the tree then); if it unmounts and remounts later, you see the remount. Recreating the mount inside a `subPath` mounted volume is the case Kubernetes documents as inconsistent — stick to `hostPath` for this pattern.
- **Nested containers don't inherit it.** A `docker run` inside a `docker run` gets its own mount namespace; the inner container's mounts propagate only if each layer is configured, and rootless inner runtimes usually cannot make shared mounts at all.

## Why Self-Hosting Makes This Your Problem

On a hosted platform, "attach a disk" is a control-plane call and the propagation wiring is the provider's job. When you run your own node, the disk is an NFS export or a ZFS dataset you mounted yourself, and the container runtime has no idea it exists — you are the one who has to put it in a shared peer group, choose `rslave` over `rshared`, and re-assert it after every reboot and every network hiccup. The reward is a backup agent that picks up a remounted share without being restarted, which is the behaviour you actually want at 3 a.m.

Related reading from this site: if the mount is fine but the *permissions* inside it are wrong (the classic `PUID`/`PGID` mismatch), our [Docker volume permissions guide](../2026-12-13-docker-volume-permissions-puid-pgid-userns-remap-acl/) covers uid mapping, `userns-remap` and POSIX ACLs; if the container instead dies with `no space left on device` while `/` has plenty of room, that is [the 64 MB `/dev/shm` limit](../2026-11-23-sysv-ipc-dev-shm-64mb-no-space-left/), not a mount problem. And for the host-side mechanics of `systemd` mount and automount units, see our [filesystem mount management comparison](../2026-05-24-self-hosted-linux-filesystem-mount-management-systemd-mount-vs-autofs-vs-systemd-automount-guide/).

## FAQ

**Why is my bind mount empty inside the container even though it is mounted on the host?**
Because the container's mount namespace took a snapshot of the mount tree when the bind was created. With the default `rprivate`, later mounts made on the host under that path are not replicated into it. Use `--mount type=bind,...,bind-propagation=rslave` (or Kubernetes `mountPropagation: HostToContainer`) so the container receives them.

**What is the difference between `rslave` and `rshared`?**
`rslave` is one-way: host mounts appear in the container, but mounts created inside the container stay there. `rshared` is two-way and recursive, and it lets the container create mounts that show up on the host — which is why Kubernetes allows `Bidirectional` only in privileged containers.

**Do I need to change anything on the host?**
Yes. Propagation only works if the source mount is in a shared peer group. Run `mount --make-rshared /mnt/backup` (or `--make-rslave` for strict one-way) and confirm with `findmnt -o TARGET,PROPAGATION /mnt/backup`. Note that a remount — NFS reconnect, failover, reboot — resets it, so automate it with a systemd oneshot that uses `RequiresMountsFor=`.

**Does mount propagation work with Docker Compose?**
Only in long syntax: `volumes: [{type: bind, source: ..., target: ..., bind: {propagation: rslave}}]`. The short `- ./host:/container` form has no field for it and silently defaults to `rprivate`.

**Why does `-v` not accept propagation?**
The legacy `-v` string is a three-field `host:container:options` syntax that predates the structured mount options; propagation never got a slot in it. Docker's own documentation lists `bind-propagation` only under `--mount`.

**Does this work on Docker Desktop or with rootless Podman?**
Not reliably. Docker's documentation states mount propagation does not work with Docker Desktop, and rootless runtimes generally cannot create shared mounts from inside a user namespace. If you depend on `rslave`, run the container as root on a Linux host.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Mount Propagation in 2026: Why Your Bind Mount Shows Up Empty (rprivate vs rslave vs rshared)",
  "description": "Linux mount propagation explained with real commands: Docker's rprivate default, the bind-propagation flag, Kubernetes mountPropagation None/HostToContainer/Bidirectional, host-side shared peer groups, and the pitfalls that break it after a remount.",
  "datePublished": "2026-12-15",
  "dateModified": "2026-12-15",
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
