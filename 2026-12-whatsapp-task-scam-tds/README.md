# Case Study: WhatsApp Task-Scam & Cloaked TDS Redirect Campaign (`FC203`)

- **Date Observed:** 14th of December 2026
- **Threat Type:** Advance-Fee Task Scam / Traffic Distribution System (TDS) / Android Dropper Lure
- **Target Region:** Spain (`+34` MSISDN prefix)
- **Status:** Reported to national CERT and law enforcement authorities (INCIBE-CERT and Policía Nacional)

---

## 1. Executive Summary

On the 14th of December 2026, an automated WhatsApp group-addition campaign (`FC203`) targeted Spanish mobile subscribers (`+34`) using coordinated international VoIP/SIM-box nodes. The operation combined two parallel monetization tracks:

1. **Advance-Fee "Task Scam" Social Engineering:** Scripts offering micro-payouts (€5) for fake social media engagement (TikTok likes) to build initial trust before demanding escalating "VIP task" deposits (€100–€1,000+).
2. **Cloaked Traffic Distribution System (TDS):** Shortened `s[.]id` redirect links employing User-Agent and IP geo-filtering to route desktop/non-target browsers to adult CPA affiliate pages while serving fake media-player/browser update prompts (`.apk` droppers) to vulnerable mobile configurations.

---

## 2. Attack Chain & Infrastructure Analysis

### A. Mass Group Addition & Multi-Country Node Rotation
- Targets were added without consent into a restricted WhatsApp group (`FC203`) managed by rotating administrative numbers across multiple international country codes:
  - `+233` (Ghana)
  - `+256` (Uganda)
  - `+267` (Botswana)
  - `+7` (Russia / Kazakhstan)
  - `+94` (Sri Lanka)
  - `+977` (Nepal)
  - `+880` (Bangladesh)
- **Operational Purpose:** Distributing administrative control across geographically dispersed SIM-box/VoIP pools prevents single-carrier takedowns; if WhatsApp suspends one number, secondary admins immediately resume posting scripted lures with new numbers.

### B. Conditional Redirect & Malvertising Pipeline
- Embedded `s[.]id` shortlinks acted as an initial traffic filter before forwarding clicks to downstream TDS domains.
- **Cloaking Behavior:** Non-Android user agents, VPN/datacenter IPs, or post-flag requests were redirected to adult affiliate/CPA landing pages to monetize residual traffic without exposing the primary payload infrastructure.
- **Mobile Payload Vector:** On targeted Android configurations, similar TDS chains deliver deceptive "video player / browser update" overlays designed to sideload malicious `.apk` banking trojans capable of SMS interception and session hijacking.

---

## 3. MITRE ATT&CK Mapping

| Tactic | Technique ID | Technique Name | Observed Behavior |
| :--- | :--- | :--- | :--- |
| **Resource Development** | `T1585` | Establish Accounts | Bulk provisioning of multi-country VoIP/SIM-box WhatsApp accounts (`+233`, `+256`, `+880`, etc.). |
| **Initial Access** | `T1566.003` | Phishing: Spearphishing via Service | Unsolicited addition to WhatsApp group delivering deceptive job and media links. |
| **Defense Evasion** | `T1027` / TDS Cloaking | Obfuscated Files or Information | User-Agent and IP-based traffic filtering via `s[.]id` redirectors to evade automated sandboxes. |
| **Execution / Delivery** | `T1476` *(Mobile)* | Deliver Malicious Application via Other Means | Off-store `.apk` sideloading lures disguised as video/browser updates. |

---

## 4. Defanged Indicators of Compromise (IOCs)

> **Warning:** All indicators below are defanged for safe documentation. Do not navigate to these URLs outside an isolated analysis environment.

### Network & Redirect Infrastructure
- `hxxps://s[.]id/<redacted-campaign-slug>` *(Initial shortlink redirector)*
- Originating MSISDN prefixes observed in group administration: `+233`, `+256`, `+267`, `+7`, `+94`, `+977`, `+880`

### Behavioral Indicators
- Unsolicited WhatsApp group creation with alphanumeric batch naming (`FC203`).
- Automated copy-paste recruitment scripts promising immediate €5 payouts for TikTok engagement.
- Multi-hop HTTP `302` redirects terminating in adult CPA networks on desktop user agents.

---

## 5. Defensive Mitigations

1. **Messaging Privacy Hardening:** Configure WhatsApp **Settings > Privacy > Groups** to **My Contacts** (or **My Contacts Except...**) to block automated mass-group additions by unknown international numbers.
2. **Android Sideloading Restrictions:** Keep **Install unknown apps** disabled across all browsers and messaging clients, and enforce **Google Play Protect**.
3. **Network / DNS Filtering:** Block unverified URL shortener redirect chains and newly registered domains at the DNS/resolver level where possible.

## 6. Methodology & Observation Notes

- **Passive Triage:** Group metadata, administrative MSISDN country prefixes, and scripted recruitment messages were documented directly from the unsolicited WhatsApp group without engaging the threat actors or executing any downloaded binaries.
- **Redirect & Cloaking Verification:** The `s[.]id` redirect chain was inspected under controlled browser configurations across desktop and mobile User-Agent profiles to verify HTTP `302` routing differences and device filtering behavior.
- **Responsible Reporting:** Complete unredacted artifacts, originating phone numbers, and full redirect logs were submitted to INCIBE-CERT and Policía Nacional prior to publishing this sanitized summary.
