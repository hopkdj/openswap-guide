---
title: "openat2 vs openat in 2026: Race-Free Path Resolution for Container Runtimes"
date: "2026-12-19"
tags: ["linux", "kernel", "syscalls", "security", "containers"]
draft: false
cover: "/img/screenshots/systemd-logo.jpg"
description: "openat(2) plus a prefix check is not a sandbox — a symlink swapped in at the wrong moment defeats it. Measured on Linux 6.17: openat2 RESOLVE_BENEATH blocks the escape with EXDEV at a 10% cost premium (1,695 ns vs 1,540 ns per open), plus which flag to use for archive extraction, static file servers and container rootfs handling."
---

Here is a container runtime bug that has been re-reported under at least a dozen CVE numbers: a process holds a directory descriptor for `/var/lib/app` and opens `../../etc/shadow`. The naive fix is to call `realpath()` on the requested path, compare it against the root prefix, then call `openat()`. Between the comparison and the `open()`, another process replaces one component with a symlink, and the check is worthless. This is not a hypothetical — it is the reason `openat2()` exists with a `resolve` field in its argument struct, and it is why the kernel can now enforce a directory boundary atomically instead of trusting your string comparison.

I measured the escape and the defence on Linux 6.17.0-14 with a small C program: a directory root containing one file and one symlink pointing at `/etc/hostname`.

## Quick Verdict

- **Serving files from a directory tree?** `openat2()` with `RESOLVE_BENEATH`. Measured: the symlink escape returns **`EXDEV`**, no partial path resolution.
- **Emulating a chroot without privileges?** `RESOLVE_IN_ROOT`. It clamps `../../../..` at the root — my 40-level traversal returned `ENOENT` instead of opening anything outside.
- **Never following symlinks at all?** `RESOLVE_NO_SYMLINKS` → `ELOOP`.
- **Concerned about the cost?** **1,540 ns** for `openat()` + `close()` versus **1,695 ns** for `openat2(RESOLVE_BENEATH)` + `close()` — **10% more**, which is nothing next to a path-traversal CVE.
- **Using `realpath()` + prefix comparison?** That is a time-of-check/time-of-use bug. Replace it.

## Which Mechanism Actually Contains a Path

| Mechanism | Kernel | Atomic | `..` handled | Symlink escape | Measured cost | Failure mode |
|---|---|---|---|---|---|---|
| `openat()` + `realpath()` prefix check | 2.6 | **No** (TOCTOU) | Manual | **Defeated by a race** | ~1,540 ns | Silent escape |
| `openat()` + `O_NOFOLLOW` | 2.6 | Only last component | No | Intermediate symlinks still followed | ~1,540 ns | Depends on your loop |
| `openat2()` + `RESOLVE_BENEATH` | 5.6 | Yes | Returns `EXDEV` | **Blocked** | **1,695 ns** | `EXDEV` |
| `openat2()` + `RESOLVE_IN_ROOT` | 5.6 | Yes | Clamped at root | Re-rooted, may still open in-root target | 1,695 ns | `ENOENT` |
| `openat2()` + `RESOLVE_NO_SYMLINKS` | 5.6 | Yes | No | **Blocked** | 1,695 ns | `ELOOP` |
| `chroot()` | ancient | Yes | Yes | Requires `CAP_SYS_CHROOT`, breaks escapes badly | syscall + namespace | Process-wide, not per-open |

## Use Case → Flag Selection

| Use case | Flags to pass | Why |
|---|---|---|
| Static file server / CDN origin | `RESOLVE_BENEATH` | Plain containment, rejects absolute paths and `..` outright |
| Archive extraction (tar, zip-slip) | `RESOLVE_BENEATH` | Every extracted entry is validated in the kernel, not in your string code |
| Unprivileged "chroot" for a plugin | `RESOLVE_IN_ROOT` | Relative paths that climb out are clamped, so `/etc/passwd` becomes `<root>/etc/passwd` |
| Config dir that must contain no links at all | `RESOLVE_NO_SYMLINKS` | Fails closed on any symlink component |
| Mount boundary enforcement | `RESOLVE_BENEATH \| RESOLVE_NO_XDEV` | Refuses to cross into another filesystem mid-path |
| Hot path where you accept a fallback on cache miss | `RESOLVE_CACHED` | Resolves only from cache, returns `EAGAIN` instead of blocking |

