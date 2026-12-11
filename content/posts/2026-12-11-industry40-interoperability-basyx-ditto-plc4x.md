---
title: "BaSyx vs Eclipse Ditto vs Apache PLC4X in 2026: Building an Industrial Interoperability Layer That Survives the Audit"
date: "2026-12-11"
draft: false
tags: ["industrial-iot", "industry-40", "eclipse-ditto", "plc4x", "asset-administration-shell", "self-hosted"]
description: "Eclipse BaSyx, Eclipse Ditto and Apache PLC4X solve three different Industry 4.0 problems. This guide shows which one owns which layer, with real compose files, Maven coordinates, licence facts and the integration traps that break pilots."
---

Every factory digitisation project eventually hits the same wall: the machines speak seven protocols, the ERP speaks JSON over REST, and the customer's audit asks for a *standardised, versioned description of every asset*. No single project solves all three — which is why the same three Eclipse and Apache projects keep appearing in architecture diagrams, often confused with each other.

Here is the split that actually works: **Apache PLC4X** talks to controllers, **Eclipse BaSyx** stores and serves standardised asset descriptions, and **Eclipse Ditto** holds live digital-twin state with per-field access policies. Repository data below was pulled on 2026-12-11.

## TL;DR — three layers, three tools

**Apache PLC4X** (1,810 stars, Apache 2.0) is the protocol adapter: one API for Siemens S7, Modbus, OPC UA, EtherNet/IP, BACnet and more. Use it whenever your Java, Go or .NET service needs to read a tag from a PLC without a vendor DLL.

**Eclipse BaSyx** (Java V2 SDK, 85 stars on the SDK repository) implements the **Asset Administration Shell** — the standardised, file-and-API-friendly description of an asset, its submodels and its capability data. Use it when a customer, auditor or supplier asks "where is the machine's specification, and can I query it over HTTP?"

**Eclipse Ditto** (964 stars, EPL-2.0) is a digital twin *state* store: things, features, desired/reported properties, change events over SSE, and policy-based authorisation per field. Use it when you need live state and eventing rather than static descriptions.

**Do not pick one.** A production line needs PLC4X to read, BaSyx to describe, and Ditto to track state. Pick the one that owns your hardest requirement first, then add the others.

## Comparison at a glance

| Dimension | Apache PLC4X | Eclipse BaSyx | Eclipse Ditto |
|---|---|---|---|
| Layer | Protocol adapter / driver library | Asset Administration Shell repository and registry | Digital twin state and event store |
| Standard implemented | Vendor protocols behind one API | Asset Administration Shell, specification V3 | Eclipse Ditto thing model with policies |
| Stars | 1,810 | 85 (Java V2 SDK repository) | 964 |
| Last upstream push | 2026-12-11 | 2026-12-07 | 2026-12-11 |
| Licence | Apache 2.0 | Apache 2.0 (Eclipse project) | EPL-2.0 |
| Language surface | Java, Go, .NET, Python and C in progress | Java (plus BaSyx Go components) | Java |
| Stateful? | No — stateless reads/writes | Yes — repositories persist AAS data | Yes — MongoDB-backed twin state |
| Primary interface | Java/Go SDK, connection strings | REST, AASX packages, MQTT integration | REST, WebSocket/SSE, MQTT, AMQP |
| Deployment shape | Library in your service | Set of Spring Boot services | Microservice stack plus MongoDB |
| Best fit | Shop-floor data acquisition | Supplier-facing asset documentation | Live dashboards, event-driven logic |

The star counts tell a story about *community shape* rather than quality. PLC4X is a developer library with broad appeal. Ditto is a platform with a distinct following. BaSyx's Java V2 SDK is one repository inside a larger project — the Eclipse BaSyx project also ships Go-based components, and the SDK repository alone understates adoption.

## Decision matrix

| Requirement | Choose | Reason |
|---|---|---|
| Read 200 tags from mixed S7 and Modbus PLCs | PLC4X | One API, no vendor DLLs, connection-string configuration |
| Hand a supplier a machine specification they can parse | BaSyx | AAS is the standard format for exactly this |
| Show live machine state on a dashboard with per-role field access | Ditto | Policies, change events, feature-level state |
| Bridge shop floor into Kafka | PLC4X plus Camel or Kafka Connect | PLC4X has documented integrations for both |
| Build an asset catalogue across plants | BaSyx (repositories plus registry) | Submodel repositories and AAS registry are the standard architecture |
| Enforce "operators see temperature, contractors see nothing" | Ditto | Policy-based authorisation at the field level |
| Start with the smallest possible footprint | PLC4X | A single Maven dependency and a connection string |

## Apache PLC4X — one API for every controller

