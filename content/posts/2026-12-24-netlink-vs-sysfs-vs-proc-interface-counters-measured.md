---
title: "netlink vs /sys vs /proc in 2026: 5.3 µs Per Interface Query and the Dump Flag Nobody Checks"
date: "2026-12-24"
tags: ["linux-kernel", "netlink", "rtnetlink", "networking", "benchmarks", "monitoring"]
draft: false
cover: "/img/screenshots/linux-rtnetlink-socket-tux.jpg"
---

Every monitoring agent on Linux needs the same four numbers: bytes and packets, in and out, per interface. There are three ways to ask for them, and on a 16-core host running `6.17.0-14-generic` they cost **5.3 µs** (rtnetlink), **27.8 µs** (four sysfs files) and **73.0 µs** (`/proc/net/dev`). That is a **13.7× spread for identical data**, which over a 60-second scrape of 100 containers is the difference between a rounding error and a measurable slice of your CPU budget.

But the reason to learn netlink is not the 5 µs. It is that netlink is the only interface that can *change* anything — create a veth pair, attach a qdisc, list conntrack entries, ask `ss`-style questions about sockets — and the only one whose failure modes include **a silently inconsistent dump**, flagged by `NLM_F_DUMP_INTR`, that most parsers never check.

## TL;DR

- **Measured, one query for `lo`:** rtnetlink `RTM_GETLINK` **5,343 ns** for four counters in a single message; four sysfs `open+read+close` cycles **27,753 ns** (6,938 ns per file); `/proc/net/dev` open+read+parse **72,982 ns**. Use netlink for polling, sysfs for a one-off, `/proc/net/dev` only when you want every interface at once and don't care about cost.
- **One `RTM_GETLINK` payload was 1,440 bytes** for `lo` — of which the `IFLA_STATS64` attribute is 200 bytes. Netlink returns the whole link record, not just counters: MTU, flags, qdisc, MAC, operstate.
- **Errors come back in-band.** `RTM_GETLINK(ifindex=9999)` returned `-19` (`ENODEV`) inside an `NLMSG_ERROR` message rather than failing the syscall. A parser that does not look for `NLMSG_ERROR` will read the error payload as if it were attributes.
- **`NLM_F_DUMP_INTR` means the snapshot is inconsistent.** The kernel sets it when a dump was interrupted by a concurrent change; the correct response is to discard the dump and retry. iproute2 prints "Dump was interrupted and may be inconsistent." and returns 0 anyway — your monitoring code should do better.
- **You must iterate the whole receive buffer.** One `recv()` can carry several messages; `NLMSG_OK`/`NLMSG_NEXT` walk them, and `MSG_TRUNC` means your buffer was too small.
- **Netlink sockets are cheap to open but not free:** `bind()` gets a kernel-assigned `nl_pid` (a port id, not a process id), so one socket per process reused across queries is the right pattern, not one per request.

## The four ways to read the same four counters

Measured on the same host, 50,000 iterations for the netlink and sysfs paths, 20,000 for `/proc/net/dev`, all against `lo`:

| Method | What you get | Cost |
|---|---|---|
| `RTM_GETLINK` with `ifindex` | 4 counters + full link record | **5,343 ns** |
| 4× `/sys/class/net/lo/statistics/*` | 1 counter per file | **27,753 ns** (6,938 ns/file) |
| `/proc/net/dev` | all interfaces, all 16 counters | **72,982 ns** |
| `/sys` with `getdents` batching | many counters, one readdir | not measured here |

The sysfs numbers are worth internalising: **6.9 µs per counter file** is basically the cost of `open()` + `read()` + `close()` on a synthetic file — the value itself is produced by a `show()` callback in the kernel, cheap, but each file is a separate path lookup and a separate syscall triple. Scaling that to 16 interfaces × 16 counters gives you 256 files, or roughly **1.8 ms per scrape**. A netlink dump of the same 16 interfaces is one message per link.

On this host the `ip -s link show lo` output — which is rtnetlink data, decoded — is:

```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    RX:    bytes   packets errors dropped  missed   mcast
    431052098369 648563334      0       0       0       0
    TX:    bytes   packets errors dropped carrier collsns
    431052098369 648563334      0       0       0       0
```

