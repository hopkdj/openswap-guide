---
title: "Sparse Files in 2026: Why du and ls Disagree, and How to Punch Holes Safely"
date: "2026-12-14"
tags: ["filesystem", "storage", "backup", "linux"]
draft: false
cover: "/img/screenshots/restic-logo.jpg"
---

`df -h` says the volume is 92% full. `du -sh /data` says 61 GB of a 100 GB disk. One 100 GB database dump occupies **2 GB** on disk — and then your backup copy of that same file occupies the full 100 GB, and the disk fills up overnight. Nothing was deleted and nothing grew. You just lost your holes.

Sparse files are one of the few storage features that silently change size depending on **which tool touched the file**. Understanding them is the difference between a 20 GB backup and a 200 GB one, and between a VM image you can copy in ten minutes and one that takes an hour.

## TL;DR

- A sparse file's **apparent size** (`ls -l`, `stat -c %s`) and its **allocated size** (`du`) can differ by orders of magnitude. Holes read back as zeroes but occupy no blocks.
- `cp` preserves holes by default (`--sparse=auto`), **`rsync` does not** unless you pass `-S`, **`tar` does not** unless you pass `-S`, and `scp` never does.
- To reclaim space inside an existing file use `fallocate --punch-hole` (ext4/XFS/btrfs) or `xfs_io -c "fpunch"` — **never** on a file a database currently has open.
- To create a sparse file, use `truncate -s` or `dd ... seek=`. `fallocate -l` does the opposite: it reserves real blocks.
- Verify everything with `du --apparent-size`, `stat -c '%s %b'`, and `filefrag -v`. Trust numbers, not the file listing.

## What a hole actually is

A filesystem stores a file as a map of allocated **extents** plus a size. A hole is a range in that map where no extent exists. Reading it returns zeroes from the page cache; writing to it allocates fresh blocks. Nothing is compressed — the bytes simply were never stored.

```bash
# 100 GiB apparent, zero blocks allocated
truncate -s 100G /srv/backup/dump.img

ls -l  /srv/backup/dump.img     # -rw-r--r-- 1 root root 107374182400 ...  <- 100G
ls -ls /srv/backup/dump.img     # 0 -rw-r--r-- ...                       <- 0 blocks
du -h  /srv/backup/dump.img     # 0
du -h --apparent-size /srv/backup/dump.img   # 100G
stat -c 'size=%s blocks=%b blocksize=%B' /srv/backup/dump.img
```

`%b` counts 512-byte blocks, so allocated bytes are `%b * 512`. This is the number that decides whether your backup fits.

The legal version of the same trick is a database or VM that preallocates a big file and only writes a fraction of it. MySQL's InnoDB data files, qcow2 images, LVM thin pools and desktop disk images all start almost entirely sparse. The trap is entirely in the copying.

## Which tools preserve holes

| Tool | Option | Preserves holes | Notes |
|---|---|---|---|
| `cp` | `--sparse=auto` (default) | Yes | Uses `SEEK_HOLE` when the filesystem supports it |
| `cp` | `--sparse=always` | Yes | Reads every byte looking for zero runs — slower, but works on filesystems without `SEEK_HOLE` |
| `cp` | `--sparse=never` | No | Expands holes into real zero blocks |
| `rsync` | `-S` / `--sparse` | Yes | **Without `-S` the destination is fully allocated** |
| GNU `tar` | `-S` / `--sparse` | Yes | Both create and extract must support it |
| `bsdtar` / libarchive | automatic | Yes | Handles sparse entries natively |
| `dd` | `conv=sparse` | Yes | Skips writing zero blocks; pair with `seek=` to place them |
| `scp`, `ssh cat`, `nc` | — | No | Pure byte streams; no sparse metadata exists on the wire |
| `qemu-img convert` | `-S 4k` | Yes | Detects zero regions and emits unallocated clusters |
| `virt-sparsify` | `--in-place` | Yes | Rewrites the image, reclaiming guest free space |
| `fallocate` | `--punch-hole` | Creates | Actually deallocates a range (ext4/XFS/btrfs) |

## Decision matrix

| Your situation | Use | Why |
|---|---|---|
| Copying a VM image between hosts | `cp --sparse=always` or `qemu-img convert -S 4k` | One copy operation, not a per-byte scan of the guest |
| Nightly backup of a sparse database dump | `tar -S` inside the job, or a backup tool that reads holes | Otherwise the repository balloons on first run |
| Syncing a directory of images | `rsync -aS --info=progress2` | `-S` is the only thing standing between you and a full disk |
| A file grew, then shrank logically | `fallocate --punch-hole` or `xfs_io -c fpunch` | Reclaim blocks without changing the file's size |
| Need a 100 GB file for testing | `truncate -s` or `dd seek=` | Instant and free; no writes |
| Need guaranteed contiguous space for a database | `fallocate -l` | Real blocks, no holes — the opposite of what you want for tests |
| Checking whether a file is sparse at all | `du` vs `du --apparent-size`, then `filefrag -v` | Two commands settle it |

