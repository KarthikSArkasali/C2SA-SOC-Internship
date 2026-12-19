# Attacker Activity Evidence

## Overview

This folder contains screenshots captured during the investigation of the TryHackMe H4cked PCAP using Wireshark. The evidence documents the attacker's activities against the compromised Linux machine, from FTP password guessing to root privilege escalation and Reptile rootkit research.

**Investigation Target:**
- Hostname: `wir3`
- Internal IP: `192.168.0.115`
- Compromised Account: `jenny`
- Operating System: Linux
- Severity: Critical

## Evidence Files

| No. | Screenshot | Description |
|---|---|---|
| 1 | `1. ftp-password-guessing-attempts.png` | Shows repeated FTP password-guessing attempts against user `jenny`. |
| 2 | `2. ftp-username-password-commands.png` | Shows FTP `USER` and `PASS` authentication commands. |
| 3 | `3. ftp-correct-password-identified.png` | Shows the correct password identified during the FTP password-guessing activity. |
| 4 | `4. ftp-current-working-directory-identified.png` | Shows the FTP `PWD` response identifying `/var/www/html`. |
| 5 | `5. php-reverse-shell-source-identified.png` | Shows the PHP reverse-shell resource associated with PentestMonkey. |
| 6 | `5.1 php-reverse-shell-uploaded-to-web-server.png` | Shows the FTP upload of `shell.php` to the web server. |
| 7 | `6. linux-whoami-command-execution.png` | Shows execution of the `whoami` command. |
| 8 | `7. linux-hostname-enumeration & python-pty-interactive-shell.png` | Shows hostname identification and Python PTY interactive shell activity. |
| 9 | `8. linux-root-privilege-escalation.png` | Shows the attacker obtaining root-level access. |
| 10 | `9. reptile-rootkit-git-clone.png` | Shows the Reptile rootkit project being cloned. |
| 11 | `10. reptile-rootkit-github-verification.png` | Shows GitHub research confirming Reptile is a Linux rootkit project. |

## Key Findings

The investigation identified the following activities:

- FTP password guessing against the `jenny` account.
- Successful FTP authentication.
- Access to `/var/www/html`.
- PHP reverse-shell upload.
- HTTP access to the uploaded PHP file.
- Linux user and hostname enumeration.
- Interactive shell creation using Python PTY.
- Root privilege escalation.
- Reptile rootkit repository download and research.

## Investigation Tools

- Wireshark
- FTP protocol analysis
- TCP stream reconstruction
- GitHub repository research

## Conclusion

The screenshots document the attacker's activity identified during the H4cked investigation. The evidence supports successful FTP access, PHP web shell activity, and root-level compromise of the Linux system.

**Note:** Reptile repository download and identification do not independently confirm rootkit installation.
