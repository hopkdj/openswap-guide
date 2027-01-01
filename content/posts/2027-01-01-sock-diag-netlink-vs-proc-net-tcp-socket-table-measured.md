---
title: "SOCK_DIAG vs /proc/net/tcp in 2026: 8.9 µs vs 5,896 µs to Find One Socket (Measured)"
date: "2027-01-01"
tags: ["linux-kernel", "syscalls", "sockets", "benchmarks", "networking", "netlink"]
draft: false
cover: "/img/screenshots/linux-sock-diag-netlink-socket-table-tux.jpg"
---

You want one question answered: *is this TCP connection still open?* Every shell-friendly answer starts by reading `/proc/net/tcp`. On this host, at 2,557 table entries, that read-and-parse costs **6.64 ms** and 383,700 bytes of text. A `SOCK_DIAG` netlink lookup for the same socket costs **8.9 µs** — 663× less — but it only works if you already hold that socket's 8-byte cookie, which means you had to dump the table once anyway.

That asymmetry is the whole story of this interface. `/proc/net/tcp` is a **searchable linear scan**: any process can grep it by port, with no knowledge of the socket. `SOCK_DIAG` is an **identity lookup**: it will not search by port, by address, or by state — it verifies a socket whose full 4-tuple *and* kernel cookie you already have. Above roughly a thousand sockets the netlink dump also becomes the cheaper way to *enumerate* the table, because its per-record cost is less than half.

Measured on this box: 16 vCPU Ryzen 7 7840HS, Linux 6.17.0-14-generic, glibc 2.39, loopback, `NETLINK_SOCK_DIAG` (family 4) via raw netlink from Python, `ss` from iproute2-6.1.0, table sizes 918 / 2,557 / 4,919 entries (baseline 918 comes from other services on this shared network namespace).

**TL;DR:** to *find* a socket you have never seen: read `/proc/net/tcp` (6.64 ms at 2,557 entries) — there is no faster portable way. To *confirm* a socket you already know (cookie in hand): `SOCK_DIAG` request without `NLM_F_DUMP`, **8.9 µs**. To *enumerate everything*: `ss -t -n` is the slowest of the three (8.39–10.51 ms), a raw `SOCK_DIAG` dump is the fastest above ~1,000 entries, and a filtered dump (`idiag_states` = `ESTABLISHED` only) cut 2,557 records to **15** and 5.45 ms to **3.53 ms** — the kernel still walks the table, it just stops serialising what you did not ask for.

## Enumeration: three ways to list every TCP socket

| Table size | `/proc/net/tcp` (read + parse) | `SOCK_DIAG` dump (`NLM_F_DUMP`) | `ss -t -n` (fork/exec + dump + format) |
|---|---|---|---|
| 918 entries | **4.17 ms** (137,850 B) | 4.85 ms (89,604 B) | 7.87 ms |
| 2,557 entries | 6.64 ms (383,700 B) | **5.55 ms** (246,948 B) | 8.39–10.51 ms |
| 4,919 entries | 13.74 ms (738,000 B) | **8.50 ms** (585,728 B) | 25.62 ms |

Two things are worth reading off this table carefully.

**The ranking flips.** At 918 entries `/proc` was faster than the netlink dump (4.17 vs 4.85 ms). By 2,557 entries the dump had overtaken it (5.55 vs 6.64 ms), and at 4,919 entries the dump is **1.6× faster** (8.50 vs 13.74 ms). The dump has the higher fixed cost — a netlink round trip and a full table walk — and the lower per-record cost. Measured marginal cost from the 918 → 4,919 delta: **2,390 ns per record for `/proc`** (adding 4,001 entries cost 9.56 ms) versus **912 ns per record for the dump** (4,001 entries, 3.65 ms). `/proc`'s per-record cost is text formatting and parsing on both sides; the dump's is a 119-byte binary struct you can read with `struct.unpack_from`.

**`ss` is never the fast path.** It performs the same netlink dump and then adds a `fork`/`exec`, netlink receive, and text formatting — 8.39–10.51 ms where the raw dump takes 5.31–5.55 ms at the same table size, and 25.62 ms against 8.50 ms at 4,919 entries. Using `ss` inside a monitoring loop is a 3× tax over the same data; it is the right tool for a human at a terminal and the wrong one inside an agent that already speaks netlink.

## Finding one socket: 8.9 µs versus 5,896 µs

| Method | What it needs to know | p50 | p99 |
|---|---|---|---|
| `SOCK_DIAG` request, no `NLM_F_DUMP` | full 4-tuple + 8-byte kernel cookie | **8.9 µs** | 15.0 µs |
| Scan `/proc/net/tcp` for the port | port number only | **5,896.5 µs** | 6,436.3 µs |

