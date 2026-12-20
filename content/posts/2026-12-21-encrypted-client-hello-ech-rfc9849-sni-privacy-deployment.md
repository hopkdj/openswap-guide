---
title: "SNI Still Leaks Every Site You Visit in 2026: Deploying ECH (RFC 9849) Without Breaking Your Stack"
date: "2026-12-21"
tags: ["tls", "privacy", "cloudflare", "networking", "ech", "dns"]
draft: false
description: "Encrypted Client Hello was published as RFC 9849 in March 2026. Here is what it actually encrypts, the real HTTPS DNS record that carries the ECHConfig, how to enable and verify it with curl 8.8+, and the routing traps it breaks."
---

# SNI Still Leaks Every Site You Visit in 2026: Deploying ECH (RFC 9849) Without Breaking Your Stack

Every HTTPS connection you make still announces the hostname in cleartext, in the very first packet. Server Name Indication (SNI) travels unencrypted inside the TLS ClientHello, which means your ISP, your hotel Wi-Fi, your employer's firewall, and anyone on the same radio channel can read a log of the exact domains you visit even though the page body is encrypted. TLS 1.3 fixed a lot of things. It did not fix that.

Encrypted Client Hello closes the gap, and in **March 2026** it stopped being a draft: **RFC 9849** was published as a Standards Track document. The client-side plumbing already exists in mainstream browsers and in curl since **8.8.0**. The server side, unfortunately, is where most self-hosters run into a wall — and that gap is what this guide is about.

## TL;DR

- **If your site sits behind Cloudflare**, turn on the ECH toggle on the Edge Certificates page (it is labeled Beta), then verify from a client with `curl --ech hard`. That takes about two minutes and you are done.
- **If you self-host bare nginx/Caddy/HAProxy with an ordinary TLS certificate**, you cannot serve ECH today. OpenSSL has no ECH server implementation, so your reverse proxy has nothing to negotiate with. You are not broken — you are early.
- **The single most common failure** is turning on ECH while still resolving over plaintext DNS. The ECHConfig lives in a DNS **HTTPS** record; if that lookup is visible or tamperable, ECH either never engages or silently degrades back to a cleartext SNI.

## What ECH Encrypts, and What It Deliberately Does Not

ECH splits one ClientHello into two. The **outer** ClientHello is what the network sees: a normal TLS 1.3 handshake, ordinary cipher suites, and an SNI pointing at a name the server operator chose to share across all of its customers. On Cloudflare that shared name is `cloudflare-ech.com`, so an observer learns "this user is talking to Cloudflare" and nothing more. The **inner** ClientHello carries the real hostname and is encrypted with HPKE under a public key the server publishes in DNS. Only the edge holding the matching private key can decrypt it.

| Approach | Hostname visible to network | What still leaks | Deployable by a self-hoster in 2026 | Standard |
|---|---|---|---|---|
| Plain TLS 1.3 | Yes, in SNI | IP, port, packet sizes, timing | Yes, trivially | RFC 8446 |
| ECH (RFC 9849) | No — replaced by a shared outer name | IP, port, sizes, timing, plus the CDN's identity | Only via a CDN that terminates ECH | RFC 9849 |
| Domain fronting | No — but the browser sends a mismatched SNI | Everything else, plus a broken TLS layering | Yes, but widely blocked and abusive by design | None (not standardized) |
| DNS-over-HTTPS only | Yes — DoH hides the lookup, not the handshake | SNI in every ClientHello | Yes | RFC 8484 |
| SNI-based pass-through proxy | Yes — the proxy is *designed* to read SNI | Everything | Yes, and it is the first thing ECH breaks | n/a |

Two things ECH does **not** hide, and you should not pretend otherwise: the destination IP address, and the shape of the traffic. If you are the only employee who connects to one rare IP every morning at 09:00, no amount of handshake encryption will anonymize that. ECH moves the goalposts from "the network reads your hostname" to "the network must work harder", which is a real improvement and not a cloak of invisibility.

If you care about the handshake's cryptography itself, our breakdown of [post-quantum TLS and ML-KEM in liboqs, pqclean and OpenSSL](../2026-11-05-post-quantum-tls-liboqs-pqclean-openssl-ml-kem/) covers the key-exchange half of the same problem — ECH is a strong complement to it, because future quantum attacks on recorded traffic are exactly the threat ECH's inner-ClientHello encryption is designed around.