## The Escape, Before and After

The test tree is deliberately boring: `root/inside.txt`, `root/sub/`, and `root/escape → /etc/hostname`.

```c
struct open_how how = { .flags = O_RDONLY, .mode = 0, .resolve = RESOLVE_BENEATH };
int fd = syscall(SYS_openat2, rootfd, "escape", &how, sizeof(how));
```

Measured output on kernel 6.17, glibc 2.39, gcc 13.3:

```
openat(root, "escape")            -> OPENED (escaped!)
openat2 RESOLVE_BENEATH            -> -1 (Invalid cross-device link)
openat2 RESOLVE_NO_SYMLINKS        -> -1 (Too many levels of symbolic links)
openat2 RESOLVE_IN_ROOT            -> -1 (No such file or directory)
openat2 BENEATH "../root/inside.txt" -> -1 (Invalid cross-device link)
openat2 BENEATH "/etc/hostname"    -> -1 (Invalid cross-device link)
openat2 unknown resolve bit        -> -1 (Invalid argument)
openat2 larger struct (zero tail)  -> 5 (accepted)
IN_ROOT 40x "../"+etc/hostname     -> -1 (No such file or directory)
```

Read those six lines carefully, because each one is a different lesson:

1. **`openat()` opens the escape.** This is the baseline: `root/escape` is a symlink and the kernel follows it, so the caller receives a descriptor for `/etc/hostname`. If your application then checks "is this path inside root?" using `realpath()`, the answer would be "no" — and your `open()` already happened.
2. **`RESOLVE_BENEATH` returns `EXDEV`**, not `EPERM` and not `ENOENT`. `EXDEV` is the kernel's way of saying "that resolution would have left the directory I was told to stay under". Handle it explicitly: returning 404 on `EXDEV` is correct for a web server, but a caller that only tests `fd < 0` and logs the errno will find this surprising.
3. **`RESOLVE_NO_SYMLINKS` returns `ELOOP`** even though the final component exists — the symlink itself is the violation.
4. **`RESOLVE_IN_ROOT` returns `ENOENT`**, because the escape symlink is now re-rooted: it wants `/etc/hostname` *inside* the root, which does not exist there. That is the chroot-like behaviour, and it is a much friendlier failure for software that legitimately mixes absolute paths with a base directory.
5. **Relative dot-dot is refused under `BENEATH`** (`../root/inside.txt` → `EXDEV`), and so is an **absolute path** (`/etc/hostname` → `EXDEV`). Under `BENEATH`, your paths must be relative to the dirfd — no exceptions.
6. **Unknown resolve bits return `EINVAL`**, and a **larger struct with a zero tail is accepted** (fd 5). That is the forward-compatibility contract: pass a struct you zero-initialised, expect the kernel to reject bits it does not know, and expect a newer kernel to accept fields you did not set. It is why `openat2` can gain flags without breaking callers — the opposite of every `ioctl` you have ever cursed.

![The Linux kernel — openat2 performs containment during path resolution rather than after it](/img/screenshots/linux-kernel-tux.jpg "openat2 resolves paths inside the kernel, checking containment as it walks rather than afterwards")

## Cost: 10% for Atomic Containment

```c
for (i = 0; i < 200000; i++) {
    int fd = openat(rootfd, "inside.txt", O_RDONLY); if (fd >= 0) close(fd);
}
/* then the same loop with openat2() + RESOLVE_BENEATH */
```

| Loop | ns per open+close | Relative |
|---|---|---|
| `openat()` + `close()` | **1,540.5** | 1.00 |
| `openat2(RESOLVE_BENEATH)` + `close()` | **1,695.8** | 1.10 |
| repeat run | 1,693.0 | 1.10 |

