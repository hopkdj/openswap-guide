---
title: "Selling a Used SSD? Wipe It Properly: nwipe vs shred vs hdparm Secure Erase (2026)"
date: "2026-12-13"
description: "A practical 2026 guide to sanitizing drives before resale, RMA or recycling: nwipe, GNU shred, ATA Secure Erase, NVMe sanitize and LUKS crypto-erase, with real commands and a verification procedure."
tags: ["data-security", "storage", "disk-management", "self-hosting", "linux"]
draft: false
cover: "/img/screenshots/bleachbit-logo.jpg"
---

You listed a 4 TB drive on a marketplace for €70, wiped it with `rm -rf` and a quick format, and shipped it. The buyer runs one pass of `photorec` and gets your old tax returns, your SSH keys and a decade of family photos. This is not a hypothetical: file deletion only unlinks inodes, and on flash media the controller may keep your data in reserve blocks for months after every logical sector has been rewritten.

The good news is that proper sanitization is a solved problem, and it takes about twenty minutes of your attention per drive. The bad news is that most of the advice online is a decade out of date, inherited from spinning disks, and actively wrong for SSDs and NVMe.

## TL;DR: The 30-Second Verdict

**If the drive was encrypted with LUKS, destroy the keys — it is instant, it works on every medium, and nothing else comes close.** If it was not encrypted, use the drive's own firmware: `hdparm --security-erase` on SATA, `nvme sanitize` or `nvme format` on NVMe. Use **nwipe** when you want a bootable, auditable tool that writes a signed-off report for a machine you are retiring. Use **GNU shred** only for individual files on filesystems that do not do copy-on-write. Use **blkdiscard** for thin-provisioned storage where the array reclaims blocks anyway. Do not use DBAN on flash, and do not trust a single overwrite pass to erase a modern SSD.

| Criterion | nwipe | GNU shred | hdparm ATA Secure Erase | blkdiscard / nvme sanitize | LUKS crypto-erase |
|---|---|---|---|---|---|
| Target | Whole disk, bootable | Individual files | Whole SATA drive | Whole NVMe / thin SSD | Encrypted volume |
| Works on SSD wear leveling | Yes, via firmware erase methods | No | Yes | Yes | Yes |
| Typical runtime (1 TB) | 40 min – 8 h depending on method | Minutes | 2–10 min | Seconds to minutes | Seconds |
| Audit trail / certificate | Yes, log file | No | No | No | No |
| Handles a "frozen" drive | N/A | N/A | Needs unfreeze step | N/A | N/A |
| Upstream activity | 1,253★, pushed 2026-11-30 | 5,400★ coreutils mirror, pushed 2026-12-12 | In-kernel tooling, no GitHub repo | 3,269★ util-linux, pushed 2026-12-08 | cryptsetup on GitLab, actively maintained |
| Licence | GPL-2.0 | GPL-3.0 | GPL-2.0 | GPL-2.0 | GPL-2.0 |

## Decision Matrix

| Your situation | Pick | Why |
|---|---|---|
| Drive was LUKS-encrypted from day one | `cryptsetup luksErase` | Destroys the master key; ciphertext becomes noise, including in over-provisioned blocks |
| SATA SSD or HDD going to a buyer | `hdparm --security-erase-enhanced` | Firmware-level erase covers remapped sectors; 2–10 minutes instead of hours |
| NVMe drive, drive not in use | `nvme sanitize -a 2` (or `-a 4` for crypto erase) | The NVMe equivalent of ATA Secure Erase, executed by the controller |
| Retiring a whole machine with several disks | nwipe from USB | One boot, sequential wipe, per-drive log you can attach to an asset record |
| Deleting a handful of files on ext4 before handing over a VM | `shred -n 3 -z -u` | Fast, no downtime, keeps the rest of the filesystem intact |
| Thin-provisioned SAN / Ceph RBD volume | `blkdiscard` | The array already tracks which blocks are in use; a discard frees them properly |
| You need to prove to an auditor that data is gone | nwipe + post-wipe readback | The log plus a sampled readback is defensible; "I ran shred" is not |

## 1. nwipe — the DBAN successor that actually boots