## The HTTPS DNS Record Is the Whole Mechanism

ECH has a bootstrapping problem: the client must fetch the server's public ECHConfig from somewhere, and if that fetch is done in plaintext DNS, the attacker you were trying to hide from just reads the answer. The answer lives in a DNS **HTTPS** resource record (RFC 9460, type 65), which also carries `alpn` and IP hints. Here is the live record for a Cloudflare-fronted host, straight from a DoH query:

```bash
# Query over DNS-over-HTTPS so the lookup itself is not revealed
curl -s "https://cloudflare-dns.com/dns-query?name=crypto.cloudflare.com&type=HTTPS" \
  -H "accept: application/dns-json"

# Answer (trimmed to the fields that matter):
# "1 . alpn=h2 ipv4hint=104.18.6.137,104.18.7.137
#    ech=AEX+DQBB0wAgACBty3B/D/AZJSg4CNVJtYn3Tlijgbp7+aXOAkO2Pui8PwAEAAEAAQASY2xvdWRmbGFyZS1lY2guY29tAAA=
#    ipv6hint=2606:4700::6812:689,2606:4700::6812:789"
```

Base64-decode that blob and the structure stops being mysterious: `cloudflare-ech.com` appears in it as the **public_name**, the shared outer SNI. Same command with `dig` if you already run a local resolver:

```bash
dig +short HTTPS crypto.cloudflare.com
```

Note what happened when we queried `www.cloudflare.com` with the same call: the record exists and has `alpn=h3,h2`, but **no `ech=` parameter**. ECH is a per-zone, explicitly toggled feature, not a platform-wide upgrade. The absence of that field is also exactly how you check whether a site actually offers ECH — presence of the field, not the presence of the record.

The practical consequence: **ECH and encrypted DNS are a package deal.** Cloudflare's own documentation is blunt about the ordering — the ECHConfig comes from the HTTPS record, so a client that resolves over UDP/53 is telling the world which name it is about to encrypt. If you have not yet moved your resolvers to encrypted transport, coming to grips with [self-hosted DNS privacy with DoH, DoT and DNSCrypt](../self-hosted-dns-privacy-doh-dot-dnscrypt-complete-guide-2026/) is the prerequisite, not a footnote.

## Turning It On at the Edge

For a site behind Cloudflare the operator-side change is genuinely three clicks. From Cloudflare's ECH documentation, the instruction is: in the Cloudflare dashboard, go to the **Edge Certificates** page, find **Encrypted ClientHello (ECH)**, and change the setting to **Enabled**. The feature is labeled **Beta**, which is a fair warning about client-side quirks rather than about the cryptography.

Requirements and realities worth knowing before you flip it:

- **The zone must be proxied (orange cloud).** ECH is negotiated at the edge; a DNS-only record that points straight at your origin never sees an ECH handshake.
- **TLS 1.3 is mandatory.** RFC 9849 is a TLS 1.3 extension. If you still force TLS 1.2 for old clients, those connections stay on plain SNI, which is correct behavior but means ECH is not protecting them.
- **Client support is uneven.** Firefox enables ECH when it is using DNS-over-HTTPS; Chrome and curl 8.8+ have client support behind their own configuration. IPv4-only traffic from an old Android WebView will keep sending plain SNI for years.
- **Your origin never sees the difference.** After decryption at the edge, the origin receives an ordinary, normal-looking TLS connection. Nothing changes in nginx or Caddy config on the origin box.

## Verifying From the Client Side

The most literal test does not need a browser. curl 8.8.0 added `CURLOPT_ECH` and the matching `--ech` option. The documented keyword set is small and precise:

| `--ech` value | Behavior | When to use |
|---|---|---|
| `false` | Disable ECH entirely | Baseline comparison |
| `grease` | Emit a GREASE ECH extension, fail if ECH cannot be attempted | Traffic-shape testing |
| `true` | Attempt ECH if possible, do not fail when impossible | Normal browsing |
| `hard` | Attempt ECH **and fail** if it cannot be negotiated | Verifying a deployment |
| `ecl:<base64>` | Use the supplied ECHConfigList instead of fetching it from DNS | Debugging a rotated config |
| `pn:<name>` | Override the `public_name` field of the config | Testing a custom outer name |

