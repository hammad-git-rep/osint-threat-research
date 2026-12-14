# Case Study: WhatsApp Task-Scam & Cloaked TDS Redirect Campaign (FC203)

- **Date Observed:** 2026-12-14
- **Threat Category:** Advance-Fee Task Scam / Traffic Distribution System (TDS) / Mobile Lure
- **Target Region:** Spain (`+34` MSISDN prefix)
- **Reporting Status:** Raw indicators and triage notes submitted to INCIBE-CERT and Policía Nacional prior to public documentation

## 1. Executive Summary

On 2026-12-14, an unsolicited WhatsApp group-addition campaign (`FC203`) targeted Spanish mobile subscribers (`+34`) using rotating international numbers. Based on observed lure scripts and redirect behavior, the operation aligns with two overlapping monetization patterns seen in messaging-based fraud and redirect infrastructure:

1. **Advance-Fee "Task Scam" Social Engineering:** Scripts offering small initial payouts (such as `€5`) for fake social media engagement (such as TikTok likes) to establish credibility before pushing escalating "VIP task" deposits or fees.
2. **Conditional Redirect / TDS Cloaking:** Shortened `s[.]id` redirect links exhibiting conditional routing across user agents/environments—directing non-targeted or desktop requests toward adult CPA/affiliate destinations while mobile/targeted flows in similar redirect chains are used to push deceptive update prompts or off-store `.apk` installers.

## 2. Attack Chain & Infrastructure Analysis

### A. Mass Group Addition & Multi-Country Admin Rotation

- Targets were added without prior consent into a WhatsApp group labeled `FC203` administered by multiple international numbers across varied country codes:
  - `+233` (Ghana)
  - `+256` (Uganda)
  - `+267` (Botswana)
  - `+7` (Russia / Kazakhstan)
  - `+94` (Sri Lanka)
  - `+977` (Nepal)
  - `+880` (Bangladesh)
- **Operational Purpose:** Spreading group administration across multi-country VoIP or SIM-box numbers reduces the impact of single-number blocks or carrier/platform restrictions, allowing rapid rotation while keeping scripted lures active.

### B. Conditional Redirect & Lure Pipeline

- Embedded `s[.]id` shortlinks acted as an initial hop before forwarding requests to downstream redirectors.
- **Observed Routing Behavior:** Requests using desktop/non-Android user-agent profiles resolved through redirect hops toward adult CPA/affiliate pages, consistent with filtering or monetization of non-target traffic.
- **Broader Threat Context (Not Directly Executed):** In comparable mobile redirect and task-scam ecosystems, conditional device/environment checks are frequently paired with deceptive browser or media-player update lures to trick Android users into sideloading `.apk` packages. No malicious binary was executed during this passive triage.

## 3. MITRE ATT&CK Mapping

| Tactic | Technique ID | Technique Name | Observed / Contextual Behavior |
| :--- | :--- | :--- | :--- |
| Resource Development | `T1585` | Establish Accounts | Use of multiple international phone numbers (`+233`, `+256`, `+267`, `+7`, `+94`, `+977`, `+880`) to administer group `FC203`. |
| Initial Access | `T1566.003` (Enterprise) / `T1660` (Mobile) | Phishing: Spearphishing via Service / Phishing | Unsolicited addition to WhatsApp group `FC203` delivering deceptive task-scam and redirect links. |
| Defense Evasion | N/A (Traffic Filtering / Cloaking) | Conditional Redirect & User-Agent Filtering | `s[.]id` redirect chain routing desktop/non-targeted requests to adult CPA pages rather than exposing a single static landing page. |
| Execution / Delivery | `T1476` (Mobile) | Deliver Malicious Application via Other Means | Contextual risk for mobile redirect chains prompting off-store `.apk` downloads outside official app stores. |

## 4. Defanged Indicators of Compromise (IOCs)

> **Safety Note:** All indicators below are defanged for safe documentation. Do not visit or interact with suspicious URLs outside an isolated analysis environment.

### Network & Redirect Infrastructure
- `hxxps://s[.]id/<redacted-campaign-slug>` (Initial URL shortener redirector observed in group lures)
- Observed administrative MSISDN country prefixes: `+233`, `+256`, `+267`, `+7`, `+94`, `+977`, `+880`

### Behavioral Indicators
- Unsolicited addition of `+34` numbers into an alphanumeric batch-named WhatsApp group (`FC203`).
- Copy-paste task-scam scripts promising quick micro-rewards (e.g., `€5`) for simple engagement actions before escalating financial requests.
- Multi-hop redirects (`HTTP 302` / web forwarding) resolving to adult CPA/affiliate pages on desktop user-agent checks.

## 5. Defensive Mitigations

1. **Harden Messaging Group Privacy:** Set WhatsApp group add permissions to **My Contacts** or **My Contacts Except...** so unknown numbers cannot add accounts to bulk groups automatically.
2. **Block Off-Store Android Installs:** Keep **Install unknown apps** disabled across browsers and messaging apps, and keep Google Play Protect active.
3. **Filter Unverified Shorteners & Newly Observed Domains:** Apply DNS/web filtering and user awareness against unverified link shorteners and unsolicited "easy money" task offers.

## 6. Methodology & Observation Notes

- **Passive Triage:** Group identifier (`FC203`), administrative country prefixes, and lure text were recorded passively without engaging threat actors or running untrusted binaries.
- **Controlled Redirect Inspection:** The `s[.]id` link was checked across controlled browser/user-agent profiles to observe redirect hops and user-agent differentiation while keeping raw capture artifacts out of version control.
- **Responsible Disclosure:** Unredacted indicators, full phone numbers, and complete triage notes were reported to INCIBE-CERT and Policía Nacional prior to publishing this sanitized case study.
