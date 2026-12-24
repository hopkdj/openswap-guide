---
title: "statx vs stat in 2026: 832 ns Per Path Lookup, 329 ns Per fd, and the Six Fields stat() Can't Return"
date: "2026-12-24"
tags: ["linux-kernel", "statx", "filesystem", "syscalls", "benchmarks", "coreutils"]
draft: false
cover: "/img/screenshots/linux-statx-metadata-tux.jpg"
---

The metadata syscall is the cheapest thing your program calls, right up until it isn't. One `stat()` on a warm ext4 page cache costs **832 ns**; run it 2,000 times across a directory and it is **6.4× slower per entry** than reading the directory itself. And because the classic `stat()` struct was frozen in 1990, six of the fields modern tooling depends on — birth time, mount id, direct-I/O alignment, attribute flags, per-mount device ids, a subsize timestamp — exist **only** in `statx()`.

I benchmarked the whole family on a 16-core box running `6.17.0-14-generic`, glibc 2.39, gcc 13.3, ext4 with 4 KiB blocks: 200,000 calls per variant, plus a 2,000-entry directory walk. Here is what the numbers say and where each API is the right answer.

## TL;DR

- **The wrapper does not matter, the path walk does:** `stat()` 832 ns, `lstat()` 837 ns, `fstatat(AT_FDCWD)` 821 ns, `statx(STATX_BASIC_STATS)` 816 ns. `fstat()` on an already-open fd is **329 ns** — 2.5× cheaper because there is no name lookup.
- **`statx` is the only way to get `btime`, `stx_mnt_id` and DIO alignment.** The probe returned `btime valid = 1` and `mnt_id = 32` on plain ext4; `struct stat` has a field for none of them.
- **`AT_STATX_DONT_SYNC` changed nothing locally** (805 vs 808 ns) — on a local filesystem there is nothing to sync. On NFS it is the difference between a cached answer and a server round trip, which is why GNU `stat` exposes it as `--cached=always`.
- **Per-entry cost dominates:** `getdents64` alone over 2,000 entries was **225 ns/entry**; adding a `statx()` for each name turned it into **1,435 ns/entry**. Read `d_type` from the dirent first and skip the syscall for files you don't need.
- **`STATX_DIOALIGN` reported 0 on this ext4** — the field exists since Linux 5.19 but not every filesystem fills it. Never assume alignment guarantees you did not read out of `stx_mask`.
- **The mask tells you which fields are real.** `statx()` returned `stx_mask = 0x1fff`: everything up to and including `STATX_BTIME` was filled, and the caller must check `stx_mask & STATX_BTIME` before trusting a timestamp.

## The five metadata calls, measured

Same file, same page cache, 200,000 calls each, `CLOCK_MONOTONIC`:

| Call | What it does | Measured |
|---|---|---|
| `stat(path, &st)` | path walk, follows symlinks | **832 ns** |
| `lstat(path, &st)` | path walk, does not follow | **837 ns** |
| `fstatat(AT_FDCWD, path, &st, 0)` | path walk, symlink behaviour via flags | **821 ns** |
| `statx(AT_FDCWD, path, 0, BASIC_STATS, &sx)` | path walk, explicit mask | **816 ns** |
| `statx(..., STATX_ALL, ...)` | path walk, all 12 field groups | **808 ns** |
| `statx(..., AT_STATX_DONT_SYNC, ...)` | local cache only | **805 ns** |
| `fstat(fd, &st)` | no name lookup | **329 ns** |

Two conclusions, both of which contradict the usual advice to "just use the fastest one":

1. **The syscall choice is a rounding error; the path walk is the cost.** `stat`, `lstat`, `fstatat` and `statx` land within 4% of each other, and asking for all twelve field groups instead of the basic set costs *nothing* (808 ns vs 816 ns — the fields come from the same inode read). Choose by semantics, not nanoseconds.
2. **If you already hold an fd, use it.** `fstat()` skips the VFS path walk entirely and runs at 2.5× the speed. Any loop that `stat()`s a file it just opened is paying twice for the lookup it already did.

## statx output, field by field

The probe asked for `STATX_ALL` on a 5-byte file created seconds earlier:

```
ino=104333799 size=5 mode=100644 nlink=1 uid=0 gid=0 blksize=4096
atime=1798113722.256239250 mtime=1798113722.256239250 ctime=1798113722.256239250 btime=1798113722.256239250
rdev=0:0 dio_mem_align=0 dio_offset_align=0
attributes=0x0  (btime valid=1, mnt_id=32)
mask=0x1fff
```