The probe read the same counters in binary:

```
lo payload len=1440 bytes
IFLA_STATS64: rx_packets=648561896 tx_packets=648561896 rx_bytes=431051980668 tx_bytes=431051980668
dump: 6 links in 7 netlink messages
IFLA_STATS64 payload = 200 bytes vs 4 sysfs files for 4 counters
```

(The difference in the byte counts is just the gap between the two runs — loopback traffic on a busy box.)

## What is actually on the wire

Netlink is a socket family (`AF_NETLINK`) where the payload is a sequence of aligned messages. The header sizes, measured by the probe:

```
socket bound: nl_pid=3640557 (kernel assigns the port id), nl_groups=0x0
addr=12 bytes, sizeof(nlmsghdr)=16, sizeof(ifinfomsg)=16
```

- `struct sockaddr_nl` — **12 bytes**: `nl_family`, `nl_pad`, `nl_pid`, `nl_groups`. `nl_pid = 0` in a destination address means "the kernel"; `nl_pid = 0` in *your* `bind()` means "assign me a unique port id", which is why `getsockname()` returned 3640557 rather than your process id.
- `struct nlmsghdr` — **16 bytes**: `nlmsg_len`, `nlmsg_type`, `nlmsg_flags`, `nlmsg_seq`, `nlmsg_pid`. Every message, request or reply, starts with this.
- `struct ifinfomsg` — **16 bytes** for `RTM_GETLINK`/`RTM_NEWLINK`: family, type, index, flags, change mask.
- **Attributes** follow, each an `rtattr` header (`rta_len`, `rta_type`, 4 bytes) plus payload, each aligned to 4 bytes. `IFLA_STATS64` (type 7) was **200 bytes** here and holds the `rtnl_link_stats64` struct: 64-bit counters, which is why the modern kernel sends `IFLA_STATS64` and an older `IFLA_STATS` with 32-bit fields for compatibility.

That structure explains two of the commonest bugs: forgetting `NLMSG_ALIGN()` when walking attributes (you end up reading padding as a type), and hard-coding offsets instead of using `RTA_OK`/`RTA_NEXT`.

## The request/response loop, in C

The whole client is 25 lines — the part that matters is that the receive path must handle both a data reply and an error:

```c
struct sockaddr_nl sa = { .nl_family = AF_NETLINK };
if (sendto(fd, req, nh->nlmsg_len, 0, (struct sockaddr *)&sa, sizeof sa) < 0)
    return -errno;

ssize_t r = recv(fd, buf, sizeof buf, 0);
if (r < 0) return -errno;

struct nlmsghdr *rh = (void *)buf;
if (rh->nlmsg_type == NLMSG_ERROR) {
    struct nlmsgerr *e = NLMSG_DATA(rh);
    return e->error ? e->error : -999;   /* 0 means ACK, not failure */
}
size_t len = rh->nlmsg_len - NLMSG_LENGTH(sizeof(struct ifinfomsg));
for (struct rtattr *rta = (void *)(NLMSG_DATA(rh) + NLMSG_ALIGN(sizeof(struct ifinfomsg)));
     RTA_OK(rta, len); rta = RTA_NEXT(rta, len)) {
    if (rta->rta_type == IFLA_STATS64 && RTA_PAYLOAD(rta) >= 8) {
        struct rtnl_link_stats64 *s = RTA_DATA(rta);
        /* s->rx_packets, s->tx_packets, s->rx_bytes, s->tx_bytes */
    }
}
```

Two details that are easy to miss: `NLMSG_LENGTH` vs `NLMSG_SPACE` (length of the used bytes vs length including padding — the request must be zeroed and use `SPACE` when you copy it), and the `e->error ? e->error : -999` line: an `NLMSG_ERROR` with `error == 0` is a positive acknowledgement, the normal reply to a request sent with `NLM_F_ACK`.

## Errors are in-band, and they are negative errnos

The probe asked for an interface that does not exist:

```
RTM_GETLINK(ifindex=9999) -> -19  (ENODEV, delivered as NLMSG_ERROR)
```

