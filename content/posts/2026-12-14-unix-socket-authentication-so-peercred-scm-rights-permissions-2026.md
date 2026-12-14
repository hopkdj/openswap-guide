---
title: "Unix Socket Security in 2026: SO_PEERCRED, SCM_RIGHTS and Who Can Talk to Your Docker Socket"
date: "2026-12-14"
tags: ["security", "linux", "docker", "access-control"]
draft: false
cover: "/img/screenshots/postgresql-logo.jpg"
---

Every guide to self-hosting says "mount the Docker socket" or "connect over the unix socket" and stops there. Nobody mentions that `/var/run/docker.sock` is a **root-equivalent credential with no password**, that `chmod 666` on a socket in `/tmp` is a local privilege escalation, or that a read-only bind mount of the Docker socket restricts nothing at all. Unix sockets have a perfectly good access-control model — it just is not the one most people assume.

Below: how socket permissions actually work, how the kernel tells a server who is on the other end, how file-descriptor passing blows past those rules, and the concrete configs that make Docker, PostgreSQL and Redis sockets behave.

## TL;DR

- **A socket file is protected by ordinary file permissions plus group membership.** `0660 root:docker` is the only thing standing between your users and root. Adding a user to the `docker` group is equivalent to giving them `sudo`.
- **Never mount the Docker socket into an untrusted container.** `:ro` does not help — the API call goes through the socket, not through file writes. Use a filtering proxy (`docker-socket-proxy`) attached to an internal network only.
- **A server can ask the kernel who connected with `SO_PEERCRED`** (uid, gid, pid at `connect()` time). The peer cannot spoof it. If your app accepts unix socket connections, check it.
- **`SCM_RIGHTS` passes an open file descriptor between processes** — possession of the fd is authority, regardless of path permissions. Never hand a privileged fd to code you would not trust with root.
- **Abstract sockets (`@name`) have no filesystem entry and therefore no permissions at all.** Anyone in the same network namespace can connect.
- **Databases already do this correctly:** PostgreSQL's `peer` authentication *is* a `SO_PEERCRED` check, and Redis has `unixsocketperm`.

## The mechanisms, compared

| Mechanism | What it enforces | Spoofable | Scope |
|---|---|---|---|
| File mode + owner (`0660 root:docker`) | Who may `connect()` to the path | No — kernel checks at connect | Any user on the host |
| Group membership / POSIX ACL | Per-user access | No | Host users and groups |
| `SO_PEERCRED` (`ucred`: pid, uid, gid) | Application-level identification of the peer | No — filled by kernel at connect | AF_UNIX, Linux |
| `SO_PEERPID` / `SO_PEERSEC` | Peer pid or LSM label (SELinux/AppArmor context) | No | AF_UNIX, Linux |
| `SCM_RIGHTS` fd passing | Nothing — transfers authority | N/A | Between cooperating processes |
| Abstract socket name (`@foo`) | **Nothing** | — | Any process in the network namespace |
| systemd `SocketMode=` / `SocketGroup=` | Ownership and mode at creation time | No | systemd-managed sockets |

## Decision matrix

| Your situation | Pick | Why |
|---|---|---|
| Two services on one host, both unprivileged | Shared group + `0660` socket in `/run` | Zero code, kernel-enforced |
| Backend must know *which* user is calling | `SO_PEERCRED` check on accept | Only trustworthy identity available on a unix socket |
| Container needs to read Docker state | `docker-socket-proxy` with `POST=0` | Filters at the API boundary, not the file boundary |
| Per-user isolation for a service | Separate sockets per user, or rootless + user namespaces | Unix sockets have no per-user ACL beyond group/owner |
| Local database access | PostgreSQL `peer` auth / Redis `unixsocketperm` | Already implemented, already audited |
| Convenience socket in `/tmp` | Stop — move to `/run/yourapp/` | Sticky-bit directories are a well-known trap |

## The socket file is the ACL

On Linux, `connect()` to a pathname unix socket requires **write permission on the socket inode** and execute permission on every directory in the path. That is the entire access-control model. There is no user database, no challenge, no password — the kernel decides at `connect()` time from the mode bits.

