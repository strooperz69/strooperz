# PQC Transition – SentinelOne PowerQuery Library

**Companion to:** *PQC Transition Playbook – Cybersecurity Department* (v1.2, December 2026)
**Source guidance:** NSA Cybersecurity Advisory PP-26-4956, *Immediate Actions to Push Toward Post-Quantum* (Dec 2026)
**Status:** DRAFT. Every query must be validated in the SentinelOne console before it is saved as a dashboard widget or detection rule.

---

## 0. How to use this file

1. **Map the fields first (Section 1).** The `<placeholders>` stand for field names, which depend on how your SentinelOne parsers normalize each source. Open one sample event of each type in Event Search, write the real field names into the mapping table, then find-and-replace them throughout this file.
2. **Confirm the right feed is ingested.** Crypto fields exist only in specific feeds:
   - **Netskope:** web transaction logs (Log Streaming). Alerts and page or application events do not carry TLS detail.
   - **Proofpoint:** PoD message and maillog logs. The TAP SIEM API does not carry TLS detail.
   - **Microsoft:** Entra ID sign-in logs, with `authenticationProcessingDetails`.
   - **Corelight:** `ssl`, `ssh`, and `x509` logs.
   - **Cisco Firepower:** connection events with SSL fields (syslog or eStreamer). SSL fields are filled in only for traffic that matches an SSL/decryption policy rule, so check coverage with Q-FP-03 first.
3. **Check value formats.** Values can be `TLSv1.2`, `TLS 1.2`, `1.2`, or a numeric code, and cipher names can be OpenSSL style (`ECDHE-RSA-AES256-GCM-SHA384`) or IANA style (`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384`). The regexes below cover both cipher styles, but you must adjust the version literals to match your data.
4. **Query IDs** (`Q-xx-nn`) are referenced in the playbook. Keep the IDs stable when you edit queries.
5. **Zones.** The playbook remediates in waves: external-facing, then DMZ, then internal. Add the zone snippet (Section 2.3) to inventory queries so results can be grouped by wave.
6. **Exceptions.** Hosts and domains on the approved Mitigation Register (Playbook Section 10) go in the `<EXCEPTION_LIST>` placeholder, so detection rules alert only on unapproved weak crypto.

> **Syntax note:** These queries use standard PowerQuery constructs (`filter`, `let`, the `? :` conditional, `matches`, `in`, `group`, `sort`, `limit`, `timebucket`). Operator support can vary by tenant and release. If the console rejects a construct, use the documented equivalent for your version.

---

## 1. Field mapping worksheet

| Placeholder | Meaning | Netskope (web transaction) | Proofpoint (PoD) | Entra sign-in | Corelight |
|---|---|---|---|---|---|
| `<ds_netskope>` | Data source filter | e.g. `dataSource.name = 'Netskope'` | | | |
| `<ds_proofpoint>` | Data source filter | | e.g. `dataSource.name = 'Proofpoint'` | | |
| `<ds_entra>` | Data source filter | | | e.g. `dataSource.name = 'Microsoft Azure AD'` | |
| `<ds_corelight>` | Data source filter | | | | e.g. `dataSource.name = 'Corelight'` |
| `<cs_ssl_version>` | Client to Netskope TLS version | often `x-cs-ssl-version` | | | |
| `<cs_ssl_cipher>` | Client to Netskope cipher | often `x-cs-ssl-cipher` | | | |
| `<sr_ssl_version>` | Netskope to server TLS version | often `x-sr-ssl-version` | | | |
| `<sr_ssl_cipher>` | Netskope to server cipher | often `x-sr-ssl-cipher` | | | |
| `<cs_ja3>` / `<sr_ja3s>` | TLS fingerprints | often `x-cs-ssl-ja3` / `x-sr-ssl-ja3s` | | | |
| `<ssl_bypass>` / `<ssl_bypass_reason>` | Decryption bypassed, and why | often `x-ssl-bypass` / `x-ssl-bypass-reason` | | | |
| `<ssl_error>` | Handshake or certificate error | (check your schema) | | | |
| `<user>` | User identity | | | `userPrincipalName` | n/a |
| `<src_host>` | Source device | | | | `id.orig_h` |
| `<dest_host>` / `<dest_domain>` | Destination | | | | `id.resp_h` / `server_name` |
| `<tls_dir>` | Inbound/outbound | | (check) | | |
| `<pp_tls_version>` / `<pp_tls_cipher>` | Mail TLS details | | e.g. `connection.tls.inbound.version` / `...cipher` | | |
| `<pp_partner_domain>` | Sender or recipient domain | | (check) | | |
| `<auth_details>` | Authentication processing details | | | `authenticationProcessingDetails` | |
| `<cl_version>` / `<cl_cipher>` / `<cl_curve>` | Zeek ssl.log | | | | `version` / `cipher` / `curve` |
| `<cl_sni>` | Zeek ssl.log SNI | | | | `server_name` |
| `<cl_kex>` / `<cl_hostkey>` | Zeek ssh.log | | | | `kex_alg` / `host_key_alg` |
| `<x509_key_alg>` / `<x509_key_len>` / `<x509_curve>` / `<x509_sig_alg>` | Zeek x509.log | | | | `certificate.key_alg` / `certificate.key_length` / `certificate.curve` / `certificate.sig_alg` |
| `<x509_subject>` / `<x509_issuer>` / `<x509_not_after>` | Zeek x509.log | | | | `certificate.subject` / `certificate.issuer` / `certificate.not_valid_after` |

