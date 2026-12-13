---
title: "Your Backups Restore Garbage: Quiescing Filesystems and Databases Before Snapshotting in 2026"
date: "2026-12-14"
tags: ["backup", "linux", "database", "storage"]
draft: false
cover: "/img/screenshots/restic-logo.jpg"
description: "Crash-consistent snapshots that fail to restore, Postgres that will not start, MySQL tables that need repair. A practical 2026 guide to fsfreeze, database backup modes and application-consistent snapshots."
---

The backup job ran green for eight months. Then the disk died, you restored the LVM snapshot, mounted it, started PostgreSQL, and got `PANIC: could not locate a valid checkpoint record`. Or MySQL came up and every InnoDB table needed repair. Or the whole VM booted fine and one container's SQLite file was 40 KB of zeros.

Nothing was broken about the backup software. The backup was **crash-consistent at best, torn at worst** — it captured files mid-write while the database believed it had a valid on-disk state. A snapshot is only as good as the moment you took it, and "now, while 400 writes per second are in flight" is a bad moment.

This guide covers the three consistency tiers, the exact freeze/snapshot/thaw procedure per storage layer, and the database-specific modes that make a hot backup actually restorable.

## TL;DR

- **Copying a running database's files is not a backup.** It is a random sample of its internal state, and the odds of it being recoverable drop with write throughput.
- **Freeze, snapshot, thaw, then copy.** The freeze window should be measured in seconds. You copy from the snapshot afterwards, never while the filesystem is frozen.
- **`fsfreeze` is the one primitive everything else builds on** — `fsfreeze -f /mnt/data` … `fsfreeze -u /mnt/data`. It flushes and blocks writes so the on-disk image is a clean point in time.
- **Databases have their own protocol.** Postgres needs `pg_backup_start()`/`pg_backup_stop()` or a streaming `pg_basebackup`; MySQL needs `FLUSH TABLES WITH READ LOCK` or XtraBackup's hot copy; SQLite needs `.backup`/`VACUUM INTO`, never a raw file copy of a database with an active `-wal`.
- **Always verify by restoring.** `pg_verifybackup`, `PRAGMA integrity_check`, `innochecksum`, or mounting the snapshot read-only. An untested backup is a hypothesis, not a backup.

## Consistency tiers, and which methods actually reach them

"Consistent" is not a yes/no. There are three tiers, and the gap between tier 1 and tier 3 is where most restore failures live.

| Tier | Meaning | What can still be wrong |
|---|---|---|
| **Torn / dirty** | Bytes copied at arbitrary times from a live system | Half-written pages, mismatched journals, unreadable files |
| **Crash-consistent** | Looks like the machine lost power at one instant | Recoverable, but the database replays logs and any in-memory state is gone |
| **Filesystem-consistent** | All pending writes flushed, journal clean, single point in time | Database-internal structures still need their own recovery, but no torn files |
| **Application-consistent** | Application quiesced or cooperating via its backup protocol | Nothing, if the restore procedure is followed |

| Method | Tier reached | Quiesce needed? | Cost |
|---|---|---|---|
| `rsync`/`cp` of live files | Torn | — | Dangerous at any write rate |
| LVM thin snapshot, no freeze | Crash-consistent | Freeze for filesystem consistency | Cheap, instant |
| LVM snapshot + `fsfreeze` | Filesystem-consistent | Yes, seconds | Cheap, instant |
| ZFS `snapshot -r` | Filesystem-consistent (atomic per dataset) | Freeze for DB data | Cheap, instant |
| Btrfs snapshot | Filesystem-consistent | Freeze recommended | Cheap, instant |
| Kubernetes CSI VolumeSnapshot | Crash-consistent by default | App-level hook or freeze | Cheap, instant |
| `pg_basebackup` / `pg_backup_*` | Application-consistent | No — protocol handles it | Moderate I/O |
| XtraBackup `--backup` | Application-consistent | No — hot copy | Moderate I/O |
| `mysqldump --single-transaction` | Application-consistent (InnoDB) | No | Slow on large datasets |
| VM snapshot (virsh/qemu) | Crash-consistent | Guest freeze for FS consistency | Instant, needs space |