That is **663×** in favour of the netlink lookup, measured over 200 iterations (lookup) and 20 iterations (file scan) at 2,560 table entries. The `/proc` number is not a strawman: it is a tight `bytes.split()` loop over a `read()` of the whole file, which is what every "check if the socket is still there" script does.

And the catch, stated plainly: **you cannot search with it.** `SOCK_DIAG` lookup returns `ENOENT` (−2) unless the request reproduces the socket's identity exactly. The measured field requirements:

| Field in `inet_diag_sockid` | Offset | Zeroed out → |
|---|---|---|
| `idiag_sport` + `idiag_dport` | 0–4 | **ENOENT** |
| `idiag_src` (16 B) | 4–20 | **ENOENT** |
| `idiag_dst` (16 B) | 20–36 | **ENOENT** |
| `idiag_if` (interface index) | 36–40 | **record returned** — not required |
| `idiag_cookie` (8 B) | 40–48 | **ENOENT** |

The cookie is the field that decides the design. It is a per-socket 64-bit value the kernel hands you *in the dump* (observed: `0x001e2a39` in the low word of the first established record, high 32 bits zero) and checks on lookup and on destroy. So the lookup is an *identity verification* primitive: "is the socket I dumped 40 ms ago still this exact socket?" — which is precisely the question a race-free reaper needs to ask before it kills something, and precisely not the question "who owns port 8080".

## The 48-byte sockid, in code

```python
import socket, struct

NETLINK_SOCK_DIAG, SOCK_DIAG_BY_FAMILY = 4, 20
NLM_F_REQUEST, NLM_F_DUMP = 0x01, 0x300


def nl_request(states=0xFFFFFFFF, sockid=b"\x00" * 48, dump=True, seq=1):
    # inet_diag_req_v2: family, protocol, ext, pad, states, sockid[48]
    body = struct.pack("=BBBBI", socket.AF_INET, socket.IPPROTO_TCP, 0, 0, states) + sockid
    return struct.pack("=IHHII", 16 + len(body), SOCK_DIAG_BY_FAMILY,
                       NLM_F_REQUEST | (NLM_F_DUMP if dump else 0), seq, 0) + body


s = socket.socket(socket.AF_NETLINK, socket.SOCK_DGRAM, NETLINK_SOCK_DIAG)
s.send(nl_request())          # dump every TCP socket in this netns
while True:
    buf = s.recv(1 << 20)
    off = 0
    while off + 16 <= len(buf):
        ln, typ = struct.unpack_from("=IH", buf, off)
        if ln < 16:
            break
        if typ == 3:                     # NLMSG_DONE
            raise SystemExit
        if typ == 2:                      # NLMSG_ERROR
            raise OSError(struct.unpack_from("=i", buf, off + 16)[0])
        msg = buf[off + 16:off + ln]      # inet_diag_msg
        state, = struct.unpack_from("=B", msg, 1)
        sockid = msg[4:52]                # 48 bytes: ports, src, dst, if, cookie
        sport, dport = struct.unpack_from("!HH", sockid, 0)
        off += (ln + 3) & ~3
```

The response side is worth knowing: each `inet_diag_msg` starts with `family`, `state`, `timer`, `retrans` as four single bytes, then the 48-byte `sockid` at offset 4, then 20 bytes of counters (`expires`, `rqueue`, `wqueue`, `uid`, `inode`). Your loop must step by `(len + 3) & ~3` — netlink messages are 4-byte aligned and padding is not included in the header's length field.

For the lookup form, the same builder with `dump=False` and a real sockid returned **124 bytes** containing exactly one record. No dump, no iteration, no text.

## `SOCK_DESTROY`: the same cookie, one extra flag

The destroy path (`nlmsg_type = 20` → `21`, `SOCK_DESTROY`) shares the sockid requirement and adds a reply convention that is easy to get wrong. Measured against a live loopback connection:

| Request | Reply | Connection afterwards |
|---|---|---|
| `SOCK_DESTROY`, cookie zeroed | `NLMSG_ERROR` err **−2** (ENOENT) | still established |
| `SOCK_DESTROY`, valid sockid, `NLM_F_REQUEST` only | **no reply at all** (1 s timeout) | torn down — next `send()` returned `ECONNABORTED` (103) |
| `SOCK_DESTROY`, valid sockid, `NLM_F_REQUEST \| NLM_F_ACK` | `NLMSG_ERROR` err **0**, 36 bytes | torn down — next `send()` returned `ECONNABORTED` (103) |