### 1.1 Cisco Firepower and zone placeholders

| Placeholder | Meaning | Cisco Firepower (FTD connection events) |
|---|---|---|
| `<ds_firepower>` | Data source filter | e.g. `dataSource.name = 'Cisco Firepower'` |
| `<fp_src_ip>` / `<fp_dest_ip>` / `<fp_dest_port>` | Connection endpoints | (check your parser) |
| `<fp_ssl_version>` / `<fp_ssl_cipher>` | TLS version and cipher suite | often `SSLVersion` / `SSLCipherSuite` in FTD syslog |
| `<fp_sni>` | Server name | often `SSLServerName` or the URL / host field |
| `<fp_ssl_action>` / `<fp_ssl_flow_status>` | Decryption rule action and flow status | often `SSLActualAction` / `SSLFlowStatus` |
| `<fp_app_protocol>` | Application protocol | often `ApplicationProtocol` |
| `<EXTERNAL_SERVICE_IPS>` | Public / NAT addresses of our published services (Wave 1) | maintained list |
| `<DMZ_IPS>` | DMZ addresses (Wave 2) | maintained list |

As far as we know, Firepower connection events do **not** record the negotiated key-exchange group (curve or named group). Check the field list for your FMC/FTD release and confirm with Cisco. Until confirmed, use active scans or Corelight to verify P-384 and PQC on edge services.

---

## 2. Reusable classification snippets

Paste these `let` blocks into any query that needs tiers. Tier definitions match Playbook Section 4.

### 2.1 Cipher tier (TLS 1.2 / 1.3)

```
| let cipher_tier =
    <CIPHER> matches '(?i)(RC4|3DES|DES-CBC|_DES_|NULL|EXPORT|MD5|anon)' ? 'T1-critical'
  : (<VERSION> matches '(?i)(SSL|TLSv?1(\.0)?$|TLSv?1\.1|1\.0|1\.1)') ? 'T1-critical'
  : (<CIPHER> matches '(?i)AES_?256.?GCM.?SHA384' and (<CIPHER> matches '(?i)DHE' or <VERSION> matches '1\.3')) ? 'T3-cnsa-cipher'
  : 'T2-non-cnsa'
```

`T3-cnsa-cipher` means the **cipher suite** meets CNSA (AES-256-GCM with SHA-384, forward secrecy). It does **not** prove that the key exchange group is P-384 or ML-KEM. Only Corelight's `curve` field can show that (Section 2.2).

### 2.2 Key exchange group tier (Corelight `curve`)

```
| let kex_tier =
    <cl_curve> matches '(?i)(mlkem1024|4589|unknown-514)' ? 'T4-pqc-cnsa2'
  : <cl_curve> matches '(?i)(mlkem|kyber|4587|4588|512|513|25497)' ? 'T3b-pqc-non-cnsa'
  : <cl_curve> matches '(?i)(secp384r1|secp521r1|ffdhe(3072|4096|6144|8192))' ? 'T3-cnsa1'
  : <cl_curve> matches '(?i)(x25519|x448|secp256r1|prime256v1|brainpool|ffdhe2048)' ? 'T2-non-cnsa'
  : 'T0-unknown'
```