```bash
ls -l /var/run/docker.sock
# srw-rw---- 1 root docker 0 Dec 14 09:12 /var/run/docker.sock

curl --silent --unix-socket /var/run/docker.sock http://localhost/version | head -5

id -nG                          # is this user in "docker"?
sudo usermod -aG docker alice   # takes a new login session to apply
```

Two consequences people consistently underestimate:

1. **The `docker` group is root.** A member can run `docker run --rm -it --privileged -v /:/host alpine chroot /host` and own the machine. Treat group membership as a sudo grant, not a convenience flag.
2. **`chmod 666` is a backdoor.** Any process on the host — including a compromised web app running as `www-data` — can talk to a world-writable socket. Sockets belong in `/run` (tmpfs, root-owned parent), never in `/tmp` or a world-writable directory.

Auditing what exists is one command:

```bash
ss -xlp | grep -E "u_str|u_dgr"     # every listening unix socket, with the process
lsof -U | head -20                  # who has unix sockets open
```

## Ask the kernel who is calling: SO_PEERCRED

Since it is a kernel facility, `SO_PEERCRED` is set when the peer calls `connect()` and cannot be forged by the peer afterwards. The value is a `struct ucred` — three integers: pid, uid, gid — returned through `getsockopt`.

```python
import socket, struct, os

SOCK_PATH = "/run/myapp/api.sock"

srv = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
if os.path.exists(SOCK_PATH):
    os.unlink(SOCK_PATH)          # stale socket from a crash
srv.bind(SOCK_PATH)
os.chmod(SOCK_PATH, 0o660)        # only owner and group may connect
srv.listen(16)

conn, _ = srv.accept()
raw = conn.getsockopt(socket.SOL_SOCKET, socket.SO_PEERCRED, struct.calcsize("3i"))
pid, uid, gid = struct.unpack("3i", raw)
print("peer pid=%d uid=%d gid=%d" % (pid, uid, gid))

if uid not in (0, 1000):
    conn.sendall(b"HTTP/1.1 403 Forbidden\r\nContent-Length: 0\r\n\r\n")
    conn.close()
else:
    conn.sendall(b"HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nok")
```

Three details that decide whether this check is real security:

- **Credentials are captured at `connect()`.** If the peer calls `setuid()` after connecting, the value does not change. That is what you want for an allow-check on connection setup.
- **Values are translated into your user namespace.** Under rootless containers or `userns-remap`, a container's uid 0 arrives as a mapped high uid (often 100000-range), not as 0. A hardcoded `uid == 0` check silently breaks — or worse, matches the wrong caller.
- **A proxy hides the original client.** If nginx fronts the socket and forwards to your backend, your backend sees nginx's uid for every request. Identity must be established and forwarded (signed header, `auth_request`) at the proxy, or the check must live at the proxy itself.

For SELinux or AppArmor environments, `SO_PEERSEC` returns the peer's security label as a string, which lets a policy allow "only processes labeled `httpd_t` may connect" — the LSM equivalent of `SO_PEERCRED`.

## SCM_RIGHTS: handing over an open door

`SCM_RIGHTS` attaches file descriptors to a message. The receiver gets a new descriptor referring to the *same* open file description, with the same access rights — **without any permission check on the original path**. This is how a listening socket gets handed from systemd to a service without the service needing permission to the socket path, and why `systemd-socket-proxyd` can forward traffic across namespaces.

```python
import socket, os

# Receiver: get a descriptor out of an ancillary message
data, fds, flags, addr = socket.recv_fds(conn, 1024, 1)
with os.fdopen(fds[0], "rb") as f:
    print("received:", f.read(64))
```

The security consequence is blunt: **an fd bypasses the permission model entirely.** If a privileged process sends you a descriptor for `/var/run/docker.sock` (or for a database file, or for a directory), your path permissions are irrelevant — you already have the capability. Practices that follow:

