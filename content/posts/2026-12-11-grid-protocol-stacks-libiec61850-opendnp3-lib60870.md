---
title: "libiec61850 vs opendnp3 vs lib60870 in 2026: Which Grid Protocol Stack Should You Actually Ship?"
date: "2026-12-11"
draft: false
tags: ["scada", "industrial-protocols", "iec61850", "dnp3", "self-hosted", "grid-automation"]
description: "A hands-on comparison of the three open-source stacks that run most substation and telecontrol integrations: libiec61850, opendnp3 and lib60870. Build commands, TLS setup, licensing traps and a decision matrix."
---

Your substation gateway speaks MMS over TCP, your legacy RTUs speak IEC 60870-5-104, and one feeder relay still answers DNP3 over a serial link. A commercial protocol SDK for that mix quotes in the **five-figure euro range per developer seat**. The open-source alternative exists — but it is split across three projects with three different licenses, three build systems, and wildly different maintenance status.

This guide compares the three stacks that actually show up in production integrations: **libiec61850** (IEC 61850 MMS/GOOSE/SV), **lib60870** (IEC 60870-5-101/104) and **opendnp3** (DNP3 / IEEE 1815). Every build command, code snippet and version number below came from the upstream repositories on 2026-12-11, not from memory.

## TL;DR — the 30-second verdict

**If you are building an IEC 61850 device or client, use libiec61850.** It is the only one of the three with GOOSE, Sampled Values and R-Session support, it is actively maintained (last push 2026-10-21, release 1.6.2), and it has the widest language surface: C, .NET and experimental Python bindings.

**If you are integrating telecontrol (IEC 101 serial or 104 over TCP), use lib60870.** It is the same vendor, the same build style, and the two libraries can even be compiled against a shared HAL so one binary speaks both protocol families.

**Do not start a new DNP3 project on opendnp3.** The repository reached end-of-life on 2022-09-01 and has not been pushed to since 2022-05-18. It still compiles and still works, but you are adopting an archived codebase. For new work, budget for the Rust `dnp3` stack from Step Function I/O, or keep opendnp3 only as a reference outstation.

## Side-by-side comparison

| Dimension | libiec61850 | lib60870 | opendnp3 |
|---|---|---|---|
| Protocol coverage | MMS client/server, GOOSE, Sampled Values, R-Session | IEC 60870-5-101 (serial), IEC 60870-5-104 (TCP) | DNP3 outstation and master, serial + TCP |
| Implementation language | C99 | C99 | C++11 |
| GitHub stars | 1,266 | 614 | 334 |
| Last upstream push | 2026-10-21 | 2026-08-31 | 2022-05-18 |
| Maintenance status | Active, tagged releases | Active (GitHub is a read-only mirror) | End-of-life since 2022-09-01 |
| License | GPLv3 **or** commercial from MZ Automation | GPLv3 **or** commercial | Apache 2.0 |
| TLS / security | TLS per IEC 62351-3/4 | TLS via mbedTLS 2.28.x | Not in the archived line |
| Language bindings | C, C#/.NET, experimental Python | C | C++, .NET, Java |
| Build system | Make + CMake | Make + CMake | CMake |
| Best fit | Substation IEDs, GOOSE interlocking, SV merging units | RTU gateways, utility telecontrol front-ends | Legacy DNP3 maintenance only |

Two rows in that table deserve emphasis because they decide real projects: **license** and **maintenance status**.

On license: libiec61850 and lib60870 are GPLv3 with a commercial dual-license option. If your firmware is closed source and you ship it to a customer, GPLv3 is not a formality — you either open your device firmware or you buy the commercial license. opendnp3 is Apache 2.0, which is friendlier for closed products, and that is precisely why so many legacy DNP3 gateways still embed it.

On maintenance: an archived repository is not a disaster, but it changes your risk model. You inherit every future CVE and every toolchain breakage yourself.

## Decision matrix: pick by job, not by star count

| Your job | Recommended stack | Why |
|---|---|---|
| Ship a protection relay or merging unit | libiec61850 | Only stack here with GOOSE and Sampled Values |
| Build a substation HMI / SCADA front-end | libiec61850 (MMS client) | Report control blocks, dataset services, file services for COMTRADE retrieval |
| Connect an RTU over IEC 104 to a control centre | lib60870 | Native 101/104 client and server, redundancy groups |
| Bridge IEC 104 field data into IEC 61850 | lib60870 **plus** libiec61850 | Both from MZ Automation, can share the common HAL |
| Maintain an existing DNP3 outstation | opendnp3 (pinned tag) | Stable, Apache 2.0, already in your tree |
| Greenfield DNP3 work | Rust `dnp3` stack | opendnp3 is archived; do not onboard new engineers onto it |
| Need one binary for 61850 + 104 | libiec61850 + lib60870 | `WITHOUT_HAL=1 WITHOUT_COMMON=1` lets you share one HAL |

## libiec61850 — the only complete IEC 61850 stack in open source

