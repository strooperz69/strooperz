# PQC Transition – SentinelOne PowerQuery Library

**Companion to:** *PQC Transition Playbook – Cybersecurity Department* (v1.4, December 2026)
**Source guidance:** NSA Cybersecurity Advisory PP-26-4956, *Immediate Actions to Push Toward Post-Quantum* (Dec 2026)
**Status:** DRAFT v0.6. Every query must be validated in the SentinelOne console before it is saved as a dashboard widget or detection rule.

---

## 0. How to use this file

1. **Fill in the field mapping (Section 1).** Each log source has its own table. Open one sample event from that source in SentinelOne Event Search, find each field, and write its real name in the *Your field name* column. Every placeholder is prefixed with its source, so `<ns_…>` is always Netskope, `<fp_…>` is always Firepower, and so on.
2. **Fill in the lists you maintain (Section 1.6).** These are values you own, such as your public service addresses and the approved exceptions.
3. **Find and replace.** Replace each `<placeholder>` in this file with the value from your tables. Every query is complete on its own, so after replacement you can paste it straight into PowerQuery.
4. **Check value formats.** Sources write TLS versions differently (`TLSv1.2`, `TLSv12`, `TLS 1.2`, `1.2`). The queries match all of these common forms, but check against your data.
5. **Query IDs** (`Q-xx-nn`) are referenced in the playbook. Keep the IDs stable when you edit queries.

> **Syntax note:** These queries use standard PowerQuery constructs: `filter`, `let`, the `? :` conditional, `matches` (regex), `in`, `group`, `sort`, `limit`, `timebucket`, `estimate_distinct`, and `= *` (field exists). Operator support can vary by tenant and release. If the console rejects a construct, use the documented equivalent for your version.

---

## 1. Field mapping worksheet

The *Likely field name* column is a starting point only. It reflects common vendor or parser naming, and your SentinelOne parser may rename fields.

### 1.1 Cisco Firepower (FTD connection events)

We don't run SSL inspection on Firepower, so its TLS fields read **Unknown** and it is **not** a TLS data source for this effort. Its connection events are still useful for two things: finding every service that receives internet traffic (Q-FP-01) and seeing who depends on a service before we change it (Q-FP-02).

| Placeholder | What it holds | Likely field name (verify) | Your field name |
|---|---|---|---|
| `<fp_source>` | Filter that selects Firepower connection events | `dataSource.name = 'Cisco Firepower'` | |
| `<fp_src_ip>` | Client (initiator) IP | `InitiatorIP` or `src_endpoint.ip` | |
| `<fp_dst_ip>` | Server (responder) IP. Use the field holding the **internal (post-NAT)** address so it matches `<EXTERNAL_SERVICE_IPS>`. FTD often logs the public address in one field and the translated one in a separate NAT field | `NAT_ResponderIP` / `ResponderIP` or `dst_endpoint.ip` | |
| `<fp_dst_port>` | Server port | `ResponderPort` or `dst_endpoint.port` | |
| `<fp_ingress_zone>` | Security zone the connection arrived on | `IngressZone` | |
| `<fp_action>` | Access-control action | `AccessControlRuleAction` or `Action` | |
| `<fp_app_protocol>` | Application protocol | `ApplicationProtocol` | |
| `<fp_ssl_version>` | TLS version field. Used only by Q-FP-03 to confirm it still reads Unknown | `SSLVersion` | |
| `<fp_ssl_expected_action>` | SSL policy action. Ours reads "Do not decrypt" | `SSLExpectedAction` | |

There is no `SSLFlowStatus` field in our events, and nothing in the connection events records the key-exchange group. Replace `<OUTSIDE_ZONE>` in Q-FP-01 with the name of your internet-facing security zone.

### 1.2 Netskope (web transaction logs)

| Placeholder | What it holds | Likely field name (verify) | Your field name |
|---|---|---|---|
| `<ns_source>` | Filter that selects Netskope web transaction events | `dataSource.name = 'Netskope'` plus a log-type filter | |
| `<ns_user>` | User | user / `cs-username` | |
| `<ns_src_host>` | Client device or IP | `c-ip` or device field | |
| `<ns_dst_domain>` | Destination host name | `cs-host` / `x-cs-sni` | |
| `<ns_cs_version>` | TLS version, client to Netskope | `x-cs-ssl-version` | |
| `<ns_cs_cipher>` | Cipher, client to Netskope | `x-cs-ssl-cipher` | |
| `<ns_sr_version>` | TLS version, Netskope to destination | `x-sr-ssl-version` | |
| `<ns_sr_cipher>` | Cipher, Netskope to destination | `x-sr-ssl-cipher` | |
| `<ns_cs_ja3>` | Client TLS fingerprint | `x-cs-ssl-ja3` | |
| `<ns_bypass>` | Whether decryption was bypassed | `x-ssl-bypass` | |
| `<ns_bypass_reason>` | Why it was bypassed | `x-ssl-bypass-reason` | |
| `<ns_ssl_error>` | Handshake or certificate error | (check your schema) | |

### 1.3 Proofpoint (PoD message / maillog)

| Placeholder | What it holds | Likely field name (verify) | Your field name |
|---|---|---|---|
| `<pp_source>` | Filter that selects Proofpoint PoD message logs | `dataSource.name = 'Proofpoint'` plus a log-type filter | |
| `<pp_direction>` | Inbound or outbound | direction / connection field | |
| `<pp_partner_domain>` | The other party's domain (sender for inbound, recipient for outbound) | sender / recipient domain field | |
| `<pp_tls_version>` | TLS version of the SMTP connection | `connection.tls.inbound.version` (or outbound) | |
| `<pp_tls_cipher>` | Cipher of the SMTP connection | `connection.tls.inbound.cipher` (or outbound) | |

### 1.4 Microsoft Entra ID (sign-in logs)

| Placeholder | What it holds | Likely field name (verify) | Your field name |
|---|---|---|---|
| `<en_source>` | Filter that selects Entra sign-in events | `dataSource.name = 'Microsoft Azure AD'` plus a sign-in filter | |
| `<en_user>` | User principal name | `userPrincipalName` | |
| `<en_app>` | Application signed in to | `appDisplayName` | |
| `<en_client_app>` | Client app type | `clientAppUsed` | |
| `<en_user_agent>` | User agent | `userAgent` | |
| `<en_processing_details>` | Authentication processing details (includes the legacy TLS flag) | `authenticationProcessingDetails` | |
| `<en_auth_details>` | Authentication details (shows the method, e.g. certificate) | `authenticationDetails` | |
| `<en_cert_issuer>` | Issuer of the certificate used in certificate-based auth | (check a CBA sign-in sample) | |