nwipe is the maintained fork of DBAN, and it is what you want when a machine is leaving the building. It runs from a USB stick with no operating system, so you are not wiping a drive from a live filesystem that is still writing to it — the single most common way people ruin a wipe.

![nwipe shredding a drive with live progress and throughput](/img/screenshots/nwipe-shred-progress.jpg "nwipe running a multi-pass shred with per-drive progress and error counters")

What makes it the default choice for decommissioning is not the overwrite patterns (they are all equivalent on modern media) but the reporting: nwipe logs serial numbers, method, pass count, throughput and sector errors per drive. That log is what turns "I think we wiped it" into an asset record.

```bash
# Write the nwipe ISO to a USB stick (replace sdX with your stick, NOT a data disk)
xz -dc nwipe-*.iso.xz | dd of=/dev/sdX bs=4M status=progress oflag=sync

# Boot the target machine from the stick, then at the nwipe TUI:
#   select all drives -> method: PRNG Stream (or "Verify" after a zero pass)
#   options: rounds=1, verify=last-pass, log to /dev/shm/nwipe.log
# Copy the log off before rebooting:
mount /dev/sdX1 /mnt && cp /dev/shm/nwipe.log /mnt/
```

For flash media, choose **one pass plus verify**, not seven. Extra passes do not reach blocks the controller has already retired; the verify pass is what actually tells you the drive answered reads with the expected pattern. If nwipe reports non-zero error counters, the drive is failing and should be physically destroyed rather than resold.

## 2. GNU shred — the one-liner that does less than you think

`shred` is in coreutils, so it is already installed, and it is genuinely useful — for files, on filesystems without copy-on-write or journaling replay.

```bash
# Three random passes, a final zero pass, then unlink the file
shred -n 3 -z -u -v /srv/backups/customer-export.sql

# Wipe free space on a filesystem you cannot unmount
shred -n 1 -z -v /mnt/scratch/freespace.tmp && rm -f /mnt/scratch/freespace.tmp
```

The caveats are not theoretical. `shred` writes to the file's logical blocks. On ext4 with data journaling, on btrfs and ZFS, and on any SSD, the blocks it writes are not necessarily the blocks that held your data, and old copies can survive in snapshots, in the journal, or in the controller's spare area. The man page says as much. Treat `shred` as a hygiene tool for a VM disk you are handing to a colleague, not as a sanitization method for hardware that is leaving your control.

