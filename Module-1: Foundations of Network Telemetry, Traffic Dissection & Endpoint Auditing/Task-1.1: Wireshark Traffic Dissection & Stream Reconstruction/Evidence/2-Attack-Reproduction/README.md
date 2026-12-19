# Attack Reproduction Evidence

## Overview

This folder contains screenshots of the attack reproduced in an isolated lab environment based on the activities identified during the TryHackMe H4cked investigation. The objective was to understand and reproduce the attack techniques, including FTP brute-forcing, PHP reverse-shell configuration, file upload, remote shell access, and privilege escalation.

## Evidence Files

| No. | Screenshot | Description |
|---|---|---|
| 1 | `hydra-ftp-brute-force-reproduction.png` | Reproduced FTP password guessing using Hydra. |
| 2 | `ftp-login-directory-listing-and-shell-download.png` | Logged into FTP, listed directory contents, and downloaded `shell.php`. |
| 3 | `php-reverse-shell-attacker-ip-port-configured.png` | Modified `shell.php` with the attacker's IP address and listening port `1234`. |
| 4 | `modified-php-shell-uploaded-to-ftp.png` | Uploaded the modified PHP reverse shell using the FTP `put` command. |
| 5 | `netcat-listener-reverse-shell-connection.png` | Started a Netcat listener on port `1234` and received a reverse-shell connection after accessing the PHP file. |
| 6 | `reverse-shell-user-and-hostname-enumeration.png` | Executed `whoami` and `hostname` to identify the current user and Linux host. |
| 7 | `python-pty-interactive-bash-shell.png` | Used Python PTY to obtain an interactive Bash shell. |
| 8 | `linux-user-switch-to-jenny.png` | Switched to the `jenny` Linux account using `su jenny`. |
| 9 | `root-access-reptile-directory-flag-captured.png` | Obtained root access, navigated to the Reptile directory, and captured `flag.txt`. |

## Tools Used

- Hydra
- FTP
- PHP Reverse Shell
- Netcat
- Linux Terminal
- Python PTY

## Reproduction Summary

The following activities were reproduced in the isolated lab:

1. FTP password guessing using Hydra.
2. FTP login and directory enumeration.
3. Download and modification of `shell.php`.
4. Configuration of the reverse-shell IP address and port.
5. Upload of the modified PHP file to the FTP server.
6. Reverse-shell connection using Netcat.
7. Linux user and hostname enumeration.
8. Interactive Bash shell creation.
9. User switching and root access.
10. Navigation to the Reptile directory and flag capture.

## Conclusion

This practical exercise helped validate the attack techniques identified during the original H4cked investigation. It provided hands-on experience with FTP password guessing, PHP reverse shells, Netcat listeners, Linux command execution, and privilege escalation.

**Environment:** Isolated lab  
**Purpose:** Security learning and attack reproduction  
**Status:** Completed