- Never pass descriptors over a socket that a less-privileged user can connect to. Check `SO_PEERCRED` *before* reading the message.
- Do not write generic "fd forwarding" services. Every one of them is a confused-deputy appliance by construction.
- Treat a passed descriptor as root-equivalent if the sender had root. Dropping privileges after receiving it does not revoke it.

## The Docker socket problem

The Docker API on `/var/run/docker.sock` has no authentication of its own — it trusts whoever can connect. Two standard mitigations, in order of preference.

**1. Rootless Docker or Podman**, where the daemon runs as your user and the socket lives in `$XDG_RUNTIME_DIR` with `0600`. Nothing to configure; the blast radius is your own user.

**2. A filtering proxy** for the cases where a container genuinely needs read-only Docker access (dashboards, reverse-proxy auto-discovery, watchtower-style tools). `tecnativa/docker-socket-proxy` wraps the socket in HAProxy and returns `403` for API sections you disable:

```yaml
services:
  socket-proxy:
    image: tecnativa/docker-socket-proxy:latest
    privileged: true          # SELinux/AppArmor context requires it to open the socket
    environment:
      CONTAINERS: 1
      NETWORKS: 1
      VOLUMES: 1
      IMAGES: 0               # disabled API sections answer 403
      EXEC: 0
      POST: 0                 # GET and HEAD only, no state changes
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks: ["proxy-internal"]     # do NOT publish the port
```

Secrets, `EXEC`, `POST` and `SYSTEM` are the ones to keep off. The proxy itself must be reachable only from the containers that need it — attach it to a dedicated Docker network and skip `ports:` entirely. If you must expose it over TCP, bind to `127.0.0.1` only, since the proxy speaks plain HTTP with no TLS layer.

**The read-only mount myth.** `-v /var/run/docker.sock:/var/run/docker.sock:ro` does not prevent API calls: the daemon never writes to the socket file, it answers on it. Verify for yourself from inside the container with `curl --unix-socket /var/run/docker.sock http://localhost/containers/json` — if it returns JSON, the `:ro` flag bought you nothing. Test your assumptions with that one command rather than trusting either side of the argument.

## Databases already solved this

PostgreSQL is the best example of unix socket identity done right. Its `peer` authentication method reads the connecting process's uid from the kernel and requires it to match the database role name:

```conf
# /etc/postgresql/17/main/pg_hba.conf
local   all             postgres                        peer
local   all             all                             peer
local   replication     all                             peer
```

```conf
# postgresql.conf
unix_socket_directories = '/var/run/postgresql'
unix_socket_permissions = 0660
unix_socket_group       = 'postgres'
```

Then `psql -U alice` works only if the OS user is `alice`; `sudo -u postgres psql` works for the `postgres` role. Reload with `SELECT pg_reload_conf();`. For remote access you need `host`/`scram-sha-256` lines — `peer` is intentionally local-only, which is exactly why it is safe to leave enabled.

Redis uses a plain permission knob, and defaults to no unix socket at all:

```conf
unixsocket /run/redis/redis.sock
unixsocketperm 770
```

`770` means owner and group can connect, others cannot — so pair it with a dedicated `redis` group and never `777`. Clients that support it (`redis-cli -s /run/redis/redis.sock`, most language clients) avoid the loopback port entirely.

systemd-created sockets follow the same model with unit options instead of `chmod`:

```ini
# app.socket
[Socket]
ListenStream=/run/app/api.sock
SocketMode=0660
SocketGroup=app
Accept=no
```

This is preferable to a `chmod` inside the application: ownership exists before the service starts, and a crash leaves a socket whose permissions were never wrong.

## Abstract sockets have no permissions at all

On Linux, an address beginning with a NUL byte lives in the **abstract namespace**. It has no directory entry, cannot be `chmod`ed, cannot be `ls`ed, and `lsof -U` shows it as `@name`. Any process sharing the network namespace can connect, regardless of uid:

```python
srv.bind("\0app-internal")     # abstract: no path, no permissions
```

```ini
# systemd equivalent
ListenStream=@app-internal
```