Reference codepoints: `0x11EB`/4587 SecP256r1MLKEM768, `0x11EC`/4588 X25519MLKEM768, `0x11ED`/4589 SecP384r1MLKEM1024, `0x0200`–`0x0202`/512–514 pure ML-KEM-512/768/1024, `0x6399`/25497 X25519Kyber768Draft00 (obsolete). Older Zeek builds log unnamed groups as `unknown-<decimal>`, so check how your sensor logs them and tighten the regex accordingly.

### 2.3 Network zone (wave)

```
| let zone =
    <IP_FIELD> in (<EXTERNAL_SERVICE_IPS>) ? 'Z1-external'
  : <IP_FIELD> in (<DMZ_IPS>) ? 'Z2-dmz'
  : 'Z3-internal'
```

Replace `<IP_FIELD>` with the server-side address field for the source (for example `<dest_host>` for Corelight, `<fp_dest_ip>` for Firepower). If your tenant supports subnet matching, asset tags, or lookup tables, use those instead of literal IP lists, since lists go stale.

---

## 3. Cisco Firepower queries (edge: Wave 1)

### Q-FP-01: Legacy TLS at the edge
**Purpose:** Find SSLv3, TLS 1.0, and TLS 1.1 seen by Firepower, split into inbound connections to our published services and outbound connections.
**Playbook steps:** 1, 2.

```
<ds_firepower> <fp_ssl_version> matches '(?i)(SSL|TLSv?1(\.0)?$|TLSv?1\.1|TLS ?1\.0|TLS ?1\.1)'
| let direction = <fp_dest_ip> in (<EXTERNAL_SERVICE_IPS>) ? 'inbound-to-our-service' : 'outbound-or-other'
| group sessions = count(), clients = estimate_distinct(<fp_src_ip>) by direction, <fp_dest_ip>, <fp_dest_port>, <fp_sni>, <fp_ssl_version>, <fp_ssl_cipher>
| sort direction, -sessions
| limit 500
```

### Q-FP-02: Edge cipher tiering by published service
**Purpose:** Rate each internet-facing service by the cipher suites it actually negotiates. This is the Wave 1 progress measure. It rates the cipher suite only; confirm the key-exchange group with active scans.
**Playbook steps:** 1, 2, 5.

```
<ds_firepower> <fp_dest_ip> in (<EXTERNAL_SERVICE_IPS>) <fp_ssl_cipher> = *
| let cipher_tier =
    <fp_ssl_cipher> matches '(?i)(RC4|3DES|DES-CBC|_DES_|NULL|EXPORT|MD5|anon)' ? 'T1-critical'
  : (<fp_ssl_version> matches '(?i)(SSL|1\.0|1\.1|TLSv1$)') ? 'T1-critical'
  : (<fp_ssl_cipher> matches '(?i)AES_?256.?GCM.?SHA384' and (<fp_ssl_cipher> matches '(?i)DHE' or <fp_ssl_version> matches '1\.3')) ? 'T3-cnsa-cipher'
  : 'T2-non-cnsa'
| group sessions = count() by cipher_tier, <fp_dest_ip>, <fp_dest_port>, <fp_sni>, <fp_ssl_version>, <fp_ssl_cipher>
| sort cipher_tier, -sessions
| limit 1000
```

### Q-FP-03: Decryption policy coverage (what Firepower can and can't see)
**Purpose:** Show how much TLS traffic has SSL fields filled in. Traffic with no SSL policy action has no version or cipher in the logs, so it's a blind spot for Q-FP-01/02.
**Playbook steps:** 1.

```
<ds_firepower> <fp_app_protocol> matches '(?i)(https|ssl|tls)'
| group sessions = count() by <fp_ssl_action>, <fp_ssl_flow_status>
| sort -sessions
```

---

## 4. Netskope queries (user / AVD egress, both connection legs)

### Q-NS-01: Legacy TLS on either leg
**Purpose:** Find SSLv3, TLS 1.0, and TLS 1.1 between endpoints and Netskope (client leg) or between Netskope and destinations (server leg).
**Playbook steps:** 1, 2, 6. **Use:** dashboard widget and scheduled detection.