The practical rule: **use the snapshot for the volume, use the database's own protocol for the database.** If the database's data directory lives on the snapped volume, you need the freeze (or the DB protocol) — a snapshot of a running Postgres data directory is crash-consistent only if the storage stack guarantees write ordering, and most self-hosted stacks do not.

## Decision matrix

| Your workload | Recommended approach | Why |
|---|---|---|
| Postgres on a single volume | `pg_basebackup -X stream` on a schedule, plus filesystem snapshots for the rest of the box | WAL streaming makes it restorable without freezing writes |
| Postgres in a container with a volume | Freeze volume (`fsfreeze`) → snapshot → thaw → copy | The DB protocol writes to the same volume; the snapshot is the transport |
| MySQL/MariaDB InnoDB | XtraBackup `--backup --prepare`, or `mysqldump --single-transaction` | Hot copy is app-consistent without a global lock |
| SQLite in a container | `sqlite3 db ".backup out.db"` or `VACUUM INTO` | Raw copies of a `-wal` database are frequently corrupt |
| ZFS/Btrfs root with many services | `zfs snapshot -r` / `btrfs subvolume snapshot`, then send/sync from the snapshot | Atomic, instant, no freeze window on busy hosts |
| Kubernetes PVC | VolumeSnapshot + pre/post hooks that quiesce the app | CSI does not quiesce anything by itself |
| Large media/NAS share | Snapshot only; no freeze | No transactional state, but files can still be mid-write |
| Anything you have never restored | Restore drill first, then automate | The only test that counts |

## `fsfreeze`: the primitive that makes snapshots honest

`fsfreeze` flushes the filesystem and blocks new writes, then lets you thaw it. It works on ext4, XFS, Btrfs, JFS and others — not on overlayfs, network filesystems, or anything without freeze support. Check first, because it fails in ways that depend on the filesystem:

```bash
# Does the filesystem support freezing?
grep -E " /data " /proc/mounts
# ext4/xfs/btrfs: yes. overlay: no. nfs/cifs: no.

# Freeze, verify, thaw
sync
fsfreeze -f /data && echo "frozen"
cat /proc/fs/freezed_fs 2>/dev/null || true   # informational, kernel-dependent
fsfreeze -u /data && echo "thawed"
```

The correct sequence for a snapshot-based backup, with the freeze window kept as short as mechanically possible:

```bash
#!/usr/bin/env bash
# /usr/local/sbin/snap-backup.sh — freeze, snapshot, thaw, then copy from the snapshot
set -euo pipefail

VG=vg0; LV=data; MOUNT=/data; SNAP=snap-data; SNAPSIZE=20G
STAMP=$(date +%Y%m%d-%H%M%S)

cleanup() {
  # ALWAYS thaw, even on error — a frozen filesystem wedges every writer
  fsfreeze -u "$MOUNT" 2>/dev/null || true
}
trap cleanup EXIT

sync
fsfreeze -f "$MOUNT"                       # writes blocked from here
lvcreate -s -L "$SNAPSIZE" -n "$SNAP" "/dev/$VG/$LV" >/dev/null
fsfreeze -u "$MOUNT"                       # thaw immediately, window = ~1s

mkdir -p /mnt/snap
mount -o ro,nouuid "/dev/$VG/$SNAP" /mnt/snap
restic backup /mnt/snap --tag "snap-$STAMP"
umount /mnt/snap
lvremove -f "/dev/$VG/$SNAP"
```

Three things about this script matter more than the syntax:

1. **The trap is not optional.** If `lvcreate` fails, an unthawed filesystem blocks every write on the box until reboot. That is a production outage caused by a backup tool.
2. **Copy from the mounted snapshot, not from the live filesystem.** Copying while frozen extends the freeze window to the duration of the copy — minutes, not seconds.
3. **Snapshot size is a hard limit.** An LVM snapshot that fills up becomes invalid and unusable (and on thin pools it can take the origin with it). Size it for your write rate × expected snapshot lifetime, and monitor `lvs -o snap_percent`.