The middle row is the trap: the destroy *worked*, but the caller heard nothing. A supervisor that waits for an acknowledgement without setting `NLM_F_ACK` will time out on every successful kill and be tempted to retry — which then fails with `ENOENT`, because the socket it just killed is gone. Add the `NLM_F_ACK` bit and you get a deterministic 36-byte success. The destroy path needs `CAP_NET_ADMIN` (these tests ran as root, so that was not the limiting factor here).

## Kernel-side filtering: 2,557 records in, 15 out

`idiag_states` is a bitmask where bit *N* selects TCP state *N*. Setting it to `1 << 1` (2) returned only established sockets on this host:

| Dump filter | Records | Bytes | p50 |
|---|---|---|---|
| `idiag_states = 0xFFFFFFFF` | 2,560 | 247,320 | **5.45 ms** |
| `idiag_states = 1 << 1` (ESTABLISHED) | **15** | **1,880** | **3.53 ms** |

The payload shrank by **99.3%** and the time by only **35%**. That gap tells you where the cost lives: the kernel still walks the socket hash table and applies the mask per socket, then serialises only the survivors. If you were hoping a state filter would make a dump free, the measured floor says otherwise — 15 records still took 3.53 ms.

This is also the moment the state histogram of this host becomes visible:

| State (`/proc/net/tcp` code) | Entries |
|---|---|
| `06` TIME_WAIT | **2,866** |
| `0A` LISTEN | 34 |
| `01` ESTABLISHED | 17 |
| `08` CLOSE_WAIT | 4 |

At 2,921 lines, **98.1%** of the table is `TIME_WAIT` — sockets that have already been closed and cannot accept or send anything. That is the practical argument for the state filter: an unfiltered dump on a busy host is 98% noise.

## TIME_WAIT grows back as fast as you clean it

Open and close 500 connections, then look again:

| | `/proc/net/tcp` lines | `TIME_WAIT` entries |
|---|---|---|
| Before | 2,921 | 2,866 |
| After 500 open/close pairs | **3,421** | **3,366** |

Exactly +500 lines, exactly +500 `TIME_WAIT` entries — nothing was freed. On this host (a busy shared network namespace) the table had already accumulated 2,866 of them. Any code that iterates the table and does something per record is doing that work 98% of the time for sockets in `TIME_WAIT`, which is why both the state filter and the per-record cost matter more than they look.

## Decision matrix

| Question | Use | Why |
|---|---|---|
| "Who owns port 8080?" with no prior knowledge | Read `/proc/net/tcp` and parse the hex port | Measured 6.64 ms; `SOCK_DIAG` cannot search by port (`ENOENT` without the cookie) |
| "Is this exact socket still alive before I kill it?" | `SOCK_DIAG` request without `NLM_F_DUMP` | **8.9 µs** vs 5,896 µs; needs the sockid + cookie from a previous dump |
| "List all established connections" from a service | `SOCK_DIAG` dump with `idiag_states = 1 << 1` | 15 records, 1,880 B instead of 2,560 / 247,320 B |
| "List everything" once per minute in a script | Raw `SOCK_DIAG` dump, not `ss` | 5.55 ms vs 8.39–10.51 ms at the same table size |
| Interactive look at the table | `ss -t -n` | It is a 3× tax, but it formats the columns and does the cookie bookkeeping for you |
| Per-connection teardown in a supervisor | `SOCK_DESTROY` with sockid + cookie and `NLM_F_ACK` | Destroy **also** requires the cookie (no cookie → `ENOENT`), and without `NLM_F_ACK` it sends no reply at all |

## Pitfalls

1. **`SOCK_DIAG` cannot search.** Zeroing any of the four identity fields (ports, `src`, `dst`, cookie) returns `ENOENT` (−2). The only field you may zero is `idiag_if`. Code that tries to look up a socket by port alone will conclude "the socket is gone" for every socket it asks about.
2. **The cookie only comes from a dump.** It is not in `/proc/net/tcp`. A reaper therefore needs both paths: dump once to harvest sockid+cookie, then verify with cheap 8.9 µs lookups before destroying anything.
3. **`/proc` is a search tool, not a lookup tool.** Finding one socket means reading all 383,700 bytes — 5,896 µs measured. There is no ioctl or seek that jumps to a port.
4. **`ss` is 3× the cost of the same dump.** 25.62 ms vs 8.50 ms at 4,919 entries, and most of that difference is process setup and formatting, not kernel work. Fine for humans; expensive in a loop.
5. **State filters do not skip the walk.** 15 survivors still cost 3.53 ms, only 35% less than the unfiltered 5.45 ms. Budget for the walk, not the bytes.
6. **Do not read `/proc/net/tcp` to learn which netns you are in.** It reports the *calling* process's network namespace. If your agent lives outside the container's netns, both `/proc` and the dump describe your namespace, not the container's — this is the most common "the socket does not exist" false alarm.
7. **The table is ~98% `TIME_WAIT` on a busy host.** Measured 2,866 of 2,921 entries here, and closing 500 connections added exactly 500 more. Any per-record work applies to those too.