## Creating and measuring holes

Creation is trivial: seek past the end and write nothing.

```bash
# 1 GiB apparent, 4 KiB allocated (bs=4k count=1)
dd if=/dev/zero of=/srv/test/sparse.bin bs=4k count=1 seek=262144

# 100 GiB apparent, nothing allocated yet
truncate -s 100G /srv/backup/dump.img

# Reserve exactly one 4 KiB block at the 50 GiB mark, leaving the rest a hole
dd if=/dev/urandom of=/srv/backup/dump.img bs=4k count=1 seek=131072 conv=notrunc

# Inspect the extent map (ext4/XFS)
filefrag -v /srv/backup/dump.img | head -20
```

`filefrag -v` is the most honest tool of the three. Each line is one extent with its logical and physical offset, length, and flags. A file that looks like one 100 GB region in `ls` will show up as a handful of extents plus `unwritten`/`last` flags — or as a single huge extent if someone expanded it.

To count holes from code, use the `SEEK_HOLE`/`SEEK_DATA` pair. `cp --sparse=auto` does exactly this in a loop: seek to the next data region, copy until the next hole, repeat.

```python
import os

path = "/srv/backup/dump.img"
st = os.stat(path)
print("apparent %.1f GiB" % (st.st_size / 2**30))
print("allocated %.1f GiB" % (st.st_blocks * 512 / 2**30))
with open(path, "rb") as f:
    offset = 0
    while True:
        try:
            data_start = os.lseek(f.fileno(), offset, os.SEEK_DATA)
        except OSError:          # ENXIO: no more data
            break
        hole_start = os.lseek(f.fileno(), data_start, os.SEEK_HOLE)
        print("data %d .. %d" % (data_start, hole_start))
        offset = hole_start
```

## Punching holes on a live filesystem

`FALLOC_FL_PUNCH_HOLE` deallocates a range while keeping the file's size: subsequent reads return zeroes. It is the mechanism behind `TRIM`-style reclamation in databases and images, and it is available directly:

```bash
# Deallocate the first 64 MiB without changing the file size
fallocate --punch-hole --offset 0 --length 64M /srv/backup/dump.img
du -h /srv/backup/dump.img     # dropped, ls -l unchanged

# Same thing through the XFS tool, which also works on ext4
xfs_io -f -c "fpunch 0 64m" /srv/backup/dump.img
```

Three rules keep this from ending badly:

1. **Never punch holes in a file a running database has open.** You are rewriting the block map underneath a process that assumes those blocks exist and hold its data. Use the database's own reclaim path (for example, InnoDB's tablespace truncate, or a dump-and-restore cycle) instead.
2. **Check support first.** If `fallocate --punch-hole` returns `EOPNOTSUPP`, the filesystem does not implement hole punching — several do not, and network filesystems vary by protocol version. `filefrag` before and after your command tells you whether it took effect.
3. **Punched regions become zeros, not free space for others** until the write is committed. In-flight ext2/ext4/ext3 and XFS behave correctly here; on anything unusual, verify with `du` and a checksum of the surrounding data.

## Backups: the inflation trap

This is where sparse files cost real money. A 100 GB apparent / 2 GB allocated file becomes a 100 GB file the moment a backup tool reads it as a byte stream and writes every zero. Two places to fix:

**In the archive.** GNU tar needs `-S`; without it the archive stores zeroes and grows to the apparent size.

```bash
tar -cSf /mnt/backup/vol1.tar -C /srv backup/        # -S keeps holes
tar -tvSf /mnt/backup/vol1.tar | grep dump.img       # confirm the entry is sparse
```

**In the sync.** `rsync` inflates sparse files unless `-S` is given, and `-S` interacts badly with `--inplace` (it allocates to seek, so the two options fight). For image directories, prefer a fresh destination and `-S`:

```bash
rsync -aS --info=progress2 /srv/images/ backup@host:/mnt/images/
```

For content-addressed deduplicating tools the story is different but not necessarily better. `restic` and `borg` chunk and deduplicate data, so a large zero region costs almost nothing in the **repository** — but restore writes bytes sequentially, and unless the restore path re-creates holes you can end up with a fully allocated 100 GB file on a filesystem that could have held it in 2 GB. Check after a restore:

```bash
du -h --apparent-size restored.img    # 100G
du -h restored.img                    # 2G if holes survived, 100G if not
```

Borg users can pass `--sparse` on extract (check `borg extract --help` for your version). For restic, verify the restored file with `du`; if it grew, run a hole punch over the zero regions or use a restore target with `qemu-img`-based workflows for images.

## VM images and containers

A raw disk image on a thin-provisioned host is sparse by nature: the guest sees 100 GB, the host stores what the guest actually wrote. Three consequences follow.