Worth knowing about each of these:

- **`stx_mask = 0x1fff`** is the returned-mask, not the requested mask. It reports which groups the filesystem actually filled. `STATX_BTIME` is 0x800 and it is set here, so `btime` is real.
- **`btime`** is creation time. On ext4 it comes from the inode's `crtime` field; on filesystems without it (tmpfs, older NFS, some FUSE backends) the bit is absent and reading the field gives you 0.
- **`stx_mnt_id`** identifies the mount the file came from. This is what lets an `ls` or a backup tool detect that two paths are on the same underlying filesystem without parsing `/proc/self/mountinfo` — the reason `find -mount`-style logic can be done with one syscall.
- **`stx_dio_mem_align` / `stx_dio_offset_align`** are the buffer and offset alignment required for `O_DIRECT` I/O. Both were **0** on this ext4, meaning the filesystem does not report them; do not treat 0 as "any alignment is fine".
- **`stx_attributes`** carries flags like `STATX_ATTR_IMMUTABLE`, `STATX_ATTR_NODUMP`, `STATX_ATTR_ENCRYPTED`, `STATX_ATTR_VERITY`, `STATX_ATTR_DAX`. Reading this is cheaper than an `ioctl(FS_IOC_GETFLAGS)`.

## The 6.4× directory walk

This is the number that matters for real tools (backup indexers, `du` clones, file search). Two passes over the same 2,000-file directory:

```
getdents64 2000 entries: 450796 ns total, 225 ns/entry (2002 entries)
dirent + statx per entry: 2872024 ns total, 1435 ns/entry (2002 files)
```

The first pass reads the whole directory in **one** `getdents64` syscall into a 64 KiB buffer and walks the records in user space — that is 225 ns per entry, and it includes the entry names. The second pass pays a full path lookup for each name, reconstructing a string with `snprintf` and asking the kernel for an inode it had already handed you.

The practical rules that follow:

- **Use `d_type` from `struct linux_dirent64`** (constants `DT_REG`, `DT_DIR`, `DT_LNK`; `DT_UNKNOWN` on some filesystems). If you only need "is this a regular file", the answer is already in the buffer.
- **If you must stat, use `fstatat(dirfd, name, &st, 0)`** with the directory's fd, not a rebuilt path string. It avoids re-walking the parent directories, and combined with `AT_SYMLINK_NOFOLLOW` it gives you exactly what `lstat` would.
- **Skip `stat` for entries you are going to ignore.** `du` needs sizes, so it pays; `grep -r` for filenames does not, and it should not be paying 1,435 ns for them.

If you want to see where those inode reads actually come from, the [page cache inspection guide](../2026-05-23-linux-page-cache-inspection-pcstat-vmtouch-fincore-guide/) covers `pcstat`, `vmtouch` and `fincore` — the same page-cache pressure that makes these numbers hold for a warm file and fall over for a cold one. Sparse files are the other side of `st_size`: [hole punching and du vs ls](../2026-12-14-sparse-files-hole-punching-du-vs-ls-backup-2026/) shows why the size `statx` returns is the apparent size, not the blocks on disk.

## statx in the wild: GNU `stat --cached=`

The GNU coreutils implementation is the clearest example of why the `AT_STATX_*` flags exist. In `src/stat.c` the tool defines:

```c
enum cached_mode
{
    cached_default,
    cached_never,
    cached_always
};

/* Ask statx to avoid syncing? */
static bool dont_sync;
/* Ask statx to force sync? */
static bool force_sync;
```

and maps its `--cached=MODE` option straight onto the two flags:

```c
case cached_never:
    force_sync = true;
    dont_sync = false;
    break;
case cached_always:
    force_sync = false;
    dont_sync = true;
```

The help text makes the intent explicit: `always` uses cached attributes if available, `never` forces revalidation. On a local ext4 both behave identically — which is exactly what my measurement showed (805 ns vs 808 ns). On NFS, `--cached=always` is how you avoid a `GETATTR` round trip per file when scanning a directory of 100,000 entries, and `--cached=never` is how you avoid trusting a stale cache during a deploy check. The same build also guards the whole path behind `HAVE_STATX && defined STATX_INO`, because the binary may run on a kernel older than 4.11.