```
<ds_netskope>
  (<cs_ssl_version> in ('SSLv3','TLSv1','TLSv1.0','TLSv1.1') or <sr_ssl_version> in ('SSLv3','TLSv1','TLSv1.0','TLSv1.1'))
| let leg = <cs_ssl_version> in ('SSLv3','TLSv1','TLSv1.0','TLSv1.1') ? 'client-side (our app/endpoint)' : 'server-side (destination)'
| group sessions = count() by leg, <user>, <src_host>, <dest_domain>, <cs_ssl_version>, <sr_ssl_version>
| sort -sessions
| limit 500
```

### Q-NS-02: Server-side cipher tiering (destination posture)
**Purpose:** Classify every destination by the strongest cipher tier it negotiated with Netskope.
**Playbook steps:** 1, 6.

```
<ds_netskope> <sr_ssl_cipher> = *
| let cipher_tier =
    <sr_ssl_cipher> matches '(?i)(RC4|3DES|DES-CBC|_DES_|NULL|EXPORT|MD5|anon)' ? 'T1-critical'
  : (<sr_ssl_version> matches '(?i)(SSL|1\.0|1\.1|TLSv1$)') ? 'T1-critical'
  : (<sr_ssl_cipher> matches '(?i)AES_?256.?GCM.?SHA384' and (<sr_ssl_cipher> matches '(?i)DHE' or <sr_ssl_version> matches '1\.3')) ? 'T3-cnsa-cipher'
  : 'T2-non-cnsa'
| group sessions = count() by cipher_tier, <dest_domain>, <sr_ssl_version>, <sr_ssl_cipher>
| sort cipher_tier, -sessions
| limit 1000
```

### Q-NS-03: Client-side weak crypto (our own apps, endpoints, AVD images)
**Purpose:** Find internal software or AVD golden images that can't negotiate modern TLS to Netskope. These are remediation targets you own (Playbook step 5).

```
<ds_netskope> <cs_ssl_cipher> = *
| let cipher_tier =
    <cs_ssl_cipher> matches '(?i)(RC4|3DES|DES-CBC|_DES_|NULL|EXPORT|MD5|anon)' ? 'T1-critical'
  : (<cs_ssl_version> matches '(?i)(SSL|1\.0|1\.1|TLSv1$)') ? 'T1-critical'
  : (<cs_ssl_cipher> matches '(?i)AES_?256.?GCM.?SHA384' and (<cs_ssl_cipher> matches '(?i)DHE' or <cs_ssl_version> matches '1\.3')) ? 'T3-cnsa-cipher'
  : 'T2-non-cnsa'
| filter cipher_tier != 'T3-cnsa-cipher'
| group sessions = count() by cipher_tier, <src_host>, <cs_ja3>, <cs_ssl_version>, <cs_ssl_cipher>
| sort cipher_tier, -sessions
| limit 500
```

**Tip:** Group by `<cs_ja3>` to cluster sessions by client software. One JA3 hash seen on many hosts usually means a single application or image to fix.

### Q-NS-04: SSL-inspection bypass inventory (blind spots)
**Purpose:** List traffic Netskope did **not** decrypt. On these flows the endpoint negotiates directly with the destination.

```
<ds_netskope> <ssl_bypass> = 'Yes'
| group sessions = count(), hosts = estimate_distinct(<src_host>) by <ssl_bypass_reason>, <dest_domain>
| sort -sessions
| limit 500
```

### Q-NS-05: Supplier / DIB partner weak-crypto list
**Purpose:** Destinations that only negotiate T1/T2 ciphers, ranked by how many of your users depend on them. Use the results for supplier risk reviews and vendor outreach (Playbook Section 9).

```
<ds_netskope> <sr_ssl_cipher> = *
| let weak = (<sr_ssl_version> matches '(?i)(SSL|1\.0|1\.1|TLSv1$)' or <sr_ssl_cipher> matches '(?i)(RC4|3DES|DES|NULL|EXPORT|MD5|CBC|AES_?128|AES128|CHACHA)') ? 1 : 0
| group total = count(), weak_sessions = sum(weak), users = estimate_distinct(<user>) by <dest_domain>
| filter weak_sessions > 0
| let weak_pct = weak_sessions * 100 / total
| sort -users
| limit 500
```

### Q-NS-06: Post-re-key certificate and handshake errors (Netskope CA change)
**Purpose:** After you rotate the Netskope SSL-inspection CA (Playbook Section 8), find clients that don't yet trust the new root.

```
<ds_netskope> <ssl_error> = *
| group errors = count() by timestamp = timebucket('1h'), <src_host>, <ssl_error>
| sort -timestamp
```

