---
title: "fanotify vs inotify in 2026: The Real Cost of On-Access File Policy (Measured)"
date: "2026-12-22"
tags: ["fanotify", "inotify", "linux-kernel", "security", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-fanotify-permission-events-tux.jpg"
---

An on-access file scanner has to make a decision every time *anything* opens a file: allow or deny. That decision is not free, and the price is paid by every process on the box. Measured on a 16-core host running kernel `6.17.0-14-generic`: a plain `open()+close()` costs **1,590 ns**; the same open with an `inotify` watch armed costs **2,350 ns**; the same open with a `fanotify` permission event that the supervisor *allows* costs **5,681–5,933 ns** — a **3.3–3.6× multiplier**, ~4 µs added to every single open.

That 3.6× is the entry fee for the only thing inotify cannot do: saying "no". If you are designing an application allow-listing daemon, a malware on-access scanner or a file-access policy engine, this article gives you the real numbers, the exact ioctl sequence, and the five traps that turn a working prototype into a hung filesystem.

## TL;DR

- **Need to *block* an open or an exec?** `fanotify` permission events (`FAN_OPEN_PERM`, `FAN_OPEN_EXEC_PERM`) are the only game in town. Budget **~4 µs per open** — and remember the answer you send back is what the kernel enforces.
- **Just need to know what changed?** Use `inotify`. It adds **+552 ns** to an open and never blocks the opener, but it also cannot stop anything.
- **The denial errno is `EPERM`, not `EACCES`.** Measured: `open()` returned `-1` with errno `1`, even though lots of documentation says EACCES.
- **Mark the smallest directory you can.** A permission-event mark on `/` intercepts your own supervisor's reads and can deadlock the machine.
- **If your policy is static**, don't run a daemon at all — a static seccomp filter costs ~25 ns (see the [seccomp_unotify vs ptrace numbers](../2026-12-22-seccomp-unotify-vs-ptrace-syscall-interception-measured/)).

## What each mechanism actually costs

Measured with a 1,000-iteration loop of `open("/tmp2/x_fan_target.txt", O_RDONLY)` + `close()` on the same host. Three runs of the baseline are reported because the spread is real.

| Setup | open+close | Added cost | Can deny | Requires privilege | Scope |
|---|---|---|---|---|---|
| No watcher (baseline) | **1,590 / 1,627 / 1,802 ns** | — | — | — | — |
| `inotify` `IN_OPEN\|IN_ACCESS`, nobody reading the queue | **2,350–2,354 ns** | **+552 … +760 ns** | no | no | directory or inode |
| `fanotify` `FAN_OPEN_PERM`, supervisor replies `FAN_ALLOW` | **5,681–5,933 ns** | **+4,091 … +4,131 ns** | **yes** | `CAP_SYS_ADMIN` for permission events | mount, filesystem or inode |
| `fanotify` `FAN_OPEN_PERM`, supervisor replies `FAN_DENY` | open() fails, errno **1 (EPERM)** | n/a | yes | `CAP_SYS_ADMIN` | mount, filesystem or inode |
| `dnotify` (legacy, kernel 2.4 era) | not measured | — | no | no | per open file descriptor, signal-based |

The permission-event figure is not a single number but a band, because a 1,000-open run does 2,000 extra context switches that the scheduler is free to stretch. The important part is the floor: **you cannot get below ~4 µs per intercepted open**, because that is the cost of the two kernel-to-userspace handups (`NOTIF_RECV`, `NOTIF_SEND`) that make the decision possible at all.

## Decision matrix

| Use case | Pick | Reason |
|---|---|---|
| Application allow-listing (block unapproved binaries at exec) | `fanotify` + `FAN_OPEN_EXEC_PERM` | The kernel waits for your verdict; this is what fapolicyd uses |
| Malware on-access scanning | `fanotify` permission events | Only mechanism with a pre-execution hook |
| Watch a project tree for rebuilds | `inotify` | 8× cheaper and no daemon in the critical path |
| Watch 100,000 directories for changes | `inotify` with a shared watcher | 4 µs per event would saturate a busy filesystem |
| Log every open for audit (no enforcement) | `fanotify` without `_PERM` or `inotify` | Both are notification-only then; inotify is cheaper |
| Blocking a single binary's exec on a dev box | Static seccomp filter | ~25 ns, no supervisor process to keep alive |

## Permission events: the four-step handshake

Permission events need `FAN_CLASS_PRE_CONTENT` (or `FAN_CLASS_CONTENT`) — a `FAN_CLASS_NOTIF` group can receive events but is not allowed to answer them. The measured sequence:

```c
int ffd = fanotify_init(FAN_CLASS_PRE_CONTENT | FAN_CLOEXEC | FAN_NONBLOCK,
                        O_RDONLY | O_LARGEFILE);
fanotify_mark(ffd, FAN_MARK_ADD | FAN_MARK_MOUNT,
              FAN_OPEN_PERM, AT_FDCWD, "/tmp2");

/* supervisor loop */
struct fanotify_event_metadata md;
while (read(ffd, &md, sizeof md) == (ssize_t)sizeof md) {
    struct fanotify_response resp = { .fd = md.fd, .response = FAN_ALLOW };
    write(ffd, &resp, sizeof resp);
    close(md.fd);            /* the fd is yours to inspect first */
}
```

The event struct is 24 bytes and the response is 8; the opener's own fd is handed to you in `md.fd`, so the supervisor can `fstat()`, hash or read the file *before* answering. That is the whole design: the memory of the decision is yours, the latency is the openter's problem.

Measured with 1,000 opens: **1,000 of 1,000 events handled, 5,681–5,933 ns per open**, metadata `vers=3, metadata_len=24, event_len=24, mask=0x10000` (`FAN_OPEN_PERM`), `FAN_ACCESS_PERM=0x20000`, `FAN_DENY=0x2`.

Then the denial path, which is the part people get wrong:

```c
struct fanotify_response deny = { .fd = md.fd, .response = FAN_DENY };
write(ffd, &deny, sizeof deny);
/* the opener now sees: open() = -1, errno = 1 (EPERM) */
```

Measured output from the child process: `open rc=-1 errno=1 (Operation not permitted)`. Not `EACCES` (13). If your policy layer translates errno values into user-facing messages, check for EPERM first.

## inotify is cheap — and that is its only trick

```c
int ifd = inotify_init1(IN_CLOEXEC | IN_NONBLOCK);
int wd  = inotify_add_watch(ifd, "/tmp2", IN_OPEN | IN_ACCESS);
```

Same 1,000 opens with the watch armed: **2,350 ns, +552 to +760 ns over baseline** — and that was with *nobody draining the queue*. The events piled up and were fetched with a single 64 KiB `read()` afterwards. inotify is fire-and-forget, so the cost you pay is kernel-side event allocation, not a round trip, and a slow reader degrades into dropped events rather than a stalled filesystem.

Dropped events are a real limit, not a theoretical one. On this host, `/proc/sys/fs/inotify/max_queued_events` is **16,384** and `max_user_watches` is **65,536** — and fanotify's own `max_queued_events` is also 16,384. A busy build directory that produces 20,000 opens in a burst will overflow the queue and you will never see the tail. The classic fix (a second notification-only watcher, or `fanotify`'s `FAN_UNLIMITED_QUEUE` flag) is worth knowing before you scale up.