## Traps that cost people real deployments

1. **Reading fields the mask says are empty.** `statx` zeroes the `struct statx`, so a missing `btime` looks like "created at epoch 0". Always test `stx_mask & STATX_BTIME` (or `& STATX_SIZE`, and so on) rather than assuming success from a 0 return code.
2. **Old seccomp profiles.** `statx` is syscall 332 on x86-64. Container runtimes whose default seccomp allowlist predates it will return **EPERM** for the syscall even though the kernel supports it; glibc's `statx()` wrapper then falls back to `stat()`/`fstat()`, and your program silently loses `btime` while working fine on the host. If `stat -c %w` prints `-` inside a container and a date outside, check the seccomp profile before the filesystem.
3. **`AT_EMPTY_PATH` requires `CAP_DAC_READ_SEARCH`.** Using `statx(fd, "", AT_EMPTY_PATH, ...)` to get metadata for an fd opened with `O_PATH` works only if you hold that capability, otherwise you get `EPERM`. `fstat()` on a normally opened fd has no such requirement.
4. **`AT_STATX_FORCE_SYNC` is not free.** It is a no-op locally but turns into a real round trip on network filesystems, which is the point — never leave it on in a hot loop by accident.
5. **Symlink semantics changed with the flag, not the function.** `fstatat(..., AT_SYMLINK_NOFOLLOW)` and `statx(..., AT_SYMLINK_NOFOLLOW, ...)` are the modern equivalent of `lstat`; `stat()` has no such parameter, so a loop that wants "do not follow" must switch calls entirely.
6. **`stx_blksize` is a hint, not a limit.** It was 4096 here. Treating it as a maximum I/O size is a common bug; `stx_dio_offset_align` and the block device's own limits are the place to look for alignment constraints.

For the neighbouring syscalls in the same family, [close_range vs close() loop](../2026-12-21-close-range-vs-close-loop-file-descriptor-benchmark/) covers fd teardown at the same measurement standard, and the [file-watching comparison](../2026-05-22-self-hosted-file-watch-tools-watchexec-vs-entr-vs-inotify-tools-guide/) covers the event path — the notification API that tells you a `statx` result is now stale.

## FAQ

**Is statx faster than stat?**
No, and it was never meant to be. Measured: 816 ns for `statx(STATX_BASIC_STATS)` vs 832 ns for `stat()` — a 2% difference that disappears in noise. `statx` wins on what it can return (birth time, mount id, direct-I/O alignment, attribute flags) and on the control it gives you over cache freshness.

**Why is fstat() so much cheaper than stat()?**
Because the expensive part is the name lookup, not the metadata read. `fstat()` takes an fd you already have: 329 ns versus 832 ns. If your loop opens the file anyway, do not `stat()` it afterwards.

**How do I get a file's creation time on Linux?**
`statx()` with `STATX_BTIME` in the mask, then check that the returned mask has `STATX_BTIME` set. The ext4 inode has a `crtime` field and the probe got `btime valid = 1`. On filesystems without it the bit is absent — that is the difference between "created at the epoch" and "not supported".

**What is stx_mnt_id for?**
It identifies the mount a file came from. Tools that need to know whether two paths live on the same filesystem used to parse `/proc/self/mountinfo`; with `stx_mnt_id` a single statx call answers it.

**Why did STATX_DIOALIGN return 0 on ext4?**
Because this filesystem does not report the alignment pair. The fields exist since Linux 5.19 and are filled by filesystems that implement `STATX_DIOALIGN`; ext4 here returned `dio_mem_align = 0, dio_offset_align = 0`, which means "unknown", not "no alignment needed". Check the mask bit before using them to size an `O_DIRECT` buffer.

**Does statx work inside containers?**
It does on current runtimes. Older default seccomp allowlists did not include syscall 332, so `statx` returned `EPERM` inside the container while working on the host, and glibc fell back to `stat()` — a silent loss of `btime` rather than an error. If a containerised tool behaves differently from the host, test the syscall directly with `strace -e statx`.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "statx vs stat in 2026: 832 ns Per Path Lookup, 329 ns Per fd, and the Six Fields stat() Can't Return",
  "description": "Measured comparison of Linux stat(), lstat(), fstatat(), fstat() and statx(): per-call cost, directory walk cost with and without statx, and the fields statx alone can return.",
  "datePublished": "2026-12-24",
  "dateModified": "2026-12-24",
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