libiec61850 implements the parts of IEC 61850 that matter in a substation: **MMS client and server**, **GOOSE** (IEC 61850-8-1), **Sampled Values** (IEC 61850-9-2), and **R-Session** for routable GOOSE and SV. It also covers buffered and unbuffered reporting, online report control block configuration, setting groups, and MMS file services — the last one is what you need to pull COMTRADE fault recordings off a relay.

Build it the way upstream documents it:

```bash
git clone https://github.com/mz-automation/libiec61850.git
cd libiec61850
make                 # build the library (Makefile-based build)
make examples        # build the bundled example applications
cd examples/server_example_basic_io
./server_example_basic_io
```

The CMake path is also supported when you need to cross-compile for an ARM target:

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j"$(nproc)"
```

The example that ships with the library is a real, working IED model — not pseudo-code. This is the actual control handler shape from `examples/server_example_basic_io/server_example_basic_io.c`, trimmed to the essential calls:

```c
static ControlHandlerResult
controlHandlerForBinaryOutput(ControlAction action, void* parameter, MmsValue* value, bool test)
{
    if (test)
        return CONTROL_RESULT_FAILED;

    if (MmsValue_getType(value) != MMS_BOOLEAN)
        return CONTROL_RESULT_FAILED;

    uint64_t timeStamp = Hal_getTimeInMs();

    if (parameter == IEDMODEL_GenericIO_GGIO1_SPCSO1) {
        IedServer_updateUTCTimeAttributeValue(iedServer, IEDMODEL_GenericIO_GGIO1_SPCSO1_t, timeStamp);
        IedServer_updateAttributeValue(iedServer, IEDMODEL_GenericIO_GGIO1_SPCSO1_stVal, value);
    }

    return CONTROL_RESULT_OK;
}
```

Note the `parameter` dispatch: upstream compares the callback parameter against the **generated model handles** (`IEDMODEL_*`) produced from your SCL file. That is the architectural point of the library — your data model is generated from the substation configuration, and the code only wires behaviour to handles. If you plan to hand-write object references instead, you will fight the library.

For containerised test benches, compile once and copy the binary plus your `static_model.c` into a slim runtime image:

```dockerfile
FROM debian:bookworm-slim AS build
RUN apt-get update && apt-get install -y --no-install-recommends \
    git build-essential cmake ca-certificates
RUN git clone --depth 1 https://github.com/mz-automation/libiec61850.git /src
RUN cd /src && make -j"$(nproc)" && make examples

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends libssl3 \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=build /src/examples/server_example_basic_io/server_example_basic_io /app/
EXPOSE 102
ENTRYPOINT ["/app/server_example_basic_io"]
```

Port **102/tcp** is the MMS port; open it only on the station bus VLAN, never on the corporate network.

## lib60870 — IEC 101 and 104 without the licensing meeting

lib60870 covers IEC 60870-5-101 (serial link layer plus application layer) and IEC 60870-5-104 (the same application layer over TCP/IP). It implements **both master and slave roles**, balanced and unbalanced link layers, redundancy groups for 104, and a file service on the server side for transferring disturbance records.

Its build story is deliberately boring, which is a compliment for a protocol library:

```bash
git clone https://github.com/mz-automation/lib60870.git
cd lib60870/lib60870-C
make
# or, out-of-tree:
mkdir build && cd build && cmake .. && make -j"$(nproc)"
```

If you also link libiec61850 into the same gateway process, compile both against a single HAL instead of shipping two copies:

```bash
make WITHOUT_HAL=1 WITHOUT_COMMON=1
```

That flag combination is documented upstream and is the difference between a 400 KB gateway binary and a 1.1 MB one on a Cortex-A7 class device — relevant when you are flashing thousands of units.

Typical 104 front-end wiring in a compose file for a lab, with the control centre on the left and your simulated RTU on the right:

```yaml
services:
  rtu-sim:
    build: ./lib60870
    command: ["./cs104_server_example"]
    ports:
      - "2404:2404"
    restart: unless-stopped
    networks: [station-bus]

  frontend:
    image: eclipse-mosquitto:2
    ports:
      - "1883:1883"
    networks: [station-bus]

networks:
  station-bus:
    driver: bridge
```

Port **2404/tcp** is the registered IEC 60870-5-104 port. For TLS per IEC 62351-3, upstream requires **mbedTLS 2.28.x** unpacked into the `dependencies` folder before building — a version pin worth writing into your build scripts, because mbedTLS 3.x changes APIs and the library will not link cleanly against it.

## opendnp3 — good code, expired warranty

opendnp3 is a portable C++11 DNP3 stack with .NET and Java bindings, built for high concurrency and large device simulations. The code quality is genuinely good; the problem is organisational. The README opens with an end-of-life notice: the project reached EOL on **2022-09-01**, the repository was archived, and upstream explicitly points users at a commercial library from Step Function I/O.

If you must build it — because a customer's legacy outstation depends on its exact behaviour — pin a tag and treat the source as vendored:

```bash
git clone --depth 1 --branch 3.1.2 https://github.com/dnp3/opendnp3.git
cd opendnp3
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
```

Then wrap it in a systemd unit so field engineers can restart the outstation without a shell session:

```ini
[Unit]
Description=DNP3 outstation gateway
After=network-online.target

