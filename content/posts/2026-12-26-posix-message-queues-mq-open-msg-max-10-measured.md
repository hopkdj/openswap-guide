---
title: "POSIX Message Queues in 2026: The Default Queue Holds 10 Messages — and mq_notify() Fires Exactly Once"
date: "2026-12-26"
tags: ["linux-kernel", "ipc", "message-queues", "systemd", "syscalls", "benchmarks"]
draft: false
cover: "/img/screenshots/linux-posix-message-queue-tux.jpg"
---

The man page says POSIX message queues give you prioritised, kernel-buffered message passing with `mq_send()` and `mq_receive()`. What it buries in `mq_overview(7)` is that a freshly created queue accepts **ten messages** and then returns `EAGAIN`, and that `mq_notify()` — the one mechanism that lets you avoid polling — **fires once per registration**. Both of those are measured facts on this host, and both of them are the reason a queue-based design that looks correct on the whiteboard dies on the first burst.

The numbers are worth having before you pick an IPC mechanism. A 64-byte round trip through a POSIX queue cost **0.906 us**, faster than a `SOCK_DGRAM` socketpair (**1.325 us**) and slower than a plain pipe (**0.524 us**). Opening, closing and unlinking a queue cost **4.4 us** — cheap, but 5x the cost of a message round trip, which is why per-message `mq_open()` in a hot loop is a design smell.

I probed all of this on the host's own kernel (`6.17.0-14-generic`, glibc 2.39, 16 cores, `/proc/sys/fs/mqueue/*` at default values) with small C programs; every number below is output from a run, not an estimate.

## TL;DR

- **Default `mq_maxmsg` is 10.** The probe sent ten 64-byte messages successfully and the 11th returned `EAGAIN` (11) with `mq_curmsgs=10`. My `mq_attr` asked for 10 explicitly; with `attr = NULL` the kernel gave `maxmsg=10 msgsize=8192` anyway.
- **`msg_max = 10` is a privilege-gated ceiling, not a hard one.** As root, `mq_open()` with `attr.mq_maxmsg = 100` succeeded and `mq_getattr()` reported 100. The same binary as uid 65534 returned **EINVAL**. A non-root service lives with 10 slots unless the host sysctl is raised.
- **`mq_notify()` is one-shot.** One `SIGEV_SIGNAL` registration, one child process sending one message, exactly **1 signal delivered**. A second send with no re-registration delivered **nothing** — total stayed at 1.
- **POSIX queues beat Unix datagram sockets on this host:** 0.906 us vs 1.325 us per 64-byte round trip (1.10M vs 755K round trips/s). Pipes still win at 0.524 us.
- **`mq_open()+mq_close()+mq_unlink()` is 4.4 us** — so a queue-per-message design spends more on the queue than on the message.
- **Priority ordering is real and strict:** sent priorities 1, 5, 3; received in the order **5, 3, 1**. Linux allows `MQ_PRIO_MAX = 32768` priority levels, not the POSIX minimum of 32.
- **Message size is capped at creation time:** a 200-byte send into a 64-byte-max queue returned **EMSGSIZE** (90). `msgsize_max` is 8192 by default.
- **Queue names are fussy:** no leading slash → **EINVAL**; a second slash in the name (`/x_bad/name`) → **EACCES**; timeout on an empty queue → **ETIMEDOUT** (110).
- **systemd is a real user:** `ListenMessageQueue=` in `systemd.socket(5)`, `mq_open()` at `src/core/socket.c:1327`, with `MessageQueueMaxMessages=` / `MessageQueueMessageSize=` to raise that depth-10 default.

## POSIX queues against the other pipes you already have

| | pipe | `SOCK_DGRAM` socketpair | POSIX message queue |
|---|---|---|---|
| measured 64 B round trip | **0.524 us** | 1.325 us | **0.906 us** |
| measured throughput | 1.91M rt/s | 755K rt/s | 1.10M rt/s |
| message boundaries | byte stream | preserved | preserved |
| priorities | no | no | **yes, 0-32767** |
| queue depth limit | 64 KiB ring | socket buffer | **10 messages by default** |
| create cost | `pipe()` syscall | `socketpair()` syscall | `mq_open()`, 4.4 us with close+unlink |
| name space | anonymous (fd) | anonymous (fd) | `/dev/mqueue/<name>`, a real filesystem |
| readable by another unrelated process by name | no (needs fd passing) | no (needs fd passing) | **yes** |
| "wake me when data arrives" without polling | poll/select | poll/select | `mq_notify()`, one-shot |
| behaviour on full queue | blocks | blocks or EAGAIN | blocks or **EAGAIN at message 11** |
| survives the process that created it | no | no | **yes, until unlinked** |