For thin-provisioned LVM the snapshot command is simpler and cheaper, but the thin pool exhaustion risk is higher:

```bash
lvcreate -s -n snap-data vg0/thin-data     # thin snapshot, no size argument
lvs -o lv_name,data_percent,metadata_percent vg0   # watch this, not df
```

ZFS and Btrfs give you the same instant-copy property without pre-allocating space, and ZFS can do it atomically across a whole tree:

```bash
# ZFS: recursive atomic snapshot, then replicate from it
zfs snapshot -r tank/data@backup-$(date +%F)
zfs send -R tank/data@backup-$(date +%F) | zfs receive -F backup/data

# Btrfs: snapshot the subvolume, mount read-only, copy
btrfs subvolume snapshot -r /mnt/btrfs/data /mnt/btrfs/snapshots/data-$(date +%F)
mount -o ro,subvol=snapshots/data-$(date +%F) /dev/sdb1 /mnt/snap
```

Btrfs snapshots are per-subvolume: if your data directory and your database directory are separate subvolumes, one snapshot command captures them at two different instants. Either put them in the same subvolume or freeze during the snapshot.

## Databases: use the protocol, not the file copy

### PostgreSQL

Copying a live `$PGDATA` is only recoverable if you also copy the matching WAL and the backup label state — which is exactly what the backup protocol formalises. Since version 15 the functions are `pg_backup_start()` and `pg_backup_stop()` (older releases used `pg_start_backup()`/`pg_stop_backup()`):

```sql
-- Session 1: begin a backup, note the returned WAL location
SELECT pg_backup_start('nightly-2026-12-14', true);  -- true = fast spread checkpoint

-- ... snapshot the volume here, or let a tool stream the files ...

-- Session 2 (must be same session as start for the non-exclusive protocol):
SELECT * FROM pg_backup_stop(true);   -- returns the WAL segment you must retain
```

For most self-hosted setups the far simpler answer is `pg_basebackup`, which streams a consistent copy and the required WAL in one pass:

```bash
pg_basebackup -D /backup/pg/base-$(date +%F) -Ft -z -Xs -P -h 127.0.0.1 -U replicator
# -Ft tar, -z gzip, -Xs stream WAL — without -X you must copy pg_wal yourself
pg_verifybackup /backup/pg/base-$(date +%F)    # PG13+
```

`pg_verifybackup` is the check people skip. It validates the backup manifest against the actual files and confirms the WAL needed to reach consistency is present. Run it in the backup job, not during an incident.

### MySQL and MariaDB

Two legitimate hot-backup paths. The dump path, for small databases:

```bash
mysqldump --single-transaction --quick --routines --triggers --events \
  --all-databases | gzip > /backup/mysql-$(date +%F).sql.gz
```

`--single-transaction` gives InnoDB a consistent snapshot without locking writers. It does **not** cover MyISAM tables — those still need the explicit lock:

```sql
FLUSH TABLES WITH READ LOCK;
-- copy MyISAM files or run the dump here, keep the session open
UNLOCK TABLES;
```

For anything large, XtraBackup does a hot physical copy and then has to be prepared before it is usable:

```bash
xtrabackup --backup --target-dir=/backup/xtra/$(date +%F) --user=backup
xtrabackup --prepare --target-dir=/backup/xtra/$(date +%F)
# A backup that has not been --prepare'd cannot be started. This is the
# step that gets forgotten when a restore is attempted at 3 a.m.
```

### SQLite

SQLite's failure mode is the most deceptive, because a live copy often *looks* fine. With WAL mode enabled, the main database file alone is not a complete database:

```bash
# WRONG on a live database: copies the file without its WAL
cp /data/app.db /backup/app.db

# RIGHT: use the backup API (safe while the app is running)
sqlite3 /data/app.db ".backup '/backup/app.db'"

# RIGHT, alternative: write a compacted copy
sqlite3 /data/app.db "VACUUM INTO '/backup/app.db'"

# Verify
sqlite3 /backup/app.db "PRAGMA integrity_check;"
```