- Copying with plain `cp` on a filesystem without `SEEK_HOLE` (or via a stream) inflates the image. `qemu-img convert -S 4k` is the reliable alternative and also converts between raw and qcow2.
- qcow2 files have a cluster table; zeroed clusters may be represented as unallocated. `qemu-img map --output=json disk.qcow2` prints exactly which ranges are allocated, zero, or unallocated — better than guessing from file size.
- Guest-side `fstrim` / `discard` is what turns deleted guest files into host-visible holes. Without `-drive discard=unmap` on the QEMU side or a `discard` mount option in the guest, the host keeps storing blocks the guest has already freed.

Inside container layers, do not attempt to punch holes manually: overlayfs copies a file up from the shared lower layer on first write, and image layers are shared between running containers. Reclaim space by rebuilding the layer, not by editing files inside it.

## Pitfalls worth the read

1. **`fallocate -l 100G` is not `truncate -s 100G`.** The first reserves real blocks (and fails on filesystems that cannot allocate contiguously); the second creates a hole instantly. Test scripts that use the wrong one fill your disk.
2. **`--sparse=always` reads the whole source.** On a 100 GB file that mostly contains data, it is slower than `auto` and finds nothing. Use it only when the filesystem lacks `SEEK_HOLE`.
3. **`rsync -S --inplace` is a known bad combination.** `--sparse` needs to seek forward, which allocates; `--inplace` prevents writing a temp file. Pick one.
4. **`du` reports allocated blocks, but `df` includes metadata and reserved space.** A gap between the two is normal — the [disk usage analyzer comparison](../2026-11-21-disk-usage-analyzers-duf-dust-gdu-duc-comparison/) walks through which tool accounts for what.
5. **NFS clients can disagree with the server.** Without protocol support for `SEEK_HOLE`, `cp --sparse=auto` degenerates to a full copy on the client. Compare `du` on the server, not the client.
6. **Checksums are safe.** Holes read as zeroes, so `sha256sum` of a sparse file equals the checksum of the fully expanded file. Sparseness is invisible to content-level verification — which is why [backup verification](../2026-04-19-self-hosted-backup-verification-testing-integrity-guide/) must also check *size*, not just hashes.
7. **Snapshotting a punched file keeps the old blocks alive.** If you punch a hole in a file that has snapshots, the blocks stay referenced by the snapshot until it is destroyed. Space is not reclaimed where you expected it.

## Why self-host this instead of renting it

Every managed object store hides the block layer from you: you get a size, a bill per gigabyte, and no insight into whether the platform stored zeroes efficiently. On hardware you control, the extent map is one `filefrag` away, backups are `tar -S` away, and a 100 GB dump can legitimately cost 2 GB. That is also why thin provisioning belongs in the same conversation — our [LVM thin provisioning guide](../2026-05-29-self-hosted-linux-lvm-management-lvm2-thin-provisioning-snapshot-tools-guide/) covers how holes interact with pool accounting, and [quiesced snapshots with fsfreeze](../2026-12-14-quiesced-snapshots-fsfreeze-database-consistent-backups-2026/) covers the consistency half of taking a backup that actually restores.

## FAQ

**How do I tell whether a file is sparse?**
Compare `du -h file` with `du -h --apparent-size file`. If they differ, the file has holes. `stat -c '%s %b'` gives the same answer numerically, and `filefrag -v` shows where the holes are.

**Does copying a sparse file with `cp` preserve it?**
Usually yes: `--sparse=auto` is the default and uses `SEEK_HOLE` when the kernel and filesystem support it. On filesystems that do not, `cp` falls back to writing every byte, so use `--sparse=always` or verify with `du` after the copy.

**Why did my backup grow after the first run?**
Because the archive tool read the file as a byte stream and stored the zeroes. Add `-S` to GNU `tar`, add `-S` to `rsync`, and check restored sizes with `du` — a deduplicating repository keeps zero chunks cheap, but restore can still allocate the full size.

**Is punching holes dangerous?**
On a file nobody is using, no. On a file with an open handle from a database or VM process, yes: you are changing the block map under a live writer. Stop the writer or use the application's own reclaim command.

**Do sparse files affect read performance?**
Holes are served from the page cache as zeroes, so reads are usually fast. What you lose is sequential locality: a heavily fragmented extent map means more seeks. For restored VM images, expect the first full read to be slower than a freshly allocated file.

**Does `fallocate --punch-hole` work on ZFS or NFS?**
Support varies by filesystem and kernel version, and network filesystems depend on the protocol. The command returns `EOPNOTSUPP` when unsupported. Run `filefrag` (or `du`) before and after to confirm the range was actually released.

**Can I shrink a database file by punching holes?**
Not safely while it is running. Use the database's own mechanism: truncate the tablespace, enable page compression, or dump and restore. Punching the active data file works only if you know exactly which byte ranges the engine has already abandoned — rarely worth the risk.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Sparse Files in 2026: Why du and ls Disagree, and How to Punch Holes Safely",
  "description": "Sparse file semantics: apparent vs allocated size, which copy and backup tools preserve holes, hole punching with fallocate, and VM image traps.",
  "datePublished": "2026-12-14",
  "dateModified": "2026-12-14",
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
