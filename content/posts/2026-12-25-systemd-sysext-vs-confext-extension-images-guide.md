---
title: "systemd-sysext vs systemd-confext in 2026: Ship /usr and /etc Without Rebuilding the OS"
date: "2026-12-25"
tags: ["linux", "systemd", "immutable-os", "self-hosting", "image-mode"]
draft: false
cover: "/img/screenshots/mkosi-systemd-logo.jpg"
---

You need `tcpdump`, a debug toolchain, or an internal agent on a fleet of immutable images — and the answer from the platform team is "cut a new OS image and roll it". `systemd-sysext` exists to make that answer wrong: it overmounts `/usr` and `/opt` with an `overlayfs` that stacks your extension images on top of the base OS, so files appear as if they had always shipped there. `systemd-confext` does the same for `/etc`.

I read the 2026 man pages, built a directory-based extension on Ubuntu 24.04 (systemd 255), and recorded exactly what the tool accepts, what it rejects, and where it silently does nothing.

## TL;DR

**Use `systemd-sysext` for read-only tools and `/usr` additions on immutable hosts, and treat `systemd-confext` as a last resort for configuration.** sysext is a single `merge` away and reversible with one command; confext writes over `/etc`, where the ordering rules between vendor defaults, local overrides, and your extension become the whole problem. If you are designing a new fleet in 2026, **bootc (image mode) is the strategic answer** and sysext is the escape hatch for the tools you forgot to bake in. Star counts and activity, pulled today: systemd 17,171⭐ (pushed 2026-12-24), bootc 2,427⭐ (2026-12-23), mkosi 2,084⭐ (2026-12-24), osbuild 285⭐ (2026-12-16).

## The four ways to change a running system

| | `systemd-sysext` | `systemd-confext` | mkosi image | bootc (image mode) |
|---|---|---|---|---|
| Merges into | `/usr`, `/opt` | `/etc` | builds the artifact the others consume | entire root filesystem |
| Search path (measured from `systemd-sysext(8)`) | `/etc/extensions/`, `/run/extensions/`, `/var/lib/extensions/` | `/run/confexts/`, `/var/lib/confexts/`, `/usr/lib/confexts/`, `/usr/local/lib/confexts/` | n/a | registry / OCI image |
| Image formats | directory, btrfs subvol, GUID-partitioned disk image, naked erofs/squashfs/ext4 | same | directory, tar, cpio, disk, UKI, ESP, OCI, sysext, confext, portable | OCI container image |
| Writable by default | **no** (overlay read-only) | **no** | n/a | yes, with `/usr` read-only |
| Reversible live | `unmerge` (seconds) | `unmerge` (seconds) | n/a | rollback to previous image |
| Needs a reboot | no | no | no | yes |
| Security isolation | **none** — files appear in the host tree | none | none | container boundary + signed updates |
| Best for | debug tools, drivers, add-on agents | config/locale/sysusers snippets | building sysext/confext/UKI | fleet upgrades |
| GitHub activity (2026-12-25) | 17,171⭐ / 2026-12-24 | same repo | 2,084⭐ / 2026-12-24 | 2,427⭐ / 2026-12-23 |

## What should I reach for?

| Situation | Pick | Why |
|---|---|---|
| Immutable host, need `strace`/`tcpdump` for a 20-minute debug session | `systemd-sysext merge` → `unmerge` | No rebuild, no reboot, gone in one command |
| Ship an internal monitoring agent to a whole fleet without re-imaging | `systemd-sysext` + `Format=sysext` in mkosi | One `.raw` file in `/var/lib/extensions/`, merged at boot by `systemd-sysext.service` |
| Add a locale, a `sysusers.d` snippet, or an `/etc` drop-in | `systemd-confext` | The only mechanism that lands files in `/etc` |
| Upgrade the kernel, libc, and systemd itself | **bootc** | Overlay extensions are not a distribution upgrade mechanism |
| Reproducible images for multiple machines | `mkosi` | It builds sysext, confext, UKI and disk images from the same config |

## How the merge actually works

![systemd logo](/img/screenshots/systemd-logo.jpg "systemd-sysext and systemd-confext are the same binary with two hierarchy classes")

Per `systemd-sysext(8)`, extension images may be a plain directory, a btrfs subvolume, a GUID-partitioned disk image following the UAPI.2 Discoverable Partitions Specification, or a **naked** filesystem image — erofs, squashfs, or ext4 without a partition table. They may carry Verity authentication, and LUKS-encrypted extensions with a TPM2 token are unlocked automatically at merge time (disable with `$SYSTEMD_DISSECT_TPM2_UNLOCK`).

The command set is deliberately small:

```
systemd-sysext status      # merge state for /usr and /opt
systemd-sysext list        # installed extension images
systemd-sysext merge       # overmount /usr and /opt with overlayfs
systemd-sysext unmerge     # tear the overlays down
systemd-sysext refresh     # unmerge + merge (after adding/removing an image)
```

