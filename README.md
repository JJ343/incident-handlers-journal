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

## Journal Entries

| Entry | Date | Topic | Tool(s) used | Type |
| :---: | :--- | :--- | :--- | :--- |
| **1** | December 14, 2026 | Ransomware attack on a U.S. healthcare clinic via a phishing email | None | Incident documentation |
| **2** | December 10, 2026 | Network traffic inspection with custom IDS signatures | Suricata, Linux CLI (`grep`, `jq`, `cat`) | Hands-on lab |
| **3** | December 9, 2026 | Suspicious file hash investigation | VirusTotal, hashing utilities | Incident investigation |
| **4** | December 17, 2026 | Log filtering and anomaly hunting with SPL queries | Splunk (SIEM) | Hands-on lab |

## Entry Summaries

### Entry 1 — Ransomware Attack on a Healthcare Clinic
**Date:** December 14, 2026 · **Tools:** None

Initial documentation of a ransomware incident affecting a small U.S. healthcare clinic. The clinic received a phishing email with a malicious attachment; once downloaded, it deployed ransomware that encrypted the organization's files, severely disrupting business operations and leaving a ransom note that demanded payment in exchange for the decryption key.

| Question | Answer |
| :--- | :--- |
| **Who** caused the incident? | An organized group of unethical hackers. |
| **What** happened? | A phishing email with a malicious attachment deployed ransomware, encrypting files and disrupting operations; a ransom note demanded money for the decryption key. |
| **When** did it occur? | Tuesday at 9:00 a.m. |
| **Where** did it happen? | At a small U.S. healthcare clinic (on its computer systems). |
| **Why** did it happen? | For financial gain: the attackers aimed to extort money from the clinic. |

**Open questions and follow-up notes:**
- **Backups:** Does the clinic have offline or isolated backups to restore data without paying the ransom?
- **Scope and privacy:** Since this is a U.S. healthcare clinic, was any protected patient information compromised or exfiltrated (HIPAA implications)?
- **Containment:** Have the affected systems been disconnected from the network to prevent the ransomware from spreading?
- **Future prevention:** Investigate why the email filter did not block the malicious attachment and strengthen employee phishing awareness training.

### Entry 2 — Network Traffic Analysis with Suricata
**Date:** December 10, 2026 · **Tools:** Suricata (IDS/IPS), Linux command line (`grep`, `jq`, `cat`)

Practical exploration of **Suricata** to inspect network traffic using custom signatures and analyze the generated alert logs. Understanding rule syntax and reviewing `eve.json` and `fast.log` outputs helps detect suspicious payloads, unauthorized access attempts and indicators of compromise (IOCs) in real time during network monitoring.

**The 5 W's:** *N/A* — this entry documents hands-on practice with a monitoring tool rather than a specific incident investigation.

**Additional notes:**
- Suricata's structured JSON output (`eve.json`) makes it much easier to filter specific fields such as source IP, destination port and alert signatures.
- Writing accurate signatures requires balancing detection sensitivity against false positives.

### Entry 3 — Suspicious File Hash Investigation
**Date:** December 9, 2026 · **Tools:** VirusTotal (threat intelligence platform), hashing utilities

Investigation of a suspicious file hash flagged on an organization's network endpoint to determine whether it matches known malware. This activity aligns with the **Detection and Analysis** phase of the NIST incident response lifecycle, as analysts validate alerts, gather threat intelligence and assess potential risk before containment.

| Question | Answer |
| :--- | :--- |
| **Who** caused the incident? | An unknown threat actor distributing a malicious file. |
| **What** happened? | A suspicious file hash was identified on a host and submitted for threat intelligence analysis to verify whether it was associated with known malware. |
| **When** did it occur? | Detected during the course activity review. |
| **Where** did it happen? | On an internal organization endpoint. |
| **Why** did it happen? | Threat actors attempt to deploy malicious payloads to compromise systems, exfiltrate data or establish persistence. |

**Additional notes:**
- Always use a file's **hash** instead of uploading sensitive internal files directly to public threat intelligence platforms, to avoid leaking confidential data.
- Check community comments and behavior tabs for additional IOCs such as command-and-control (C2) domains or IP addresses.

### Entry 4 — Log Analysis with Splunk (SIEM)
**Date:** December 17, 2026 · **Tools:** Splunk (SIEM)

Executing structured search queries in **Splunk** using **SPL (Search Processing Language)** to filter event logs, correlate security alerts and isolate anomalous activity. Using a SIEM accelerates incident triage by aggregating logs from multiple sources into a single searchable interface for rapid investigation.

**The 5 W's:** *N/A* — this entry documents hands-on practice querying security logs in a SIEM platform rather than a specific incident investigation.

**Additional notes:**
- Narrowing the time range and filtering by specific fields (e.g., `host`, `source`, `event_id`) significantly improves query performance.
- Visualizing event spikes over time helps pinpoint the exact start of an attack window.

## Reflections

**Was there a specific activity that was challenging? Why or why not?**
Writing and analyzing custom Suricata signatures alongside filtering JSON log outputs was initially challenging because it required close attention to exact rule syntax and protocol fields. However, breaking the rules down into smaller components — action, protocol, IP addresses and alert options — made interpreting the generated alerts much more straightforward and intuitive.

**Has your understanding of incident detection and response changed?**
Yes — it has become much more structured and practical. Before this course, I viewed incident response as reacting to alerts as they appeared. Now I see how frameworks like the NIST lifecycle guide every step, from preparation through post-incident review. Thorough documentation and systematic log correlation are essential for effective containment and recovery.

**Which tool or concept did you enjoy the most? Why?**
I particularly enjoyed working with **Splunk** and **Suricata**, because they show how raw network traffic and system logs become actionable security intelligence. Running targeted queries to uncover hidden anomalies feels like solving a puzzle, and seeing automated signatures catch malicious patterns in real time reinforced my interest in hands-on security operations.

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