PLC4X's premise is simple and valuable: your integration code should not care whether the tag lives in a Siemens DB, a Modbus holding register or an OPC UA node. Add the dependency:

```xml
<dependency>
  <groupId>org.apache.plc4x</groupId>
  <artifactId>plc4j-api</artifactId>
  <version>0.13.1</version>
</dependency>
```

Then address the device with a connection string and read a tag:

```java
try (PlcConnection connection = PlcDriverManager.getDefault()
        .getConnectionManager()
        .getConnection("s7://192.168.10.20/0/0")) {

    PlcReadRequest request = connection.readRequestBuilder()
        .addTagAddress("lineSpeed", "%DB4:DBD0:REAL")
        .addTagAddress("motorTemp", "%DB4:DBD4:REAL")
        .build();

    PlcReadResponse response = request.execute().get();
    System.out.println(response.getFloat("lineSpeed"));
}
```

Two operational notes. First, the driver ecosystem is uneven: S7, Modbus and OPC UA are well trodden, while some building-automation drivers are newer. Test the exact driver you need before you promise a customer a protocol list. Second, PLC4X is a library, not a gateway — it belongs inside your service, which means your service owns reconnect logic, backoff and tag validation.

For Kafka-centric shops, the documented integration path is Camel or Kafka Connect rather than hand-rolled polling. That is usually the difference between a demo and a system that survives a network outage.

## Eclipse BaSyx — the asset description layer

BaSyx implements the Asset Administration Shell: an asset (a pump, a press, a whole line) gets an AAS with **submodels** describing its nameplate, technical data and capabilities. The Java V2 SDK provides ready components for each role in that architecture:

- **AAS Repository** and **Submodel Repository** — the actual data stores
- **AAS Environment** — a single deployment exposing an environment of assets
- **AAS Registry** / **Submodel Registry** — discovery, so clients find assets without hardcoded URLs
- **AAS Discovery** and **AASX File Server** — lookup and file exchange

A minimal deployment pulls the published images and points them at MongoDB for persistence:

```yaml
services:
  aas-env:
    image: eclipsebasyx/aas-environment:2.0.0-milestone-17
    environment:
      BASYX_BACKEND: MongoDB
      SPRING_DATA_MONGODB_URI: mongodb://mongo:27017/
      BASYX_AASREPOSITORY_FEATURE_REGISTRYINTEGRATION: http://aas-registry:8080
    ports:
      - "8081:8081"
    depends_on: [mongo]

  aas-registry:
    image: eclipsebasyx/aas-registry-log-mem:2.0.0-milestone-17
    ports:
      - "8082:8080"

  mongo:
    image: mongo:7.0
    volumes:
      - aas-data:/data/db

volumes:
  aas-data:
```

Two traps are baked into that file. The **milestone tags** are real: BaSyx V2 has been shipping milestone builds, so pin the exact tag and re-test on upgrade rather than tracking `latest`. And the **Java V2 SDK is not the only option** — upstream explicitly points users at BaSyx Go for ready-to-run server components, and provides a graphical Starter Kit. For a new deployment, evaluate BaSyx Go before committing to a Spring Boot stack you have to operate yourself.

The payoff is interoperability with the outside world: AASX packages are what suppliers and auditors can consume without reading your database schema.

## Eclipse Ditto — twin state with policies that survive an audit

Ditto models each asset as a **thing** with **features** and **properties**, keeps desired and reported state, and emits change events. Its distinguishing feature is that authorisation is part of the data model: a **policy** defines who may read or write which path of which thing. That is exactly what you need when the same twin feeds an operator dashboard, a maintenance app and a customer portal.

Upstream ships a complete compose stack, and the shape is worth understanding before you deploy it:

```yaml
services:
  mongodb:
    image: docker.io/mongo:7.0
    command: mongod --storageEngine wiredTiger --noscripting
    volumes:
      - mongo-data:/data/db
    restart: always

  policies:
    image: docker.io/eclipse/ditto-policies:${DITTO_VERSION:-latest}
    restart: always

  things:
    image: docker.io/eclipse/ditto-things:${DITTO_VERSION:-latest}
    restart: always

  gateway:
    image: docker.io/eclipse/ditto-gateway:${DITTO_VERSION:-latest}
    ports:
      - "8080:8080"
    restart: always

volumes:
  mongo-data:
```

That is a trimmed version of the real `deployment/docker/docker-compose.yml`, which also runs `things-search`, `connectivity` and `gateway` behind an nginx front end. The `DITTO_VERSION` variable is upstream's own pattern — use it, because "latest" across six microservices is how you get a partial upgrade and a very confusing afternoon.