Run this for 72 hours before the cutover to set a baseline, then compare it against the same window after the cutover.

---

## 5. Proofpoint queries (mail transport)

### Q-PP-01: Mail TLS posture by partner domain
**Purpose:** Find which partner domains exchange mail on legacy TLS or weak ciphers.
**Playbook steps:** 1, 2, 6.

```
<ds_proofpoint> <pp_tls_version> = *
| let tls_tier = <pp_tls_version> matches '(?i)(SSL|1\.0|1\.1|TLSv1$)' ? 'T1-legacy'
               : <pp_tls_version> matches '1\.2' ? 'T2-tls12'
               : 'T3-tls13'
| group msgs = count() by <tls_dir>, tls_tier, <pp_partner_domain>, <pp_tls_version>, <pp_tls_cipher>
| sort tls_tier, -msgs
| limit 500
```

### Q-PP-02: Mail with no TLS
**Purpose:** Find mail sent or received in cleartext. These domains are candidates for an enforced-TLS policy.

```
<ds_proofpoint>
| filter !(<pp_tls_version> = *)
| group msgs = count() by <tls_dir>, <pp_partner_domain>
| sort -msgs
| limit 500
```

### Q-PP-03: Proofpoint and EOP connector health
**Purpose:** Confirm that the Proofpoint to Exchange Online Protection connection always uses TLS 1.2 or higher and an approved cipher. Replace `<eop_hosts_regex>` with your tenant's GCC High EOP endpoints.

```
<ds_proofpoint> <pp_partner_domain> matches '<eop_hosts_regex>'
| group msgs = count() by <tls_dir>, <pp_tls_version>, <pp_tls_cipher>
| sort -msgs
```

---

## 6. Microsoft (Entra ID / GCC High) queries

### Q-MS-01: Legacy TLS in Entra sign-ins
**Purpose:** Find users, apps, and scripts still connecting with legacy TLS.

```
<ds_entra> <auth_details> contains 'Legacy TLS'
| group signins = count() by <user>, appDisplayName, clientAppUsed, userAgent
| sort -signins
| limit 500
```

If your parser flattens `authenticationProcessingDetails` into key/value fields, filter on the key `Legacy TLS (TLS 1.0, 1.1, 3DES)` with value `True` instead.

### Q-MS-02: Certificate-based authentication issuers (trust anchor inventory)
**Purpose:** List which CAs issue the certificates used for Entra CBA sign-ins. Feeds Playbook step 4 (PKI review).

```
<ds_entra> <auth_details> contains 'Certificate'
| group signins = count(), users = estimate_distinct(<user>) by <cert_issuer_field>
| sort -signins
```

The field that holds the certificate issuer varies by parser. Look in `authenticationDetails` and `authenticationProcessingDetails` in a CBA sign-in sample.

---

## 7. Corelight queries (DMZ and internal where in view, east-west, NPA publisher segments, Netskope bypass)

Use these only if Corelight logs are being ingested into SentinelOne. Playbook Section 3 explains why that ingestion is needed.

### Q-CL-01: Key exchange group tier by zone (the only passive source for P-384 or PQC confirmation)

```
<ds_corelight> <cl_curve> = *
| let kex_tier =
    <cl_curve> matches '(?i)(mlkem1024|4589|unknown-514)' ? 'T4-pqc-cnsa2'
  : <cl_curve> matches '(?i)(mlkem|kyber|4587|4588|512|513|25497)' ? 'T3b-pqc-non-cnsa'
  : <cl_curve> matches '(?i)(secp384r1|secp521r1|ffdhe(3072|4096|6144|8192))' ? 'T3-cnsa1'
  : <cl_curve> matches '(?i)(x25519|x448|secp256r1|prime256v1|brainpool|ffdhe2048)' ? 'T2-non-cnsa'
  : 'T0-unknown'
| let zone =
    <dest_host> in (<EXTERNAL_SERVICE_IPS>) ? 'Z1-external'
  : <dest_host> in (<DMZ_IPS>) ? 'Z2-dmz'
  : 'Z3-internal'
| group sessions = count(), clients = estimate_distinct(<src_host>) by zone, kex_tier, <dest_host>, <cl_sni>, <cl_version>, <cl_curve>
| sort zone, kex_tier, -sessions
| limit 1000
```

### Q-CL-02: Legacy TLS versions and critical ciphers on internal and DMZ services

