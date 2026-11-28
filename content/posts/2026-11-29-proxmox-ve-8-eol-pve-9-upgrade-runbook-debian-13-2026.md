---
title: "Proxmox VE 8 Reached End of Life on 31 August 2026: The PVE 9 Upgrade Runbook (Debian 13 Trixie)"
date: "2026-11-29"
tags: ["proxmox", "virtualization", "upgrade", "eol", "debian", "homelab"]
draft: false
description: "Proxmox VE 8 stopped receiving updates on 31 August 2026. A verified PVE 9 upgrade runbook: pve8to9 pre-checks, Debian 13 apt sources, Ceph Squid, cluster order, and rollback limits."
---

# Proxmox VE 8 Reached End of Life on 31 August 2026: The PVE 9 Upgrade Runbook (Debian 13 Trixie)

Proxmox VE 8 hit end of life on **31 August 2026** — three months ago. If your hypervisor is still reporting `8.4` from `pveversion -v`, it has not received a security update since summer, and the repository it is pointed at is now a museum piece.

The upgrade to Proxmox VE 9 is not a scary one, but it is a **distribution-level** upgrade: PVE 9.0 moved the base from Debian 12 "Bookworm" to Debian 13 "Trixie", and with it came QEMU 10.0.2, LXC 6.0.4, Ceph Squid 19.2.3 and ZFS 2.3.3. That is a lot of moving parts underneath a guest workload you cannot afford to lose.

This runbook covers the pre-flight script, the exact apt changes, cluster and HA ordering, what genuinely breaks, and — importantly — the three things you can no longer undo once you cross.

## TL;DR — Quick Verdict

**In-place upgrade, node by node, with `pve8to9 --full` as the gate.** For a standard PVE 8 host the whole operation is 45–90 minutes per node including reboot and verification.

**Upgrade the operating system and Ceph as two separate projects.** PVE 9 ships Ceph Squid; jumping Debian and Ceph in one `dist-upgrade` is how people lose a storage cluster.

**Do not `zpool upgrade` until you are certain you will not roll back.** ZFS feature flags are one-way.

**If the host carries years of hand-patched third-party repos and custom kernel modules, reinstall instead.** The evacuate-reinstall-rejoin path is faster than fighting module builds, and it is fully supported by the cluster.

**PVE 8 is not "still fine".** It is unpatched. The clock is no longer a warning; it already expired.

## Support Status, Verified 29 November 2026

| Version | Released | Base OS | End of life | Status today | Component highlights |
|---|---|---|---|---|---|
| **PVE 9** | 5 Aug 2025 | Debian 13 "Trixie" | Not announced | **Current — 9.3 (25 Nov 2026)** | QEMU 10.0.2, LXC 6.0.4, Ceph Squid 19.2.3, ZFS 2.3.3, SDN Fabrics, HA affinity rules |
| **PVE 8** | 22 Jun 2023 | Debian 12 "Bookworm" | **31 Aug 2026** | **Unsupported** (last: 8.4, Apr 2025) | QEMU 8.x, Ceph Reef |
| **PVE 7** | 6 Jul 2021 | Debian 11 "Bullseye" | 31 Jul 2024 | Unsupported | Ceph Quincy |
| **PVE 6** | 16 Jul 2019 | Debian 10 "Buster" | 30 Sep 2022 | Unsupported | Ceph Octopus |

Proxmox VE 9.0 was announced as the company's 20th-year release, with a stated install base of more than **1.6 million hosts**, 31 interface languages and roughly 225,000 community members. It is published under AGPLv3, and the free `pve-no-subscription` repository carries the same packages as the enterprise repository minus the support contract — which is exactly what most self-hosted deployments run.

The feature list matters less than three operational facts: the base distribution changed, the kernel changed, and the storage layer gained capabilities (snapshots on thick-provisioned LVM shared storage, SDN Fabrics for routed fabrics and Ceph full-mesh) that require a coherent PVE 9 cluster to use. A mixed 8/9 cluster gets none of them.

## Decision Matrix: In-Place, Reinstall, or Leave?

