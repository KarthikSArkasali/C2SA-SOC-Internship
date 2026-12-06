# Week 1–2 SOC Analyst Internship — Module 1-Report

# C2 SA INTEL: SOC Analyst Internship
# Module 1Practical Tasks
# Module 1: Weeks 1–2 SOC Investigation Report

## 1. Incident Triage Summary

### 1.1 Executive Overview

During the investigation of the TryHackMe H4cked network packet capture using Wireshark, suspicious FTP authentication activity was identified originating from internal IP address `192.168.0.147`.

Multiple FTP authentication requests were observed targeting the username `jenny`, with different password candidates submitted within a short period.

TCP stream reconstruction revealed that the FTP server returned response code `230 Login successful`, confirming successful authentication.

Following authentication, the client performed directory enumeration, uploaded a PHP file named `shell.php` into the `/var/www/html` directory, and changed its permissions to `777`.

These activities indicate potential unauthorized access through FTP password guessing, followed by suspicious file upload activity.

### 1.2 Incident Classification

- Incident Type: FTP Brute-Force / Password Guessing
- Additional Activity: Suspicious PHP File Upload
- Protocol: FTP
- Destination Service: TCP Port 21
- Source IP: 192.168.0.147
- Target Username: jenny
- Authentication Status: Successful
- Uploaded File: shell.php
- Target Directory: /var/www/html
- Severity: HIGH

### 1.3 Investigation Timeline

The following timestamps are relative packet times visible in the supplied Wireshark screenshots.

| Activity | Observed Time |
|---|---|
| Initial FTP authentication requests | Approximately 4.030 seconds |
| Multiple password attempts | Approximately 4.03–4.14 seconds |
| Successful FTP authentication | Confirmed in TCP stream |
| Directory enumeration | Confirmed in TCP stream |
| PHP file upload | Confirmed in TCP stream |
| Permission modification | Confirmed in TCP stream |
| FTP session termination | Confirmed in TCP stream |

Note: The complete incident timeline must be established from the full PCAP. These are observed packet times, not absolute clock timestamps.

### 1.4 Affected Assets

| Asset | Details |
|---|---|
| Source IP | 192.168.0.147 |
| Target Service | FTP |
| Destination Port | 21 |
| Account | jenny |
| Target Directory | /var/www/html |
| Uploaded File | shell.php |
| HTTP Destination Observed Separately | 192.168.0.115:80 |
| Server MAC Address | Pending investigation |
| Server Hostname | Pending investigation |

The FTP server IP must be confirmed from the original FTP packets. The separately observed HTTP connection should not be assumed to belong to the same server without correlation.

### 1.5 Severity Classification

**Assigned Severity: HIGH**

Justification:

- Multiple password candidates were submitted.
- FTP authentication succeeded.
- Directory enumeration was performed.
- A PHP file was uploaded to the web server directory.
- The uploaded file permissions were changed to 777.

The file's execution and actual malicious functionality have not yet been confirmed.

### 1.6 Recommended Containment Actions

1. Restrict access to the affected FTP service.
2. Disable or reset the potentially compromised FTP account.
3. Preserve the original PCAP and relevant server logs.
4. Investigate the uploaded PHP file through static analysis.
5. Calculate and record the uploaded file's SHA-256 hash.
6. Examine HTTP access logs for requests involving shell.php.
7. Review the web server directory for additional unauthorized files.
8. Replace insecure FTP authentication with SFTP or FTPS.
9. Review account permissions and enforce least privilege.

---

## 2. Network Dissection Evidence

### 2.1 DNS Traffic Analysis

Display Filter:

`dns.flags.response == 0`

Objective:
Identify DNS queries and investigate requested domain names, source addresses and destination DNS servers.

Findings:
Pending completion of DNS packet analysis.

Evidence:
`evidence/Task1.1-Wireshark/DNS-Analysis.png`

### 2.2 HTTP Traffic Analysis

Display Filter:

`http.request.method == "POST" || http.request.uri contains ".exe"`

Objective:
Identify HTTP POST requests and executable-related resource requests.

Findings:
Pending completion of HTTP request analysis.

Additional investigation required:
Check whether the uploaded shell.php file was subsequently requested through HTTP.

Evidence:
`evidence/Task1.1-Wireshark/HTTP-Analysis.png`

### 2.3 FTP Authentication Analysis

Display Filter:

`ftp.request.command == "USER" || ftp.request.command == "PASS"`

Objective:
Identify repeated FTP authentication attempts and investigate potential password guessing.

Observations:

- Multiple USER commands targeting the same username were observed.
- Multiple different password candidates were submitted.
- The source IP was 192.168.0.147.
- The destination service was FTP on TCP port 21.

Analysis:

The repeated authentication attempts are consistent with an FTP password-guessing or dictionary brute-force attack.

The reconstructed TCP stream confirmed successful authentication through FTP response code 230.

Evidence:
`evidence/Task1.1-Wireshark/FTP-Brute-Force-Analysis.png`

### 2.4 FTP TCP Stream Reconstruction

The FTP communication was reconstructed using Follow TCP Stream.

The following activities were identified:

| FTP Command / Response | Investigation Finding |
|---|---|
| USER | Username submitted |
| 331 | Server requested password |
| PASS | Password candidate submitted |
| 230 | Successful authentication |
| SYST | Server identified as UNIX |
| PWD | Current directory identified as /var/www/html |
| LIST -la | Directory listing requested |
| STOR shell.php | PHP file uploaded |
| CHMOD 777 | File permissions changed |
| 221 | FTP session terminated |

Analysis:

The attacker successfully authenticated to the FTP service and subsequently uploaded a PHP file into the web server document directory.

The permission modification indicates potentially unauthorized server modification.