```
<ds_corelight> (<cl_version> matches '(?i)(SSL|TLSv10|TLSv11|TLSv1$|1\.0|1\.1)' or <cl_cipher> matches '(?i)(RC4|3DES|DES|NULL|EXPORT|MD5|anon)')
| group sessions = count() by <dest_host>, <cl_sni>, <cl_version>, <cl_cipher>
| sort -sessions
| limit 500
```

Zeek writes versions as `TLSv10`, `TLSv11`, `TLSv12`, and `TLSv13`. Adjust the regex if your parser rewrites them.

### Q-CL-03: SSH key exchange and host key posture

```
<ds_corelight> <cl_kex> = *
| let ssh_tier =
    <cl_kex> matches '(?i)(group1-|group14-sha1|group-exchange-sha1|sha1)' or <cl_hostkey> matches '(?i)(ssh-dss|^ssh-rsa$)' ? 'T1-critical'
  : <cl_kex> matches '(?i)(mlkem1024nistp384)' ? 'T4-pqc-cnsa2'
  : <cl_kex> matches '(?i)(mlkem|sntrup)' ? 'T3b-pqc-non-cnsa'
  : <cl_kex> matches '(?i)(nistp384|nistp521|group15-sha512|group16-sha512|group18-sha512)' ? 'T3-cnsa1'
  : 'T2-non-cnsa'
| group sessions = count() by ssh_tier, <dest_host>, <cl_kex>, <cl_hostkey>
| sort ssh_tier, -sessions
| limit 500
```

Note that OpenSSH 10 defaults to `mlkem768x25519-sha256`. That algorithm is post-quantum but not CNSA 2.0 (tier T3b).

### Q-CL-04: Weak certificates observed (TLS 1.2 and earlier, STARTTLS, LDAPS)

```
<ds_corelight> <x509_key_alg> = *
| let cert_issue =
    <x509_sig_alg> matches '(?i)(md5|sha1)' ? 'T1-sha1/md5-signature'
  : (<x509_key_alg> matches '(?i)rsa' and <x509_key_len> < 2048) ? 'T1-rsa<2048'
  : (<x509_key_alg> matches '(?i)rsa' and <x509_key_len> < 3072) ? 'T2-rsa2048'
  : (<x509_key_alg> matches '(?i)(ec|ecdsa)' and !(<x509_curve> matches '(?i)(secp384r1|secp521r1)')) ? 'T2-non-cnsa-curve'
  : (<x509_key_alg> matches '(?i)(ed25519|ed448|dsa)') ? 'T2-non-cnsa-alg'
  : 'OK'
| filter cert_issue != 'OK'
| group seen = count() by cert_issue, <x509_subject>, <x509_issuer>, <x509_key_alg>, <x509_key_len>, <x509_curve>, <x509_sig_alg>, <x509_not_after>
| sort cert_issue, -seen
| limit 1000
```

**Blind spot:** TLS 1.3 encrypts the server certificate, so it never appears in x509.log. Cover TLS 1.3 services with active scanning (Playbook Section 6.3).

### Q-CL-05: PQC adoption trend (proves remediation is working)

```
<ds_corelight> <cl_curve> = *
| let pqc = <cl_curve> matches '(?i)(mlkem|kyber|4587|4588|4589|512|513|514|25497)' ? 1 : 0
| let cnsa1 = <cl_curve> matches '(?i)(secp384r1|secp521r1)' ? 1 : 0
| group total = count(), pqc_sessions = sum(pqc), p384_sessions = sum(cnsa1) by day = timebucket('1d')
| let pqc_pct = pqc_sessions * 100 / total
| let p384_pct = p384_sessions * 100 / total
| sort day
```

---

## 8. Detection rules (scheduled / STAR)

Build alerting rules from the inventory queries. To avoid alert fatigue, follow these rules:

- Alert only on **T1-critical**, or on **new** weak services. Report T2 findings through dashboards, not alerts.
- Exclude assets on the approved Mitigation Register with `<EXCEPTION_LIST>`.
- Run rules hourly or daily. Don't alert on every session.

### Q-DET-01: Critical crypto on an internal or DMZ service (Corelight)