## Neighbouring measurements

[netlink vs sysfs vs /proc for interface counters](../2026-12-24-netlink-vs-sysfs-vs-proc-interface-counters-measured/) is the same trade-off applied to NIC statistics — where the `/proc`-style text file again wins at small sizes and loses at scale. [FIONREAD vs MSG_PEEK](../2026-12-30-fionread-vs-msg-peek-socket-readable-bytes-measured/) answers "how many bytes are readable" *without* touching the socket table at all, which is the cheaper question when that is all you need. And if the port question is really a load-balancing question, [SO_REUSEPORT vs SO_REUSEADDR](../2026-12-20-so-reuseport-vs-so-reuseaddr-socket-load-balancing/) covers why several sockets can legitimately own port 8080 at once — at which point "who owns the port" has no single answer for either interface to return.

## FAQ

**Is reading `/proc/net/tcp` faster than `ss`?**
Yes, in a script: 6.64 ms versus 8.39–10.51 ms at 2,557 entries on this host. But a raw `SOCK_DIAG` dump (5.31–5.55 ms) beats both, and `ss` costs 25.62 ms against 8.50 ms at 4,919 entries because it does the same dump plus process setup and formatting.

**When does `/proc/net/tcp` stop being the faster enumeration path?**
Between 918 and 2,557 entries here: `/proc` won at 918 (4.17 vs 4.85 ms), the dump won at 2,557 (5.55 vs 6.64 ms) and by 1.6× at 4,919 (8.50 vs 13.74 ms). The measured marginal costs were 2,390 ns per record for `/proc` versus 912 ns for the dump.

**Can I look up a socket by port with `SOCK_DIAG`?**
No. Zeroing the ports, `src`, `dst` or cookie each produced `ENOENT` (−2). Only `idiag_if` could be zeroed and still return the record. The cookie is a per-socket 64-bit value only present in a dump, so a lookup is "is this the same socket", not a search.

**What does the `SOCK_DIAG` response look like?**
One `inet_diag_msg` per message: `family`, `state`, `timer`, `retrans` as four bytes, a 48-byte `inet_diag_sockid` at offset 4, then 20 bytes of `expires`/`rqueue`/`wqueue`/`uid`/`inode`. Messages are 4-byte aligned — advance by `(len + 3) & ~3`. A single-record reply measured 124 bytes.

**Why did a state-filtered dump only save 35% of the time?**
Because the kernel still walks the socket hash table and tests each socket against the `idiag_states` mask; the filter only saves serialisation. 2,560 records / 247,320 B / 5.45 ms became 15 records / 1,880 B / 3.53 ms.

**Does the table really fill up with dead sockets?**
Yes. 2,866 of 2,921 entries on this host were `TIME_WAIT` (98.1%), and 500 open/close cycles added exactly 500 more lines and 500 more `TIME_WAIT` entries — nothing was reclaimed in between.

**Why did my `SOCK_DESTROY` time out even though the connection closed?**
Because `SOCK_DESTROY` sends no reply unless you set `NLM_F_ACK`. Measured: with only `NLM_F_REQUEST` the socket was torn down (next `send()` returned `ECONNABORTED`, 103) but nothing came back within a second; adding `NLM_F_ACK` produced a 36-byte `NLMSG_ERROR` with errno 0. Without the cookie the request fails up front with `ENOENT`.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "SOCK_DIAG vs /proc/net/tcp in 2026: 8.9 µs vs 5,896 µs to Find One Socket (Measured)",
  "description": "Measured on Linux 6.17: SOCK_DIAG targeted lookup costs 8.9 µs against 5,896 µs for a /proc/net/tcp scan, enumeration costs 5.55 ms vs 6.64 ms at 2,557 sockets, the 48-byte sockid requires the kernel cookie (lookup cannot search by port), and a state filter cuts 2,560 records to 15 but only 35% of the time.",
  "datePublished": "2027-01-01",
  "dateModified": "2027-01-01",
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