### 1.5 Corelight (Zeek ssl, ssh, x509 logs)

In our SentinelOne tenant, the IP and port fields are mapped to standard fields (`src_endpoint.*`, `dst_endpoint.*`), and the TLS details sit under `unmapped.*` with their original Zeek names. Rows marked ✔ are confirmed and already filled into the ssl-based queries. The **ssh** and **x509** rows still need checking.

| Placeholder | What it holds | Likely field name (verify) | Your field name |
|---|---|---|---|
| `<cl_ssl_source>` | Filter that selects Corelight **ssl** log events | `dataSource.name = 'Corelight'` plus `_path = 'ssl'` | `dataSource.name contains 'Corelight' unmapped.version = *` ✔ (confirm the data source name) |
| `<cl_ssh_source>` | Filter that selects Corelight **ssh** log events | as above with `'ssh'` | |
| `<cl_x509_source>` | Filter that selects Corelight **x509** log events | as above with `'x509'` | |
| `<cl_src_ip>` | Client IP (ssl and ssh logs) | `id.orig_h` | `src_endpoint.ip` ✔ |
| `<cl_src_port>` | Client port | `id.orig_p` | `src_endpoint.port` ✔ (not used in queries) |
| `<cl_dst_ip>` | Server IP (ssl and ssh logs) | `id.resp_h` | `dst_endpoint.ip` ✔ |
| `<cl_dst_port>` | Server port | `id.resp_p` | `dst_endpoint.port` ✔ |
| `<cl_sni>` | Server name (ssl log) | `server_name` | `unmapped.server_name` ✔ |
| `<cl_version>` | TLS version (ssl log) | `version` | `unmapped.version` ✔ |
| `<cl_cipher>` | Cipher suite (ssl log) | `cipher` | `unmapped.cipher` ✔ |
| `<cl_curve>` | **Negotiated key-exchange group** (ssl log) | `curve` | `unmapped.curve` ✔ |
| `<cl_kex>` | SSH key-exchange algorithm (ssh log) | `kex_alg` | |
| `<cl_hostkey>` | SSH host key algorithm (ssh log) | `host_key_alg` | |
| `<cl_x509_key_alg>` | Certificate key algorithm | `certificate.key_alg` | |
| `<cl_x509_key_len>` | Certificate key length (bits) | `certificate.key_length` | |
| `<cl_x509_curve>` | Certificate curve (ECDSA) | `certificate.curve` | |
| `<cl_x509_sig_alg>` | Certificate signature algorithm | `certificate.sig_alg` | |
| `<cl_x509_subject>` | Certificate subject | `certificate.subject` | |
| `<cl_x509_issuer>` | Certificate issuer | `certificate.issuer` | |
| `<cl_x509_not_after>` | Certificate expiry | `certificate.not_valid_after` | |

### 1.6 Lists you maintain

Write each list as quoted, comma-separated values, for example `'203.0.113.10','203.0.113.11'`. If your tenant supports lookup tables, subnet matching, or asset tags, use those instead, since literal lists go stale.

| Placeholder | What it holds | Source of truth |
|---|---|---|
| `<EXTERNAL_SERVICE_IPS>` | **Internal (post-NAT) addresses** of our internet-facing services (Wave 1). Our Corelight sensor sits just inside Firepower, so inbound connections reach it after NAT and it never sees the public addresses. Use Firepower's NAT rules to translate public to internal | Edge inventory, Firepower NAT rules, Q-FP-01 |
| `<DMZ_IPS>` | DMZ server addresses (Wave 2) | Network / CMDB |
| `<EXCEPTION_LIST>` | Hosts or domains with an approved mitigation register entry | Mitigation register (playbook Section 10) |
| `<REMEDIATED_LIST>` | Hosts already moved to TLS 1.3 / CNSA | Change records (playbook Section 7) |
| `<ENFORCED_TLS_PARTNERS>` | Partner domains on a Proofpoint enforced-TLS policy | Messaging team |
| `<EOP_HOST_REGEX>` | Regex matching our GCC High Exchange Online Protection endpoints | Messaging team |

**Our address space.** The zone queries treat the private ranges **plus our registered public ranges** as internal (`Z3-internal`), because we still use some owned public space internally. From the ARIN registry and BGP routing data, checked 3 December 2026. Confirm with the network team.

| Range | Registered to | In the internal pattern? | Notes |
|---|---|---|---|
| 153.11.0.0/16 | Electric Boat Corporation (EBC-106-Z, GDEC-NET) | Yes (`153\.11\.`) | Main block. Only parts are advertised to the internet (below); the rest is internal-only |
| 192.48.36.0/24 | Electric Boat Corporation (EBC-106) | Yes (`192\.48\.36\.`) | Not currently advertised |
| 192.48.38.0/23 | Electric Boat Corporation (EBC-106) | Yes (`192\.48\.3[89]\.`) | Not currently advertised |
| 65.140.103.216/29 | General Dynamics Electric Boat (GDEB-1, Rocky Mount) | No | Small block assigned by an ISP, most likely a remote site's internet circuit. Add `65\.140\.103\.2(1[6-9]\|2[0-3])$` if it's used internally |

**Advertised to the internet by AS397115** (Electric Boat Corporation): 153.11.0.0/19, 153.11.96.0/21, 153.11.218.0/24, 153.11.232.0/21, 153.11.245.0/24, 153.11.248.0/21 (aggregated; some of these are also announced as more specific /22–/24s). Internet-facing services can only be reached in these prefixes, so they are the **scan scope for Wave 1** and the place to look when building `<EXTERNAL_SERVICE_IPS>`. Routing changes, so re-check before each scan cycle.

As ranges move to private addressing, delete them from the pattern in each zone query (Q-CL-01, Q-CL-02, Q-CL-03, Q-DET-01, Q-DET-04).

---

## 2. Reading the results: tiers and zones

The queries label each result with a **tier** and, where a server IP is available, a **zone**. These labels match the playbook's Sections 4 and 5.1.