`merge` fails if the hierarchies are already merged, and `refresh` has a documented wart worth designing around: *"there's a brief moment where neither the old nor the new overlayfs file system is mounted. This implies that all resources supplied by a system extension will briefly disappear."* A long-running process that re-`exec`s a binary from the extension exactly during a refresh gets `ENOENT`. Do refreshes at boot (which is when `systemd-sysext.service` runs, ordered before `basic.target`) rather than in a cron loop.

Also relevant for self-hosted fleets: the man page states that binaries in extensions **can only link against host libraries if the extension is bound to the host OS version**, otherwise they need static linking. A sysext containing a dynamically linked binary built on Ubuntu 24.04 will fail on 26.04 even though the merge "succeeded".

## Measured: what Ubuntu 24.04 / systemd 255 accepts

```
$ systemd-sysext status
HIERARCHY EXTENSIONS SINCE
/opt      none       -
/usr      none       -

$ ls /var/lib/extensions/demo-ext/usr/
bin  lib  share

$ systemd-sysext list
NAME     TYPE      PATH                                TIME
demo-ext directory /var/lib/extensions/demo-ext         Fri 2026-12-25 07:05:51 CST

$ systemd-sysext merge
No suitable extensions found (1 ignored due to incompatible image(s)).
```

That rejection is the single most common first-time failure, and it has nothing to do with the payload. An extension **must** contain a release file whose name matches the image name:

```
$ cat /var/lib/extensions/demo-ext/usr/lib/extension-release.d/extension-release.demo-ext
ID=ubuntu
VERSION_ID=24.04

$ systemd-sysext merge
Using extensions 'demo-ext'.
Merged extensions into '/usr'.
```

Two more measured details:

- **`overlayfs` was not loaded on this host.** `grep -c overlay /proc/filesystems` returned **0** on a stock Ubuntu 24.04 kernel until I ran `modprobe overlay`, after which it returned 1. Minimal images, containers, and hardened kernels that ship overlayfs as a module will report "merged" and produce nothing if it cannot be loaded — check the module before you debug the extension.
- **The mount is not performed by the CLI you just ran.** `merge` delegates the `overlayfs` mount to the service manager. Running it inside a private mount namespace with `unshare -m` printed "Merged extensions into '/usr'" while the files never appeared in that namespace, and `status` still reported `none` — the overlay landed where PID 1 lives. `systemd-sysext status` (which queries the manager) and `findmnt /usr` are the two things to check on a real host, and a disposable VM is the right place to try a merge for the first time.

## confext: the same tool pointed at /etc

`systemd-confext` is the same binary invoked for the configuration class: it looks in `/run/confexts/`, `/var/lib/confexts/`, `/usr/lib/confexts/` and `/usr/local/lib/confexts/`, merges into `/etc`, and is served by `systemd-confext.service`. Everything read-only, merge/unmerge/refresh, mutability rules and the `extension-release` requirement apply unchanged.

The reason to be cautious is precedence. Files merged into `/usr` shadow the base image without competing with local edits — `/usr` is vendor territory. `/etc` is where the admin's own drop-ins live, and an extension that ships `/etc/nginx/nginx.conf` will sit in a single overlay where the ordering between base image, local edits, and extension is now a policy question. If you need to add configuration, prefer a discrete drop-in path (`/etc/systemd/system/foo.service.d/10-extension.conf`) over replacing files, and never ship a whole `/etc` tree from an extension you did not build.

## Building the image properly: mkosi

Hand-assembling directories works, but mkosi produces the same artifact reproducibly and can emit the extension format directly. `mkosi(1)` accepts `Format=` values `sysext`, `confext`, `portable` and `addon` alongside `disk`, `uki`, `oci` and `tar`:

```ini
# mkosi.conf
[Distribution]
Distribution=ubuntu

[Output]
Format=sysext
```

```bash
mkosi                       # writes the extension image into the output directory
SYSEXT_SCOPE="initrd system portable" mkosi   # scope written into extension-release
```

`SYSEXT_SCOPE` and `CONFEXT_SCOPE` override the default value of `initrd system portable` in the generated release file. If your extension should apply only on the running system, drop `initrd` and `portable` — otherwise it will also try to merge in the initrd, where the sysroot service has its own documented limitation: extensions cannot be merged from `/sysroot/var/lib/extensions/` when `/var` is a separate partition, and are merged later by the main-boot service instead.

## Pitfalls that cost real time

