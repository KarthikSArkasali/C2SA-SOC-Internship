# SOC INCIDENT INVESTIGATION REPORT
## TryHackMe H4cked: Network Traffic Analysis and Linux Host Compromise

**Investigation Type:** Network Forensics and Incident Response  
**Platform:** TryHackMe  
**Lab:** H4cked  
**Primary Tool:** Wireshark  
**Operating System:** Linux  
**Analysis Level:** SOC Analyst L1  
**Classification:** TLP:CLEAR  
**Status:** Completed Investigation Documentation

---

# 1. Executive Summary

## 1.1 Investigation Overview

This investigation analyzes a compromised Linux web server using network packet capture (PCAP) analysis.

The objective is to reconstruct the attacker's activities, identify the initial access method, investigate malicious file uploads, analyze reverse-shell communication and determine how the attacker obtained elevated privileges.

Wireshark was used to inspect network traffic and reconstruct attacker communications through TCP stream analysis.

The investigation focuses on identifying:

- FTP authentication attempts.
- Password brute-force activity.
- Successful authentication.
- Malicious PHP file upload.
- Reverse-shell establishment.
- Remote command execution.
- Privilege escalation.
- Rootkit-related activity.

## 1.2 Key Findings

The investigation walkthrough documents the following activities:

1. FTP authentication was targeted using Hydra.
2. The attacker successfully accessed the FTP service using compromised credentials.
3. The compromised account was identified as `jenny`.
4. A PHP reverse shell named `shell.php` was uploaded to the web server.
5. The attacker established a reverse-shell connection.
6. Remote commands were executed on the compromised Linux system.
7. The attacker obtained root privileges.
8. The Reptile rootkit project was downloaded for further investigation.

## 1.3 Severity Assessment

| Finding | Severity |
|---|---|
| FTP brute-force activity | High |
| Successful unauthorized authentication | High |
| PHP reverse-shell upload | Critical |
| Remote command execution | Critical |
| Root privilege escalation | Critical |
| Rootkit-related activity | Critical |

**Overall Severity: Critical**

The investigation demonstrates a successful Linux host compromise involving unauthorized access, remote command execution and root privilege escalation.

---

# 2. Investigation Scope and Methodology

## 2.1 Investigation Objectives

The investigation aims to:

- Identify the attacker's initial access method.
- Examine FTP authentication traffic.
- Reconstruct suspicious network communications.
- Identify uploaded malicious files.
- Investigate reverse-shell activity.
- Analyze attacker-executed commands.
- Determine the privilege escalation method.
- Document indicators of compromise.
- Recommend containment and remediation measures.

## 2.2 Tools Used

| Tool | Purpose |
|---|---|
| Wireshark | PCAP analysis and network investigation |
| TCP Stream | Reconstruct attacker communications |
| Display Filters | Isolate suspicious traffic |
| TryHackMe | Practical investigation environment |
| CyberChef | Decode suspicious encoded data, if encountered |
| VirusTotal | Enrich extracted file hashes or network indicators |
| MITRE ATT&CK | Map attacker techniques |

---

# 3. Network Traffic Investigation

## 3.1 PCAP Analysis

The supplied H4cked PCAP was investigated using Wireshark.

The analysis focused on FTP authentication, HTTP communication and suspicious TCP connections.

### Wireshark Display Filters

**FTP authentication:**

```text
ftp.request.command == "USER" ||
ftp.request.command == "PASS"
```

**FTP responses:**

```text
ftp.response.code
```

**HTTP requests:**

```text
http.request
```

**HTTP POST requests:**

```text
http.request.method == "POST"
```

**TCP connection initiation:**