| Your situation | Recommended path | Why |
|---|---|---|
| Standard PVE 8 host, no exotic repos | **In-place upgrade** | Fastest, preserves local storage and config |
| 2+ node cluster | **In-place, one node at a time** | Rolling upgrade with quorum maintained throughout |
| Heavy third-party kernel modules (custom NIC drivers, vendor storage) | **Evacuate, reinstall, rejoin** | Module rebuilds against a new kernel are the main upgrade casualty |
| Running Ceph Reef | **OS upgrade first, then Ceph to Squid** | Two independent risk windows beat one combined one |
| Homelab with snapshot-capable storage | **In-place** — and take a VM-level backup first | Rollback via snapshots is realistic here |
| Evaluating hypervisors anyway | **Compare before you commit** | An EOL moment is the cheapest time to reconsider |

## Pre-Flight: The `pve8to9` Script Is the Gate

Proxmox ships an upgrade checker named `pve8to9` inside `pve-manager`. It exists specifically to find the configurations that will break, and it is the difference between a routine upgrade and a 2 a.m. debugging session.

```bash
# First, be fully current on 8.x
apt update
apt dist-upgrade
pveversion -v

# Then run the checklist, in full mode
pve8to9 --full
```

Run it, and then **read the output rather than skimming it**. The script flags unsupported storage configurations, leftover packages from removed features, third-party repositories that will not resolve against Trixie, and kernel modules that need attention. `--full` makes it check VMs and containers too, which is slower and considerably more useful.

Do not start the upgrade while the checker is reporting failures. Every warning it prints is cheaper to fix on 8.x than on a half-upgraded 9.x.

### Take configuration and guest backups you can actually restore

```bash
install -d -m 0700 /root/pve-preupgrade
tar czf /root/pve-preupgrade/etc-pve-$(date +%F).tar.gz \
  /etc/pve /etc/network/interfaces /etc/apt /etc/systemd/network 2>/dev/null

# Guest-level backups to separate storage
vzdump --all --mode snapshot --compress zstd \
  --dumpdir /mnt/backup/pve-preupgrade --notes-template 'pre-pve9'
```

`/etc/pve` is a FUSE filesystem backed by the cluster database. A tarball of it is not a supported restore mechanism for cluster state, but it is invaluable for reconstructing storage definitions and VM configs when a node refuses to come back. Pair it with real guest backups — those are the ones that matter.

### Verify `ifupdown2` before you reboot anything

```bash
dpkg -l ifupdown2 | tail -2
```

Proxmox networking depends on `ifupdown2`, not classic `ifupdown`. If both are present, or if `ifupdown` has taken over `/etc/network/interfaces` handling, the node can come back from the upgrade **without network** — which on a remote host means a console session or a rescue boot. Fix it before the upgrade, not after.

## The In-Place Upgrade, Step by Step

### Step 1: Deal with third-party repositories first

```bash
ls /etc/apt/sources.list.d/
```

Disable anything that is not Proxmox or Debian — Docker's repository, vendor GPU repositories, monitoring agents, ZFS from external sources. A Trixie `apt update` against a Bookworm-era third-party repo either fails outright or, worse, succeeds and pulls a package that conflicts with the new base.

Move them aside rather than deleting them; you will re-add the Trixie equivalents afterwards:

```bash
mkdir -p /root/pve-preupgrade/disabled-repos
mv /etc/apt/sources.list.d/<vendor>.list /root/pve-preupgrade/disabled-repos/
```

### Step 2: Repoint apt at Trixie

```bash
cat > /etc/apt/sources.list <<'EOF'
deb http://deb.debian.org/debian trixie main contrib non-free-firmware
deb http://deb.debian.org/debian trixie-updates main contrib non-free-firmware
deb http://security.debian.org/debian-security trixie-security main contrib non-free-firmware
EOF

cat > /etc/apt/sources.list.d/pve-no-subscription.list <<'EOF'
deb http://download.proxmox.com/debian/pve trixie pve-no-subscription
EOF
```

