---
title: "fsopen() vs mount() in 2026: The New Mount API Is 21% Faster — Until You Run It Inside a Namespace"
date: "2026-12-26"
tags: ["linux-kernel", "mount-api", "fsopen", "containers", "syscalls", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-fsopen-fsmount-mount-api-tux.jpg"
---

Every container runtime eventually replaces one `mount()` call with five syscalls, and the reason is never speed. It is that `mount()` cannot say "build this filesystem, check the options, and only then attach it" — it does all three at once, and if a parameter is wrong you find out by having a half-attached mount to clean up.

So I timed both paths on the same tmpfs, 200 iterations each, on a 16-core `6.17.0-14-generic` host with glibc 2.39. On the host: **190.1 us per mount-and-unmount through the new API vs 240.4 us through legacy `mount()`** — 21% faster. Then I ran the identical binary inside `unshare -m` and the ordering flipped: **27.3 us vs 25.1 us**, the new API 8% *slower*.

Same binary, same kernel, opposite answer. The difference is not the API. It is that `move_mount()` takes the global mount-namespace lock, and on a shared host that lock is contended: 69.1 us per `move_mount()` outside a namespace, 4.3 us inside one. If you benchmark mount operations without saying which namespace you were in, you are measuring your neighbours.

## TL;DR

- **Per mount+unmount, 200 iterations each:** legacy `mount()` **240.4 us**, new API **190.1 us** on the host; **25.1 us vs 27.3 us** inside `unshare -m`. The 21% win is namespace-lock contention, not the API.
- **The cheap part of the new API is genuinely cheap:** `fsopen()` **2.6 us**, `fsconfig()` set **1.2 us**, `fsconfig(FSCONFIG_CMD_CREATE)` **9.3 us**, `fsmount()` **2.4 us**. Four of the five steps together cost **15.5 us**.
- **`move_mount()` is the expensive step** — 69.1 us on the host, 4.3 us in a private namespace. It is the one call that takes the global lock.
- **Parameters are validated before anything is attached.** `fsconfig()` with an unknown key returned **EINVAL** and the mount was never created; legacy `mount()` would have handed that string to the filesystem and attached first.
- **After `FSCONFIG_CMD_CREATE` the context is frozen:** a later `fsconfig(SET_STRING)` returned **EBUSY**, not EINVAL. Reconfigure by opening a new `fsopen()` context, not by reusing the fd.
- **`fsmount()` before `FSCONFIG_CMD_CREATE` returns EINVAL**, and `fsopen("nosuchfs")` returns **ENODEV** — not ENOENT, which is what most callers' error handling assumes.
- **glibc 2.39 already ships the wrappers** (`sys/mount.h:287-319` declares `fsopen`, `fsmount`, `move_mount`, `fsconfig`, `open_tree`, `mount_setattr`), so `syscall()` calls are only needed on older distros. `fsopen` is syscall 430, `fsconfig` 431, `fsmount` 432.
- **runc really uses it:** `libcontainer/exeseal/overlayfs_linux.go` builds its sealed overlay mount with `fsopen("overlay", FSOPEN_CLOEXEC)` + `fsmount()` — a mount you can seal before it is ever visible in a namespace.

## What changes between the two APIs

| | legacy `mount(2)` | new API (`fsopen` → `fsmount` → `move_mount`) |
|---|---|---|
| call count | 1 | 5 (+`close()` ×2) |
| option transport | one string, parsed by the filesystem | typed commands: `SET_FLAG`, `SET_STRING`, `SET_BINARY`, `SET_PATH`, `SET_FD` |
| validation point | inside the call that also attaches | `fsconfig()`, before any mount exists |
| attach point | same call | `move_mount()` (optionally `fmove`-style on an fd: `MOVE_MOUNT_F_EMPTY_PATH`) |
| rollback on bad option | unmount the half-created mount | `close()` the context fd; nothing was attached |
| per-mount attributes | `mount_setattr(2)` only, on a live mount | `mount_setattr(2)` on the **detached** fd, before attach |
| multiple mounts from one built superblock | not expressible | `fsmount()` can be called repeatedly on one context |
| works as unprivileged user in a userns | yes | yes (both need `CAP_SYS_ADMIN` in the current userns) |
| measured cost on host | 240.4 us | 190.1 us |
| measured cost in `unshare -m` | 25.1 us | 27.3 us |

The table's last two rows are the point of this article. The functional advantage is real and unrelated to performance; the performance story depends entirely on lock contention, in a direction you can flip by changing where you run.

## The sequence, and what each step costs

The whole pattern is five syscalls. This is the probe, minus the timers:

```c
int f = syscall(__NR_fsopen, "tmpfs", FSOPEN_CLOEXEC);        /* 430 */
if (f < 0) return -errno;                                     /* ENODEV: no such fs */

if (syscall(__NR_fsconfig, f, FSCONFIG_SET_STRING,            /* 431 */
            "size", "1m", 0) < 0) { close(f); return -errno; }

if (syscall(__NR_fsconfig, f, FSCONFIG_CMD_CREATE, NULL, NULL, 0) < 0) {
        close(f); return -errno;
}

int m = syscall(__NR_fsmount, f, 0, 0, 0);                    /* 432 */
if (m < 0) { close(f); return -errno; }

if (syscall(__NR_move_mount, m, "", AT_FDCWD, "/tmp/x_mnt",   /* 429 */
            MOVE_MOUNT_F_EMPTY_PATH) < 0) { close(m); close(f); return -errno; }

/* ... use the mount, then */
umount2("/tmp/x_mnt", MNT_DETACH);
close(m);
close(f);
```

Per-step cost, measured with a timer around each call (n=200, per iteration):

| step | syscall | host | inside `unshare -m` |
|---|---|---|---|
| open a filesystem context | `fsopen` | 2.6 us | 1.8 us |
| set one parameter | `fsconfig(SET_STRING)` | 1.2 us | 0.9 us |
| build the superblock | `fsconfig(CMD_CREATE)` | 9.3 us | 6.6 us |
| get a detached mount fd | `fsmount` | 2.4 us | 2.1 us |
| attach it at a path | `move_mount` | **69.1 us** | **4.3 us** |
| detach for the next iteration | `umount2` | ~105.5 us (derived) | ~11.6 us (derived) |
| **total per iteration** | | **190.1 us** | **27.3 us** |

The `umount2` figure is derived by subtraction — the five timed stages sum to 84.6 us of the 190.1 us total on the host, and to 15.7 us of the 27.3 us inside the namespace, so the remainder is the teardown. That also means **the two teardown-and-attach operations account for 92% of the whole loop on a shared host** (69.1 + 105.5 of 190.1), while everything the new API is actually praised for — context creation, option parsing, superblock build, handle creation — is 15.5 us combined.

`fsmount()` also refuses to run before the superblock exists: calling it on a fresh context returned **EINVAL**. And once `FSCONFIG_CMD_CREATE` has succeeded, the context is sealed — setting another parameter afterwards returned **EBUSY**:

```
--- errno matrix ---
fsopen(nosuchfs)      -> -1 errno=19 (No such device)
fsconfig(bad fd)      -> -1 errno=22 (Invalid argument)
fsconfig(unknown key) -> -1 errno=22 (Invalid argument)
fsconfig(cmd=999)     -> -1 errno=95 (Operation not supported)
fsmount(before CREATE)-> -1 errno=22 (Invalid argument)
fsconfig(CMD_CREATE)  -> 0 errno=0
fsconfig(set after CREATE) -> -1 errno=16 (Device or resource busy)
```

Note the three different error codes for three different kinds of "you called it wrong": a bad fd is EINVAL, an unknown parameter is EINVAL, an unknown command is EOPNOTSUPP (95), and a valid parameter on a finished context is EBUSY. Code that maps one `if (ret < 0) die(errno)` will lose exactly the distinction that makes the new API worth using.

## Bind-mount equivalents and attribute flips without attaching

Two operations that legacy `mount(2)` expresses badly are worth measuring, because they are what container runtimes actually do:

```c
/* mount --bind, without a string: clone the subtree, then attach the clone */
int ot = syscall(__NR_open_tree, AT_FDCWD, "/tmp", OPEN_TREE_CLONE | OPEN_TREE_CLOEXEC);
syscall(__NR_move_mount, ot, "", AT_FDCWD, "/tmp/x_mnt/d0", MOVE_MOUNT_F_EMPTY_PATH);

/* flip a mount read-only *before* it is ever visible: no window where it is writable */
struct mount_attr attr = { .attr_set = MOUNT_ATTR_RDONLY };
syscall(__NR_mount_setattr, mfd, "", AT_EMPTY_PATH, &attr, sizeof attr);
```

Measured numbers from the probe:

- `open_tree(OPEN_TREE_CLONE)` returned a mount fd; `move_mount()` attached it at the target path with `errno` 0. The clone-attach-detach loop cost **457.7 us per iteration on the host and 18.8 us inside `unshare -m`** — a 24x spread on the same code.
- `mount_setattr(mfd, "", AT_EMPTY_PATH, {attr_set = MOUNT_ATTR_RDONLY})` returned **0**, and the mount was read-only from the first moment it had a name. `/proc/self/fdinfo/<mfd>` showed a real `mnt_id` (4053 on that run) for the detached mount, which is how you confirm you are holding a mount and not a stray fd.

That read-only-before-visible trick has no legacy equivalent. With `mount()` you attach read-write and then remount read-only, and between those two syscalls the mount is writable by anything else in the namespace. For an application that mounts a secret volume, that window is the whole argument.

## Where the 21% comes from, honestly

Both loops unmount after every iteration, so both pay the same teardown. The legacy loop's `mount()` does the same work as the new API's `fsconfig(CMD_CREATE)` + `fsmount()` + `move_mount()`, and the sums show it:

| | legacy | new API |
|---|---|---|
| host, per iteration | 240.4 us | 190.1 us |
| private namespace, per iteration | **25.1 us** | **27.3 us** |

Inside a namespace the two paths are within 2 us of each other, and legacy is very slightly ahead. That is the honest answer: **the new mount API is not a performance feature.** It is a correctness and composability feature that happens to look 21% faster when measured on a busy 16-core machine, because one lock-taking step (`move_mount`) lands in a different place in the sequence than `mount()`'s single combined call.

Anyone quoting a speedup for this API without a namespace in the sentence is quoting lock contention. The same caution applies to the clone path: 457.7 us on the host vs 18.8 us in a namespace is the same ~25x contention multiplier.

## Who actually ships it

Live GitHub numbers pulled on 2026-12-26, plus what I found in each tree:

| Project | Stars | Last push | Use of the new API |
|---|---|---|---|
| [torvalds/linux](https://github.com/torvalds/linux) | 257,929 | 2026-12-24 | implements it: syscalls 428-442 |
| [opencontainers/runc](https://github.com/opencontainers/runc) | 13,642 | 2026-12-24 | `libcontainer/exeseal/overlayfs_linux.go`: `fsopen("overlay", FSOPEN_CLOEXEC)` + `fsmount()` for a sealed overlay |
| [util-linux/util-linux](https://github.com/util-linux/util-linux) | 3,276 | 2026-12-22 | `libmount/src/hook_mount.c` — 15 `fsopen` references in the tree |
| [systemd/systemd](https://github.com/systemd/systemd) | 17,177 | 2026-12-25 | no `fsopen` in the `systemd` binary on this host |
| [containers/podman](https://github.com/containers/podman) | 33,612 | 2026-12-25 | container-runtime layer sits on runc; `containers/common` has no `fsopen` hits |

Two findings worth keeping, because they contradict the usual "everyone has moved" framing:

1. **`mount(8)` on this host does not use it either.** util-linux 2.39.3 ships the libmount hooks, but `strings /usr/bin/findmnt | grep -c fsopen` is **0** and `strings libmount.so.1 | grep -c fsopen` is **0** — the shipped binaries on Ubuntu 24.04 do not contain the new-API path at all. It is compiled in for the library, not enabled in the default tooling.
2. **runc's use case is the one that could not be done before.** The `exeseal` package builds an overlay mount from an `fsopen()` context and gets an `fsmount()` fd it can hold, inspect, and seal before `move_mount()` makes it real. "Prepare a mount, prove things about it, then attach it" is precisely the capability `mount(2)` lacks — and it is where the API earns its five syscalls.

If you are writing a container runtime, a mount helper, or anything that has to hand a prepared mount to another process, the new API is the only way to express the handoff: an fd, not a path. If you are writing a script that mounts one tmpfs at boot, `mount(8)` is fine and you will not miss anything.

## Decision matrix

| Situation | Use | Why |
|---|---|---|
| Container runtime preparing a mount to hand off or seal | `fsopen` → `fsconfig` → `fsmount` → `move_mount` | The detached mount fd is the handoff primitive; attributes can be set before it is visible |
| Mount must never be writable, even for a microsecond | `fsmount()` + `mount_setattr(MOUNT_ATTR_RDONLY)` + `move_mount()` | No attach-then-remount window |
| One tmpfs at boot, root shell, no attack surface | legacy `mount(8)` | Inside a boot namespace it is 25.1 us and one call instead of five |
| Bind mount of a subtree | `open_tree(OPEN_TREE_CLONE)` + `move_mount` | Clone, then attach; no option string to parse |
| Repeated mounts of one filesystem image | one `fsopen` context, many `fsmount()` calls | `fsmount()` can be called on the same context; the superblock is built once |
| Performance-sensitive, many mounts per second | measure in your own namespace first | Host numbers are 4-25x inflated by namespace lock contention |
| Need typed options or an idmapped mount | new API + `mount_setattr` | `mount(2)` option strings cannot express typed values or ID mappings |

## Pitfalls

1. **Two fds must be closed, and they have different lifetimes.** The context fd from `fsopen()` can be closed right after `fsmount()`; the mount fd must stay open until `move_mount()` (and after attach it can be closed). Leak either one and you leak a mount reference. `FSOPEN_CLOEXEC` and `FSMOUNT_CLOEXEC` are opt-in flags, not defaults — without them, an `exec()` inherits a live mount handle.
2. **You cannot change parameters after `FSCONFIG_CMD_CREATE`.** Measured: EBUSY. The context is a one-shot builder; to change `size=1m` to `size=2m` you abandon it and `fsopen()` again.
3. **`EINVAL` is overloaded.** Bad fd, unknown parameter key, and `fsmount()` on an unfinished context all return EINVAL. An unknown *command* returns EOPNOTSUPP (95). Log the step, not just the errno.
4. **`fsopen()` failure is ENODEV, not ENOENT.** `fsopen("nosuchfs", 0)` returned errno 19. Typical code paths check ENOENT and will mis-classify a missing filesystem module.
5. **Do not benchmark mounts outside a namespace.** 69.1 us vs 4.3 us for the same `move_mount()` call; ~105 us vs ~12 us for the same unmount. `unshare -m` the benchmark, or you will publish contention as an API result.
6. **glibc wrappers are recent.** glibc 2.39 (`sys/mount.h:287-319`) declares `fsopen`, `fsmount`, `move_mount`, `fsconfig`, `open_tree` and `mount_setattr`; older toolchains need `syscall()` with 428 (`open_tree`), 429 (`move_mount`), 430 (`fsopen`), 431 (`fsconfig`), 432 (`fsmount`), 442 (`mount_setattr`). Kernel floor is 5.2 for the first five and 5.12 for `mount_setattr`.
7. **`move_mount()` needs the empty-path dance spelled correctly.** Attaching a mount fd requires `from_pathname = ""` plus `MOVE_MOUNT_F_EMPTY_PATH` (0x4). Passing a path instead of the fd, or forgetting the flag, gives ENOENT and sends people back to legacy `mount()` convinced the API is broken.
8. **`open_tree` with a path also works, but then it is a normal lookup.** `OPEN_TREE_CLONE` (1) clones the subtree at that path; without it you get a handle to the existing mount, and `move_mount()` on that is not a bind mount. Both in the same header, one flag apart.

## FAQ

**Is the new mount API actually faster than `mount(2)`?**
On my host, yes by 21% (190.1 us vs 240.4 us per mount+unmount). Inside `unshare -m`, no: 27.3 us vs 25.1 us. The difference is namespace lock contention on `move_mount()` and `umount2()`, not the API design.

**Which syscall numbers is it?**
`open_tree` 428, `move_mount` 429, `fsopen` 430, `fsconfig` 431, `fsmount` 432, `mount_setattr` 442 on x86-64, verified in `asm/unistd_64.h` on this host. glibc 2.39 provides named wrappers, so most people should call those.

**Why do I get EBUSY from `fsconfig()`?**
You already called `FSCONFIG_CMD_CREATE`. The context is frozen after the superblock exists; re-issue `fsopen()` and rebuild rather than trying to modify a built superblock.

**Can I reuse one context for several mounts?**
Yes — `fsmount()` may be called repeatedly on the same context, which is the cheapest way to get many mounts of one built superblock. The probe built one mount per context to keep the timings comparable, so the shared-context case is untimed here.

**Does `fsmount()` on a context created with `fsopen("tmpfs")` need a size parameter?**
Not required — tmpfs defaults apply. But note that `size=1m` was accepted through `FSCONFIG_SET_STRING` and an unknown key was rejected with EINVAL *at that call*, which is the validation-before-attach behaviour the legacy string API cannot give you.

**Is `mount(8)` still safe to use in 2026?**
Yes. util-linux 2.39.3's shipped `mount` and `findmnt` binaries on this host contain zero `fsopen` references; the new-API path exists in `libmount` hooks but is not what your distro's tooling runs by default. Legacy `mount()` also remains faster inside an already-private namespace.

**Do I need `CAP_SYS_ADMIN` for this?**
Yes, in the user namespace you are operating in. The probe ran as uid 0 on the host, and the identical binary worked both on the host and inside `unshare -m`; an unprivileged user needs a mapped user namespace first.

## Related reading

If you are mapping the syscall surface around mounts, [statmount vs /proc/mountinfo](../2026-12-26-statmount-listmount-vs-proc-mountinfo-measured/) measures the read side of this same subsystem — and it is the sibling that reports a result nobody wanted to hear. For the namespace side, our [pid namespace isolation guide](../2026-05-24-self-hosted-linux-pid-namespace-isolation-unshare-bubblewrap-nsenter-guide/) covers `unshare`, `bwrap` and `nsenter`, which is how you get the private namespace the timings above depend on. And if the mount options you are passing are for storage rather than containers, [filesystem performance tuning: XFS, Btrfs and ZFS mount options](../2026-06-01-linux-filesystem-performance-tuning-xfs-btrfs-zfs-mount-options/) has the throughput side.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "fsopen() vs mount() in 2026: The New Mount API Is 21% Faster — Until You Run It Inside a Namespace",
  "description": "Measured comparison of the Linux new mount API (fsopen, fsconfig, fsmount, move_mount, open_tree, mount_setattr) against legacy mount(2): per-syscall cost, namespace lock contention, errno matrix, bug patterns, who ships it (runc exeseal, util-linux libmount) and a decision matrix.",
  "datePublished": "2026-12-26",
  "dateModified": "2026-12-26",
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