Further static analysis is required to determine whether the PHP file contains web shell functionality.

Evidence:
`evidence/Task1.1-Wireshark/FTP-TCP-Stream-Reconstruction.png`

### 2.5 TCP SYN Traffic Analysis

Display Filter:

`tcp.flags.syn == 1 && tcp.flags.ack == 0`

Observations:

- Multiple TCP SYN packets originated from 192.168.0.147.
- Several connection attempts targeted FTP port 21.
- Additional TCP connection activity involving port 20 was observed.
- An HTTP connection initiation from 192.168.0.147 to 192.168.0.115 on port 80 was also observed.

Analysis:

The repeated TCP connection initiations targeting FTP port 21 are consistent with the previously identified FTP authentication activity.

The HTTP connection requires further investigation to determine whether it is associated with the uploaded PHP file.

Evidence:
`evidence/Task1.1-Wireshark/TCP-SYN-Analysis.png`

---

## 3. Endpoint Telemetry Analysis

### 3.1 Windows Sysmon Event ID 1

Objective:
Investigate Windows process creation activity and identify suspicious process execution.

Required fields:

- ParentImage
- Image
- CommandLine
- ProcessGuid
- Timestamp

Investigation Status: Pending.

Required Evidence:
`evidence/Task1.3-Sysmon/Sysmon-EventID1.png`

### 3.2 Windows Security Event ID 4625

Objective:
Investigate failed Windows authentication attempts and identify potentially suspicious login activity.

Required investigation fields:

- Account Name
- Source Network Address
- Workstation Name
- Failure Reason
- Logon Type
- Timestamp

Investigation Status: Pending.

Required Evidence:
`evidence/Task1.3-Sysmon/Security-EventID4625.png`

### 3.3 Linux Authentication Log Analysis

Objective:
Investigate Linux authentication logs to identify failed SSH attempts, successful logins and privilege escalation activity.

Required investigation:

- Failed SSH authentication
- Source IP addresses
- Successful authentication
- Sudo activity

Log Location:

`/var/log/auth.log`

Investigation Status: Pending.

Required Evidence:

- Failed-SSH-Login.png
- Successful-SSH-Login.png
- Sudo-Activity.png

---

## 4. Deobfuscated Payloads & Defanged IOC Table

### 4.1 PowerShell Payload Analysis

Objective:
Decode Base64-encoded PowerShell commands using CyberChef.

Decoding Method:

1. From Base64
2. Decode Text
3. UTF-16LE

Investigation Status: Pending.

No PowerShell payload has been identified in the FTP TCP stream examined so far.

### 4.2 IOC Investigation

The following indicators are supported by the current network investigation.

| IOC Type | Observed Indicator | Defanged Indicator | Status |
|---|---|---|---|
| Source IP | 192.168.0.147 | 192[.]168[.]0[.]147 | Identified |
| FTP Port | TCP/21 | TCP port 21 | Identified |
| HTTP Destination | 192.168.0.115 | 192[.]168[.]0[.]115 | Observed in separate TCP SYN |
| Username | jenny | N/A | Identified |
| Uploaded File | shell.php | N/A | Identified |
| File SHA-256 | Pending | Pending | Not calculated |
| Suspicious Domain | Pending | Pending | Not identified |
| Malicious URL | Pending | Pending | Not identified |
| VirusTotal Verdict | Pending | Pending | Not investigated |

### 4.3 MITRE ATT&CK Mapping

| Technique ID | Technique Name | Investigation Evidence |
|---|---|---|
| T1110.001 | Password Guessing | Repeated FTP password candidates |
| T1078 | Valid Accounts | Successful FTP authentication using an account |
| T1505.003 | Web Shell | Potential mapping only, pending PHP file analysis |

T1505.003 should only be confirmed if analysis establishes that the uploaded PHP file provides web shell functionality.

### 4.4 VirusTotal Reputation Analysis

Investigation Status: Pending.

Required:
- Source IP reputation.
- Suspicious domain reputation.
- PHP file SHA-256 reputation.

Do not upload confidential or sensitive files to public scanning services.

---

## 5. Extended Research & Initiative

### 5.1 Additional Sysmon Event ID 3

Objective:
Investigate network connections initiated by processes.

Required Investigation:
- ProcessGuid
- Image
- Source IP
- Destination IP
- Destination Port
- Timestamp

Status: Pending.

### 5.2 Additional Sysmon Event ID 22

Objective:
Investigate DNS queries generated by processes.

Required Investigation:
- Process ID
- Image
- Query Name
- Query Status
- Timestamp

Status: Pending.

### 5.3 Custom Detection Development

Planned activities:

- Create a PowerShell script to correlate Sysmon Event ID 1 and Event ID 3.
- Develop a detection rule for suspicious PowerShell execution.
- Create custom Wireshark filters for suspicious network traffic.
- Document additional investigation findings.

Status: Pending.

---

## 6. Overall Investigation Conclusion

The Wireshark investigation identified suspicious FTP authentication activity originating from 192.168.0.147.

Multiple password candidates were submitted against the FTP account jenny. TCP stream reconstruction confirmed that one authentication attempt succeeded.

After successful authentication, the client accessed the /var/www/html directory, uploaded a PHP file named shell.php and changed its permissions to 777.

These findings are consistent with FTP password guessing followed by successful account access and suspicious file upload activity.

The investigation is provisionally classified as HIGH severity.

Further investigation of the uploaded PHP file, HTTP access logs, endpoint telemetry and authentication logs is required to establish whether the server was fully compromised and whether the uploaded file was executed.

**Investigation Status:** Network traffic analysis partially completed. Endpoint telemetry, IOC enrichment and extended research remain pending.