## Kubernetes: CSI snapshots do not quiesce anything

A `VolumeSnapshot` is a storage-layer operation. It captures whatever the volume contains at that instant — typically crash-consistent, sometimes better if the CSI driver supports application consistency. The API has no idea your application has 200 MB of unwritten state in memory.

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: pg-data-2026-12-14
spec:
  volumeSnapshotClassName: csi-snapclass
  source:
    persistentVolumeClaimName: pg-data
```

To reach application consistency you must quiesce yourself — either a `preStop`-style hook that runs `fsfreeze` inside the pod (requires `CAP_SYS_ADMIN`, so most hardened clusters cannot), or an application-level command (`pg_backup_start`, a maintenance-mode endpoint, a `FLUSH TABLES WITH READ LOCK` session), or a logical dump run alongside the snapshot. The pragmatic pattern for most teams: **snapshot for fast rollback, plus a nightly logical dump for real recovery.** The snapshot is the volume's undo button; the dump is the backup.

## Verify by restoring, or you have no backup

```bash
# Postgres: manifest + WAL presence
pg_verifybackup /backup/pg/base-2026-12-14

# Postgres: actually start a throwaway instance from it
pg_ctl -D /backup/pg/base-2026-12-14/data -o "-p 5433" start
psql -p 5433 -c "SELECT count(*) FROM important_table;"
pg_ctl -D /backup/pg/base-2026-12-14/data stop

# MySQL: page checksums without starting the server
innochecksum /var/lib/mysql/ibdata1

# SQLite
sqlite3 /backup/app.db "PRAGMA integrity_check;"

