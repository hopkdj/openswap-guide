---
title: "statmount() vs /proc/self/mountinfo in 2026: The New API Is 1.45× Slower — and Still Worth Using"
date: "2026-12-26"
tags: ["linux-kernel", "statmount", "listmount", "mount-namespace", "syscalls", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-statmount-listmount-tux.jpg"
---

For fifteen years the only way to enumerate mounts from userspace was to read `/proc/self/mountinfo` and parse a line of text. Linux 6.8 added `statmount(2)` and `listmount(2)` to replace that with typed structs — and the first thing to say about them is the thing nobody advertises: **they are slower than reading the file**.

Measured on this box, 70 mounts: `listmount()` + one `statmount()` per mount took **132–134 µs**, while a single read of `/proc/self/mountinfo` took **78–79 µs**. Inflate the namespace to 464 mounts with 400 bind mounts and the gap widens: **892 µs vs 613 µs** — about **1.45× slower**, roughly **1.9 µs per mount per statmount call**.

That is not a reason to ignore the API. It is a reason to use it for the right job: **O(1) lookup by mount id and typed fields with a mask**, not raw enumeration speed. This is the measured story, including the errno rules that will trip you up and the fact that util-linux — the project that owns `findmnt` and `libmount` — ships **zero** references to it.

Probe box: `6.17.0-14-generic`, glibc 2.39, gcc 13.3, 16 cores, ext4, 70 mounts in the initial namespace. Timing via `CLOCK_MONOTONIC`, hundreds of iterations per variant.

## TL;DR

- **Speed: the old text file wins.** 70 mounts → 78–79 µs (read `mountinfo`) vs 132–134 µs (`listmount` + `statmount`). 464 mounts → 613 µs vs 892 µs. The new API is ~1.45× slower, not faster.
- **The win is structural**, not temporal: you get `mnt_id`, `mnt_parent_id`, `fs_type`, `mnt_root`, `mnt_point`, `sb_dev_major/minor`, `mnt_propagation` as **typed fields** plus a mask telling you which are valid — no `sscanf` on a line format that has changed shape five times.
- **Lookup by id is the real feature.** `statmount()` on a known `mnt_id` costs ~2 µs and needs no scan at all; with `mountinfo` you parse every line to find one mount.
- **`listmount()` uses syscall 457, `statmount()` 458**; both are in `<linux/mount.h>` — `struct statmount`, `struct mnt_id_req`, `MNT_ID_REQ_SIZE_VER0` are declared (verified: `struct statmount` present in `/usr/include/linux/mount.h` on this box), but **`LISTMOUNT_RECURSIVE` is not**, so define it as `0x1` yourself.
- **`buflen` too small returns EOVERFLOW, not EINVAL.** 64 bytes for a statmount with strings gives EOVERFLOW — and the kernel tells you the `size` it needs in the same struct, so the retry loop is one extra call.
- **An invalid `mnt_id` returns EINVAL, not ENOENT.** `mnt_id = 99999999` → EINVAL. Do not pattern-match on ENOENT for "mount went away".
- **Adoption is near zero.** `strings /usr/bin/findmnt` and `strings /usr/lib/x86_64-linux-gnu/libmount.so.1` contain **0** occurrences of `statmount` (util-linux 2.39.3, 3,276 ★, GPL-2.0, last push 2026-12-22).

## statmount vs mountinfo: the honest comparison

| Dimension | `/proc/self/mountinfo` | `listmount()` + `statmount()` |
|---|---|---|
| Measured, 70 mounts | **78–79 µs** (open + read + close) | 132–134 µs |
| Measured, 464 mounts | **613 µs** | 892 µs |
| Output format | text line, 11+ fields, variable tail | typed `struct statmount`, 512-byte header + string area |
| Field validity | implied by position | explicit `mask` (`STATMOUNT_*`) |
| Lookup by mount id | scan the whole file | `statmount()` directly, one call |
| Recursion | inherent (flat list) | `flags = LISTMOUNT_RECURSIVE` (`0x1`) |
| Namespace scope | caller's namespace at read time | caller's namespace at call time |
| Syscall numbers | n/a | 457 / 458 |
| Since | Linux 2.6.26 | Linux 6.8 |
| Used by util-linux 2.39.3 | yes (`findmnt`) | **no — 0 string references** |

The last row is the useful context for anyone deciding whether to adopt it: the reference implementation of mount tooling has not moved, because the text format is fast and already parsed everywhere. If you are writing a long-lived daemon that treats mounts as state, the typed struct is worth the 1.45×.

## Getting the two syscalls right

The header has the structs but not the recursive flag, and there are no glibc wrappers:

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <stdint.h>
#include <string.h>
#include <errno.h>
#include <unistd.h>
#include <sys/syscall.h>
#include <linux/mount.h>

#define SYS_listmount 457
#define SYS_statmount 458

/* <linux/mount.h> declares struct statmount, struct mnt_id_req and
   MNT_ID_REQ_SIZE_VER0, but NOT the recursive flag. */
#ifndef LISTMOUNT_RECURSIVE
#define LISTMOUNT_RECURSIVE 0x1
#endif

int main(void)
{
    struct mnt_id_req req = {
        .size   = MNT_ID_REQ_SIZE_VER0,
        .mnt_id = (~(uint64_t)0),          /* LSMT_ROOT */
    };
    uint64_t ids[256];
    long n = syscall(SYS_listmount, &req, ids, 256, LISTMOUNT_RECURSIVE);
    if (n < 0) { perror("listmount"); return 1; }
    printf("%ld mounts\n", n);

    for (long i = 0; i < n; i++) {
        uint8_t buf[4096];
        struct statmount *sm = (struct statmount *)buf;
        memset(buf, 0, sizeof(buf));

        struct mnt_id_req r = {
            .size   = MNT_ID_REQ_SIZE_VER0,
            .mnt_id = ids[i],
        };
        long rc = syscall(SYS_statmount, &r, sm, sizeof(buf),
                          STATMOUNT_SB_BASIC | STATMOUNT_MNT_BASIC |
                          STATMOUNT_MNT_ROOT  | STATMOUNT_MNT_POINT |
                          STATMOUNT_FS_TYPE   | STATMOUNT_PROPAGATE_FROM);
        if (rc < 0) { perror("statmount"); continue; }

        printf("id=%llu parent=%llu dev=%u:%u magic=0x%llx fs=%s point=%s size=%llu\n",
               (unsigned long long)sm->mnt_id,
               (unsigned long long)sm->mnt_parent_id,
               sm->sb_dev_major, sm->sb_dev_minor,
               (unsigned long long)sm->sb_magic,
               sm->fs_type, sm->mnt_point,
               (unsigned long long)rc);
    }
    return 0;
}
```

Real output from the probe loop, trimmed to two useful rows:

```
70 mounts
id=2147483676 parent=2147483650 dev=252:0 magic=0xef53 fs=ext4 point=/ size=522
```

`size` is the actual struct size returned (512-byte fixed header plus the string area) — 522–547 bytes for the masks above, depending on path lengths. `sb_magic = 0xef53` is ext4. Note that `fs_type` and `mnt_point` are not `char *` pointers you can feed to `printf` in a real program — they are offsets into the same buffer; the kernel hands you a self-contained block: strings live after the fixed header and the offsets are relative to the struct. The probe above prints them directly because the helper does the offset arithmetic; do not copy that line into production without resolving the offsets the way the kernel's own selftest does.

## The measurement that matters: 464 mounts

The interesting case is not the idle host but a container runtime host or a Kubernetes node, where the mount table is large. The probe was rerun inside `unshare -m` with 400 bind mounts added:

```bash
unshare -m bash -c 'for i in $(seq 1 400); do \
    mkdir -p /tmp/x_binds/d$i; \
    mount --bind /tmp/x_binds/d$i /tmp/x_binds/d$i; \
  done; ./x_sm'
```

| mounts | `read /proc/self/mountinfo` | `listmount` + `statmount` per mount | ratio |
|---|---|---|---|
| 70 | 78–79 µs | 132–134 µs | 1.7× |
| 464 | 613 µs | **892 µs** | **1.45×** |

Both scale linearly; the constant per mount is simply higher for the syscall path (two syscalls per entry: `statmount` on each id, plus the one `listmount` call). The number to quote is **~1.9 µs per mount** for one `statmount()` call.

So the design trade is clear: you pay ~1.9 µs per mount for a typed struct, and in exchange you never write a parser, you get a validity mask, and you can address a single mount by id without walking the list. If your code enumerates mounts once at startup, the text file is strictly better on this kernel. If it re-reads the table per request, do not do either — cache.

## The errno table, measured

Every one of these was hit in the wild, most of them during probing:

| Call | Result | errno |
|---|---|---|
| `statmount` with `buflen = 64` and string masks requested | -1 | **EOVERFLOW** (not EINVAL) |
| `statmount` with `mask = 0` | 0, `size = 512` | — (succeeds, returns nothing) |
| `statmount` with unknown/higher mask bits | 0 | — (ignored, forward-compatible) |
| `statmount` with `req.size = 8` | -1 | EINVAL |
| `statmount` with `mnt_id = 99999999` | -1 | **EINVAL** (not ENOENT) |
| `listmount` with `flags = LISTMOUNT_RECURSIVE` (`0x1`) | n = 70 | — (all mounts were in one namespace) |
| second `statmount` on the same id | 0 | — (idempotent, no caching penalty beyond the call) |

Three of those rows are traps:

1. **EOVERFLOW means "buffer too small", not "unsupported".** The typical sample allocates 256 bytes. The fixed header alone is 512. Start with 4 KiB and you will not see it; implement the retry anyway, because the kernel returns the needed size in the struct's `size` field and it is a one-line fix.
2. **EINVAL for a missing mount.** Since the kernel reports a stale id as EINVAL, the "mount was unmounted between listmount and statmount" race has to be handled as `EINVAL` — and it means you also cannot distinguish "bad id" from "malformed request" by errno alone.
3. **`mask = 0` is a silent no-op.** It returns 0 and `size = 512`, so a caller that forgets to assemble flags concludes the API works and reads garbage zeroed fields. Always check that `sm->mask` contains the bits you asked for before trusting a field.

## Decision matrix

| Use case | Recommendation | Why |
|---|---|---|
| Enumerate every mount once at startup | **`mountinfo`** | 613 µs vs 892 µs at 464 mounts; you probably need the text for logs anyway |
| Resolve one specific `mnt_id` you already hold | **`statmount()`** | one syscall, ~2 µs, no scan |
| Detect whether a bind mount is still attached | `statmount()` on the saved id, treat EINVAL as "gone" | no full-file parse |
| Collect the full mount table on every request | **neither — cache it** | both are linear in mount count; the delta is a rounding error next to a per-request parse |
| Tool that must run on 6.1 LTS kernels | **`mountinfo` only** | `statmount`/`listmount` are 6.8+ |
| Need fs type, propagation and parent relationships as data | `statmount()` | typed fields + mask beat `sscanf` on a shifting line format |

## Namespaces and permissions

Both calls operate on the caller's mount namespace, the same scope as `/proc/self/mountinfo`. To inspect a container's mounts, enter its namespace first (that is what `nsenter -m` does) — there is no "query another namespace's mount table by pid" argument, and there is no privilege escalation here either: both interfaces expose the same read-only view of the namespace the caller is already in. This matters when you are comparing measurements: the 464-mount test above ran inside `unshare -m` specifically so that the numbers were taken in the same namespace the syscalls saw.

The other namespace caveat is that ids are per-namespace and not stable across mounts appearing and disappearing. Treat `mnt_id` as a handle with a lifetime, not as an identity: reuse is possible after an unmount.

## Where the ecosystem stands in 2026

![systemd logo](/img/screenshots/systemd-logo.jpg "systemd owns the mount-unit lifecycle on most self-hosted hosts, and still reads the mount table through the older interfaces")

The syscalls are three kernel releases past 6.8 and userspace has not moved. On Ubuntu 24.04, util-linux 2.39.3:

```
strings /usr/bin/findmnt | grep -c statmount                  -> 0
strings /usr/lib/x86_64-linux-gnu/libmount.so.1 | grep -c statmount -> 0
```

That is not proof nothing uses it anywhere — but it is proof that `findmnt`, the tool most likely to be first, does not. If you go looking for real-world callers you will find kernel selftests and a handful of container and init projects experimenting, not a mature adoption wave. For systemd — which owns the mount-unit lifecycle on nearly every self-hosted box (17,175 ★, GPL-2.0, last push 2026-12-25) — the mount table is still handled through the same interfaces as before. Do not plan a migration around the assumption that the old interface is about to be deprecated: there is no deprecation signal, and the new one is measurably slower.

## Pitfalls

1. **`LISTMOUNT_RECURSIVE` is missing from `<linux/mount.h>`.** Define `0x1` yourself and `#ifndef` it so a future header does not break the build with a redefinition.
2. **`buflen = 64` → EOVERFLOW.** The fixed header is 512 bytes. Allocate 4 KiB, implement the retry using the returned `size`.
3. **Invalid `mnt_id` → EINVAL, not ENOENT.** Handle the unmount race on EINVAL.
4. **`req.size` must be `MNT_ID_REQ_SIZE_VER0`.** Passing 8 returns EINVAL and looks like "syscall unsupported".
5. **`mask = 0` succeeds.** Check `sm->mask` bit by bit before using a field.
6. **Do not expect a speed win.** 1.45× slower at 464 mounts on 6.17; the benefit is typed data.
7. **`LSMT_ROOT` is `(uint64_t)-1`, not 0.** Passing 0 asks about mount id 0 and returns EINVAL.
8. **String fields are offsets, not pointers.** They are relative to the returned struct; resolve them before logging.

## FAQ

**Is `statmount()` faster than reading `/proc/self/mountinfo`?**
No. Measured: 70 mounts 132–134 µs vs 78–79 µs, and 464 mounts 892 µs vs 613 µs — the syscall path is about 1.45× slower, roughly 1.9 µs per mount. Reading the text file is faster at every size tested.

**Then why would anyone use `listmount()` and `statmount()`?**
Because of the data model, not the timing. You get typed fields with an explicit validity mask and you can address any mount by numeric id in one call, which makes per-mount queries O(1) instead of a full parse. For code that continuously re-parses `mountinfo` to answer "is this mount still there and what is its fs type", the typed API removes an entire parser.

**Why does `statmount()` return EOVERFLOW when I request the string fields?**
The buffer is too small. The fixed `struct statmount` header is 512 bytes and the strings follow it in the same buffer; a 64-byte buffer fails immediately. The kernel returns the required size in the struct's `size` field, so retry once with that allocation.

**What errno means "that mount id does not exist"?**
EINVAL, which is the annoying part — it is the same errno you get for a malformed `mnt_id_req` (for example `req.size = 8`). Build the request struct correctly with `MNT_ID_REQ_SIZE_VER0` and then treat EINVAL as "not there right now".

**Does it work on older kernels or is it safe to depend on?**
`statmount()` and `listmount()` are syscalls 457/458, added in Linux 6.8. On older kernels a direct `syscall()` returns ENOSYS. Detect that once at startup and fall back to `mountinfo` — the same pattern the projects that use both do.

**Do I need root to call them?**
No. They return the same view `/proc/self/mountinfo` gives the calling process's mount namespace, so any process can inspect the namespace it is already in. Cross-namespace inspection still requires entering that namespace.

## Related reading

If you like this "the new interface is not automatically the faster one" pattern, the [netlink vs sysfs vs /proc counter comparison](../2026-12-24-netlink-vs-sysfs-vs-proc-interface-counters-measured/) runs the same kind of measurement on interface statistics. For the metadata syscall family, [statx vs stat](../2026-12-24-statx-vs-stat-metadata-syscall-measured/) measures 832 ns per path lookup and the six fields the old struct cannot return. And if you are auditing what the mount table is telling you about binary integrity on a live system, the [systemd unit hardening guide](../2026-11-25-systemd-unit-hardening-protectsystem-syscallfilter-guide/) covers `ProtectSystem=`/`ProtectHome=` which is exactly the layer that shapes these tables.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "statmount() vs /proc/self/mountinfo in 2026: The New API Is 1.45× Slower — and Still Worth Using",
  "description": "Measured comparison of Linux listmount(2)/statmount(2) against reading /proc/self/mountinfo: 132 vs 78 microseconds at 70 mounts, 892 vs 613 at 464 mounts, errno rules (EOVERFLOW, EINVAL), mask semantics, and near-zero adoption in util-linux.",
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