Because `hard` fails closed, it doubles as an assertion in a deploy script:

```bash
# Pass only if ECH is negotiated. DoH is required so the HTTPS RR lookup
# is not itself a plaintext leak.
curl --ech hard \
     --doh-url https://cloudflare-dns.com/dns-query \
     -sI https://crypto.cloudflare.com/ | head -1
# HTTP/2 200

# Prove the negative: the same host with ECH forced off still works,
# but now an observer can read the SNI.
curl --ech false -sI https://crypto.cloudflare.com/ | head -1

# Belt and braces: inspect what the client was offered over DNS
curl -s "https://cloudflare-dns.com/dns-query?name=crypto.cloudflare.com&type=HTTPS" \
  -H "accept: application/dns-json" | grep -o 'ech=[A-Za-z0-9+/=]*' | cut -c1-40
```

One subtlety that confuses people running their first test: `--ech true` succeeding proves almost nothing. It succeeds when ECH works and also when it quietly does not. Only `hard` gives you a real signal, and only when paired with `--doh-url` or a resolver that speaks encrypted DNS.

## Self-Hosting ECH: The Honest 2026 Answer

Here is the part that vendors tend to skip. **There is no production-path way to serve ECH from a bare self-hosted reverse proxy today.** The reason is not Caddy's or nginx's fault — the TLS library underneath them simply does not implement the server half of RFC 9849. OpenSSL, which both stacks use by default, has no ECH server support. The implementations that do exist sit in BoringSSL (the engine at Cloudflare's edge) and in early work around rustls and the ECH client side of other libraries.

What that means in practice, ranked by how much work you are signing up for:

1. **Put the ECH termination point at a CDN.** Cloudflare in front of your self-hosted origin is the only configuration the majority of operators will ever run. Your origin keeps serving the same TLS certificate; the edge handles outer/inner split.
2. **Run your own HTTPS RR publisher anyway.** Even if you terminate at a CDN, owning the DNS record lets you publish `alpn`, `ipv4hint`, and the `ech=` parameter deliberately instead of by default. This matters when you later change providers.
3. **Stop designing around SNI.** This is the real self-hoster action item. Every trick that reads SNI — SNI-based pass-through, "route by hostname at L4", single-IP multi-tenant TLS — becomes unreliable when a client that negotiated ECH arrives with an outer name of `cloudflare-ech.com`. If your architecture depends on it, read how [SNI proxies like sniproxy, HAProxy and Caddy actually route traffic](../2026-04-26-sniproxy-vs-haproxy-vs-caddy-self-hosted-sni-proxy-tls-routing-guide-2026/) and start planning the migration to a real HTTP-layer router or per-tenant certificates.

If you insist on terminating ECH yourself today, the honest description of that path is: build against BoringSSL, keep an ECHConfigList rotation process, and accept that you are running unshipped code. That is a research project, not an operations decision. We are recommending it to exactly nobody with a production SLA.

## The Traps That Bite After It Works

**Trap 1 — SNI filtering disappears, and so does yours.** Cloudflare's documentation warns explicitly that enterprise networks applying domain-name filtering lose the domain names they were filtering on. The flip side: if you run an outbound filter on a corporate network, ECH traffic becomes opaque, and you may find yourself in the awkward position of blocking a protocol you also want to use. Decide your policy before the client rollout, not after.

**Trap 2 — Fallback is silent, and silence is the default.** Both curl's `true` mode and browsers are built to degrade: no HTTPS RR, no ECHConfig, a rejected config, a middlebox that strips the extension — and the connection just proceeds with a cleartext SNI. A user who thinks they are protected is not. Monitoring the number of connections that actually negotiated ECH (an edge-side metric, not something your origin can see) is the only way to know your rollout worked.

**Trap 3 — Retry configs and key rotation.** Servers rotate their ECH key material, and when a client arrives with a stale config the server can reply with `retry_configs` inside an ECH rejection so the client can retry. That mechanism is why HTTPS record TTLs matter more than usual: a long TTL pins clients to a dead config and they will silently fall back. Keep the HTTPS RR TTL short — minutes, not hours — while ECH is enabled.

**Trap 4 — GREASE traffic must keep looking normal.** Clients that negotiate ECH only sometimes (because the first request of a session did not have the config yet) produce a telltale pattern of one plaintext SNI followed by encrypted ones. That is a traffic-analysis signal. The `grease` keyword exists exactly to let you emit ECH extensions that fail harmlessly, so the presence of the extension stops being meaningful.

**Trap 5 — Your observability loses hostname data on the wire.** Any firewall rule, TLS-inspection appliance, or IDS signature that fired on SNI or on a decrypted hostname needs a different signal — TLS fingerprinting, IP reputation, or an authenticated proxy layer. Budget for the ticket queue this opens.

## Decision Matrix: What Should You Do Today?

| Your situation | Recommended action | Why |
|---|---|---|
| Site behind Cloudflare, want SNI privacy | Enable ECH + verify with `curl --ech hard` | Two minutes of work, immediate benefit for DoH-using clients |
| Site behind another CDN | Check the HTTPS RR for an `ech=` parameter, then ask the vendor | Without the parameter there is nothing to negotiate |
| Bare nginx/Caddy with your own cert | Do not attempt ECH; publish an HTTPS RR anyway | No server support in OpenSSL; the record is still useful for ALPN and hints |
| You run SNI-based pass-through routing | Audit and replace it before enabling ECH | ECH's outer name breaks hostname-based pass-through |
| Corporate egress filter | Write the ECH policy explicitly; do not discover it via incident | Domain-name filtering no longer sees hostnames |
| Threat model is "ISP reads my list of sites" | ECH + DoH together, short HTTPS TTL | The two controls only work as a pair |
| Threat model includes traffic correlation | ECH is not sufficient | IP, size and timing remain visible |

## FAQ

**Is ECH the same thing as ESNI?** No. ESNI was the earlier proposal, and it was replaced because it encrypted only the server name while leaving the rest of the ClientHello in the clear. ECH encrypts the *entire inner ClientHello* — cipher suites, extensions, key shares, the lot — with HPKE, and keeps an outer ClientHello that is indistinguishable from an ordinary TLS 1.3 handshake.

**Does ECH make my site anonymous?** No. It hides the hostname from the network between the client and the edge. The destination IP, connection timing, and traffic volume are still observable. Anyone who can correlate "one laptop to one IP at 09:00" already has a strong signal.

**Which RFCs define it, and when?** RFC 9849, "TLS Encrypted Client Hello", Standards Track, published March 2026. The HTTPS DNS record that carries the config is RFC 9460. HPKE, the encryption scheme ECH uses, is RFC 9180.

**Can nginx serve ECH in 2026?** Not through any released path. nginx uses OpenSSL by default and OpenSSL has no ECH server implementation. The same applies to Caddy's default stack. Real ECH server code lives in BoringSSL, which is why Cloudflare's edge can do it and your origin cannot.

**If I enable ECH, do clients without support break?** No. ECH is negotiated, never required. A client that does not know about the extension sends a normal ClientHello with plain SNI; the edge answers it normally. ECH is strictly additive for compatibility.

**Why does enabling ECH sometimes seem to do nothing?** Because the client could not obtain the ECHConfig. That usually means the HTTPS record was not fetched over encrypted DNS, was cached past a rotation, or was stripped in transit. Test with `--ech hard`, which fails loudly instead of degrading.

**Is there a cost on the handshake?** It is one HPKE encryption and decryption per handshake — negligible next to certificate verification, but it is not free. Because the inner ClientHello is larger, the first flight exceeds a 1500-byte packet more often, which can add a packet on constrained paths. No benchmark will show it; no capacity plan needs to.

**Does ECH break certificate transparency or pinning?** No. The real certificate is still presented by the shared outer name's key, obtained normally. What changes is the network's ability to see *which* of the operator's many names was requested.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "SNI Still Leaks Every Site You Visit in 2026: Deploying ECH (RFC 9849) Without Breaking Your Stack",
  "description": "Encrypted Client Hello was published as RFC 9849 in March 2026. What it encrypts, the real HTTPS DNS record that carries the ECHConfig, how to enable and verify it with curl 8.8+, and the routing traps it breaks.",
  "datePublished": "2026-12-21",
  "dateModified": "2026-12-21",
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
