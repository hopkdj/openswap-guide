---
title: "Permission Denied on /config: Docker Volume Ownership Explained (PUID, PGID, userns-remap, ACLs)"
date: "2026-12-13"
description: "Why Docker containers cannot write to bind mounts, and the four real fixes compared: LinuxServer.io PUID/PGID, explicit user mapping, Docker userns-remap, and rootless Podman with keep-id. Includes diagnostics and migration steps."
tags: ["docker", "self-hosting", "linux", "permissions", "containers"]
draft: false
cover: "/img/screenshots/podman-logo.jpg"
---

You copied a compose file from a tutorial, started the stack, and the container died with `Permission denied: '/config/config.xml'`. You added `PUID=1000` and `PGID=1000` because that is what the tutorial said. Still denied. You ran `chmod -R 777 /srv/app` and it worked — and now you own a data directory that any process on the host can rewrite, which you will never remember to fix.

The underlying issue is not a Docker bug and it is not a mystery: a container is a set of processes with numeric UIDs, and a bind mount is a window into your host filesystem. When the numbers do not line up, writes fail. There are exactly four ways to make them line up, and they behave very differently when something breaks at 2 a.m.

## TL;DR: The 30-Second Verdict

**For a single-user homelab running LinuxServer.io-style images, use PUID/PGID with an explicit UMASK and stop there.** It is the least invasive, it survives host upgrades, and it keeps your media library owned by your normal user. **If you want real isolation from a compromised container, use Docker's `userns-remap` — and accept that you must re-own your existing volumes.** If you are starting fresh and want rootless by default, **Podman with `--userns=keep-id`** gives you the same protection without a daemon running as root. **Use ACLs instead of `chmod 777`** whenever several containers or users must share one directory tree. Never solve a permission error with `777`; solve it with the right numeric identity.

| Approach | Isolation strength | Setup effort | Breaks existing volumes | Works with LinuxServer images | Upstream |
|---|---|---|---|---|---|
| PUID / PGID env vars | None (container still starts as root) | Low | No | Yes, by design | docker-jellyfin 912★, pushed 2026-12-08 |
| `user:` in compose | Low–medium | Low | Sometimes | Only if image tolerates non-root start | Docker Engine, moby 72,379★, pushed 2026-12-12 |
| `userns-remap` | High (global UID shift) | Medium | Yes, all of them | Yes, with ownership fixes | Docker Engine, moby 72,379★ |
| Rootless Podman + keep-id | High (no root daemon) | Medium | Yes, per volume | Yes | podman 33,508★, pushed 2026-12-13 |
| POSIX ACLs / setgid dirs | None | Low | No | Yes | Linux kernel / acl package |

## Decision Matrix

| Your situation | Pick | Why |
|---|---|---|
| One user, a handful of media containers, you want it working today | PUID/PGID + `UMASK=022` | Zero host-level change; the image's init chowns `/config` for you |
| Container is internet-facing or runs untrusted code | `userns-remap` or rootless Podman | Container root is not host root, so a breakout gains nothing |
| Several containers must write to one media share | One shared GID + `group_add` + setgid directory | Every writer joins the same group; no per-container chown races |
| You already have gigabytes of files owned by root | PUID/PGID plus a one-time `chown` | Cheaper than re-owning everything for userns-remap |
| You want no root-owned daemon on the host at all | Rootless Podman | The whole container runtime runs inside your user session |
| A bind mount must be read-only for the container | `:ro` plus correct group read bits | Read-only mounts sidestep the write problem entirely |
| You are tempted by `chmod 777` | Stop and use an ACL | 777 lets any local process rewrite your data; ACLs grant exactly one group |

## Why the error happens at all

Three facts explain every case:

1. **Container images bake in numeric UIDs, not names.** An image that declares `USER app` resolves that name to a number at build time. Inside the container, that number is what matters.
2. **Bind mounts do not translate ownership.** A bind mount exposes the host inode with its host UID/GID. Unlike a named volume, there is no copy-up and no ownership fix-up.
3. **UID 0 inside a container is UID 0 on the host** unless user namespaces are in play. That is why a container running as root can write anywhere, and why "it worked before I added PUID" is a common story.