```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

**All FTP traffic:**

```text
ftp
```

## 3.2 FTP Authentication Investigation

The investigation identified FTP as the initial access vector.

The attacker used Hydra to perform password brute-forcing against the FTP service.

Following successful authentication, the attacker accessed the server using the compromised account.

**Identified account:** `jenny`

The FTP session was examined to identify authentication attempts and subsequent file operations.

**Evidence:**
- Screenshot 01: FTP authentication attempts.
- Screenshot 02: Successful FTP authentication.
- Screenshot 03: FTP session reconstruction.

## 3.3 Malicious File Upload Investigation

After gaining FTP access, the attacker navigated to:

```text
/var/www/html
```

A PHP reverse-shell file was uploaded.

**Identified filename:**

```text
shell.php
```

The uploaded PHP file provided the attacker with a mechanism to execute commands remotely through the web server.

**Evidence:**
- FTP file upload activity.
- Uploaded filename.
- Relevant TCP stream reconstruction.

## 3.4 TCP Stream Reconstruction

Wireshark's Follow TCP Stream functionality was used to reconstruct network communication.

The investigation focused on:

- FTP username and password exchanges.
- Successful authentication.
- File upload activity.
- Reverse-shell communication.
- Commands executed by the attacker.

**Evidence:**
- Screenshot 04: Reconstructed FTP TCP stream.
- Screenshot 05: Reverse-shell communication.
- Screenshot 06: Attacker command execution.

## 3.5 Compromised Host Identification

| Attribute | Finding |
|---|---|
| Operating System | Linux |
| Hostname | wir3 |
| Compromised Username | jenny |
| Initial Access | FTP |
| Brute-force Tool | Hydra |
| Web Server Directory | /var/www/html |
| Uploaded File | shell.php |
| Initial Shell Context | www-data |
| Final Privilege | root |
| Additional Project | Reptile |

**Internal IP Address:** To be extracted from the PCAP.

**MAC Address:** To be extracted from the PCAP, if available.

---

# 4. Attack Reconstruction

## 4.1 Attack Sequence

The reconstructed attack can be divided into the following stages.

| Stage | Attacker Activity | Finding |
|---|---|---|
| 1 | Initial access attempt | FTP targeted |
| 2 | Credential attack | Hydra brute-forcing |
| 3 | Account compromise | jenny credentials obtained |
| 4 | Server access | FTP login successful |
| 5 | Malicious file upload | shell.php |
| 6 | Remote execution | PHP reverse shell |
| 7 | System discovery | Linux commands executed |
| 8 | Interactive shell | Python PTY |
| 9 | Privilege escalation | Root access obtained |
| 10 | Additional activity | Reptile project downloaded |

## 4.2 Attacker Command Investigation

The reverse-shell communication was examined to identify commands executed by the attacker.

Commands documented in the walkthrough include:

```bash
whoami
```

Used to identify the current execution context.

```bash
python -c 'import pty; pty.spawn("/bin/bash")'
```

Used to spawn an interactive shell.

```bash
sudo su
```

Used to switch to the root account.

These commands demonstrate remote command execution and privilege escalation.

---

# 5. Linux Host Compromise Analysis

## 5.1 Initial Access

The attacker targeted the FTP service using password brute-forcing.

Successful authentication enabled access to the compromised user's account.

## 5.2 Execution

The attacker uploaded a PHP reverse shell into the web server directory.

Accessing the malicious PHP file established remote command execution.

## 5.3 Privilege Escalation

The attacker subsequently obtained root-level privileges.

This represents a significant escalation from the initial web-server execution context.

## 5.4 Rootkit-Related Activity

The investigation walkthrough documents the download of the Reptile project.

This activity should be investigated as potential rootkit installation or persistence-related behavior.

Downloading the project alone does not establish that a rootkit was successfully installed.

---

# 6. Indicator of Compromise (IOC) Analysis

The following indicators are relevant to the H4cked investigation.

| IOC Type | Indicator | Status |
|---|---|---|
| Username | jenny | Identified |
| Hostname | wir3 | Identified |
| Tool | Hydra | Identified |
| Malicious File | shell.php | Identified |
| Directory | /var/www/html | Identified |
| Rootkit Project | Reptile | Identified |
| Attacker IP | Pending PCAP extraction | Pending |
| Target IP | Pending PCAP extraction | Pending |
| Reverse-shell IP | Pending PCAP extraction | Pending |
| SHA-256 | Pending artifact extraction | Pending |
| Domain | Pending PCAP extraction | Pending |

All IP addresses, domains and URLs should be defanged before publishing the final IOC table.

File hashes should be calculated from actual extracted artifacts.

---

# 7. MITRE ATT&CK Mapping

The following techniques are applicable to the observed H4cked attack activities.

| Technique ID | Technique | Observed Activity |
|---|---|---|
| T1110 | Brute Force | FTP password brute-forcing |
| T1078 | Valid Accounts | Use of compromised credentials |
| T1505.003 | Web Shell | PHP reverse-shell upload |
| T1059.004 | Unix Shell | Linux command execution |
| T1548.003 | Sudo and Sudo Caching | Privilege escalation through sudo |
| T1105 | Ingress Tool Transfer | Downloading additional tools |
| T1014 | Rootkit | Reptile-related rootkit investigation |

Technique mappings should be treated as evidence-based classifications, not assumptions.

---

# 8. Incident Timeline

The final timeline must use timestamps extracted from the actual PCAP.

| Timestamp | Activity | Classification |
|---|---|---|
| 22:26:22.796 (last failed login at 22:26:29.416) | FTP brute-force activity | Initial Access |
| 22:26:26.825 (first hit), 22:26:36.444 (manual login) | Successful FTP authentication | Account Compromise |
| 22:26:41.765 | PHP reverse-shell upload | Execution |
| 22:26:54.690 | Reverse-shell connection | Remote Access |
| 22:26:58.979 | Remote command execution | Execution |
| 22:27:25.545 | Root privilege escalation | Privilege Escalation |
| 22:27:41.745 | Reptile project download | Additional Tool Transfer |

---

# 9. Incident Assessment and Recommendations

## 9.1 Incident Assessment

The H4cked investigation demonstrates a successful compromise of a Linux web server. The attacker obtained access through FTP credential brute-forcing, uploaded a PHP reverse shell and executed commands remotely. The attacker subsequently escalated privileges to root. The investigation also identified activity involving the Reptile rootkit project, requiring further verification to establish whether rootkit installation occurred.

## 9.2 Recommended Containment

| Priority | Recommendation | Purpose |
|---|---|---|
| Critical | Isolate the compromised server | Prevent further unauthorized activity |
| Critical | Reset compromised credentials | Prevent account reuse |
| Critical | Investigate rootkit-related artifacts | Determine system integrity |
| High | Remove unauthorized PHP web shells after evidence preservation | Eliminate unauthorized access |
| High | Restrict FTP access | Reduce attack surface |
| High | Review sudo permissions | Prevent privilege escalation |
| Medium | Enable centralized authentication logging | Improve monitoring |
| Medium | Monitor repeated FTP authentication failures | Detect brute-force attempts |
| Medium | Review web server file permissions | Prevent unauthorized file uploads |

---

# 10. Conclusion

The TryHackMe H4cked investigation demonstrates a multi-stage Linux server compromise. Network traffic analysis identified FTP brute-force activity, successful authentication, malicious PHP file upload and reverse-shell communication. Further investigation documented remote command execution and privilege escalation to root. The investigation highlights the importance of network traffic inspection, authentication monitoring, file-upload detection and privilege escalation analysis in identifying compromised Linux systems. The findings demonstrate practical SOC Analyst L1 skills in network forensics, attack reconstruction, IOC identification and incident reporting.

**Final Severity: Critical**

---

# 11. Evidence Appendix

| Evidence ID | Description |
|---|---|
| E-01 | Wireshark PCAP overview |
| E-02 | FTP authentication attempts |
| E-03 | Successful FTP authentication |
| E-04 | FTP directory inspection |
| E-05 | PHP reverse-shell upload |
| E-06 | FTP TCP stream reconstruction |
| E-07 | Reverse-shell communication |
| E-08 | Attacker command execution |
| E-09 | Interactive shell evidence |
| E-10 | Root privilege escalation |
| E-11 | Reptile project download evidence |
| E-12 | IOC extraction and enrichment |