```
<ds_corelight> (<cl_version> matches '(?i)(SSL|TLSv10|TLSv11)' or <cl_cipher> matches '(?i)(RC4|3DES|DES|NULL|EXPORT|anon)')
  !(<dest_host> in (<EXCEPTION_LIST>))
| group sessions = count(), first_seen = min(timestamp) by <dest_host>, <cl_sni>, <cl_version>, <cl_cipher>
```
**Severity:** Medium. Raise it to High if the destination is in the DMZ or is a Tier-0 asset (DC, PKI, hypervisor, NPA publisher, Firepower/FMC).

### Q-DET-02: Endpoint or AVD client using legacy TLS (Netskope client leg)

```
<ds_netskope> <cs_ssl_version> in ('SSLv3','TLSv1','TLSv1.0','TLSv1.1')
  !(<src_host> in (<EXCEPTION_LIST>))
| group sessions = count() by <src_host>, <user>, <cs_ja3>, <cs_ssl_version>, <dest_domain>
```
**Severity:** Low to Medium. Route to the endpoint engineering queue, not to incident response.

### Q-DET-03: Cleartext mail with a DIB partner on the enforced-TLS list

```
<ds_proofpoint> !(<pp_tls_version> = *) <pp_partner_domain> in (<ENFORCED_TLS_PARTNERS>)
| group msgs = count() by <tls_dir>, <pp_partner_domain>
```
**Severity:** Medium. Enforced-TLS policy should block this traffic, so an alert means the policy has a gap.

### Q-DET-04: Downgrade on a remediated service

Fires when a host that was moved to TLS 1.3 / CNSA (listed in `<REMEDIATED_LIST>`) negotiates anything weaker.

```
<ds_corelight> <dest_host> in (<REMEDIATED_LIST>) !(<cl_version> matches '(?i)(TLSv13|1\.3)')
| group sessions = count() by <dest_host>, <src_host>, <cl_version>, <cl_cipher>, <cl_curve>
```
**Severity:** Medium (High if external-facing). Possible causes are a configuration regression, a rollback, a misconfigured load balancer, or a downgrade attempt.

### Q-DET-05: Legacy TLS on an external-facing service (Firepower)

Fires when one of our published services (Wave 1) negotiates SSLv3, TLS 1.0, or TLS 1.1.

```
<ds_firepower> <fp_dest_ip> in (<EXTERNAL_SERVICE_IPS>)
  <fp_ssl_version> matches '(?i)(SSL|TLSv?1(\.0)?$|TLSv?1\.1|TLS ?1\.0|TLS ?1\.1)'
  !(<fp_dest_ip> in (<EXCEPTION_LIST>))
| group sessions = count(), clients = estimate_distinct(<fp_src_ip>) by <fp_dest_ip>, <fp_dest_port>, <fp_sni>, <fp_ssl_version>, <fp_ssl_cipher>
```
**Severity:** High. External-facing services are Wave 1, and legacy TLS there is exposed to the whole internet.

---

## 9. Dashboard: PQC readiness (suggested widgets)

| Widget | Query | Visualization |
|---|---|---|
| Wave 1: external services by cipher tier | Q-FP-02 (group by `cipher_tier`) | Stacked bar |
| Firepower decryption coverage | Q-FP-03 | Bar by action |
| TLS sessions by zone and key exchange tier | Q-CL-01 (group by `zone`, `kex_tier`) | Stacked bar by zone |
| PQC and P-384 adoption over time | Q-CL-05 | Line |
| Legacy TLS sessions (all sources) | Q-FP-01 + Q-NS-01 + Q-CL-02 + Q-MS-01 counts | Stat tiles |
| Weak destinations by user reach | Q-NS-05 | Table (top 25) |
| Client-side weak crypto by JA3 | Q-NS-03 | Table |
| SSL-inspection bypass volume | Q-NS-04 | Bar by reason |
| Mail TLS posture | Q-PP-01 (group by `tls_tier`) | Stacked bar |
| Weak certificates observed | Q-CL-04 (group by `cert_issue`) | Bar |
| SSH posture | Q-CL-03 (group by `ssh_tier`) | Donut |

---

## 10. Change log

| Version | Date | Change |
|---|---|---|
| 0.1 (draft) | 2026-12-02 | Initial query set. Field names not yet mapped. |
| 0.2 (draft) | 2026-12-03 | Added Cisco Firepower queries (Q-FP-01 to 03) and Q-DET-05; zone snippet (2.3) and zone grouping in Q-CL-01; aligned to playbook v1.2 (department-wide, wave order). |