Once you see the error as a numeric mismatch, the fixes become obvious: change the container's numbers (PUID/PGID), change the kernel's mapping (userns-remap, rootless), or change the file's group bits (ACLs).

## 1. PUID/PGID — the LinuxServer.io pattern, done right

Images from LinuxServer.io start their init as root, `chown` the config directory to the UID/GID you specify, then drop privileges to that identity before starting the application. That is why the pattern works so well: it is an explicit, documented contract rather than an accident.

```yaml
services:
  jellyfin:
    image: lscr.io/linuxserver/jellyfin:latest
    container_name: jellyfin
    environment:
      - PUID=1000          # your user's numeric UID, from `id -u`
      - PGID=1000          # your user's numeric GID, from `id -g`
      - UMASK=022          # 022 = files 644/dirs 755; use 002 for group-writable shares
      - TZ=Europe/Berlin
    volumes:
      - ./config:/config
      - /srv/media:/data/media:ro
    ports:
      - "8096:8096"
    restart: unless-stopped
```

Two details that trip people up. First, `PUID` must be a **number**, not a username — `PUID=alice` is silently useless. Second, `UMASK` controls what new files look like: with `022`, a file created by the container is readable by everyone but writable only by its owner. If another container in the same stack must also write to that tree, use `UMASK=002` and put both containers in the same group, otherwise you will be back to permission errors the moment the second service writes a file.

Check what actually happened after a restart:

```bash
docker exec -it jellyfin id
# expected: uid=1000(abc) gid=1000(abc) groups=1000(abc),...

stat -c '%u:%g %a %n' ./config ./config/* | head
# expected: 1000:1000 755 (or 775 with UMASK=002)
```

If `stat` shows `0:0`, the init never ran or it ran before the mount was populated. If `id` shows a different number than `stat`, the container is not using the PUID you set — check for a stray `user:` key in the compose file, which wins over the entrypoint logic in confusing ways.

## 2. `user:` and `group_add` — no magic, no surprises

If the image does not have an init that fixes ownership, run it as your UID directly and make sure the directories are already owned correctly:

```yaml
services:
  app:
    image: ghcr.io/example/app:1.4
    user: "1000:1000"
    group_add:
      - "44"        # host video group, for hardware transcoding
      - "998"       # shared media group
    volumes:
      - ./data:/data
```

This is the most honest configuration you can write: what you see is what the kernel enforces. The cost is that images which expect to start as root (to bind port 80, install packages on start, or `chown` their own data directory) will fail — and they fail loudly, which is better than failing silently later.

`group_add` is the underrated half of this pattern. A container needs only one primary GID but can belong to many supplementary groups, which is exactly how you let a transcoding container read `/dev/dri` and a download client write into the same media tree without making anything world-writable.

## 3. `userns-remap` — real isolation, at the price of a re-own

With user namespace remapping, Docker maps container UID 0 to an unprivileged host UID (by default the first ID in the `dockremap` subrange, typically 100000). A container breakout lands on the host as an unprivileged user with no rights to your files.

```json
{
  "userns-remap": "default",
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
```

```bash
sudo systemctl restart docker
id dockremap                     # confirm the remap user exists
grep dockremap /etc/subuid /etc/subgid

# Existing bind mounts will now look root-owned to the container. Re-own them
sudo chown -R 100000:100000 /srv/app/data
```

![Podman rootless networking: the container runs entirely inside the user session](/img/screenshots/podman-rootless-network.jpg "Rootless container networking as documented in the Podman tutorials")

The blunt truth about `userns-remap` is that it is a whole-host decision with a migration cost: every existing volume and bind mount needs new ownership, `--privileged` stops working, and some images that assume they can write to `/var/run` break. On a single-user homelab with a media library measured in terabytes, the `chown -R` alone can take hours and will fight with running services. Turn it on when you build the host, not when you have 40 containers.