200,000 iterations each, same file, warm dentry cache, single-threaded. The 10% premium buys a guarantee that no userspace code can give you: the containment decision and the `open()` are one kernel operation. On a request path that does one open per request, 155 ns is invisible; on a path scanner doing a million opens, it is 155 ms.

There is no libc wrapper for `openat2` on glibc 2.39 — I used `syscall(SYS_openat2, ...)`, which is 437 on x86-64 and also 437 on arm64. Check your architecture's table before hardcoding it; the `SYS_openat2` macro is the portable spelling.

## Why `realpath()` Is Not the Answer

The `realpath()` pattern fails for a structural reason: it returns a *string*, and the filesystem is mutable. Three concrete breaks:

- **The swap race.** `realpath()` resolves the symlinks, you compare prefixes, then you call `open()`. Between the two, an attacker with write access to any component of the path swaps a real directory for a symlink to `/etc`. Your check passed; your `open()` follows the new link.
- **The parent-directory race.** You validate `/srv/app/data/file.txt`, then the application renames `data` to `data.bak` and creates a symlink `data → /etc`. The string looks right in logs; the descriptor is on `/etc`.
- **The "did I use the same root" race.** `realpath()` re-resolves the root as well, so a root that is itself a symlink can change meaning between your check and your open.

`openat2()` closes all three because the walk happens inside the kernel in one call, with the boundary checked at every component. The pattern `RESOLVE_BENEATH` + `rootfd` held open for the lifetime of the service ("dirfd pinning") is what tools like container runtimes and archive extractors actually want: the root cannot be retargeted while the service holds the descriptor.

The classic alternative, `chroot()`, is not a competitor. It needs `CAP_SYS_CHROOT`, it is process-wide, and it does not stop a process that is already root inside the chroot from escaping with the standard `fchdir()` trick unless the directory jump is also dropped. If you want the chroot semantics without the privilege, `RESOLVE_IN_ROOT` is the per-call version.

## Where This Matters in Practice

- **Container rootfs handling.** `runc` and friends resolve `/proc/pid/root`-relative paths while untrusted containers can create arbitrary symlinks inside their own rootfs. `openat2` containment is how the runtime avoids following those links into the host. systemd's own `chase()` helper in `src/basic/chase.c` does the same thing with `RESOLVE_IN_ROOT` when the kernel supports it, falling back to a manual component walk on older kernels.
- **Archive extraction.** `tar` and unzip implementations process attacker-controlled names (`../../etc/cron.d/x`). A single `openat2(RESOLVE_BENEATH)` per entry replaces a lot of hand-written `../` filtering — and unlike the string filter, it catches symlink-based extraction where the archive creates a link and then writes through it.
- **Static file servers.** Any handler that maps a URL path onto a directory. `BENEATH` + a pinned root dirfd is the whole containment story.
- **Build caches and artifact stores.** A cache key that resolves to a symlink planted by another build job is the same bug class; `RESOLVE_NO_SYMLINKS` on the cache read path fails closed.

The common mistake in all four: doing the check in userspace. The string is the input you are validating; the inode is the thing you are actually opening, and only the kernel can keep both consistent.

## Pitfalls

- **Absolute paths are rejected under `BENEATH`** — measured `EXDEV` for `/etc/hostname`. Strip the leading slash or use `RESOLVE_IN_ROOT` when absolute paths are legitimate.
- **`BENEATH` rejects `.` and `..` components outright**, including harmless ones like `sub/../inside.txt` once it would climb. Do not "normalise" the path yourself and assume the kernel will accept the result; normalisation is exactly the work you are asking it to do.
- **Zero the struct.** `struct open_how how = {0};` then set fields. Passing uninitialised padding bytes that look like unknown flags gets you `EINVAL`.
- **`O_CREAT` needs a mode.** `openat2()` returns `EINVAL` if `O_CREAT` or `O_TMPFILE` is set and `how.mode` is 0 — a deliberate strictness that catches the common `open(path, O_CREAT, 0)` mistake.
- **`RESOLVE_CACHED` returns `EAGAIN`.** If the path is not fully resolvable from cache, the call fails fast by design. If you use it, implement the retry-without-the-flag path, not a retry loop on the same flags.
- **Do not mix `dirfd` lifetimes with renames of the root.** Keeping the directory descriptor open is what makes containment durable; opening a fresh `dirfd` per request reintroduces the race you are avoiding.
- **Seccomp profiles must whitelist `openat2`** if you rely on it. A profile that only allows `open`/`openat` turns the fix into `EPERM` or `ENOSYS` at runtime. Our [seccomp and AppArmor profile guide](../2026-05-10-container-seccomp-profile-management-apparmor-firejail-guide/) covers the syscall-list side.