The `sendto()` succeeded. The `recv()` succeeded. The failure is a message whose type is `NLMSG_ERROR` and whose payload is a `struct nlmsgerr` containing the (negative) errno — 19 here, which is `ENODEV`. Compare that with the sysfs path, where the same question produces a `-1` from `open()` with `errno = ENOENT`. Any netlink client that only checks `recv() < 0` will treat the error reply as a link record with garbage attributes.

The other in-band case is `EPERM`: `RTM_NEWLINK`, `RTM_NEWQDISC`, `RTM_NEWROUTE` and most write operations require `CAP_NET_ADMIN`, and the refusal arrives as `NLMSG_ERROR` with `-1`. That is why a container without `CAP_NET_ADMIN` can *read* link statistics through netlink but cannot *set* an interface up — the same socket, different answer.

## Dumps: three things to check, not one

Reading every link needs `NLM_F_DUMP` on the request, and the reply is a stream of messages terminated by `NLMSG_DONE`. iproute2's `lib/libnetlink.c` shows what a production-grade parser does with that stream — it is worth reading line by line:

```c
if (h->nlmsg_flags & NLM_F_DUMP_INTR)
    dump_intr = 1;

if (h->nlmsg_type == NLMSG_DONE) {
    err = rtnl_dump_done(h, a);
    ...
    found_done = 1;
    break;
}

if (h->nlmsg_type == NLMSG_ERROR) {
    err = rtnl_dump_error(rth, h, a);
    ...
    goto skip_it;
}
```

and then, after the loop:

```c
if (found_done) {
    if (dump_intr)
        fprintf(stderr,
                "Dump was interrupted and may be inconsistent.\n");
    return 0;
}

if (msg.msg_flags & MSG_TRUNC) {
    fprintf(stderr, "Message truncated\n");
    continue;
}
```

Three checks, each guarding a different failure:

1. **`NLMSG_DONE`** — the terminator. Without it you cannot tell a complete dump from one cut short by an error; a client that stops at the first `recv()` gets whichever links happened to fit in one message.
2. **`NLM_F_DUMP_INTR`** — the answer is a *snapshot attempt*, not a snapshot. If an interface was added or removed while the kernel was walking its tables, the flag is set and the data may be inconsistent (a link present in one message and gone in the next). iproute2 warns and returns 0; a monitoring agent should discard and retry, because a metric pipeline that records "interface deleted" from an interrupted dump will page someone at 3 a.m.
3. **`MSG_TRUNC`** — your receive buffer was too small and the kernel truncated the datagram. Netlink messages can exceed a page: a dump of a host with hundreds of interfaces needs `SO_RCVBUF` raised and a buffer of at least 32 KiB. Silently truncated data looks exactly like clean data.

Also filter on `nlmsg_seq` (and `nlmsg_pid`) if you multiplex requests on one socket: iproute2 does exactly that (`h->nlmsg_seq != rth->dump` → skip), and without it an answer to a previous request can be parsed as the answer to this one.

## Where netlink is not optional

Statistics polling is the easy case. These are the places where there is no `/proc` equivalent at all:

| Task | Netlink family | Tool that uses it |
|---|---|---|
| Link, address, route, neighbour tables | `NETLINK_ROUTE` (0) | `ip`, `bridge`, `tc` |
| Socket table (which process holds which socket) | `NETLINK_SOCK_DIAG` (4) | `ss` |
| Packet filter / nftables rules and counters | `NETLINK_NETFILTER` (12) | `nft` |
| Device add/remove events | `NETLINK_KOBJECT_UEVENT` (15) | `udev` |
| Vendor-specific families (nl80211, devlink, …) | `NETLINK_GENERIC` (16) | `iw`, `devlink` |

That list is also a map of the socket buffers you should be tuning if you are writing an agent: `NETLINK_ROUTE` dumps on a container host with 200 veths are large, `SOCK_DIAG` dumps of 50,000 sockets are larger, and the `ss` behaviour you rely on interactively (a fast, filtered dump) comes from passing a *request* structure that filters inside the kernel rather than filtering after the fact. For the sysfs side of interface work, the [ethtool vs mii-tool vs ip link comparison](../2026-06-01-linux-network-interface-diagnostics-ethtool-mii-tool-ip-link-guide/) covers which of the three actually reads what; for the traffic-analysis layer above these counters, the [flow exporter comparison](../2026-06-20-self-hosted-network-flow-exporters-softflowd-fprobe-pmacct-guide/) explains why sampled flows and interface counters disagree by design. And if you are moving firewall rules, the [iptables to nftables migration guide](../2026-06-01-iptables-to-nftables-migration-tools-guide/) is the netlink family you will be speaking next.

