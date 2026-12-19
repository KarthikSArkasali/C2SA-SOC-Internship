# Artifacts

This folder contains the files collected and generated during the TryHackMe H4cked network traffic investigation.

The artifacts provide evidence of FTP authentication, directory enumeration, PHP web shell activity, and file analysis.

## Artifact Files

| No. | Artifact | Description |
|---|---|---|
| 1 | `http-request-shell-execution.txt` | Contains the HTTP request to access `shell.php` on the compromised Linux web server. |
| 2 | `ftp-directory-listing.txt` | Contains the FTP directory listing showing files available in `/var/www/html`. |
| 3 | `Shell.php's MD5 Hash.txt` | Contains the MD5 hash calculated for the `shell.php` file. |
| 4 | `ftp-login-and-web-shell-upload.txt` | Contains FTP authentication commands, login response, file upload, and permission modification details. |
| 5 | `Shell.php` | PHP reverse shell file identified during the investigation. |

## Key Findings

The collected artifacts support the following findings:

- FTP authentication attempts against the account `jenny`.
- Successful FTP authentication.
- Access to the `/var/www/html` directory.
- Upload of `shell.php` through FTP.
- Modification of the PHP file permissions to `777`.
- HTTP request to access the uploaded PHP file.
- Identification of the PHP reverse shell file for further analysis.

## Investigation Tools

- Wireshark
- FTP
- Linux Terminal
- MD5 Hash Calculation

## Security Note

The `shell.php` file is a potentially dangerous PHP reverse shell. Do not execute it on a production system or an internet-connected machine.

Credentials, private IP information, and other sensitive details should be reviewed before making this repository public.

## Investigation Status

**Status:** Completed core network traffic investigation.

**Key Finding:** FTP was abused to upload a PHP reverse shell to the Linux web directory.

**Severity:** Critical