| Label | Meaning |
|---|---|
| `T1-critical` | Broken or deprecated: SSLv3, TLS 1.0/1.1, RC4, 3DES, NULL, EXPORT, anonymous, MD5/SHA-1 signatures, small keys |
| `T2-non-cnsa` | Sound but not CNSA-approved: e.g. AES-128, ChaCha20, X25519, P-256, RSA-2048 |
| `T3-cnsa-cipher` | Cipher suite meets CNSA (AES-256-GCM, SHA-384, forward secrecy). **Cipher only**: it does not prove the key-exchange group |
| `T3-cnsa1` | Key-exchange group is P-384 / P-521 / large FFDHE (CNSA 1.0) |
| `T3b-pqc-non-cnsa` | Post-quantum, but not CNSA 2.0 parameters (e.g. X25519MLKEM768) |
| `T4-pqc-cnsa2` | ML-KEM-1024 or the P-384 + ML-KEM-1024 hybrid |
| `T0-unknown` | Group not recognized. Check the raw value and update the query |
| `Z1-external` / `Z2-dmz` / `Z3-internal` | Wave 1 / Wave 2 / Wave 3 (`Z3-internal` = any other private address or registered public range; see Section 1.6) |
| `outbound-internet` | Corelight only: a server on the internet that one of our hosts connected to. Not ours to fix; treat like the Netskope supplier list (Q-NS-05). Our registered public ranges are already counted as internal (Section 1.6) |

Only Corelight's `curve` field shows the key-exchange group. Netskope queries can rate the cipher suite only, and Firepower logs no TLS details at all without SSL inspection.

PQC group codepoints, for reference: `0x11EB`/4587 SecP256r1MLKEM768, `0x11EC`/4588 X25519MLKEM768, `0x11ED`/4589 SecP384r1MLKEM1024, `0x0200`–`0x0202`/512–514 pure ML-KEM-512/768/1024, `0x6399`/25497 X25519Kyber768Draft00 (obsolete). Older Zeek builds log unnamed groups as `unknown-<decimal>`.

---

## 3. Cisco Firepower queries (edge: scan targeting and impact checks)

These queries don't look at TLS details, because Firepower doesn't log them without SSL inspection. For TLS posture at the edge, use Corelight (Section 7) and active scans (playbook Section 6.3).

### Q-FP-01: Published service inventory

- **Question it answers:** Which of our addresses and ports actually receive connections from the internet, and are they all on our external service list?
- **How it works:** Keeps allowed connections that arrived on the internet-facing zone. Groups by server address, port, and application protocol, and counts sessions and distinct clients. Marks each row `on-list` or `NOT-ON-LIST` against `<EXTERNAL_SERVICE_IPS>`.
- **Reading the results:** `NOT-ON-LIST` rows are services we expose but haven't inventoried; add them to the list and the scan targets. Rows on TLS ports (443, 8443, 636, 993, 995, 465, 990, and so on) or with an SSL/HTTPS application protocol are the Wave 1 scan targets. Rows with very few clients may be stale services that can be retired instead of upgraded.
- **What to do next:** Update `<EXTERNAL_SERVICE_IPS>`, hand the TLS rows to Vulnerability Management as the Wave 1 scan list, and confirm an owner for each service.
- **Playbook:** PLAY-1. **Use:** inventory, monthly. **Time range:** 30 days.

```
<fp_source> <fp_ingress_zone> = '<OUTSIDE_ZONE>' <fp_action> matches '(?i)allow|trust'
| let listed = <fp_dst_ip> in (<EXTERNAL_SERVICE_IPS>) ? 'on-list' : 'NOT-ON-LIST'
| group sessions = count(), clients = estimate_distinct(<fp_src_ip>) by listed, <fp_dst_ip>, <fp_dst_port>, <fp_app_protocol>
| sort listed, -clients
| limit 1000
```

### Q-FP-02: Who depends on a published service

- **Question it answers:** Before we change a service's TLS settings, who connects to it, how often, and when were they last seen?
- **How it works:** Keeps connections to one service (address and port you enter) and groups by client address, with session counts and first / last seen times.
- **Reading the results:** A short list of client addresses that belong to partners or suppliers tells you whom to notify before the change. A long tail of one-off addresses is ordinary internet traffic. Compare the client list with Corelight (Q-CL-01 / Q-DET-05 results for the same service) to see which of those clients still negotiate legacy or non-CNSA settings, since they are the ones the change could break.
- **What to do next:** Attach the list to the change request (playbook Section 7) and contact the heavy or partner clients before cutover. Re-run after cutover to confirm they reconnected.
- **Playbook:** PLAY-2; Section 7. **Use:** ad hoc, per change. **Time range:** 30 days.

```
<fp_source> <fp_dst_ip> = '<SERVICE_IP>' <fp_dst_port> = <SERVICE_PORT>
| group sessions = count(), first_seen = min(timestamp), last_seen = max(timestamp) by <fp_src_ip>
| sort -sessions
| limit 500
```

### Q-FP-03: TLS visibility check

- **Question it answers:** Does Firepower still log TLS version as Unknown, or has someone turned on SSL inspection for part of the traffic?
- **How it works:** Keeps HTTPS/TLS connections and labels each one by whether a real TLS version was logged. Groups by that label and the SSL policy action.
- **Reading the results:** Today every row should be `unknown` with "Do not decrypt". Any `logged` rows mean inspection now covers some traffic; that traffic can then be added to the edge analysis, and the inspection CA joins the playbook Section 8 runbook.
- **What to do next:** Nothing while all rows read `unknown`. If `logged` rows appear, tell CSOC and Security Engineering.
- **Playbook:** PLAY-1. **Use:** ad hoc, quarterly. **Time range:** 24 hours.

```
<fp_source> <fp_app_protocol> matches '(?i)(https|ssl|tls)'
| let tls_version = (<fp_ssl_version> = * and !(<fp_ssl_version> matches '(?i)unknown')) ? 'logged' : 'unknown'
| group sessions = count() by tls_version, <fp_ssl_expected_action>
| sort -sessions
```

---

## 4. Netskope queries (user / AVD egress, both connection legs)

Netskope sees two separate TLS connections for each steered session: **client side** (our endpoint or AVD host to Netskope) and **server side** (Netskope to the destination). Client-side problems are ours to fix. Server-side problems belong to the destination.

### Q-NS-01: Legacy TLS on either leg

- **Question it answers:** Where is SSLv3, TLS 1.0, or TLS 1.1 being used on steered traffic, and is it our side or the destination's?
- **How it works:** Keeps events where either leg used a legacy version. Labels the row `client-side` if our endpoint used legacy TLS, otherwise `server-side`. Groups by user, device, destination, and both versions.
- **Reading the results:** `client-side` rows point to old software on our endpoints or AVD images. `server-side` rows point to outside sites that only support legacy TLS.
- **What to do next:** Client-side: open an endpoint engineering ticket (PLAY-5). Server-side: add the destination to the supplier list (Q-NS-05).
- **Playbook:** PLAY-1, PLAY-6. **Use:** inventory and dashboard. **Time range:** 7 days.