If the host is on a subscription, keep the enterprise line and change `bookworm` to `trixie` in it instead — but never enable both enterprise and no-subscription on the same host.

### Step 3: Ceph gets its own repository, and its own project

```bash
cat > /etc/apt/sources.list.d/ceph.list <<'EOF'
deb http://download.proxmox.com/debian/ceph-squid trixie no-subscription
EOF
```

PVE 9 ships **Ceph Squid 19.2.3**. If you are coming from Reef (18.x), that is a Ceph major upgrade, and Ceph major upgrades have their own rules: one daemon type at a time, health checks green between steps, and no simultaneous Debian upgrade. Do the OS first, confirm the cluster is healthy on Squid's repositories, then perform the Ceph upgrade on a separate maintenance window.

### Step 4: Run the distribution upgrade

```bash
apt update
apt dist-upgrade
```

Read the package list before confirming. If apt proposes to **remove** `proxmox-ve`, `pve-manager` or `corosync`, stop and investigate — that is the signature of a repository misconfiguration, not a normal upgrade.

### Step 5: Reboot and verify

```bash
reboot
```

Then, once it is back:

```bash
pveversion -v
pvecm status
pvesm status
zpool status -x
systemctl --failed
qm list && pct list
```

`pveversion -v` should show a 9.x kernel and 9.x packages. `zpool status -x` should print `all pools are healthy`. `pvecm status` should show quorum. Anything in `systemctl --failed` gets fixed before you touch the next node.

## Clusters: Order of Operations Is the Whole Job

A PVE cluster is upgraded **one node at a time**, never in parallel. The mixed-version window is supported for the duration of the upgrade, not as a permanent state.

### Put the node in maintenance mode first

If HA is managing guests on that node, let HA move them rather than shutting VMs down by hand:

```bash
ha-manager crm-command node-maintenance enable pve1
# ... upgrade pve1 ...
ha-manager crm-command node-maintenance disable pve1
```

This is the difference between an orderly migration and a set of guests that restart on a node you were about to reboot.

### Confirm quorum between nodes

```bash
pvecm status | grep -E "Nodes|Expected votes|Quorate"
```

After each node returns, confirm it rejoined and that the cluster is still quorate before starting the next one. A cluster that lost quorum during an upgrade will happily let you upgrade the next node into an unrecoverable state.

### Watch for the SDN and HA feature gap

SDN Fabrics and HA affinity rules are PVE 9 features. A cluster containing any PVE 8 node cannot use them consistently, and the API will behave differently depending on which node answers. Finish the rollout — do not park a cluster at "mostly 9" for weeks.

## What Actually Breaks, and How to Get Past It

**1. Third-party kernel modules.** NVIDIA drivers, out-of-tree NIC drivers and vendor storage modules must be rebuilt against the PVE 9 kernel. Check availability before you upgrade, not after:

```bash
apt list --installed 2>/dev/null | grep -iE "dkms|nvidia|r8168|zfs"
```

If the module has no Trixie-compatible build, that host is a reinstall candidate, not an upgrade candidate.

**2. `zpool upgrade` is a one-way door.** PVE 9 ships ZFS 2.3.3, which can add devices to existing RAIDZ pools and enables newer feature flags. Running `zpool upgrade` makes the pool unreadable by the PVE 8 kernel you might want to roll back to. Wait until the node has been stable for a week.

**3. Thick-provisioned LVM snapshots need a storage edit.** The new capability applies to LVM-thick storage on shared iSCSI/FC backends, but an existing storage definition does not gain it silently. Verify with `pvesm status` and the storage configuration in the UI before promising anyone snapshots on the SAN.

**4. Ceph and Debian do not upgrade together.** Two independent major changes in one window means an ambiguous failure and no clean rollback boundary.

**5. Network configuration drift.** If `ifupdown2` was not the active network manager, the node comes back without connectivity — the single most common way an in-place upgrade turns into a physical visit.

**6. Backup jobs that reference removed storage.** After a storage definition changes, scheduled `vzdump` jobs fail silently into their logs. Re-run one job manually after the upgrade and read the output.