`dnotify`, the 2.4-era predecessor, is not in the table for a reason: it attached a watch to *file descriptors*, delivered `SIGIO`, and had to be re-armed. inotify replaced it in 2.6.13 and nothing in 2026 should be built on it.

## What ships this in 2026

| Project | Stars | License | Last push | Role |
|---|---|---|---|---|
| [fapolicyd](https://github.com/linux-application-whitelisting/fapolicyd) | 252 | GPL-3.0 | 2026-12-17 | The file access policy daemon: fanotify `FAN_OPEN_EXEC_PERM` allow-listing |
| [watchman](https://github.com/facebook/watchman) | 13,789 | MIT | 2026-12-22 | Large-scale file change watcher (inotify on Linux) |
| [inotify-tools](https://github.com/inotify-tools/inotify-tools) | 3,440 | GPL-2.0 | 2026-12-17 | `inotifywait` / `inotifywatch` CLI wrappers |
| [bubblewrap](https://github.com/containers/bubblewrap) | 9,983 | Other | 2026-11-25 | Namespace sandbox; seccomp filters, no file-event supervisor |

Two facts from fapolicyd's own README are worth more than any blog post:

- It states **"kernel >= 4.20"** as a hard requirement, specifically for `FAN_OPEN_EXEC_PERM` (0x00040000 in `/usr/include/linux/fanotify.h`). If you need to block exec rather than open, that is your floor.
- Since **v1.3.8** it ships an `ignore_mounts` option, described as removing "selected mount points from fanotify monitoring to reduce overhead on very busy filesystems (for example, cache or logging partitions)". The README is explicit that this "improves performance **at the cost of visibility**". A permission-event daemon on a busy host is a latency problem first and a policy problem second.

Its audit trail is also fanotify-native: `ausearch --start today -m fanotify --raw | aureport --file --summary` reads the kernel audit records your supervisor generates.

## Pitfalls that will bite you

1. **Never mark `/`.** Any open under the marked mount — including your own supervisor's reads of config and policy files — generates an event. A supervisor that reads a file inside its own mark deadlocks instantly. Mark the smallest tree that matters, and use `FAN_MARK_IGNORE` (0x00000400, kernel 5.18+) or `FAN_MARK_IGNORED_MASK` to keep your own accesses out.
2. **`FAN_CLASS_NOTIF` cannot answer.** If `fanotify_init()` is called with the wrong class, you receive events and any `write()` of a `fanotify_response` fails — the opener is not waiting for you.
3. **The errno is EPERM.** `FAN_DENY` produces `EPERM` (1), measured. Docs that say EACCES are wrong for this path.
4. **Choose the mark type deliberately.** `FAN_MARK_MOUNT` (what the probe used) covers the mount point's subtree, `FAN_MARK_FILESYSTEM` (0x00000100) covers the whole filesystem, and an inode mark covers one object. Wider marks cost more because they catch more events.
5. **Watch the queue, not the CPU.** 16,384 queued events is the default for both inotify and fanotify on this host. Overflow means silent gaps in your audit trail.
6. **`O_NONBLOCK` plus a blocking supervisor is fine — a blocking read with a lagging supervisor is not.** In the probe, `FAN_NONBLOCK` stopped the reader from hanging when the queue emptied; if you block in `read()` you need a timeout thread anyway, because the opener is stuck for as long as you are.

For the path-resolution side of the same problem — what the kernel is actually resolving before your mark fires — see the [openat2 vs openat benchmark](../2026-12-19-openat2-vs-openat-resolve-beneath-path-resolution/). If you are pairing a fanotify daemon with other containment primitives, the [sandboxing frameworks comparison](../2026-05-24-self-hosted-linux-sandboxing-frameworks-landlock-seccomp-bubblewrap-guide/) covers Landlock and bubblewrap, and the [container seccomp profile guide](../2026-05-10-container-seccomp-profile-management-apparmor-firejail-guide/) covers the static-filter alternative for exec denial.

## FAQ

**Is fanotify faster or slower than inotify?**
Slower per event: measured **5,681–5,933 ns** per open with a permission event that the supervisor allows, versus **2,350 ns** with an inotify watch armed and nobody reading the queue. The 3.3–3.6× difference buys you the ability to block the operation.

**Does fanotify require root?**
Permission events (`FAN_CLASS_PRE_CONTENT`/`FAN_CLASS_CONTENT` with `FAN_OPEN_PERM`) require `CAP_SYS_ADMIN`; notification-only groups do not. That is why fapolicyd runs as a system service and inotify-based watchers can run as any user.

**What errno does a denied open return?**
`EPERM` (1). Measured directly: `open()` returned `-1` with `errno=1` after the supervisor replied `FAN_DENY` (0x2).

**Can fanotify block exec as well as open?**
Yes — `FAN_OPEN_EXEC_PERM` (0x00040000), which requires kernel 4.20 or newer. fapolicyd lists that kernel version as its minimum requirement for exactly this reason.

**Why would a permission-event daemon hang my server?**
Because every intercepted open waits for your answer. If the supervisor is slow, swapped out, or reading a file inside its own mark, the opener waits indefinitely — there is no built-in timeout. Keep the policy path in memory and mark only the trees you need.

**Can I get the same effect without any daemon?**
For fixed rules, yes: a static seccomp-BPF filter (or a Landlock ruleset) enforces allow/deny in-kernel at tens of nanoseconds per syscall. You lose the ability to inspect file contents or consult a dynamic policy.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "fanotify vs inotify in 2026: The Real Cost of On-Access File Policy (Measured)",
  "description": "Measured on kernel 6.17: a fanotify FAN_OPEN_PERM event costs 5,681-5,933 ns per open (3.3-3.6x baseline), inotify adds 552-760 ns, FAN_DENY returns EPERM. Code, pitfalls and who ships it.",
  "datePublished": "2026-12-22",
  "dateModified": "2026-12-22",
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