# Filesystem/volume: mount read-only and diff a known checksum manifest
mount -o ro /dev/vg0/snap-data /mnt/snap && sha256sum -c /backup/manifest.sha256 --ignore-missing
```

The checksum manifest is worth the three lines of code: generate `find /data -type f -print0 | xargs -0 sha256sum > manifest.sha256` after each snapshot, and `sha256sum -c` tells you instantly whether a restored copy is bit-identical to what you snapped.

## Pitfalls worth the read

1. **An unthawed filesystem is an outage.** Every `fsfreeze -f` needs a guaranteed `fsfreeze -u` in a `trap`, a `finally`, or a systemd unit with `ExecStopPost`. If your backup crashes mid-window, the host must not stay frozen.
2. **NFS and overlayfs do not freeze.** `fsfreeze` fails on network filesystems and on Docker's overlay2. Freeze the underlying block-device filesystem, or take the snapshot at the storage layer.
3. **LVM snapshot exhaustion invalidates the snapshot silently.** The volume still exists, the data is unusable. Monitor `snap_percent`/`data_percent` and alert at 70%.
4. **Thin pool exhaustion can take down the origin volume**, not just the snapshot. This is a production outage caused by an undersized pool plus a long-lived snapshot.
5. **`pg_start_backup` without WAL is not a backup.** The non-exclusive protocol needs the WAL segments returned by `pg_stop_backup`; `pg_basebackup -Xs` handles this for you, hand-rolled copies usually do not.
6. **MyISAM and `--single-transaction` do not mix.** The flag is an InnoDB feature; a mixed-engine database still needs `FLUSH TABLES WITH READ LOCK`.
7. **XtraBackup output must be `--prepare`d.** An unprepared target directory is not startable, and the error you get at restore time looks like corruption.
8. **Do not snapshot a database and its WAL on different schedules.** If `pg_wal` lives on another volume and is snapped at a different instant, you have a backup that cannot reach a consistent state.
9. **Container restarts invalidate assumptions.** A backup script that ran `fsfreeze` on `/var/lib/docker/volumes/...` may now be freezing a bind mount that does not exist. Verify the mount path from inside the container namespace.
10. **Testing only the backup job, never the restore, is the most common failure of all.** Schedule a quarterly restore into a throwaway namespace; it takes an hour and it is the only thing that proves the pipeline works.

## Why self-host the whole consistency chain

Every piece here is already in your stack: `fsfreeze`, LVM/ZFS/Btrfs snapshots, `pg_basebackup`, XtraBackup, `sqlite3 .backup`, `restic`/`borg` for transport. A managed backup service will happily snapshot your volumes on a schedule and report success — and it will be crash-consistent at best unless you tell it how to quiesce your workloads. Owning the chain means owning the freeze window, the verification step, and the restore drill, which is exactly where the recoverability comes from.

For the storage layer specifics, our [LVM thin provisioning and snapshot tooling guide](../2026-05-29-self-hosted-linux-lvm-management-lvm2-thin-provisioning-snapshot-tools-guide/) covers pool sizing and snapshot management, the [ZFS snapshot management comparison](../2026-05-20-self-hosted-zfs-snapshot-management-sanoid-zrepl-zfs-auto-snapshot-guide/) covers replication and retention, and the [Btrfs snapshot guide](../2026-05-26-self-hosted-btrfs-snapshot-management-snapper-timeshift-btrfs-assistant-guide/) explains subvolume layout. If your workloads run on Kubernetes, the [CSI snapshot management guide](../2026-05-11-kubernetes-csi-snapshot-management-external-snapshotter-stash-velero-guide/) covers the snapshot CRDs and restore flow.

![restic — the backup transport used to copy from the mounted snapshot](/img/screenshots/restic-logo.jpg "restic backup transport: copy from the snapshot, never from the live filesystem")

## FAQ

### Can I just use `rsync` on a live database directory instead of freezing?

You can, and it will usually appear to work — that is the trap. `rsync` copies files in whatever order it walks them, so a multi-file database is captured at many different instants. Postgres will fail to reach a consistent checkpoint, InnoDB will need repair, and SQLite may silently lose the WAL contents. Use the database's own backup command, or freeze the filesystem first and copy from a snapshot.

### How long can I keep the filesystem frozen?

Seconds, not minutes. The freeze blocks every write to that filesystem, so applications queue up and time out. The window only needs to cover creating the snapshot (milliseconds to a second on LVM/ZFS/Btrfs), not the copy. If creating the snapshot takes longer than a second or two, something else is wrong — check for a busy volume or an overloaded storage backend.

### Is a Kubernetes VolumeSnapshot consistent enough for a database?

By default it is crash-consistent, which for Postgres or MySQL means "recoverable if the storage ordering and WAL are intact" — often true, never guaranteed across all CSI drivers. For a database you actually care about, combine the snapshot with a logical dump, or quiesce the application before the snapshot. Snapshot for fast rollback; dump for recovery.

### Do I need to freeze if I use ZFS snapshots?

ZFS snapshots are atomic and instant, so you never get a torn *filesystem* — but a running database's on-disk files can still be at a moment its own recovery logic does not expect, especially when multiple files (data + WAL/log) are involved. Freeze for the instant of the snapshot, or use the database's backup protocol, and your snapshot becomes both filesystem- and application-consistent.

### What is the difference between a crash-consistent and an application-consistent backup?

A crash-consistent backup looks like the machine lost power at one instant: the data is recoverable but the database must replay or repair. An application-consistent backup was taken while the application was quiesced or was produced by its own backup protocol, so it restores without recovery steps. Crash-consistent is fine for stateless data; databases want the second kind.

### How do I test that my restores actually work?

Restore into an isolated namespace or VM on a schedule, start the service, and run a query that touches real tables — `SELECT count(*)`, `PRAGMA integrity_check`, `innochecksum`, `pg_verifybackup`. Then record the time it took. A backup that has never been restored is a hypothesis, and the restore duration is the number you actually need during an incident.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Your Backups Restore Garbage: Quiescing Filesystems and Databases Before Snapshotting in 2026",
  "description": "fsfreeze procedures for LVM, ZFS, Btrfs and CSI snapshots, plus PostgreSQL, MySQL and SQLite backup protocols that actually restore.",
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