Operational realities: Ditto is memory-hungry (upstream's own compose sets per-service memory limits in the 256–512 MB range, and that is a floor, not a target), it needs MongoDB, and its search service is eventually consistent. If your dashboard demands read-after-write consistency on a twin update, read the thing directly rather than through search.

Security default: **policies deny by default**. A freshly created thing with no policy is invisible to everyone, including you. That is correct behaviour and a frequent support ticket.

## Where the three meet

A defensible architecture for a line with mixed controllers:

1. **PLC4X** runs inside a collector service, reads tags on a fixed cadence, and publishes normalised values.
2. **Ditto** holds the live twin: reported properties from the collector, desired properties from the MES.
3. **BaSyx** holds the static and semi-static description: nameplate, documentation, submodel references, capability descriptions.

The collector writes to Ditto; the ERP and supplier portal read from BaSyx; nobody queries a PLC directly from the internet-facing tier. Our [MES comparison covering Qcadoo, PLC4X and Odoo](../2026-06-16-self-hosted-manufacturing-execution-mes-qcadoo-plc4x-odoo/) shows how that collector layer sits inside a production-execution stack, and the [Ditto vs FIWARE vs ThingsBoard digital-twin comparison](../2026-05-02-eclipse-ditto-vs-fiware-vs-thingsboard-digital-twin-guide-2026/) goes deeper on twin-platform selection.

For the protocol layer underneath, the [OPC UA server guide covering Eclipse Milo, open62541 and node-opcua](../2026-05-16-self-hosted-opc-ua-server-eclipse-milo-open62541-node-opcua-guide/) is the natural companion, and the [OpenPLC, Beremiz and Rusty PLC guide](../2026-06-05-self-hosted-open-source-plc-programming-openplc-beremiz-rusty-plc-guide/) covers the control side of the same story.

## Pitfalls that break pilots

**1. Confusing the AAS with a database schema.** The Asset Administration Shell is a *standard*, and its value is that outsiders can parse it. If you use BaSyx as a private key-value store with custom submodels, you get the operational cost without the interoperability payoff.

**2. Milestone versions in production.** BaSyx V2 components have shipped milestone tags. Pin them, snapshot your data, and test upgrades in staging — AAS repositories are the system of record for asset documentation.

**3. Ditto without policies is invisible.** Create the policy first, attach it to the thing, then grant read access to the consuming application's subject. Building the dashboard before the policy is a guaranteed hour of confusion.

**4. Treating PLC4X as a gateway.** It is a library. If you need protocol translation as a service with its own lifecycle, put it behind your own thin service with health checks and metrics — otherwise every protocol change is a redeploy of the MES.

**5. Polling rates that flatten the PLC.** Reading 500 tags every 50 ms from a small S7-1200 will hurt scan-cycle behaviour. Batch reads by DB block, raise the interval to what the process actually needs, and prefer subscription-capable drivers where available.

**6. Ignoring licence boundaries.** All three are permissive (Apache 2.0 and EPL-2.0), which is a genuine advantage over vendor middleware — but EPL-2.0 has reciprocal obligations if you modify Ditto itself and distribute it. Embedding it as a service is fine; forking and shipping it is a legal conversation.

## FAQ

### Do I need all three projects?

No, but they solve non-overlapping problems. Start with the single hardest requirement: shop-floor connectivity means PLC4X, standardised asset documentation means BaSyx, live twin state with field-level access control means Ditto. Most plants that reach production end up with all three at different layers.

### Is Eclipse BaSyx the same thing as Eclipse Ditto?

No. BaSyx implements the Asset Administration Shell — a standardised *description* format with repositories and a registry. Ditto implements digital twins — living state, desired versus reported properties, and eventing. A common pattern is to describe the asset in BaSyx and track its runtime state in Ditto.

### What is the difference between PLC4X and an OPC UA server?

OPC UA is a single protocol with an information model; PLC4X is an abstraction over many vendor protocols. If every device in your plant speaks OPC UA, you may not need PLC4X at all. If you have S7, Modbus and EtherNet/IP alongside OPC UA, PLC4X removes per-vendor integration code.

### Which one has the lowest operational burden?

PLC4X by a wide margin — it is a library inside a service you already run. BaSyx is a set of Spring Boot services with a database. Ditto is a multi-service stack with MongoDB, a search service and a gateway, and it needs the most operational attention of the three.

### Can these run on-premises without any cloud dependency?

Yes. All three are designed for on-premises deployment, ship container images, and store data locally (MongoDB for both BaSyx and Ditto). Nothing in the reference architectures requires an external service.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "BaSyx vs Eclipse Ditto vs Apache PLC4X in 2026: Building an Industrial Interoperability Layer That Survives the Audit",
  "description": "How Eclipse BaSyx, Eclipse Ditto and Apache PLC4X divide the Industry 4.0 stack, with real compose files, Maven coordinates, licence facts and integration pitfalls.",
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