## Path 2: Evacuate, Reinstall, Rejoin

For a host with a long history of local modifications, a clean install is faster and produces a better result:

```bash
# 1. Migrate guests off the node
ha-manager crm-command node-maintenance enable pve1

# 2. Capture the config you need to rebuild
cp -a /etc/pve/storage.cfg /etc/network/interfaces /root/pve-preupgrade/ 2>/dev/null

# 3. Reinstall PVE 9 from the current ISO, then rejoin
pvecm add <existing-cluster-ip>
```

The cluster tolerates a member being absent for the duration of a reinstall as long as quorum survives. This path also gives you a clean package database — no Bookworm-era leftovers, no orphaned third-party repos to chase.

## FAQ

### Is Proxmox VE 8 still supported?

No. Proxmox VE 8 reached end of life on **31 August 2026**. It no longer receives security or bug-fix updates. The last 8.x release was 8.4. Hosts still running it should be upgraded to PVE 9, which was released on 5 August 2025 and is currently at 9.3 (25 November 2026).

### What is `pve8to9` and do I have to run it?

`pve8to9` is Proxmox's official pre-upgrade checker, shipped in the `pve-manager` package. It inspects the host for configurations that will break during the move to Debian 13 and reports them before you change anything. Running it with `--full` also checks VMs and containers. You should treat a non-clean report as a hard stop.

### Can I upgrade Proxmox VE 8 to 9 without reinstalling?

Yes — that is the normal path. Repoint `/etc/apt/sources.list` and the Proxmox repository from `bookworm` to `trixie`, run `apt dist-upgrade`, and reboot. The upgrade is in-place and preserves local storage, VM definitions and cluster membership.

### Do I need to upgrade Ceph at the same time?

No, and you should not. PVE 9 ships Ceph Squid 19.2.3; if you are on Reef, treat the Ceph major upgrade as a separate maintenance window with its own health checks. Combining a Debian major upgrade with a Ceph major upgrade removes your ability to tell which change caused a failure.

### Can a PVE 8 node stay in a cluster with PVE 9 nodes?

Only during the upgrade window. Mixed-version clusters are expected while you roll through the nodes one at a time, but PVE 9 features such as SDN Fabrics and HA affinity rules behave inconsistently when some nodes are still on 8. Finish the rollout promptly rather than parking the cluster at a mixed state.

### How long does the upgrade take, and what is the rollback?

A standard single node takes roughly 45–90 minutes including the reboot and verification. Rollback is limited: you can restore guest backups and rebuild a node, but you cannot downgrade a data directory or revert `zpool upgrade`. Take guest-level backups before you begin — that is your real rollback.

### Does the mobile interface change anything for API users?

The PVE 9 mobile interface was rebuilt on a new widget toolkit, but the API surface is the versioned one you already use. Automation against `/api2/json` continues to work; only browser-side presentation changed.

If you are weighing hypervisors rather than upgrading one, our [Proxmox VE vs XCP-ng vs oVirt comparison](../proxmox-ve-vs-xcp-ng-vs-ovirt-self-hosted-virtualization-guide-2026/) covers the architectural differences. For fleets that have outgrown single-host management, the [Proxmox multi-cluster management guide](../2026-10-28-proxmox-multi-cluster-management-proxcenter-pegaprox-pdm/) covers ProxCenter, PegaProx and Proxmox Datacenter Manager. And once the upgrade is done, our [Proxmox VE monitoring guide](../2026-11-13-proxmox-ve-monitoring-pulse-proxmenux-prometheus-grafana/) covers the Pulse, ProxMenux and Prometheus paths for keeping an eye on the new version.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Proxmox VE 8 Reached End of Life on 31 August 2026: The PVE 9 Upgrade Runbook (Debian 13 Trixie)",
  "description": "Proxmox VE 8 stopped receiving updates on 31 August 2026. A verified PVE 9 upgrade runbook: pve8to9 pre-checks, Debian 13 apt sources, Ceph Squid, cluster order, and rollback limits.",
  "datePublished": "2026-11-29",
  "dateModified": "2026-11-29",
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
