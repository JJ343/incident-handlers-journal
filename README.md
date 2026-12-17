<div align="center">

<img src="assets/incident-handler-icon.png" alt="Incident Handler's Journal icon" width="220">

# Incident Handler's Journal

**A structured incident response journal — Google Cybersecurity Professional Certificate**

**English** · [Español](README.es.md)

</div>

---

## Overview

This repository contains my **Incident Handler's Journal**, a structured record of the hands-on activities, incident investigations and reflections completed during the **Google Cybersecurity Professional Certificate**.

Every entry follows the standard incident documentation template:

- **Description** — a brief summary of the entry.
- **Tool(s) used** — the cybersecurity tools involved.
- **The 5 W's** — *Who, What, When, Where and Why* of the incident.
- **Additional notes** — open questions, findings and follow-up actions.

The journal applies an incident responder's mindset to each scenario: understand what happened, assess scope and impact, and document the next steps for containment, recovery and prevention.

## Repository Structure

```text
.
├── Incident-handler's-journal-.docx   # Original journal document (primary source)
├── README.md                          # English documentation (this file)
├── README.es.md                       # Spanish documentation
└── assets/
    └── incident-handler-icon.png      # Cover icon extracted from the journal
```

## Frameworks & Concepts

- **NIST Incident Response Lifecycle:** Preparation → Detection and Analysis → Containment, Eradication and Recovery → Post-Incident Activity.
- **The 5 W's:** structured incident documentation (Who, What, When, Where, Why).
- **Indicators of Compromise (IOCs):** file hashes, C2 domains and IP addresses.
- **SIEM & IDS/IPS:** centralized log analysis (Splunk) and signature-based network detection (Suricata).

## Tools & Skills

| Tool / Skill | Used in |
| :--- | :--- |
| Incident documentation & the 5 W's | Entry 1 |
| Suricata (IDS/IPS) signature writing and alert analysis | Entry 2 |
| Linux CLI (`grep`, `jq`, `cat`) | Entry 2 |
| Threat intelligence research with file hashes (VirusTotal) | Entry 3 |
| Log filtering, correlation and anomaly hunting with SPL (Splunk) | Entry 4 |

## How to Use This Repository

The original document **`Incident-handler's-journal-.docx`** is the primary source and can be opened with Microsoft Word, Google Docs, LibreOffice Writer or any compatible `.docx` viewer. The README files offer a quick, browsable summary of its contents in English and Spanish.

## Notes

- This is educational material created as part of the Google Cybersecurity Professional Certificate and shared for portfolio purposes.
- The entries document simulated or course-based scenarios and hands-on labs; they do not contain real patient, organizational or confidential data.