For a graphical file-level cleaner, [BleachBit](https://www.bleachbit.org/) (7,766★) can wipe free space across a mounted volume with `bleachbit --wipe-free-space /mnt/data`, which is a reasonable last step before you reinstall an OS on a disk you keep.

## 3. hdparm ATA Secure Erase — let the firmware do it

ATA Secure Erase is a command the drive executes internally: it discards the internal encryption key on self-encrypting drives, or rewrites all blocks including remapped ones. It finishes in minutes because the controller does it in parallel across channels, and it is the method NIST SP 800-88 treats as "Purge" for magnetic and flash media.

```bash
# 1. Confirm the drive supports it (look for "supported: enhanced erase")
sudo hdparm -I /dev/sdb | grep -A2 -i "security"

# 2. If the drive is "frozen", suspend and resume to unfreeze it
sudo hdparm -I /dev/sdb | grep -i frozen
sudo systemctl suspend    # wake the machine, then re-check

# 3. Set a temporary password, erase, then confirm the password is cleared
sudo hdparm --user-master u --security-set-pass p /dev/sdb
sudo hdparm --user-master u --security-erase-enhanced p /dev/sdb
sudo hdparm -I /dev/sdb | grep -i "not.*enabled"
```

Two pitfalls dominate here. First, many BIOSes lock the drive in a "frozen" security state at boot; the suspend/resume trick unfreezes it without pulling cables. Second, `--security-erase` accepts the password as an argument, so on a shared machine it lands in your shell history — prefix the command with a space or run it in a subshell with `HISTCONTROL=ignorespace`.

The result is a drive that reads back as all zeros from the host's perspective, with remapped sectors also cleared. That is the property `shred` cannot give you.

## 4. blkdiscard and nvme sanitize — the NVMe path

NVMe drives do not speak ATA. Their equivalents are the sanitize operation, the format command with a secure erase setting, and secure discard.

```bash
# Instant crypto erase on a self-encrypting NVMe drive
sudo nvme format /dev/nvme0n1 --ses=2

# Controller-side sanitize (block erase); use -a 4 for crypto erase
sudo nvme sanitize /dev/nvme0n1 -a 2
sudo nvme sanitize-log /dev/nvme0n1     # poll progress and completion status

# For thin-provisioned block devices: discard every mapped block
sudo blkdiscard --secure /dev/vg0/scratch
```

`nvme format --ses=2` is the fastest correct answer for a drive you are reselling, and `nvme sanitize -a 4` is the strongest when the drive supports it. Check capability first with `nvme id-ctrl /dev/nvme0n1 | grep -i sanicap`; if the sanitize capability field is zero, fall back to format with `--ses=1`.

A warning that costs people their data: `blkdiscard` is irreversible and takes `--secure` support for granted. Run `lsblk -o NAME,SIZE,MODEL,DISC-GRAN,DISC-MAX` first and confirm you are pointing at the right device. There is no undo.

## 5. LUKS crypto-erase — the only method that scales

If the drive was encrypted before any data touched it, sanitization collapses to a single operation: destroy the key slots. Everything else on the platter or in the NAND becomes indistinguishable from random noise, including snapshots, remapped blocks, and the controller's spare area.

```bash
# Irreversibly destroy all keyslots (the volume becomes unrecoverable)
sudo cryptsetup luksErase /dev/sdb1

# Or, if you may still want the header for forensics, erase only the keys
sudo cryptsetup erase /dev/sdb1

# Verify: the header should now report no usable keyslots
sudo cryptsetup luksDump /dev/sdb1 | grep -iE "keyslots|Key Slot"
```

This is why "encrypt from day one" is the single best decommissioning strategy you can adopt: it turns a two-hour sanitization problem into a two-second one, and it works identically on HDD, SATA SSD and NVMe. If you already run encrypted volumes, our [LUKS and encrypted swap guide](../2026-06-03-self-hosted-encrypted-swap-luks-dm-crypt-zram-guide/) covers the header backup discipline that makes `luksErase` safe to run — and why you should keep a header backup for volumes you intend to keep.

## How to verify a wipe actually worked

Never ship a drive on the strength of the wiping tool's own claim. Sample-read from the raw device, skipping the partition table and any filesystem metadata that the tool may have rewritten:

```bash
# Sample 16 MiB at four offsets and check for non-zero bytes
for off in 64 1024 4096 8192; do
  printf "offset %s MiB: " "$off"
  sudo dd if=/dev/sdb bs=1M skip=$off count=16 status=none | od -An -tx1 | tr -d ' \n' | tr -d '0' | wc -c
done
# Output should be 0 for every offset (no non-zero nibbles found)

# Confirm the device no longer exposes the old filesystem signature
sudo blkid /dev/sdb   # expected: no output, or "does not contain a recognised filesystem"
```

`blkid` producing nothing is a stronger signal than any overwrite count: it means the filesystem superblock and partition signature are gone, which is precisely what a forensic tool would look for first. For a formal asset record, capture `smartctl -a` before and after, and store the nwipe log next to the serial number.

## The decommissioning runbook, in order

1. **Inventory** — `lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN` and record serials; this is the list your asset record refers to.
2. **Check health first** — `smartctl -a /dev/sdX` and note reallocated sectors and power-on hours. A drive failing SMART is a destroy candidate, not a resale candidate.
3. **Identify the method** — encrypted? crypto-erase. SATA? `hdparm`. NVMe? `nvme sanitize`. Booting a whole machine? nwipe.
4. **Unmount everything** — `findmnt -S /dev/sdX1` and `swapoff` any swap partition on the device; an active swap partition is the classic reason a wipe "completes" while leaking pages.
5. **Erase** — run the chosen method, and log the start and end time.
6. **Verify** — sampled readback plus `blkid`, as above.
7. **Record** — serial, method, duration, verification result. Attach the nwipe log if you used it.

## Pitfalls worth the read

- **`rm -rf` and `mkfs` are not sanitization.** Both leave the data blocks intact; only the pointers change.
- **DBAN is not suitable for SSDs.** It was written for magnetic media, cannot address over-provisioned blocks, and on some drives the extra passes just burn endurance.
- **A frozen ATA drive silently refuses the erase command.** Check for `frozen` in `hdparm -I` output before you conclude that the drive is broken.
- **Swap partitions survive wipe attempts.** If a swap device on the same disk is active, pages can be written back mid-wipe. Disable swap on the device first.
- **`shred` cannot see snapshots.** On btrfs or ZFS, the data you deleted lives in a snapshot until the snapshot is destroyed. Delete the snapshots, then the dataset.
- **Overwrite counts above one are theatre on flash.** One pass plus verification, or a firmware erase, is the defensible standard. Seven-pass Gutmann belongs to 1996 hardware.
- **Keep the drive powered and mounted read-only after verification** until it ships. A "wiped" drive that boots a live OS again can pick up new writes from a stray service.

## Why handle this yourself instead of paying for a wiping service

A commercial IT asset disposition vendor charges per drive and wants a chain-of-custody form for anything they collect. For a homelab or a small team, the entire process above is free, takes fifteen minutes per drive, and produces better documentation than most vendors hand you. More importantly, doing it yourself forces the inventory discipline that makes the rest of your storage work sane: once you have a spreadsheet of serials, wipe methods and verification results, you also know which drives are worth keeping.

If a drive fails verification or SMART, do not hand it to a buyer — move straight to physical destruction. Our [data recovery guide](../2026-05-25-linux-data-recovery-tools-ddrescue-testdisk-photorec-guide/) covers the opposite direction of this workflow, and the [disk imaging guide](../2026-06-07-self-hosted-disk-imaging-cloning-clonezilla-partclone-g4l-guide/) is what you want when the goal is cloning a drive rather than erasing it. For the wear-leveling background that explains why overwrite passes are unreliable on flash, see our [SSD endurance planning write-up](../2026-11-20-ssd-endurance-planning-dwpd-tbw-write-amplification-2026/) and the [TRIM and discard guide](../2026-06-02-linux-ssd-trim-block-discard-fstrim-blkdiscard-systemd-guide/).

## FAQ

**Is one overwrite pass enough to sanitize a modern SSD?**
No, and it is not really about the number of passes. On flash media the controller decides which physical blocks your logical writes land in, so no host-side overwrite can guarantee coverage of over-provisioned or retired blocks. Use the drive's firmware erase (`hdparm --security-erase`, `nvme sanitize`) or crypto-erase an encrypted volume instead.

**Does `shred` work on btrfs or ZFS?**
Not reliably. Both filesystems are copy-on-write, so an overwrite lands in new blocks while the original data remains in older blocks or snapshots until they are destroyed. `shred` is appropriate for individual files on ext4 without snapshots, and for wiping free space on a volume you will keep.

**How long does ATA Secure Erase take?**
Minutes, not hours — commonly 2 to 10 minutes for a 1 TB SATA SSD, because the controller erases in parallel. A spinning disk may take longer. If the command returns immediately and the drive still mounts, the erase did not run; check whether the drive was frozen or the password step failed.

**Can I recover data after `cryptsetup luksErase`?**
No. `luksErase` overwrites the keyslots, so the master key that decrypts the volume is gone. This is the intended property. Keep a header backup only for volumes you intend to keep — a header backup of a volume you are sanitizing defeats the entire exercise.

**What is the difference between Clear, Purge and Destroy in NIST SP 800-88?**
Clear removes data through logical techniques such as overwrite and is appropriate for reuse inside the same trust boundary. Purge uses firmware-level techniques (ATA Secure Erase, NVMe sanitize, crypto-erase) and is appropriate for media leaving your control. Destroy means physically shredding or degaussing the media, and is the only option for drives that fail verification.

**Do I need to wipe a drive I am RMA-ing to the manufacturer?**
Yes. A warranty replacement does not imply a trusted data path, and drives are frequently refurbished and resold. Use the same procedure, keep the log, and note the RMA number in your asset record so the drive can be traced if it reappears.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Selling a Used SSD? Wipe It Properly: nwipe vs shred vs hdparm Secure Erase (2026)",
  "description": "A practical 2026 guide to sanitizing drives before resale, RMA or recycling: nwipe, GNU shred, ATA Secure Erase, NVMe sanitize and LUKS crypto-erase, with real commands and a verification procedure.",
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