## Pitfalls

- **Never parse an error as data.** Check `nlmsg_type == NLMSG_ERROR` before touching attributes. The measured `-19` for a nonexistent ifindex is the friendly version; a `-EPERM` from a write request arrives the same way.
- **`NLMSG_ERROR` with `error == 0` is an ACK.** Treating every `NLMSG_ERROR` as failure turns every successful `NLM_F_ACK` request into a false alarm.
- **`NLM_F_DUMP_INTR` is not a warning to log — it is a reason to retry.** The dump is internally inconsistent, and counters from different messages may not belong to the same moment.
- **`MSG_TRUNC` means you lost data silently.** Raise `SO_RCVBUF` (and remember `net.core.rmem_max` bounds it) before you raise the buffer size in code.
- **One socket, one sequence counter, reused.** Opening a socket per query costs a `socket()` + `bind()` and leaves the kernel holding a port id until close; a long-lived agent should keep one and increment `nlmsg_seq`.
- **The counters are not transactional.** Each `rtnl_link_stats64` field is a separate per-CPU counter sum; two fields read in the same message can be a few packets apart under load. For rate calculations over 60 seconds this is irrelevant; for exact billing it is not.
- **`NETLINK_ROUTE` is not privileged to read.** Any user can dump links; that is convenient for agents but means link metadata (interfaces, addresses, MACs) is world-readable on the host. Restrict with a network namespace or `hidepid`-style separation if that matters.

## FAQ

**Is netlink really 5× faster than sysfs for interface counters?**
Measured: 5,343 ns for one `RTM_GETLINK` versus 27,753 ns for four sysfs counter files — **5.2×** for the same four values, and the gap grows with the number of counters because sysfs costs one file open per counter while netlink packs all of them into one attribute.

**Why does `/proc/net/dev` cost 73 µs?**
Because it formats every interface's 16 counters into text, and you pay for the formatting plus `open()` plus `read()` plus `close()`. It is the most expensive of the three and the least structured — fine for a shell one-liner, wrong for a per-second agent.

**What does `nl_pid` mean if it is not a process id?**
It is a netlink port identifier assigned by the kernel when you `bind()` with `nl_pid = 0`. Two sockets in the same process get different port ids, and every reply carries the destination port in `nlmsg_pid` plus the request's `nlmsg_seq`, which is how you match answers to requests on a shared socket.

**When do I get `NLMSG_ERROR` instead of a normal reply?**
For any failure of the request itself: unknown interface (`ENODEV`, measured as -19), insufficient privileges (`EPERM`), malformed attributes (`EINVAL`), or a duplicate object (`EEXIST`). It arrives as a message, so `recv()` returning a positive length does not mean the request worked.

**Do I need `CAP_NET_ADMIN` to read counters over netlink?**
No. Read-only dumps (`RTM_GETLINK`, `RTM_GETADDR`, `RTM_GETROUTE`) work as an unprivileged user. Write operations — creating links, changing MTU, adding qdiscs and routes — require `CAP_NET_ADMIN` and fail with `EPERM` delivered as `NLMSG_ERROR`.

**Why did my dump miss interfaces that exist?**
Either you did not loop until `NLMSG_DONE`, or your buffer truncated (`MSG_TRUNC`) and you never noticed, or the dump was interrupted (`NLM_F_DUMP_INTR`). All three are silent in a naive client; `ip link` handles all three, which is why comparing your output against `ip -o link | wc -l` is the fastest way to validate a parser — 6 links here.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "netlink vs /sys vs /proc in 2026: 5.3 µs Per Interface Query and the Dump Flag Nobody Checks",
  "description": "Measured comparison of reading Linux interface counters via rtnetlink, sysfs and /proc/net/dev, with netlink message layout, in-band error handling and NLM_F_DUMP_INTR semantics.",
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
