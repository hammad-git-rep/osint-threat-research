# OSINT & Threat Intelligence Research

Sanitized Open-Source Intelligence (OSINT) and Threat Intelligence case studies documenting phishing infrastructure, mobile malware distribution networks, and online fraud Tactics, Techniques, and Procedures (TTPs) with defanged Indicators of Compromise (IOCs).

## Responsible Disclosure & OPSEC Policy

- **Passive Observation Only:** All investigations rely strictly on passive OSINT, metadata inspection, and controlled sandbox/header analysis without engaging threat actors or accessing unauthorized systems.
- **Defanged Indicators:** All malicious domains, URLs, and IP addresses are defanged (`hxxps://`, `[.]`) to prevent accidental execution.
- **PII Redaction:** Victim details, personal identifiers, and active law-enforcement ticket numbers are stripped prior to publication.
- **Law Enforcement Reporting:** Actionable infrastructure indicators are responsibly reported to relevant national CERTs (e.g., INCIBE-CERT) and cybercrime authorities.

## Case Studies

| Date | Case ID | Threat Category | Target Region | Summary |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12 | [`2026-12-whatsapp-task-scam-tds`](./2026-12-whatsapp-task-scam-tds/) | Task Scam / Malvertising TDS | Spain (`+34`) | Multi-country VoIP/SIM-box WhatsApp group campaign combining advance-fee task fraud with `s[.]id` user-agent cloaked redirects. |

## Disclaimer

All materials in this repository are published strictly for educational, defensive security, and threat intelligence research purposes.