The last row is the one that surprises people in both directions. A queue created with `O_CREAT` and never unlinked outlives every process that used it and eats from the 256-queue global budget (`queues_max = 256` here) until someone cleans it up. That is the classic "message queue leak" incident: not memory, a name.

The `mqueue` filesystem is real and inspectable — with a live queue open, `/dev/mqueue` contains a file for it:

```
$ ls -l /dev/mqueue/
总计 0
-rw------- 1 root root 80 12月 26 20:06 x_vis
$ grep -m1 mqueue /proc/self/mountinfo
42 29 0:22 / /dev/mqueue rw,nosuid,nodev,noexec,relatime shared:16 - mqueue mqueue rw
```

An 80-byte pseudo-file per queue, owned by whoever created it, mode from the `mode` argument of `mq_open()`. `cat` on it shows the limits; you cannot read messages out of it.

## The API, and the limits it actually enforces

```c
#include <mqueue.h>              /* links without -lrt on glibc 2.39 */

struct mq_attr attr = {0};
attr.mq_maxmsg  = 10;            /* /proc/sys/fs/mqueue/msg_max      = 10   */
attr.mq_msgsize = 64;            /* /proc/sys/fs/mqueue/msgsize_max   = 8192 */

mqd_t q = mq_open("/jobs", O_CREAT | O_RDWR | O_NONBLOCK, 0600, &attr);
if (q == (mqd_t) -1)                /* errno: EINVAL = bad name, EACCES = nested slash */
        return -errno;

if (mq_send(q, buf, 64, /* prio */ 5) != 0) {
        /* EAGAIN (11) once the queue holds mq_maxmsg messages,
           EMSGSIZE (90) if 64 > mq_msgsize */
}

char  rbuf[128]; unsigned pr;
ssize_t n = mq_receive(q, rbuf, sizeof rbuf, &pr);   /* highest priority first */
```

The limits, straight from the sysctls on this host:

| sysctl | value | meaning |
|---|---|---|
| `fs.mqueue.msg_max` | **10** | messages per queue; ceiling for unprivileged `mq_maxmsg`, bypassed by `CAP_SYS_RESOURCE` |
| `fs.mqueue.msgsize_max` | **8192** | max bytes per message |
| `fs.mqueue.queues_max` | **256** | queues **per queue name space (per IPC namespace)** |
| `fs.mqueue.msg_default` | 10 | `mq_maxmsg` when `attr == NULL` |
| `fs.mqueue.msgsize_default` | 8192 | `mq_msgsize` when `attr == NULL` |
| `MQ_PRIO_MAX` (`getconf`) | 32768 | priority levels on Linux |

`msg_max = 10` is the ceiling for *unprivileged* callers, and I only discovered that by testing the assumption. As root the probe's `mq_open()` with `attr.mq_maxmsg = 100` succeeded and `mq_getattr()` reported `maxmsg=100`; running the identical binary as uid 65534 returned **EINVAL** for 100 and success for 10. Root carries `CAP_SYS_RESOURCE`, which lifts the sysctl ceiling. So the depth-10 default is a real constraint for the service account that will run your daemon, and a non-issue for anything running as root — which is exactly the kind of difference that makes a queue work in staging (as root) and fail in production (as `www-data`). `systemd`'s socket unit exposes the same knob as `MessageQueueMaxMessages=`.

```
# as root
maxmsg=100 -> fd=3 errno=0 (Success)
got maxmsg=100
# same binary, setpriv --reuid=65534 --regid=65534 --clear-groups
maxmsg=100 -> fd=-1 errno=22 (Invalid argument)
unpriv maxmsg=10 -> fd=3 errno=0 (Success)
```

## What the probe measured

Round trip = one `mq_send()` plus one `mq_receive()` in the same process, 20,000 iterations, 64-byte payload, `CLOCK_MONOTONIC` around the loop:

```c
t0 = now_us();
for (int i = 0; i < 20000; i++) {
        mq_send(q, msg, 64, 0);
        mq_receive(q, rbuf, sizeof rbuf, NULL);
}
printf("POSIX mq send+recv round trip (64 B): %.4f us/rt\n", (now_us() - t0) / 20000);
```

Output, in the order the program printed it:

```
created /x_probe_q maxmsg=10 msgsize=64
POSIX mq  send+recv round trip (64 B, 1 proc): 0.9060 us/rt  (1103762 rt/s)
socketpair DGRAM send+recv (64 B)          : 1.3250 us/rt  (754711 rt/s)
pipe write+read (64 B)                     : 0.5240 us/rt  (1908484 rt/s)
filled queue: 10 sends accepted, next send errno=11 (Resource temporarily unavailable)
  mq_curmsgs after fill = 10
mq_send(200 B > msgsize 64) with prio 10 -> -1 errno=90 (Message too long)
mq_open("no_leading_slash") -> -1 errno=22 (Invalid argument)
mq_open("/x_bad/name")      -> -1 errno=13 (Permission denied)
mq_open+mq_close+mq_unlink: 4.4 us/iter
mq_notify(SIGEV_SIGNAL): signals delivered = 1
  after one delivery, signals without re-arming = 1
```

Two things in that block deserve a paragraph each.

**The 0.906 us figure is a same-process round trip**, so it includes two syscalls and one scheduling-free loop: it is the floor, not a promise. Across processes the sender and receiver are on different CPUs and the cost becomes an IPI and a wakeup — closer to the `poll(pidfd)` wakeup numbers in our [eventfd/timerfd/signalfd measurement](../2026-12-22-eventfd-vs-timerfd-vs-signalfd-linux-event-descriptors-measured/) than to this loop.

**`mq_notify()` delivered one signal and then stopped.** I registered `SIGEV_SIGNAL` on the queue with `SIGUSR1`, forked a child that sent one message, waited, and counted. Then I forked another child that sent another message without re-registering, and the count stayed at 1. POSIX is explicit that the registration is consumed by the notification, but this is the detail that turns a "no polling needed" design into a signal storm, because to keep receiving notifications you must re-arm from inside the handler — and the handler must be `async-signal-safe`, and `mq_notify()` is on that list, which is why every correct implementation looks like a handler that immediately calls `mq_notify()` again. If you only re-arm on the next read, the second message arrives silently.

Priorities behave: sending at priority 1, then 5, then 3 produced receives in the order 5, 3, 1 (`fivet(p5) three(p3) oneee(p1)` in the probe output, names chosen to make the order obvious). If you need FIFO, use priority 0 for everything; if you need "urgent control message overtakes the backlog", this is the one mechanism in this table that gives it to you for free.

## Where this shows up in real systems: systemd socket units

`man 5 systemd.socket` documents `ListenMessageQueue=`:

> Specifies a POSIX message queue name to listen on (see `mq_overview(7)` for details). This expects a valid message queue name (i.e. beginning with `/`). Behaviour otherwise is very similar to the `ListenFIFO=` directive above. On Linux message queue descriptors are actually file descriptors and can be inherited between processes.

The implementation is in `src/core/socket.c`, and it is the ordinary API with the two limits made explicit as unit settings:

```c
if (maxmsg > 0 && msgsize > 0) {
        _attr = (struct mq_attr) {
                .mq_flags = O_NONBLOCK,
                .mq_maxmsg = maxmsg,       /* MessageQueueMaxMessages= */
                .mq_msgsize = msgsize,     /* MessageQueueMessageSize= */
        };
        attr = &_attr;
}
fd = mq_open(path, O_RDONLY|O_CLOEXEC|O_NONBLOCK|O_CREAT, mq_mode, attr);
```

So a socket unit can be a message queue, the daemon inherits the descriptor, and systemd sets `O_NONBLOCK` unconditionally — meaning a full queue is EAGAIN at the sender, not a blocked sender, and the depth is whatever you configured. Live numbers for the projects involved, pulled 2026-12-26:

| Project | Stars | Last push | Relevance |
|---|---|---|---|
| [torvalds/linux](https://github.com/torvalds/linux) | 257,929 | 2026-12-24 | implements `mqueue` fs, `msg_max`, `queues_max` |
| [systemd/systemd](https://github.com/systemd/systemd) | 17,177 | 2026-12-26 | `ListenMessageQueue=` socket units, `mq_open()` in `src/core/socket.c:1327` |
| [util-linux/util-linux](https://github.com/util-linux/util-linux) | 3,276 | 2026-12-22 | `ipcmk`/`ipcs` cover the SysV side, not the POSIX one |
| [mkerrisk/man-pages](https://github.com/mkerrisk/man-pages) | 392 | 2024-05-16 | `mq_overview(7)` is where the depth-10 default is documented |

If you are auditing syscall exposure rather than designing IPC, note that `mq_open`/`mq_notify`/`mq_getsetattr` appear in container security profiles — our [container seccomp profile guide](../2026-05-10-container-seccomp-profile-management-apparmor-firejail-guide/) covers that side, and it is the article that mentions message queues as a syscall-allowlist concern.

## Decision matrix

| Situation | Use | Why |
|---|---|---|
| Two processes, need message boundaries, both alive, high throughput | pipe or `socketpair` | 0.524 us / 1.325 us vs 0.906 us; no name to leak, no 10-slot ceiling |
| Producer and consumer find each other by name, not by inherited fd | POSIX mq | The queue name is a real filesystem path at `/dev/mqueue/<name>` |
| Need urgent messages to overtake the backlog | POSIX mq | Priority ordering measured: 5, 3, 1 for sends at 1, 5, 3 |
| Bursty producer, no reader for a while | POSIX mq **with `msg_max` raised**, or a pipe | Default depth is 10 messages; message 11 is EAGAIN |
| "Notify me instead of polling" | POSIX mq + `mq_notify()` **re-armed in the handler** | One registration = one notification, measured |
| Bulk data, no priorities, want a filesystem-backed artefact | SysV shared memory | POSIX queues cap at 8192 bytes/message; see the [/dev/shm limits](../2026-11-23-sysv-ipc-dev-shm-64mb-no-space-left/) |
| Queue per request or per job | almost never | `mq_open()` is 4.4 us; create once, reuse |

## Pitfalls

1. **Depth 10 is the default, and the ceiling depends on who you are.** `msg_max` is 10 here; `attr = NULL` gives `maxmsg=10, msgsize=8192`, and `mq_setattr()` cannot resize a queue after creation. Above 10 an unprivileged caller gets EINVAL (measured as uid 65534); root gets it accepted (measured, `maxmsg=100`). Test with the service account, not with `sudo`.
2. **`mq_notify()` is one-shot, and "one-shot" means you must re-arm inside the handler.** Measured: 1 signal for the first message, 0 for the second message without re-registration. The handler must be `async-signal-safe`; `mq_notify()` is, `malloc()` is not.
3. **A queue outlives its creator.** `O_CREAT` without `O_EXCL` on a fixed name plus a missing `mq_unlink()` on exit leaves an 80-byte entry in `/dev/mqueue` and one of your 256 slots consumed. Add `mq_unlink()` in the exit path, or open with `O_EXCL` and treat `EEXIST` as an operator error.
4. **Name validation is two different errnos.** `mq_open("no_leading_slash")` → EINVAL (22); `mq_open("/x_bad/name")` → EACCES (13). Neither is ENOENT, so a generic "create if missing" wrapper will misreport both.
5. **`EAGAIN` vs `EMSGSIZE` are both "send failed".** A full queue gives EAGAIN (11) and a too-large message gives EMSGSIZE (90). Retry logic that treats every send failure as backpressure will spin forever on an oversized message.
6. **Blocking mode changes the failure mode from EAGAIN to a hung producer.** The probe used `O_NONBLOCK` throughout. If you drop the flag, an 11th message blocks the sender indefinitely — and if the reader is the same thread, you have a self-deadlock that no timeout will rescue unless you used `mq_timedsend()`.
7. **A timeout is ETIMEDOUT (110), not EAGAIN.** `mq_timedreceive()` with a 5 ms deadline on an empty queue returned -1/110. Code that only checks EAGAIN will treat a timeout as a fatal error.
8. **`mq_open()` in the hot path is a design smell.** 4.4 us for open+close+unlink is 5x a message round trip. Open once per process and pass the fd — which is exactly what systemd does by making the queue a socket unit and handing the descriptor to the service.
9. **Queues are per IPC namespace.** `queues_max = 256` is the budget for the namespace; a container with its own IPC namespace sees its own `/dev/mqueue` and its own 256. That isolation is useful, and it also means "the queue is empty" tests run in the wrong namespace report the wrong answer.

## FAQ

**What is the default maximum number of messages in a POSIX queue?**
Ten. `mq_maxmsg` with `attr = NULL` came back as 10 (with `mq_msgsize` 8192) on this host, matching `/proc/sys/fs/mqueue/msg_max`. The probe sent exactly ten and the eleventh `mq_send()` returned EAGAIN.

**Why does my `mq_notify()` only fire once?**
Because the registration is consumed by the first notification — measured: 1 signal delivered for the first message, still 1 after a second message with no re-arm. Re-register from inside the signal handler.

**Are POSIX message queues faster than Unix sockets?**
On this host, for a 64-byte same-process round trip: 0.906 us for the queue, 1.325 us for a `SOCK_DGRAM` socketpair, 0.524 us for a pipe. Across processes the wakeup cost dominates and the ordering becomes workload-specific — measure your own.

**Can I raise the queue depth without being root?**
Not above the sysctl. `msg_max` is a global limit under `/proc/sys/fs/mqueue/`, and an unprivileged `mq_open()` asking for more fails with EINVAL (measured as uid 65534, `mq_maxmsg=100`). Root carries `CAP_SYS_RESOURCE` and is allowed past it — the same call as root returned a working queue with `maxmsg=100`. So the answer depends on the account your daemon runs as, which is the trap: it works when you test it as root. systemd exposes the same ceiling per socket unit as `MessageQueueMaxMessages=`.

**Do messages survive if the sending process exits?**
Yes. The queue is a kernel object in the mqueue filesystem; messages stay queued until received or the queue is unlinked. That is the flip side of its persistence: an unlinked-never queue leaks a name and one of the 256 slots.

**Do I need `-lrt` to link this code?**
On glibc 2.39 here, no — the probe compiled and ran without it. Old glibc (before 2.34) needed `-lrt`, and adding it is harmless, so keep it if you build on mixed hosts.

**What happens if I send a message larger than `mq_msgsize`?**
EMSGSIZE (90), measured with a 200-byte payload into a 64-byte queue — `mq_msgsize` is fixed at creation and `msgsize_max` defaults to 8192. There is no partial send, so size your `mq_msgsize` for the largest message and accept padding on the small ones, or move bulk payloads to shared memory and queue only the reference.

**How do I see the queues on a running system?**
`ls -l /dev/mqueue/` while one is alive (the probe saw `<name>` as an 80-byte file owned by its creator), and `/proc/sys/fs/mqueue/*` for the ceilings. There is no `ipcs` equivalent for POSIX queues — `ipcs` and `ipcmk` in util-linux are the SysV side.

## Related reading

For the event-descriptor family that usually competes with a queue in a single-process event loop, [eventfd vs timerfd vs signalfd](../2026-12-22-eventfd-vs-timerfd-vs-signalfd-linux-event-descriptors-measured/) has the same kind of measured costs. If your interest is the *other* IPC family and its size limits, [SysV IPC and /dev/shm: the 64 MB wall](../2026-11-23-sysv-ipc-dev-shm-64mb-no-space-left/) explains the `No space left on device` that SysV shared memory throws at 64 MB. And when the question becomes "which of these syscalls should the container be allowed to call at all", the [container seccomp profile guide](../2026-05-10-container-seccomp-profile-management-apparmor-firejail-guide/) is where `mq_open` lands.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "POSIX Message Queues in 2026: The Default Queue Holds 10 Messages — and mq_notify() Fires Exactly Once",
  "description": "Measured deep dive into Linux POSIX message queues: 0.906 us round trip vs socketpair and pipe, the 10-message default depth and 8192-byte msgsize cap, priority ordering, one-shot mq_notify semantics, errno matrix (EAGAIN, EMSGSIZE, ETIMEDOUT, EINVAL, EACCES), systemd ListenMessageQueue= usage, and a decision matrix.",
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