Use abstract sockets only when the network namespace *is* your trust boundary — for example between processes in the same container, or in a systemd unit plus `PrivateNetwork=` sandboxing. For everything host-wide, use a pathname socket in `/run` with `0660`. Container orchestration makes this trap concrete: two containers sharing `--network=host` can reach each other's abstract sockets, while a container in its own namespace cannot see the host's.

## Pitfalls worth the read

1. **Adding a user to `docker` is a sudo grant.** Audit group membership with `getent group docker` after every onboarding.
2. **`:ro` on the socket changes nothing.** The API is the attack surface, not the file.
3. **`SO_PEERCRED` breaks under user namespaces** if you compare against the host view of uids. Compare against the mapped range, or use `SO_PEERSEC` labels.
4. **A proxy becomes the peer.** nginx or HAProxy in front of your socket makes every request look like it comes from the proxy's uid. Do authorization in the proxy, not behind it.
5. **Stale sockets are a denial of service.** A crashed daemon leaves the inode behind; new clients get `ECONNREFUSED` instead of a clean restart. Unlink on start (as the Python example does) or let systemd own the socket.
6. **`umask` can widen or narrow your socket.** Creating a socket with `socket()` then `chmod`-ing it is safe; relying on `umask 002` is not, because it changes the resulting mode for everyone.
7. **Don't pass descriptors casually.** Any service that accepts fds from another process must treat them as capability transfers, not data — including validation that the sender's uid is what you expect.

## Why self-host with a socket instead of a port

A unix socket inside your own host is the last place where you get a real kernel-enforced identity without standing up TLS, tokens, or an identity provider. That is why PostgreSQL ships `peer` auth, why Docker's socket is authenticated by nothing but file mode, and why every managed container platform hides it from you behind a network endpoint. If you want the rest of the isolation story, our [systemd socket activation guide](../2026-06-01-linux-systemd-generators-socket-activation-template-units/) covers how units hand sockets to services, the [volume permission guide](../2026-12-13-docker-volume-permissions-puid-pgid-userns-remap-acl/) covers PUID/PGID and user-namespace remapping that makes `SO_PEERCRED` values surprising, and [container seccomp and AppArmor profiles](../2026-05-10-container-seccomp-profile-management-apparmor-firejail-guide/) covers the syscall-level layer beneath all of this.

## FAQ

**Is the Docker socket protected by a password or token?**
No. Access is decided entirely by file mode (`0660 root:docker`) and the group that owns it. Anyone who can connect has root-equivalent control over the host.

**Does mounting the Docker socket read-only make it safer?**
No. The socket is a communication endpoint, not a data file; the daemon answers API calls regardless of the mount's read-only flag. Verify with `curl --unix-socket` from inside the container.

**How can a service verify which user connected to its unix socket?**
Read `SO_PEERCRED` via `getsockopt`: the kernel fills a `struct ucred` with the peer's pid, uid and gid at `connect()` time. It cannot be forged, but remember the values are expressed in your user namespace.

**What is `SCM_RIGHTS` and why is it dangerous?**
It is the ancillary message type that transfers open file descriptors. The receiver gains the sender's authority over that descriptor with no permission check on the path, so a leaked or forwarded fd is a full capability leak.

**Why does PostgreSQL `peer` authentication work only locally?**
Because it relies on kernel-supplied credentials from `SO_PEERCRED`, which do not exist for a TCP connection. Remote connections need `scram-sha-256` or a certificate in `pg_hba.conf`.

**Are abstract sockets (`@name`) insecure?**
They have no permissions at all; access is limited only by the network namespace. That is fine for two processes inside the same container or a sandboxed systemd unit, and not fine for anything host-wide.

**How do I list what unix sockets exist on my host?**
`ss -xlp` lists listening unix sockets with their processes; `lsof -U` shows open ones. Look for sockets in `/tmp` and for anything with mode `666` or `777` first.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Unix Socket Security in 2026: SO_PEERCRED, SCM_RIGHTS and Who Can Talk to Your Docker Socket",
  "description": "How unix socket permissions work on Linux, how to identify peers with SO_PEERCRED, why SCM_RIGHTS bypasses ACLs, and how to lock down the Docker socket.",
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