## 4. Rootless Podman with `keep-id` — isolation without the root daemon

Rootless Podman runs the entire runtime inside your user session, with subuid/subgid ranges doing the mapping. The ergonomic wrinkle is that by default your UID maps to container root, so files created inside a container come back owned by a high subordinate UID on the host.

```bash
# One-time: make sure subordinate ID ranges exist for your user
sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 "$USER"

# Run with an identity that matches the host exactly (no mapping at all)
podman run -d --name app \
  --userns=keep-id \
  -v /srv/app/data:/data:Z \
  -e PUID=1000 -e PGID=1000 \
  ghcr.io/example/app:1.4

# Fix ownership of a volume that was created under the default mapping
podman unshare chown -R 1000:1000 /srv/app/data
podman unshare cat /proc/self/uid_map    # see the mapping the runtime uses
```

The `:Z` volume flag relabels the directory for SELinux, which is mandatory on Fedora and RHEL hosts and harmless elsewhere. `podman unshare` is the key command most guides omit: it drops you into the same user namespace the container uses, so `chown` inside it produces the ownership you actually want.

## 5. ACLs and setgid directories — sharing without 777

When two containers and one human must all write to the same tree, per-file ownership cannot express the rule. POSIX ACLs can:

```bash
# Shared group for everything that writes to the media library
sudo groupadd -f media
sudo usermod -aG media alice

# Existing content: give the group full rights
sudo setfacl -R -m g:media:rwX /srv/media

# New content inherits the same rule automatically
sudo setfacl -R -d -m g:media:rwX /srv/media

# Setgid on directories keeps the group sticky, so new files inherit "media"
sudo find /srv/media -type d -exec chmod g+s {} \;

# Verify
getfacl -p /srv/media | head -12
```

Three properties make this the right answer for media libraries. Files stay owned by whoever created them, so no service can lock another out by writing first. New files inherit access without a cron job re-chowning anything. And revoking access is one `setfacl -x` away, rather than a recursive operation across 400,000 files.

Make sure your `UMASK` cooperates: with `022`, new files are created `644` and the group write bit is stripped before the ACL default applies. Use `UMASK=002` in the containers that write to an ACL-managed tree.

## Diagnosing it in four commands

```bash
# 1. What identity is the process actually running as?
docker exec -it <container> id

# 2. What identity does the image declare?
docker inspect -f '{{.Config.User}}' <image>   # empty = root

# 3. Who owns the directory on the host, and what mode is it?
stat -c '%u:%g %a %U:%G %n' /srv/app /srv/app/config

# 4. What is the container's view of the same path?
docker exec -it <container> stat -c '%u:%g %a %n' /config
```

Read the four outputs together. If (1) and (3) disagree, you have an identity mismatch — fix with PUID or `user:`. If (3) and (4) disagree, the bind mount is not what you think it is — check for a typo in the volume path or a named volume shadowing a bind mount. If both agree and writes still fail, look at SELinux (`ausearch -m avc -ts recent`) or at the filesystem being mounted read-only.

## Migrating a root-owned stack to PUID without downtime

1. Stop the containers writing to the tree: `docker compose stop app downloads`.
2. Find the damage: `find /srv/app -not -user 1000 -printf '%u:%g %p\n' | head -20`.
3. Re-own only the data that must be writable: `sudo chown -R 1000:1000 /srv/app/config /srv/app/data`. Leave read-only media alone.
4. Add `PUID`, `PGID`, `UMASK` to every service in the compose file, not just the one that failed.
5. `docker compose up -d` and confirm with `docker exec ... id` and `stat`.
6. Delete any `chmod 777` you applied earlier: `sudo chmod -R u=rwX,g=rX,o= /srv/app` then re-apply the ACL for the shared group.

## Pitfalls worth the read