```
<ns_source> (<ns_cs_version> matches '(?i)(SSL|^TLS ?v?1(\.?[01])?$|^1\.[01]$)' or <ns_sr_version> matches '(?i)(SSL|^TLS ?v?1(\.?[01])?$|^1\.[01]$)')
| let leg = <ns_cs_version> matches '(?i)(SSL|^TLS ?v?1(\.?[01])?$|^1\.[01]$)' ? 'client-side (our endpoint)' : 'server-side (destination)'
| group sessions = count() by leg, <ns_user>, <ns_src_host>, <ns_dst_domain>, <ns_cs_version>, <ns_sr_version>
| sort leg, -sessions
| limit 500
```

### Q-NS-02: Server-side cipher tiering (destination posture)

- **Question it answers:** What tier of cipher does each outside destination negotiate with Netskope?
- **How it works:** Keeps events with a server-side cipher logged, labels each with a cipher tier (`T1-critical` for broken ciphers or legacy versions, `T3-cnsa-cipher` for AES-256-GCM-SHA384 with forward secrecy or TLS 1.3, otherwise `T2-non-cnsa`), and groups by destination and cipher.
- **Reading the results:** Shows how strong the crypto is on the sites and SaaS our users depend on. We can't change these; they inform supplier engagement.
- **What to do next:** Feed T1/T2 destinations used for business with CUI or DIB partners into vendor engagement (playbook Section 9).
- **Playbook:** PLAY-1. **Use:** inventory. **Time range:** 7 days.

```
<ns_source> <ns_sr_cipher> = *
| let cipher_tier =
    <ns_sr_cipher> matches '(?i)(RC4|3DES|DES-CBC|_DES_|NULL|EXPORT|MD5|anon)' ? 'T1-critical'
  : <ns_sr_version> matches '(?i)(SSL|^TLS ?v?1(\.?[01])?$|^1\.[01]$)' ? 'T1-critical'
  : (<ns_sr_cipher> matches '(?i)AES_?256.?GCM.?SHA384' and (<ns_sr_cipher> matches '(?i)DHE' or <ns_sr_version> matches '1\.?3')) ? 'T3-cnsa-cipher'
  : 'T2-non-cnsa'
| group sessions = count() by cipher_tier, <ns_dst_domain>, <ns_sr_version>, <ns_sr_cipher>
| sort cipher_tier, -sessions
| limit 1000
```

### Q-NS-03: Client-side weak crypto by software fingerprint

- **Question it answers:** Which of our endpoints, AVD hosts, or applications can't negotiate CNSA-grade TLS, and what software is it?
- **How it works:** Labels each client-side connection with a cipher tier, drops the ones that already meet CNSA, and groups the rest by JA3 fingerprint with a device count. A JA3 fingerprint identifies the TLS library or application that made the connection.
- **Reading the results:** One JA3 value seen on many devices usually means one application or one golden image to fix. The device count shows how widespread it is.
- **What to do next:** Identify the software behind each JA3 (match a device to SentinelOne application inventory). Send it to endpoint or AVD engineering (PLAY-5). Before an inspection CA re-key, also use this list to find clients with custom trust stores.
- **Playbook:** PLAY-5; Sections 7 and 8. **Use:** inventory. **Time range:** 7 days.

```
<ns_source> <ns_cs_cipher> = *
| let cipher_tier =
    <ns_cs_cipher> matches '(?i)(RC4|3DES|DES-CBC|_DES_|NULL|EXPORT|MD5|anon)' ? 'T1-critical'
  : <ns_cs_version> matches '(?i)(SSL|^TLS ?v?1(\.?[01])?$|^1\.[01]$)' ? 'T1-critical'
  : (<ns_cs_cipher> matches '(?i)AES_?256.?GCM.?SHA384' and (<ns_cs_cipher> matches '(?i)DHE' or <ns_cs_version> matches '1\.?3')) ? 'T3-cnsa-cipher'
  : 'T2-non-cnsa'
| filter cipher_tier != 'T3-cnsa-cipher'
| group sessions = count(), devices = estimate_distinct(<ns_src_host>) by cipher_tier, <ns_cs_ja3>, <ns_cs_version>, <ns_cs_cipher>
| sort cipher_tier, -devices
| limit 500
```

### Q-NS-04: SSL-inspection bypass inventory

- **Question it answers:** Which traffic does Netskope **not** decrypt, and why?
- **How it works:** Keeps bypassed connections and counts them, with distinct devices, by bypass reason and destination.
- **Reading the results:** For bypassed traffic the endpoint negotiates TLS directly with the destination, so Netskope can't report its version or cipher. Each row is a blind spot.
- **What to do next:** Review new bypass entries monthly. Remove ones no longer needed, especially any added during a CA re-key (playbook Section 8).
- **Playbook:** PLAY-1; Section 8. **Use:** dashboard, monthly review. **Time range:** 30 days.

```
<ns_source> <ns_bypass> = 'Yes'
| group sessions = count(), devices = estimate_distinct(<ns_src_host>) by <ns_bypass_reason>, <ns_dst_domain>
| sort -sessions
| limit 500
```

### Q-NS-05: Supplier and DIB partner weak-crypto list