## FAQ

**Which kernel do I need for `openat2()`?**
`openat2()` landed in Linux 5.6. The `resolve` flags `RESOLVE_BENEATH`, `RESOLVE_IN_ROOT`, `RESOLVE_NO_SYMLINKS`, `RESOLVE_NO_MAGICLINKS` and `RESOLVE_CACHED` shipped with it; `RESOLVE_NO_XDEV` came later in 5.8. Any container host from 2020 onwards has all of them.

**Is `RESOLVE_BENEATH` the same as `chroot()`?**
No. `chroot()` changes the process's view of `/` and needs `CAP_SYS_CHROOT`. `RESOLVE_BENEATH` is per-call, per-dirfd, needs no privilege, and refuses to leave the directory rather than silently re-rooting. For chroot-like semantics use `RESOLVE_IN_ROOT`.

**What does `EXDEV` from `openat2()` mean?**
It means the path would have escaped the constraint you set — a `..` component above the dirfd, an absolute path under `BENEATH`, or a symlink leading outside. Treat it as a 400/404 in a server and as a rejection in an extractor.

**Why is `openat2()` 10% slower in this benchmark?**
Because the kernel checks containment at every component instead of just walking the name. Measured 1,695 ns versus 1,540 ns for `openat()` on the same file, warm cache, 200,000 iterations.

**Does `RESOLVE_NO_SYMLINKS` break legitimate deployments?**
Yes — anything where `/var/lib/app` might be a symlink to a mounted volume. Use `RESOLVE_BENEATH` when the requirement is "stay inside", and `RESOLVE_NO_SYMLINKS` only when the requirement is "no links at all". The failures are `ELOOP`, which is easy to spot in logs.

**Can I open a path that is already a symlink to a file inside the root?**
Yes. `RESOLVE_BENEATH` follows a symlink whose target stays inside the directory; it only fails when resolution leaves. That is the difference from `RESOLVE_NO_SYMLINKS`, which fails on the first link regardless of destination — my test's `escape` link points outside, so both flags reject it, but only `NO_SYMLINKS` returns `ELOOP`.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "openat2 vs openat in 2026: Race-Free Path Resolution for Container Runtimes",
  "description": "Measured comparison of path containment mechanisms on Linux 6.17: openat2 with RESOLVE_BENEATH blocks a symlink escape with EXDEV at 1,695 ns per open versus 1,540 ns for openat, plus RESOLVE_IN_ROOT, RESOLVE_NO_SYMLINKS, the open_how struct and why realpath prefix checks are a TOCTOU bug.",
  "datePublished": "2026-12-19",
  "dateModified": "2026-12-19",
  "author": { "@type": "Organization", "name": "OpenSwap Guide" },
  "publisher": {
    "@type": "Organization",
    "name": "OpenSwap Guide",
    "logo": { "@type": "ImageObject", "url": "https://hopkdj.github.io/openswap-guide/logo.png" }
  }
}
</script>

For the namespace plumbing that usually accompanies a container rootfs, our [mount propagation guide to rshared, rslave and Kubernetes](../2026-12-15-mount-propagation-docker-rshared-rslave-kubernetes/) explains why the bind mount underneath your dirfd can change without your process doing anything. Filesystem credentials and peer identity, the other half of sandboxing, are covered in the [UNIX socket authentication guide](../2026-12-14-unix-socket-authentication-so-peercred-scm-rights-permissions-2026/). And if your sandbox needs syscall filtering on top of path containment, start with the [seccomp profile management guide](../2026-05-10-container-seccomp-profile-management-apparmor-firejail-guide/).

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