- **`PUID` is ignored by images that do not implement it.** Only LinuxServer.io-style images, and a few others, read those variables. Check the image's documentation before assuming.
- **`user:` silently overrides an image's init.** If a LinuxServer image is pinned to `user: "1000:1000"`, its init can no longer `chown` the config directory; you must pre-own it on the host.
- **A named volume hides your bind mount.** Two mounts on the same target path, and the last one wins. `docker inspect -f '{{json .Mounts}}'` settles the argument.
- **`chmod 777` on a media library is a permanent security hole.** Any local process — including a compromised container — can rewrite your files. Use a group plus ACL.
- **`userns-remap` and bind mounts interact badly with pre-existing data.** Plan the `chown` before you enable it, and expect `--privileged` to stop working.
- **SELinux denials look exactly like permission errors.** On Fedora and RHEL, use `:Z` or `:z` on the volume, and check `ausearch -m avc -ts recent` when the numbers all look correct.
- **Hardware transcoding needs a group, not a chmod.** Add the host's `video`/`render` GID via `group_add` instead of loosening `/dev/dri`.

## Why fix this properly instead of pasting a chmod

Permissions are the part of self-hosting that silently determines whether your backups are readable, whether your media library survives a container reinstall, and whether one compromised service can rewrite another's data. A correct identity model — one user, one shared group, consistent UMASK — makes every future container a two-line addition instead of an afternoon of debugging.

Once the ownership is sane, backups become straightforward: our [Docker volume backup guide](../2026-05-11-self-hosted-docker-volume-backup-offen-nautical-loomchild-guide/) covers the tools that preserve UIDs correctly, which is exactly where a naive `tar` backup fails. If you want the isolation properties discussed above without changing your compose files, start with the [rootless container runtimes comparison](../2026-05-09-rootless-container-runtimes-docker-podman-containerd-guide/) and the [rootless infrastructure deep dive](../2026-05-10-rootless-container-infrastructure-rootlesskit-fuse-overlayfs-slirp4netns-guide/). For a concrete stack where these settings matter — hardware transcoding plus a large shared library — see the [media server comparison](../jellyfin-vs-plex-vs-emby/).

## FAQ

**Why does `chmod 777` fix it when PUID does not?**
Because `777` removes the ownership requirement entirely: every process can write regardless of its UID. It works, and it also lets any process on the host — including a compromised container — modify or delete your data. A shared group with ACLs grants the same access to exactly the identities that need it.

**Do I need PUID/PGID if I set `user: "1000:1000"` in compose?**
No, and you should pick one. `user:` sets the process identity directly; PUID/PGID is an init-script convention that chowns directories and then drops privileges. Running both is harmless only if the numbers match, and confusing when they do not.

**Does userns-remap break Docker volumes?**
Named volumes created before you enable remapping will be owned by the old mapping and become inaccessible. New volumes are created with the remapped ownership. Existing bind mounts always need a manual `chown` to the remapped range, typically `100000:100000`.

**How do I share one media folder between a download client and a media server?**
Create a shared group, add both containers' GIDs to it, set `UMASK=002`, and give the tree a default ACL plus the setgid bit. That way whichever container writes first, the other can still modify and delete.

**What does `podman unshare chown` actually do?**
It runs `chown` inside the same user namespace the container uses, so the numeric IDs it writes are interpreted through the container's mapping. Running plain `chown` on the host produces ownership that looks wrong from inside the container.

**Is `userns-remap` worth it on a single-user homelab?**
If the host only runs containers you wrote or trust, PUID/PGID plus a non-root user is usually enough. If any container is internet-facing or runs third-party code you have not audited, remapping or rootless Podman meaningfully reduces what a breakout can reach.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Permission Denied on /config: Docker Volume Ownership Explained (PUID, PGID, userns-remap, ACLs)",
  "description": "Why Docker containers cannot write to bind mounts, and the four real fixes compared: LinuxServer.io PUID/PGID, explicit user mapping, Docker userns-remap, and rootless Podman with keep-id.",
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