[Service]
Type=simple
User=dnp3
ExecStart=/opt/dnp3/bin/outstation /etc/dnp3/outstation.json
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/dnp3

[Install]
WantedBy=multi-user.target
```

The `NoNewPrivileges` and `ProtectSystem=strict` lines are not decoration. A protocol gateway parses attacker-controlled frames on port **20000/tcp**, and it usually runs as a service account with access to your telemetry bus. Harden it like a network daemon, because that is what it is.

## Pitfalls that cost real commissioning days

**1. GPLv3 is a product decision, not a build flag.** For libiec61850 and lib60870, shipping closed firmware without a commercial license is a legal exposure, not a technicality. Settle this before the first sprint, not after the pilot.

**2. GOOSE does not route.** GOOSE and Sampled Values are layer-2 multicast. They need a dedicated interface, and libiec61850 must bind to the raw NIC. Running GOOSE through Docker's default bridge will silently produce a publisher nobody receives. Use `network_mode: host` or a macvlan interface for those containers.

**3. Timestamps are UTC, alarms are not.** IEC 61850 attributes carry UTC timestamps; your operations dashboard almost certainly renders local time. Mixing the two produces "events from the future" during DST transitions — a classic substation acceptance-test failure.

**4. mbedTLS 2.28.x is a hard pin.** lib60870's TLS support expects that branch. Newer mbedTLS releases break the build, and distro packages will happily give you 3.x.

**5. Do not model the whole substation by hand.** libiec61850 expects a generated model from an SCL/ICD file. Hand-written models drift from the configuration and break client browsing.

**6. Test with a second implementation.** Loopback tests against your own client prove nothing. Point a third-party client at your server and check report buffering under network loss — that is where report control block handling actually breaks.

## Where this fits in a wider stack

Grid protocol work never happens alone. If you are standing up the surrounding infrastructure, our guide to [self-hosted OPC UA servers with Eclipse Milo, open62541 and node-opcua](../2026-05-16-self-hosted-opc-ua-server-eclipse-milo-open62541-node-opcua-guide/) covers the factory-side counterpart to MMS, and the [BACnet building-automation comparison](../2026-05-20-self-hosted-bacnet-protocol-servers-bacnet-stack-vs-bacnet4j-vs-yabe-guide/) shows how the same problems (device modelling, licensing, TLS) play out in buildings. If your gateway also needs to drive PLC logic, see the [open-source PLC programming guide covering OpenPLC, Beremiz and Rusty PLC](../2026-06-05-self-hosted-open-source-plc-programming-openplc-beremiz-rusty-plc-guide/).

For the visualisation layer above these protocols, the [self-hosted SCADA systems comparison](../2026-05-02-self-hosted-scada-systems-fuxa-scada-lts-rapidscada-guide/) is the practical next read.

## FAQ

### Is libiec61850 really free for commercial products?

It is dual-licensed: GPLv3 for open-source projects, and a commercial license from MZ Automation for closed-source products. If you distribute firmware binaries without source, you need the commercial license. Internal use that never leaves your organisation is a different analysis — but get it reviewed by counsel, not by a blog post.

### Can one gateway speak both IEC 61850 and IEC 60870-5-104?

Yes. libiec61850 and lib60870 come from the same vendor with a shared platform abstraction layer. Build both with `WITHOUT_HAL=1 WITHOUT_COMMON=1` and link a single HAL implementation, and one process can serve MMS to a substation client while acting as a 104 slave to the control centre.

### Should I still use opendnp3 in 2026?

Only to maintain existing deployments. It has been end-of-life since 2022-09-01 and archived since 2022-05-18. It is Apache 2.0 and it works, but you own all future fixes. For new DNP3 work, evaluate the maintained Rust `dnp3` stack or a commercial library.

### Which port does each protocol use?

MMS over IEC 61850 uses **102/tcp**, IEC 60870-5-104 uses **2404/tcp**, and DNP3 uses **20000/tcp**. GOOSE and Sampled Values use raw Ethernet multicast and have no TCP port at all — a detail that breaks more container deployments than any other.

### Do I need TLS for a lab setup?

Not for a lab on an isolated VLAN. For anything crossing an untrusted network, yes: IEC 62351-3 defines TLS for 104 and MMS, and IEC 62351-4 covers end-to-end security for MMS. libiec61850 supports TLS directly; lib60870 needs mbedTLS 2.28.x built in.

### What hardware can run these stacks?

All three are C/C++ with small footprints and have been deployed on Cortex-A class Linux devices. libiec61850 and lib60870 are explicitly written for embedded targets; a gateway serving a few hundred data points fits comfortably in a 256 MB container.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "libiec61850 vs opendnp3 vs lib60870 in 2026: Which Grid Protocol Stack Should You Actually Ship?",
  "description": "Hands-on comparison of libiec61850, lib60870 and opendnp3 for substation and telecontrol integrations, including build commands, TLS requirements, licensing traps and a decision matrix.",
  "datePublished": "2026-12-11",
  "dateModified": "2026-12-11",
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