- **Question it answers:** Which outside destinations use weak crypto, ranked by how many of our users depend on them?
- **How it works:** Marks each server-side connection as weak (legacy version, or a cipher that isn't AES-256-GCM) and totals, per destination, all sessions, weak sessions, and distinct users. Keeps destinations with at least one weak session and computes the weak percentage.
- **Reading the results:** High user counts plus a high weak percentage are the suppliers to contact first.
- **What to do next:** Take the top 25 to vendor management for engagement (playbook Section 9).
- **Playbook:** PLAY-1; Section 9. **Use:** monthly report. **Time range:** 30 days.

```
<ns_source> <ns_sr_cipher> = *
| let weak = (<ns_sr_version> matches '(?i)(SSL|^TLS ?v?1(\.?[01])?$|^1\.[01]$)' or <ns_sr_cipher> matches '(?i)(RC4|3DES|DES|NULL|EXPORT|MD5|CBC|AES_?128|AES128|CHACHA)') ? 1 : 0
| group total = count(), weak_sessions = sum(weak), users = estimate_distinct(<ns_user>) by <ns_dst_domain>
| filter weak_sessions > 0
| let weak_pct = weak_sessions * 100 / total
| sort -users
| limit 500
```

### Q-NS-06: Certificate and handshake errors over time

- **Question it answers:** Are TLS errors rising, and on which devices? This is the main signal during an inspection CA re-key.
- **How it works:** Keeps events with an SSL error and counts them per hour, device, and error type.
- **Reading the results:** Run it for 72 hours before a change to set a baseline, then during and after the cutover. A jump above baseline on specific devices means they don't trust the new CA yet.
- **What to do next:** Push the new root to the affected devices, or roll back if the agreed threshold is exceeded.
- **Playbook:** PLAY-3, PLAY-4; Sections 7 and 8. **Use:** cutover monitoring. **Time range:** 72 hours.

```
<ns_source> <ns_ssl_error> = *
| group errors = count() by hour = timebucket('1h'), <ns_src_host>, <ns_ssl_error>
| sort -hour, -errors
```

---

## 5. Proofpoint queries (mail transport)

### Q-PP-01: Mail TLS posture by partner domain

- **Question it answers:** Which partner domains exchange mail with us over legacy TLS, and which use TLS 1.2 or 1.3?
- **How it works:** Keeps messages with a TLS version logged, labels each as `T1-legacy`, `T2-tls12`, or `T3-tls13`, and groups by direction, partner domain, version, and cipher.
- **Reading the results:** `T1-legacy` partners are the priority. `T2-tls12` is acceptable in the interim if the cipher is strong.
- **What to do next:** Contact `T1-legacy` partners, then add them to an enforced-TLS policy once they can meet it.
- **Playbook:** PLAY-1, PLAY-2. **Use:** inventory and dashboard. **Time range:** 30 days.

```
<pp_source> <pp_tls_version> = *
| let tls_tier =
    <pp_tls_version> matches '(?i)(SSL|^TLS ?v?1(\.?[01])?$|^1\.[01]$)' ? 'T1-legacy'
  : <pp_tls_version> matches '1\.?2' ? 'T2-tls12'
  : 'T3-tls13'
| group msgs = count() by <pp_direction>, tls_tier, <pp_partner_domain>, <pp_tls_version>, <pp_tls_cipher>
| sort tls_tier, -msgs
| limit 500
```

### Q-PP-02: Mail sent or received without TLS

- **Question it answers:** Which partner domains exchange mail with us in cleartext?
- **How it works:** Keeps messages with no TLS version logged and counts them by direction and partner domain.
- **Reading the results:** Every row is mail that crossed the internet unencrypted. First confirm the field really is empty, not just named differently.
- **What to do next:** Add DIB partners to an enforced-TLS policy, and watch them with Q-DET-03.
- **Playbook:** PLAY-1, PLAY-6. **Use:** inventory. **Time range:** 30 days.

```
<pp_source> !(<pp_tls_version> = *)
| group msgs = count() by <pp_direction>, <pp_partner_domain>
| sort -msgs
| limit 500
```

### Q-PP-03: Proofpoint to Exchange Online connector health

- **Question it answers:** Does the connection between Proofpoint and our GCC High Exchange Online Protection always use strong TLS?
- **How it works:** Keeps messages whose partner side matches our EOP endpoints and counts them by direction, TLS version, and cipher.
- **Reading the results:** Every row should be TLS 1.2 or 1.3 with a strong cipher. Anything else is a connector misconfiguration.
- **What to do next:** Send any weak or missing TLS to the messaging team. Re-check after connector certificate changes.
- **Playbook:** PLAY-4. **Use:** monthly check. **Time range:** 7 days.

```
<pp_source> <pp_partner_domain> matches '<EOP_HOST_REGEX>'
| group msgs = count() by <pp_direction>, <pp_tls_version>, <pp_tls_cipher>
| sort -msgs
```

---

## 6. Microsoft Entra ID queries

### Q-MS-01: Legacy TLS in Entra sign-ins

- **Question it answers:** Which users, apps, and clients still sign in to Entra ID using TLS 1.0, TLS 1.1, or 3DES?
- **How it works:** Keeps sign-ins whose processing details contain Microsoft's "Legacy TLS" flag, and counts them by user, app, client type, and user agent.
- **Reading the results:** These are usually old scripts, service accounts, or outdated clients. The user agent usually identifies the software.
- **What to do next:** Send them to the owning team for update or retirement (PLAY-5). If your parser splits the details into key/value fields, filter on the key `Legacy TLS (TLS 1.0, 1.1, 3DES)` with value `True` instead.
- **Playbook:** PLAY-1, PLAY-5. **Use:** dashboard. **Time range:** 30 days.

```
<en_source> <en_processing_details> contains 'Legacy TLS'
| group signins = count() by <en_user>, <en_app>, <en_client_app>, <en_user_agent>
| sort -signins
| limit 500
```

### Q-MS-02: Certificate-based authentication issuers

- **Question it answers:** Which certificate authorities issue the certificates people use for certificate-based sign-in to Entra ID?
- **How it works:** Keeps sign-ins that used a certificate and counts sign-ins and distinct users by certificate issuer.
- **Reading the results:** Each issuer is a trust anchor in the inventory (PLAY-3). Unexpected issuers need investigation.
- **What to do next:** Record each issuer's key algorithm and size in the trust anchor register. Watch for the new issuer to appear during a CA migration.
- **Playbook:** PLAY-3. **Use:** inventory, cutover monitoring. **Time range:** 30 days.

```
<en_source> <en_auth_details> contains 'Certificate'
| group signins = count(), users = estimate_distinct(<en_user>) by <en_cert_issuer>
| sort -signins
```

---

## 7. Corelight queries (sensor on the inside link, just before Firepower)

Our Corelight sensor sits on the inside link, just before Firepower on the way out. It sees: inbound connections to published services **after NAT** (internal server address, real internet client address); outbound connections from our servers and anything not steered through Netskope; and internal-to-DMZ traffic if it routes through Firepower. It does **not** see internet-to-DMZ traffic that enters and leaves Firepower on other interfaces, user web traffic inside Netskope tunnels, or east-west traffic. Zones are labeled `Z1-external`, `Z2-dmz`, `Z3-internal`, or `outbound-internet` (Section 2). The ssl-based queries (Q-CL-01, 02, 05) use our confirmed field names and are ready to run. Q-CL-03 (ssh) and Q-CL-04 (x509) assume the same IP/port mapping but their other fields still need checking. If `dataSource.name contains 'Corelight'` doesn't match your data source, change it to the exact filter you used.

### Q-CL-01: Key-exchange group tier by zone

- **Question it answers:** For each TLS service the sensor sees, which key-exchange group is negotiated (P-256, P-384, ML-KEM, and so on), and in which zone is the service?
- **How it works:** Keeps ssl log events with a `curve` value. Labels the group with a tier: ML-KEM-1024 is `T4`, other ML-KEM / Kyber is `T3b`, P-384 / P-521 / large FFDHE is `T3`, X25519 / P-256 / small FFDHE is `T2`, anything else is `T0-unknown`. Labels the server's zone from the address lists. Groups by zone, tier, and service, counting sessions and distinct clients.
- **Reading the results:** This is the only passive way to confirm P-384 or PQC. `T0-unknown` rows usually mean the sensor logs a PQC group as `unknown-<number>`; check the raw value against the codepoints in Section 2.
- **What to do next:** Build wave target lists from `T2` rows. Use client counts to judge the impact of a change before making it.
- **Playbook:** PLAY-1, PLAY-2, PLAY-5; Section 7. **Use:** inventory and dashboard. **Time range:** 7 days.

```
dataSource.name contains 'Corelight' unmapped.version = * unmapped.curve = *
| let kex_tier =
    unmapped.curve matches '(?i)(mlkem1024|4589|unknown-514)' ? 'T4-pqc-cnsa2'
  : unmapped.curve matches '(?i)(mlkem|kyber|4587|4588|unknown-512|unknown-513|25497)' ? 'T3b-pqc-non-cnsa'
  : unmapped.curve matches '(?i)(secp384r1|secp521r1|ffdhe(3072|4096|6144|8192))' ? 'T3-cnsa1'
  : unmapped.curve matches '(?i)(x25519|x448|secp256r1|prime256v1|brainpool|ffdhe2048)' ? 'T2-non-cnsa'
  : 'T0-unknown'
| let zone =
    dst_endpoint.ip in (<EXTERNAL_SERVICE_IPS>) ? 'Z1-external'
  : dst_endpoint.ip in (<DMZ_IPS>) ? 'Z2-dmz'
  : dst_endpoint.ip matches '^(10\.|192\.168\.|172\.(1[6-9]|2[0-9]|3[01])\.|153\.11\.|192\.48\.3[689]\.)' ? 'Z3-internal'
  : 'outbound-internet'
| group sessions = count(), clients = estimate_distinct(src_endpoint.ip) by zone, kex_tier, dst_endpoint.ip, dst_endpoint.port, unmapped.server_name, unmapped.version, unmapped.curve
| sort zone, kex_tier, -sessions
| limit 1000
```

### Q-CL-02: Legacy TLS and critical ciphers by zone

- **Question it answers:** Which services the sensor sees still negotiate legacy TLS or broken ciphers, and in which zone?
- **How it works:** Keeps ssl log events with SSL / TLS 1.0 / TLS 1.1 or a broken cipher, labels the zone, and groups by zone and service.
- **Reading the results:** Every row is T1. Zeek writes versions as `TLSv10`, `TLSv11`, `TLSv12`, and `TLSv13`; the query handles this.
- **What to do next:** Remediate in wave order. Contain any T1 within 30 days if its wave hasn't started.
- **Playbook:** PLAY-1, PLAY-2. **Use:** inventory. **Time range:** 7 days.

```
dataSource.name contains 'Corelight' unmapped.version = * (unmapped.version matches '(?i)(SSL|^TLS ?v?1(\.?[01])?$|^1\.[01]$)' or unmapped.cipher matches '(?i)(RC4|3DES|DES-CBC|_DES_|NULL|EXPORT|MD5|anon)')
| let zone =
    dst_endpoint.ip in (<EXTERNAL_SERVICE_IPS>) ? 'Z1-external'
  : dst_endpoint.ip in (<DMZ_IPS>) ? 'Z2-dmz'
  : dst_endpoint.ip matches '^(10\.|192\.168\.|172\.(1[6-9]|2[0-9]|3[01])\.|153\.11\.|192\.48\.3[689]\.)' ? 'Z3-internal'
  : 'outbound-internet'
| group sessions = count(), clients = estimate_distinct(src_endpoint.ip) by zone, dst_endpoint.ip, dst_endpoint.port, unmapped.server_name, unmapped.version, unmapped.cipher
| sort zone, -sessions
| limit 500
```

### Q-CL-03: SSH key exchange and host key posture

- **Question it answers:** Which SSH servers use weak, classical, or post-quantum key exchange, and in which zone?
- **How it works:** Keeps ssh log events with a key-exchange algorithm. Labels a tier: SHA-1 key exchange or DSA / SHA-1 RSA host keys are `T1`; `mlkem1024nistp384` is `T4`; other ML-KEM or sntrup is `T3b`; P-384 / P-521 / large DH with SHA-512 is `T3`; everything else (e.g. curve25519, P-256) is `T2`. Labels the zone and groups by server.
- **Reading the results:** OpenSSH 10 defaults to `mlkem768x25519-sha256`. That is post-quantum but not CNSA 2.0 (`T3b`).
- **What to do next:** Fix `T1` first, especially on bastion hosts in the DMZ. Plan CNSA-compliant key exchange for the rest.
- **Playbook:** PLAY-1, PLAY-5. **Use:** inventory. **Time range:** 7 days.

```
<cl_ssh_source> <cl_kex> = *
| let ssh_tier =
    (<cl_kex> matches '(?i)(group1-|group14-sha1|group-exchange-sha1|sha1)' or <cl_hostkey> matches '(?i)(ssh-dss|^ssh-rsa$)') ? 'T1-critical'
  : <cl_kex> matches '(?i)mlkem1024nistp384' ? 'T4-pqc-cnsa2'
  : <cl_kex> matches '(?i)(mlkem|sntrup)' ? 'T3b-pqc-non-cnsa'
  : <cl_kex> matches '(?i)(nistp384|nistp521|group15-sha512|group16-sha512|group18-sha512)' ? 'T3-cnsa1'
  : 'T2-non-cnsa'
| let zone =
    dst_endpoint.ip in (<EXTERNAL_SERVICE_IPS>) ? 'Z1-external'
  : dst_endpoint.ip in (<DMZ_IPS>) ? 'Z2-dmz'
  : dst_endpoint.ip matches '^(10\.|192\.168\.|172\.(1[6-9]|2[0-9]|3[01])\.|153\.11\.|192\.48\.3[689]\.)' ? 'Z3-internal'
  : 'outbound-internet'
| group sessions = count(), clients = estimate_distinct(src_endpoint.ip) by zone, ssh_tier, dst_endpoint.ip, dst_endpoint.port, <cl_kex>, <cl_hostkey>
| sort zone, ssh_tier, -sessions
| limit 500
```

### Q-CL-04: Weak certificates observed

- **Question it answers:** Which certificates seen on the network use weak keys or signatures?
- **How it works:** Keeps x509 log events and labels each certificate: MD5/SHA-1 signature or RSA under 2048 bits is `T1`; RSA-2048, an ECDSA curve other than P-384/P-521, or Ed25519/Ed448/DSA is `T2`. Drops certificates that are fine and groups the rest by subject, issuer, key, and expiry.
- **Reading the results:** TLS 1.3 encrypts the server certificate, so certificates from TLS 1.3 services never appear here. Cover those with active scans (playbook Section 6.3).
- **What to do next:** Give the list to the PKI team with owners (PLAY-4). Use the expiry date to schedule reissue at the next renewal where possible.
- **Playbook:** PLAY-1, PLAY-3, PLAY-4. **Use:** inventory. **Time range:** 30 days.

```
<cl_x509_source> <cl_x509_key_alg> = *
| let cert_issue =
    <cl_x509_sig_alg> matches '(?i)(md5|sha1)' ? 'T1-sha1-or-md5-signature'
  : (<cl_x509_key_alg> matches '(?i)rsa' and <cl_x509_key_len> < 2048) ? 'T1-rsa-under-2048'
  : (<cl_x509_key_alg> matches '(?i)rsa' and <cl_x509_key_len> < 3072) ? 'T2-rsa-2048'
  : (<cl_x509_key_alg> matches '(?i)(^ec|ecdsa|id-ecpublickey)' and !(<cl_x509_curve> matches '(?i)(secp384r1|secp521r1)')) ? 'T2-non-cnsa-curve'
  : <cl_x509_key_alg> matches '(?i)(ed25519|ed448|dsa)' ? 'T2-non-cnsa-algorithm'
  : 'OK'
| filter cert_issue != 'OK'
| group seen = count() by cert_issue, <cl_x509_subject>, <cl_x509_issuer>, <cl_x509_key_alg>, <cl_x509_key_len>, <cl_x509_curve>, <cl_x509_sig_alg>, <cl_x509_not_after>
| sort cert_issue, -seen
| limit 1000
```

### Q-CL-05: PQC and P-384 adoption trend

- **Question it answers:** Day by day, what share of TLS sessions use post-quantum or P-384 key exchange?
- **How it works:** Flags each ssl log session as PQC (any ML-KEM / Kyber group) or P-384/P-521. Totals sessions per day and computes both percentages.
- **Reading the results:** Both lines should rise as remediation progresses. A sudden drop usually means a configuration rollback or a new service coming online with defaults.
- **What to do next:** Report the trend monthly (playbook Section 12). Investigate drops with Q-CL-01.
- **Playbook:** PLAY-6; Section 12. **Use:** dashboard. **Time range:** 90 days.

```
dataSource.name contains 'Corelight' unmapped.version = * unmapped.curve = *
| let pqc = unmapped.curve matches '(?i)(mlkem|kyber|4587|4588|4589|unknown-512|unknown-513|unknown-514|25497)' ? 1 : 0
| let p384 = unmapped.curve matches '(?i)(secp384r1|secp521r1)' ? 1 : 0
| group total = count(), pqc_sessions = sum(pqc), p384_sessions = sum(p384) by day = timebucket('1d')
| let pqc_pct = pqc_sessions * 100 / total
| let p384_pct = p384_sessions * 100 / total
| sort day
```

---

## 8. Detection rules (scheduled / STAR)

These are complete queries to save as scheduled detections. To avoid alert fatigue:

- They alert only on **T1** findings, cleartext mail with enforced partners, and downgrades. T2 findings are reported through dashboards.
- Each excludes approved exceptions with `<EXCEPTION_LIST>`.
- Run them hourly or daily, grouped per service, not per session.

### Q-DET-01: Critical crypto on an internal or DMZ service

- **What fires it:** Corelight sees a server negotiating SSL / TLS 1.0 / TLS 1.1 or a broken cipher, and the server isn't an approved exception.
- **How it works:** Same filter as Q-CL-02, minus exceptions, with the zone labeled so the analyst can set severity. Records the first time it was seen in the window.
- **Severity:** Low if the zone is `outbound-internet` (an outside site; add it to the supplier list instead of opening a case). Medium for `Z3-internal`. **High** if the zone is `Z1-external` or `Z2-dmz`, or the server is Tier-0 (domain controller, PKI, hypervisor, NPA publisher, Firepower/FMC).
- **Analyst action:** Playbook Section 6.2 triage runbook.
- **Schedule:** hourly, 1-hour lookback.

```
dataSource.name contains 'Corelight' unmapped.version = * (unmapped.version matches '(?i)(SSL|^TLS ?v?1(\.?[01])?$|^1\.[01]$)' or unmapped.cipher matches '(?i)(RC4|3DES|DES-CBC|_DES_|NULL|EXPORT|anon)')
  !(dst_endpoint.ip in (<EXCEPTION_LIST>))
| let zone =
    dst_endpoint.ip in (<EXTERNAL_SERVICE_IPS>) ? 'Z1-external'
  : dst_endpoint.ip in (<DMZ_IPS>) ? 'Z2-dmz'
  : dst_endpoint.ip matches '^(10\.|192\.168\.|172\.(1[6-9]|2[0-9]|3[01])\.|153\.11\.|192\.48\.3[689]\.)' ? 'Z3-internal'
  : 'outbound-internet'
| group sessions = count(), first_seen = min(timestamp) by zone, dst_endpoint.ip, dst_endpoint.port, unmapped.server_name, unmapped.version, unmapped.cipher
```

### Q-DET-02: Endpoint or AVD client using legacy TLS

- **What fires it:** One of our endpoints or AVD hosts connects to Netskope with SSL / TLS 1.0 / TLS 1.1, and the device isn't an approved exception.
- **How it works:** Filters the Netskope client-side version and groups by device, user, and JA3 fingerprint so one ticket covers one piece of software.
- **Severity:** Low to Medium. Route to the endpoint engineering queue, not incident response.
- **Analyst action:** Identify the software from the JA3 and device, then open an engineering ticket (PLAY-5).
- **Schedule:** daily, 24-hour lookback.

```
<ns_source> <ns_cs_version> matches '(?i)(SSL|^TLS ?v?1(\.?[01])?$|^1\.[01]$)'
  !(<ns_src_host> in (<EXCEPTION_LIST>))
| group sessions = count() by <ns_src_host>, <ns_user>, <ns_cs_ja3>, <ns_cs_version>, <ns_dst_domain>
```

### Q-DET-03: Cleartext mail with an enforced-TLS partner

- **What fires it:** A message to or from a partner on the enforced-TLS list has no TLS recorded.
- **How it works:** Filters Proofpoint messages with no TLS version and a partner domain on the enforced list.
- **Severity:** Medium. Enforced-TLS policy should have blocked this, so an alert means the policy has a gap.
- **Analyst action:** Confirm with the messaging team and fix the policy. Check whether CUI was in the message.
- **Schedule:** hourly, 1-hour lookback.

```
<pp_source> !(<pp_tls_version> = *) <pp_partner_domain> in (<ENFORCED_TLS_PARTNERS>)
| group msgs = count() by <pp_direction>, <pp_partner_domain>
```

### Q-DET-04: Downgrade on a remediated service

- **What fires it:** A server already moved to TLS 1.3 / CNSA (on the remediated list) negotiates anything other than TLS 1.3.
- **How it works:** Filters Corelight ssl log events for remediated servers whose version isn't 1.3, labels the zone, and groups by server and client.
- **Severity:** Medium; **High** if external-facing. Possible causes are a configuration regression, a rollback, a misconfigured load balancer, or a downgrade attempt.
- **Analyst action:** Check recent changes on the server. If none explain it, treat it as a possible downgrade attack.
- **Schedule:** hourly, 1-hour lookback.

```
dataSource.name contains 'Corelight' unmapped.version = * dst_endpoint.ip in (<REMEDIATED_LIST>) !(unmapped.version matches '(?i)1\.?3')
| let zone =
    dst_endpoint.ip in (<EXTERNAL_SERVICE_IPS>) ? 'Z1-external'
  : dst_endpoint.ip in (<DMZ_IPS>) ? 'Z2-dmz'
  : dst_endpoint.ip matches '^(10\.|192\.168\.|172\.(1[6-9]|2[0-9]|3[01])\.|153\.11\.|192\.48\.3[689]\.)' ? 'Z3-internal'
  : 'outbound-internet'
| group sessions = count() by zone, dst_endpoint.ip, dst_endpoint.port, src_endpoint.ip, unmapped.version, unmapped.cipher, unmapped.curve
```

### Q-DET-05: Legacy TLS on an external-facing service

- **What fires it:** The Corelight sensor sees one of our published services negotiate SSL / TLS 1.0 / TLS 1.1, and the service isn't an approved exception.
- **How it works:** Keeps Corelight ssl events whose server is on `<EXTERNAL_SERVICE_IPS>` and whose version is legacy, drops approved exceptions, and groups per service with a session count, a distinct-client count, and the cipher and group used.
- **Severity:** High. These services are Wave 1 and exposed to the whole internet.
- **Analyst action:** Notify the service owner the same day. Confirm with an active scan whether the service *offers* legacy TLS or a single client forced it, and run Q-FP-02 for the service to see who depends on it.
- **Schedule:** hourly, 1-hour lookback.

```
dataSource.name contains 'Corelight' unmapped.version = *
  dst_endpoint.ip in (<EXTERNAL_SERVICE_IPS>)
  unmapped.version matches '(?i)(SSL|^TLS ?v?1(\.?[01])?$|^1\.[01]$)'
  !(dst_endpoint.ip in (<EXCEPTION_LIST>))
| group sessions = count(), clients = estimate_distinct(src_endpoint.ip) by dst_endpoint.ip, dst_endpoint.port, unmapped.server_name, unmapped.version, unmapped.cipher, unmapped.curve
| sort -sessions
```

---

## 9. Dashboard: PQC readiness

Each widget uses the listed query unchanged unless the Query column says otherwise. Set the widget's chart to the columns shown.

| Widget | Query | Chart |
|---|---|---|
| Wave 1: external services by key-exchange tier | Q-CL-01 with `\| filter zone = 'Z1-external'` added before the `group` line | Stacked bar: `sessions` by `dst_endpoint.ip`, colored by `kex_tier` |
| Published services not on the list | Q-FP-01 with `\| filter listed = 'NOT-ON-LIST'` added before the `group` line | Table |
| TLS key exchange by zone | Q-CL-01 | Stacked bar: `sessions` by `zone`, colored by `kex_tier` |
| PQC and P-384 adoption over time | Q-CL-05 | Line: `pqc_pct` and `p384_pct` by `day` |
| Legacy TLS on external services | Q-DET-05 (7-day range) | Stat tile: total `sessions` |
| Legacy TLS on Netskope | Q-NS-01 | Stat tile: total `sessions`, split by `leg` |
| Legacy TLS by zone | Q-CL-02 | Stat tile: total `sessions`, split by `zone` |
| Legacy TLS sign-ins | Q-MS-01 | Stat tile: total `signins` |
| Weak destinations by user reach | Q-NS-05 | Table: top 25 |
| Client-side weak crypto by software | Q-NS-03 | Table |
| SSL-inspection bypass | Q-NS-04 | Bar: `sessions` by `<ns_bypass_reason>` |
| Mail TLS posture | Q-PP-01 | Stacked bar: `msgs` by `tls_tier` |
| Weak certificates observed | Q-CL-04 | Bar: `seen` by `cert_issue` |
| SSH posture | Q-CL-03 | Stacked bar: `sessions` by `zone`, colored by `ssh_tier` |

---

## 10. Change log

| Version | Date | Change |
|---|---|---|
| 0.1 (draft) | 2026-12-02 | Initial query set. Field names not yet mapped. |
| 0.2 (draft) | 2026-12-03 | Added Cisco Firepower queries (Q-FP-01 to 03) and Q-DET-05; zone grouping; aligned to playbook v1.2. |
| 0.3 (draft) | 2026-12-03 | Field mapping split into one table per source with source-prefixed placeholders and a fill-in column. Reusable snippets removed; every query is now complete, with an explanation. Zone labels added to Q-CL-02/03 and Q-DET-01/04. Aligned to playbook v1.3. |
| 0.4 (draft) | 2026-12-03 | Corelight ssl fields confirmed in our tenant (`unmapped.version/cipher/curve/server_name`, `src_endpoint.ip`, `dst_endpoint.ip/port`) and filled into Q-CL-01/02/05 and Q-DET-01/04; server port added to Corelight results. |
| 0.5 (draft) | 2026-12-03 | Firepower confirmed to log no TLS details without SSL inspection. Q-FP-01 to 03 rewritten as published-service inventory, per-service dependency check, and TLS visibility check; Firepower mapping table updated (`SSLExpectedAction` present, no `SSLFlowStatus`). Q-DET-05 moved to Corelight. Dashboard updated. Corelight placement confirmed (inside link, just before Firepower): external service list uses post-NAT addresses; zones gain `outbound-internet`. Aligned to playbook v1.4. |
| 0.6 (draft) | 2026-12-03 | Registered public ranges (153.11.0.0/16, 192.48.36.0/24, 192.48.38.0/23) added to the internal test in all zone queries; address-space table and advertised prefixes (AS397115) added to Section 1.6. |