1. **Missing `extension-release.<name>`** → `No suitable extensions found (1 ignored due to incompatible image(s))`. The file must be at `usr/lib/extension-release.d/extension-release.<image-name>` and its `ID=` must match the host (or be `_any`).
2. **`overlayfs` as an unloaded module** → silent no-op on minimal kernels. `modprobe overlay` and re-check `/proc/filesystems`.
3. **`merge` when already merged fails by design** — script `refresh` instead of `merge`, and expect the resource gap it creates.
4. **`/usr` becomes read-only while merged** unless you opt into mutability: the man page is explicit that merging on a mutable host renders `/usr` immutable. If a package manager needs to work, `unmerge` first.
5. **`.mstack/` directories are ignored** with a warning — do not build an extension around systemd's mount-stack layout.
6. **Initrd extensions need the EFI partition path** — `/.extra/sysext/` is populated by `systemd-stub` from the ESP, and a tighter image policy applies there by default.
7. **No isolation whatsoever.** The man page contrasts sysext with portable services directly: extensions "imply no security isolation". `systemd-sysext merge` is a way to get files onto a host, not a way to sandbox them.

## Mutability, when you must write

Default is immutable (`Mutable=` defaults to `no`); merging `/usr` read-only is the point. When you cannot avoid writing, the modes are `no`, `yes`, `auto`, `import`, `ephemeral` and `ephemeral-import`. They are configured in `/etc/systemd/sysext.conf` (or `sysext.conf.d/*.conf`) under the `[SysExt]` and `[ConfExt]` sections, and both options live there — `Mutable=` and `ImagePolicy=`:

```ini
# /etc/systemd/sysext.conf
[SysExt]
Mutable=auto
ImagePolicy=root=verity+encrypted

[ConfExt]
Mutable=no
```

In `auto` and `ephemeral` modes, writes to `/usr` are routed to `/var/lib/extensions.mutable/usr/`, `/opt` to `/var/lib/extensions.mutable/opt/`. That keeps the image itself pristine and gives you an audit trail of what the running system changed — which is also the honest reason mutability is off by default.

## sysext or bootc?

They solve different halves of the same problem, and picking wrong is expensive. sysext adds files **on top of** an existing OS and depends on that OS's libraries — it is a runtime escape hatch, reversible in seconds, with no isolation and no versioning of the base. bootc makes the **whole OS** a container image: you build it, you sign it, you boot it, you roll back to the previous tag. If your fleet already boots immutable images and you need `tcpdump` for an hour, sysext. If you need to change glibc, the kernel, or systemd on 200 hosts, sysext cannot do it and bootc is the tool designed for it. mkosi sits underneath both: it is the builder that can emit `Format=sysext` for the escape hatch and `Format=disk`/`uki` for the bootc-style image.

For the reproducible-build side of that pipeline, see our [mkosi vs debos vs linuxkit comparison](../2026-11-07-mkosi-vs-debos-vs-linuxkit-reproducible-os-image-builders/), and for the OS-level floor these extensions land on, the [immutable container OS comparison](../2026-04-21-talos-linux-vs-flatcar-vs-bottlerocket-immutable-container-os-guide-2026/) covers what Talos, Flatcar and Bottlerocket already bake in.

## Frequently Asked Questions

**What is the difference between systemd-sysext and systemd-confext?**
The class of hierarchy they extend. sysext merges into `/usr` and `/opt`; confext merges into `/etc`. Same binary, same commands, different search paths (`/var/lib/extensions/` vs `/var/lib/confexts/`) and different systemd service.

**Why does `systemd-sysext merge` say "No suitable extensions found"?**
The extension is missing `usr/lib/extension-release.d/extension-release.<name>`, or its `ID=`/`VERSION_ID=` does not match the host. I reproduced exactly this message on Ubuntu 24.04 by omitting the release file, and the merge succeeded once it was added.

**Is an extension image a security boundary?**
No. The systemd documentation states that extensions appear as if they had shipped in the OS image and imply no security isolation. For per-service sandboxing use portable services or a container.

**Can extensions survive a reboot?**
Yes, if `systemd-sysext.service` (and `systemd-confext.service`) is enabled — the images in `/var/lib/extensions/` are merged automatically before `basic.target`. Merges are not persistent in the sense of mutating the OS; they are re-created at every boot.

**What formats are supported?**
A plain directory, a btrfs subvolume, a GUID-partitioned disk image per the UAPI.2 Discoverable Partitions Specification, or a naked erofs/squashfs/ext4 image. Verity signatures and TPM2-bound LUKS are supported; `.mstack/` directories are ignored.

**Do I have to use mkosi?**
No — a directory tree with a release file is a valid extension and is what I used for the probe. mkosi earns its place when you want reproducible builds and the same config to produce sysext, confext, UKI or disk images.

**Can sysext replace an OS upgrade?**
No. Binaries in an extension can only link against host libraries if they are bound to the host OS version, otherwise they must be statically linked. A syscall or libc change needs a new image — that is bootc's job.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "systemd-sysext vs systemd-confext in 2026: Ship /usr and /etc Without Rebuilding the OS",
  "description": "How systemd-sysext and systemd-confext merge extension images with overlayfs, what Ubuntu 24.04 / systemd 255 accepts and rejects, and when bootc is the better answer.",
  "datePublished": "2026-12-25",
  "dateModified": "2026-12-25",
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
