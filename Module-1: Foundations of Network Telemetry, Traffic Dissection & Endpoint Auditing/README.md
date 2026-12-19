# Module 1: Network Telemetry, Traffic Analysis & Endpoint Auditing

## Overview

This module covers the foundational technical capabilities required for Security Operations Center (SOC) operations, with an emphasis on network traffic analysis, endpoint telemetry, security event investigation, and threat intelligence.

Through structured, hands-on exercises, the module explores how to analyze network communications, investigate suspicious authentication activity, examine endpoint events, identify indicators of compromise (IOCs), and document security findings.

Each task is maintained independently with its own technical documentation, supporting evidence, investigation artifacts, and findings.

## Objectives

The primary objectives of this module are to:

- Analyze network traffic and investigate suspicious communication patterns using Wireshark.
- Reconstruct TCP sessions and examine application-layer activity.
- Deploy Sysmon and examine Windows endpoint telemetry.
- Investigate Windows Security Events and Linux authentication logs.
- Extract, decode, hash, and enrich indicators of compromise.
- Correlate relevant security events to establish investigative timelines.
- Apply MITRE ATT&CK techniques to observed adversary behavior where supported by evidence.
- Produce structured investigation reports with evidence-based findings and recommendations.

## Task Directory

| Task | Investigation | Technical Focus |
|---|---|---|
| 1.1 | [Wireshark Traffic Dissection & Stream Reconstruction](./Task-1.1%3A%20Wireshark%20Traffic%20Dissection%20%26%20Stream%20Reconstruction/) | PCAP analysis, protocol inspection, TCP stream reconstruction, and network activity investigation |
| 1.2 | [Malware-Traffic-Analysis PCAP Triage](./Task-1.2%3A%20Malware-Traffic-Analysis%20PCAP%20Triage/) | Network-based malware investigation, suspicious communication analysis, and IOC identification |
| 1.3 | [Sysmon Deployment & Windows Event Log Auditing](./Task-1.3%3A%20Sysmon%20Deployment%20%26%20Windows%20Event%20Log%20Auditing/) | Sysmon deployment, endpoint telemetry collection, and Windows event analysis |
| 1.4 | [Linux Authentication & Service Log Triage](./Task-1.4%3A%20Linux%20Authentication%20%26%20Service%20Log%20Triage%28-var-log%29/) | Linux authentication monitoring, service log analysis, and suspicious login investigation |
| 1.5 | [IOC Deobfuscation, Hashing & Reputation Enrichment](./Task-1.5%3A%20IOC%20Deobfuscation%2C%20Hashing%20%26%20Reputation%20Enrichment/) | IOC extraction, data deobfuscation, cryptographic hashing, and threat intelligence enrichment |
| 1.6 | [Intermediate Stretch Goals (Optional Advanced Track)](./Task-1.6%3A%20Intermediate%20Stretch%20Goals%28Optional%20Advanced%20Track%29/) | Additional technical exercises and advanced investigation techniques |

## Tools & Technologies

| Area | Tools and Technologies |
|---|---|
| Network Traffic Analysis | Wireshark |
| Endpoint Telemetry | Sysmon |
| Operating Systems | Windows, Linux |
| Windows Event Analysis | Windows Event Viewer |
| Linux Log Analysis | Authentication and service logs |
| IOC Analysis | CyberChef, hashing utilities |
| Threat Intelligence | VirusTotal and reputation analysis platforms |
| Documentation & Version Control | Markdown, GitHub |

*The tools listed represent technologies associated with the module. Refer to individual task reports for the tools actually used.*

## Investigation Methodology

The exercises follow a structured security investigation workflow:

| Phase | Activities |
|---|---|
| Data Collection | Identify relevant PCAP files, endpoint telemetry, and system logs. |
| Initial Triage | Review available data and identify potentially suspicious events. |
| Technical Analysis | Examine network protocols, communication sessions, authentication activity, and endpoint events. |
| IOC Extraction | Identify relevant IP addresses, domains, URLs, file names, and cryptographic hashes. |
| Event Correlation | Correlate related observations and reconstruct activity timelines. |
| Threat Assessment | Evaluate observed behavior, potential impact, and incident severity. |
| Documentation | Record technical findings, supporting evidence, and recommended actions. |

## Repository Structure

Each task follows an independent documentation structure to maintain clear separation between investigation evidence, extracted artifacts, and final reports.

```text
Module-1/
│
├── README.md
│
├── Task-1.1/
│   ├── README.md
│   ├── Evidence/
│   ├── Artifacts/
│   └── Report.md
│
├── Task-1.2/
│   ├── README.md
│   ├── Evidence/
│   ├── Artifacts/
│   └── Report.md
│
├── Task-1.3/
├── Task-1.4/
├── Task-1.5/
└── Task-1.6/
```

The directory structure above illustrates the documentation approach. Individual task directories retain their existing repository names.

## Reporting & Evidence Standards

Investigation reports are documented using a consistent, evidence-driven approach.

Depending on the nature of each task, reports may include:

- Executive Summary
- Investigation Scope
- Tools and Methodology
- Technical Analysis
- Evidence and Observations
- Indicators of Compromise
- Incident Timeline
- MITRE ATT&CK Mapping
- Severity Assessment
- Findings and Recommendations
- Conclusion

Technical conclusions are based on available investigation evidence. Where forensic details cannot be established, they are identified as unknown or requiring further validation rather than assumed.

## Learning Outcomes

This module develops practical familiarity with core SOC investigation activities, including:

- Network traffic inspection and protocol analysis.
- Identification of suspicious network behavior.
- Windows endpoint telemetry and event log investigation.
- Linux authentication and service log analysis.
- IOC extraction and threat intelligence enrichment.
- Evidence documentation and incident timeline reconstruction.
- Technical reporting and security recommendations.

## Repository

**Project:** [C2SA SOC Internship](https://github.com/KarthikSArkasali/C2SA-SOC-Internship)

**Module:** 01  
**Domain:** Security Operations and Incident Investigation  
**Focus Areas:** Network Security Monitoring, Endpoint Auditing, Log Analysis, and Threat Intelligence

---

*This repository documents practical security investigation exercises, technical observations, supporting evidence, and the methodologies applied throughout the module.*
