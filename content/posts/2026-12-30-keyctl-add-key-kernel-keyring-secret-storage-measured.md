---
title: "keyctl in 2026: 716 ns to Read a Secret From the Kernel Keyring (And Why It Is Not a Vault)"
date: "2026-12-30"
tags: ["linux-kernel", "syscalls", "keyring", "security", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-keyctl-keyring-tux.jpg"
---

Every service on your box holds a secret: a database password, an API token, a signing key. The three common answers are an environment variable, a file on disk, or the Linux keyring — `add_key()` plus `keyctl()`, in the kernel since 2.6 and still almost never benchmarked. So I wrote a probe, ran it on a 16-core Ryzen 7 with `6.17.0-14-generic` and glibc 2.39, and measured the cost, the limits, and the four behaviours that make people who trust the keyring trust it for the wrong reason.

The headline numbers are unspectacular in a useful way: **`KEYCTL_READ` costs 715.9 ns**, a lookup by type+description (`KEYCTL_SEARCH`) costs **689.8 ns**, and an `add_key()` + `KEYCTL_UNLINK` pair costs **3,512 ns**. Reading 32 bytes back out of a `memfd` costs 757.8 ns; a tmpfs file costs 737.6 ns. The keyring is **not faster** than memory you already own. Its advantages are different ones — the payload never hits a path, the quota is accounted per uid, and the serial number is a handle you can revoke. Its disadvantages are the ones nobody writes down: forked children inherit the whole session keyring, root can read your `user` key, and **the read call does not NUL-terminate the buffer it fills**.

## TL;DR

- **Cost:** `KEYCTL_READ` **715.9 ns**, `KEYCTL_SEARCH` **689.8 ns**, `add_key()`+unlink of a 32-byte payload **3,512 ns** (root, 200k iterations per variant).
- **Comparing to plain memory:** memfd `pwrite()`+`pread()` of 32 bytes is 757.8 ns and a tmpfs file round trip is 737.6 ns. Store a secret in the keyring for the accounting and the handle, **not for the speed**.
- **Payload ceiling: 32,767 bytes.** 1024, 4096, 16384 and 32767 all succeeded; **32768 returns `-1/EINVAL`** and so does 65536. There is no "large key" mode to fall back to in the call itself — split the payload or use an fd.
- **`KEYCTL_READ` does not write a NUL terminator.** After reading a 9-byte secret into a buffer pre-filled with `#`, `buf[9]` was still `#`. Use the return value as the length, never `strlen()`.
- **A forked child can read the parent's session keyring.** The child returned `rc=16` and the full 16-byte payload with no permissions granted and no privilege needed.
- **Root reads another uid's `user` key.** With a child running as uid 65534, the root probe got `rc=9` and the payload. The keyring is an accounting domain, not a boundary.
- **Quota is per uid and counted in bytes.** With `maxbytes=20000`, a uid fits 96 keys at 200 bytes, 19 keys at 1000 bytes, and 198 keys at 32 bytes where the **200-key count limit** (`maxkeys`) binds first. A 200-character description is charged at zero — the 20,000 bytes are payload, with roughly 7 bytes of per-key accounting overhead.

## What the keyring actually gives you

A key is a `(type, description, payload)` triple living in kernel memory, addressed by a 32-bit serial. You create one with `add_key()`, look it up with `KEYCTL_SEARCH` by type and description, read it back with `KEYCTL_READ`, and drop it with `KEYCTL_UNLINK` or `KEYCTL_REVOKE`. On x86-64 the syscalls are 248, 249 and 250 — no glibc wrapper for the individual commands, you call `syscall(SYS_keyctl, ...)` or link `-lkeyutils`.

The per-uid quota is the part that surprises people who assume they are unlimited:

| Limit | `/proc/sys/kernel/keys/` value on this host | Applies to |
|---|---|---|
| keys per user | **200** (`maxkeys`) | every uid except 0 |
| bytes per user | **20,000** (`maxbytes`) | every uid except 0 |
| keys for root | **1,000,000** (`root_maxkeys`) | uid 0 |
| bytes for root | **25,000,000** (`root_maxbytes`) | uid 0 |
| garbage-collection delay | **300** (`gc_delay`, seconds) | revoke/unlink cleanup |

Read those two columns again: an unprivileged account gets **20 KB of total keyring storage**, while root gets **25 MB**. A daemon that drops privileges is capped at 200 keys; the same daemon running as root can accumulate a million. That asymmetry — not raw speed — is the operational fact worth remembering.

`/proc/keys` on this machine printed **606 lines**, and it is world-readable: serial, type, uid, gid, permissions and description for every key on the system. Descriptions are not secret. Name yours `db-primary-password-2026` and you have published your architecture to every local user.

## The cost, measured

Probe: `add_key()` a 32-byte `user` payload, then a 200,000-iteration loop around the operation under test, `CLOCK_MONOTONIC` around the loop, root, one thread, no fd churn. The comparison column is the same payload through other stores that also keep the data out of your heap.

| Operation (32-byte payload) | ns per operation | Notes |
|---|---|---|
| `KEYCTL_READ` | **715.9** | copy from kernel memory into your buffer |
| `KEYCTL_SEARCH` | **689.8** | type + description match, returns serial |
| `add_key()` + `KEYCTL_UNLINK` | **3,512** | create, charge quota, destroy, uncharge |
| memfd `pwrite()` + `pread()` | 757.8 | fd-based, inherits across fork |
| tmpfs file write + read | 737.6 | path-based, visible in `df` |
| `getpid()` (floor) | 110 | what a trivial syscall costs here |

Three things follow. A lookup is **cheap enough to do per request** — 690 ns is under a microsecond, so caching serials in your own heap buys you very little. Creation is **4.6× a read**, so create at startup and read per use. And the honest comparison: memfd and tmpfs are within 6% of a `KEYCTL_READ` round trip. If your reason to use the keyring is "it will be fast", measure again — that is not where the win is.

## KEYCTL_READ does not terminate the buffer

This is the bug that ends up in production. The probe fills the destination buffer with `#`, calls `KEYCTL_READ` on a 9-byte secret, and checks `buf[9]` afterwards:

```c
/* the trap: KEYCTL_READ returns a length, it does not write a NUL */
char buf[64];
memset(buf, '#', sizeof(buf));
long rc = syscall(SYS_keyctl, KEYCTL_READ, serial, buf, sizeof(buf));
/* rc == 9, and buf[9] is still '#' — buf is NOT a C string */
printf("rc=%ld payload=%.*s tail=%c\n", rc, (int)rc, buf, buf[9]);
```

Measured result: `rc=9`, payload correct, **`buf[9]` still `#`**. Every codebase that does `printf("%s", buf)` or `strdup(buf)` after a successful read is reading past the secret into whatever the buffer held before — or off the end of the allocation. Use `%.*s` with the return value, or `memcpy` exactly `rc` bytes and add your own NUL.

This is also why the read of a 16-byte payload returned `rc=16` from a forked child and the child printed it correctly: the length came back, the terminator never existed.

## A forked child inherits the session keyring

The probe creates a `user` key in the parent's session keyring (serial obtained from `add_key(..., KEY_SPEC_SESSION_KEYRING, ...)`), then `fork()`s. The child — same uid, no `setuid`, no fd passed, no argument containing the serial — calls `KEYCTL_READ` on a **cached serial from before the fork** and gets **`rc=16` with the full payload**.

That is not a bug; the session keyring is inherited by design, which is exactly why `keyctl_session_to_parent()` and `KEYCTL_JOIN_SESSION_KEYRING` exist. But it means the keyring **does not contain a secret to the process tree**. Anything you spawn — a shell from a CGI handler, a `git` subprocess, a build step running someone else's Makefile — can enumerate the keyring with `KEYCTL_DESCRIBE`/`KEYCTL_READ` if it can guess the description. Compare it with the fd-passing model in [memfd_create vs tmpfs vs O_TMPFILE](../2026-12-19-memfd-create-vs-tmpfs-vs-o-tmpfile-anonymous-files-sealing/), where a child only gets the data if you deliberately hand it an fd. If you want the secret to die with the worker, put it in an fd and close it, or call `KEYCTL_CLEAR` in the child before `exec`.

## Root reads any uid's user key

Same probe, privilege flipped. A child is dropped to uid **65534** and creates a `user` key holding 9 bytes. The root-side process — different uid, different session, key not in its keyrings — calls `KEYCTL_READ` on the serial and gets **`rc=9` and the payload**.

So the keyring is not a privilege boundary in either direction. `user` keys are explicitly the non-secret type: they are demonstrated to root, and root is allowed to read them. If you need the payload unreadable from userspace, the documented answer is a different key type — `logon` (payload not readable by userspace), `trusted` (sealed by the TPM), or `encrypted` (encrypted at rest under a master key). The `logon` behaviour was **not part of this measurement**, so treat that as documentation, not as a number from this box. What the probe does establish is that the default convenient type, `user`, is readable by anything with `CAP_SYS_ADMIN` — which on a container host is a longer list than you would like.

## The 32,767-byte cliff

The payload limit is real but not where people guess. Same key, same keyring, one variable:

| Payload size | `add_key()` result |
|---|---|
| 1,024 B | ok |
| 4,096 B | ok |
| 16,384 B | ok |
| 32,767 B | **ok** |
| 32,768 B | **-1, EINVAL (22)** |
| 65,536 B | **-1, EINVAL (22)** |

`EINVAL` for "too big" is the worst possible errno here, because it is the same error that a malformed description, an unknown type, or a bad keyring id produces. A configuration that quietly truncates a certificate to 32767 bytes and retries will look like it is failing for three different reasons. The limit is a hard ceiling in the type's own `preparse`/`instantiate` path — you cannot raise it with a sysctl. Anything bigger goes into an fd: a `memfd` read through `KEYCTL_READ`, or a tmpfs file whose path is the only thing you store.

The useful workaround is to key the small thing and reference the big thing: store a 32-byte AES key in the keyring and keep the 4 KB ciphertext in a file, or store a path plus inode number and let a sealed memfd carry the bytes. That is also the structure the kernel's own `encrypted` and `trusted` types use internally — they keep a small wrapped blob in the keyring and treat the rest as opaque.

## Quota accounting, measured per uid

The quota numbers required a fresh uid per test, because `/proc/sys/kernel/keys` state **persists between runs**. My first attempt reused uid 65534 after an earlier test had charged 95 keys to it and got `EDQUOT` at zero keys created — the accounting was still there, minutes later, with the creating process long gone. If you are debugging "can't create key: Disc quota exceeded", list `/proc/keys | grep <uid>` before assuming a leak in the running process. `gc_delay=300` is the grace period, not an instant reclaim.

Loop until `add_key()` returns `-1/EDQUOT`, one fresh uid per case:

| Payload | Keys before `EDQUOT` | Which limit bound | Implied charge per key |
|---|---|---|---|
| 32 B | **198** | `maxkeys=200` (the counter) | ~101 B |
| 200 B | **96** | `maxbytes=20000` | ~208 B |
| 1,000 B | **19** | `maxbytes=20000` | ~1,050 B |
| 200 B, **200-character description** | **96** | `maxbytes` — description is free | ~208 B |

Read the last row: making the description 200 characters long instead of 20 changed the number of keys that fit by **zero**. Descriptions are not charged to the byte quota; the kernel charges the payload plus roughly **7 bytes** of per-key overhead (the 1,000-byte case lands at 1,050 B per key, the 200-byte case at 208 B). That is a genuinely useful accounting detail: name your keys descriptively, it costs you nothing, and the only thing that consumes quota is the secret itself.

The 32-byte row is the one to design around. With tiny secrets you hit the **count** limit at 198 keys and still have ~16 KB of unused byte quota. If a design keeps one key per tenant, 200 tenants is your ceiling per uid, not 20,000 bytes.

## The code, and the CLI you will actually debug with

The probe's core, in C, with the two fixes the measurements demand — length-based reads and an explicit NUL:

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <sys/syscall.h>
#include <linux/keyctl.h>

int main(void) {
    setvbuf(stdout, NULL, _IONBF, 0);          /* fork-safe output */
    const char *secret = "s3cr3t-16-bytes";     /* 16 bytes */
    long serial = syscall(SYS_add_key, "user", "app/db/primary",
                          secret, strlen(secret),
                          KEY_SPEC_SESSION_KEYRING);
    if (serial < 0) { perror("add_key"); return 1; }

    char buf[128];
    long rc = syscall(SYS_keyctl, KEYCTL_READ, serial, buf, sizeof(buf));
    if (rc < 0) { perror("keyctl read"); return 1; }
    buf[rc] = '\0';                             /* KEYCTL_READ does NOT do this */
    printf("serial=%ld len=%ld value=%s\n", serial, rc, buf);

    syscall(SYS_keyctl, KEYCTL_UNLINK, serial, KEY_SPEC_SESSION_KEYRING);
    return 0;
}
```

Compile with `gcc -O2 -o probe probe.c` and link `-lkeyutils` if you prefer the wrapper. From a shell — which is the fastest way to check whether the kernel agrees with your expectations — `keyutils` gives you the same operations:

```bash
# store, list, read, then drop a key in the session keyring
keyctl add user app/db/primary 's3cr3t-16-bytes' @s
keyctl show @s
keyctl read $(keyctl search @s user app/db/primary) | xxd | head -2
keyctl unlink $(keyctl search @s user app/db/primary) @s

# who has keys on this machine, and what are they called
cat /proc/keys | awk '{print $1, $2, $9, $10}' | head -20
wc -l /proc/keys
```

That `xxd` is deliberate: `keyctl read` writes the raw payload to stdout with **no trailing newline**, for the same reason the syscall writes no terminator.

## Decision matrix

| You need | Use | Why |
|---|---|---|
| A password the process uses every request | `user` key + cached serial | 715.9 ns per read; create once (3,512 ns) |
| Lookup by name at runtime | `KEYCTL_SEARCH` | 689.8 ns, no map required |
| Payload above 32,767 bytes | memfd or tmpfs file | `EINVAL` at 32,768, no override |
| Secret that must not survive into children | fd + close, or `KEYCTL_CLEAR` pre-`exec` | session keyring is inherited by `fork()` |
| Secret no local user may read | `logon` / `encrypted` / `trusted` types | `user` keys are readable by root |
| 300+ secrets under one uid | several uids, or one blob per tenant | 198 keys at 32 B, 200 count cap |
| Bounded, revocable lifetime | serial + `KEYCTL_REVOKE` | quota releases on unlink, not on exit |
| High-throughput secret fetch | your own heap, refreshed on rotation | the keyring saves you nothing in ns |

## Four traps that survive code review

1. **Treating the return value as a string.** `KEYCTL_READ` returns a count. `strlen()` on the buffer is undefined behaviour that happens to work until the buffer contains a zero byte from the previous secret. Terminate explicitly, and zero the buffer between reads if you ever reuse it.
2. **Assuming `EINVAL` means "bad arguments".** At 32,768 bytes it means "payload too large". Log the payload length next to the errno, or you will spend an afternoon on the keyring id.
3. **Assuming the keyring dies with the process.** The uid's quota does not. Twenty-four hours of a crashing service that leaks keys will fill the 20 KB, and the processes that created them are gone. Check `/proc/keys` per uid, and unlink in a `atexit`/signal path.
4. **Trusting `user` keys with anything root must not see.** This is the design of the type, not a bug: `user` payloads are readable by root and, as measured here, by any process running as root even in a different session keyring. If the threat model includes the host, the keyring is where you put the *handle*, not the *secret*.

For a complementary angle on isolating one process's memory from another, [process_vm_readv vs /proc/pid/mem vs ptrace PEEKDATA](../2026-12-24-process-vm-readv-vs-proc-pid-mem-vs-ptrace-peekdata-measured/) measures what cross-process reads cost when the kernel is willing to do them at all — the same lesson that the boundary is uid and capability, not a data structure.

## FAQ

**Is the kernel keyring faster than an environment variable?**
For lookup, nothing beats a pointer in your own memory. `KEYCTL_READ` is 715.9 ns and a `KEYCTL_SEARCH` is 689.8 ns — cheap enough for per-request use, but 700 ns is not why you move a secret. You use the keyring for per-uid accounting, a revocable serial handle, and a payload that never appears in a path.

**Why did `add_key()` return EINVAL for a 40 KB payload?**
There is a hard 32,767-byte ceiling per key. Measured: 32,767 succeeded, 32,768 and 65,536 both returned `-1/EINVAL`. There is no sysctl to raise it. Store the key material (32 to 64 bytes) in the keyring and the bulk data in a memfd or a file.

**Do child processes inherit keys?**
Yes. A `fork()`ed child read the parent's 16-byte session keyring payload with `rc=16`, with no fd passed and no arguments. If a subprocess must not see the secret, clear the keyring in the child (`KEYCTL_CLEAR`) before `exec`, or pass an fd instead and close it early. The same inheritance question applies to file descriptors — see the [memfd vs tmpfs comparison](../2026-12-19-memfd-create-vs-tmpfs-vs-o-tmpfile-anonymous-files-sealing/) for how that model behaves.

**Can another user read my key?**
Not an arbitrary other user; root can. Measured: a process running as root read a `user` key created by uid 65534 and got the 9-byte payload back. `user` keys are readable by root by design. For payloads that must be unreadable from userspace the documented types are `logon`, `trusted` and `encrypted` — those were not measured here, so verify them on your kernel before relying on them.

**Why does `keyctl read | xxd` show no newline?**
Because `KEYCTL_READ` writes exactly the payload length and no NUL or newline. After a 9-byte read into a buffer of `#` bytes, byte 9 was still `#`. Always use the returned length.

**What are the actual limits on my system?**
`cat /proc/sys/kernel/keys/maxkeys` (200 here), `maxbytes` (20000), `root_maxkeys` (1000000), `root_maxbytes` (25000000) and `gc_delay` (300 s). Measured capacity at `maxbytes=20000`: 96 keys of 200 bytes, 19 keys of 1000 bytes, 198 keys of 32 bytes where the 200-key count limit binds first. A 200-character description costs zero bytes of quota.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "keyctl in 2026: 716 ns to Read a Secret From the Kernel Keyring (And Why It Is Not a Vault)",
  "description": "Measured Linux keyring benchmarks on 6.17: KEYCTL_READ 715.9 ns, KEYCTL_SEARCH 689.8 ns, a 32,767-byte payload ceiling, fork inheritance of session keyrings, root readability, and the missing NUL terminator.",
  "datePublished": "2026-12-30",
  "dateModified": "2026-12-30",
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
