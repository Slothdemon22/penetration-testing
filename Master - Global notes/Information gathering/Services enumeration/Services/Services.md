ex# Service Cheatsheets

> [!note] 🧩 **Services index**
> One page per protocol or Windows remote stack. After you see **what** is listening, open the matching note for tools, misconfig patterns, and quick wins.

---

## Purpose

Work top-down during labs: confirm the service → skim the index row for that protocol → deep dive in the linked cheatsheet. Each subpage is meant to be **actionable**, not theory-only.

---

## Protocol & Remote-access Notes

## FTP

- Anonymous access + banner/version checks
- Common misconfigs and quick enumeration
[[Master - Global notes/Information gathering/Services enumeration/Services/ftp|Ftp]]

## SMB

- Shares + null sessions + auth posture
- High-signal enumeration commands
[[Master - Global notes/Information gathering/Services enumeration/Services/smb|Smb]]

## SSH

- Auth methods + keys + banner/version
- Safe first-pass enumeration ideas
[[Master - Global notes/Information gathering/Services enumeration/Services/ssh|Ssh]]

## Telnet

- Legacy plaintext service
- Banners + possible credential exposure
[[Master - Global notes/Information gathering/Services enumeration/Services/telnet|Telnet]]

## NFS

- Exports discovery + mount-based enumeration
- File permissions and access checks
[[Master - Global notes/Information gathering/Services enumeration/Services/nfs|Nfs]]

## DNS

- Records + resolution checks + basic recon
- Useful pivots for subdomain discovery
[[Master - Global notes/Information gathering/Services enumeration/Services/dns|Dns]]

## SMTP

- Service checks + user enumeration basics
- Mail-related recon entry points
[[Master - Global notes/Information gathering/Services enumeration/Services/SMTP|SMTP]]

## IMAP / POP3

- Mailbox service checks
- Auth discovery and common misconfigs
[[Master - Global notes/Information gathering/Services enumeration/Services/imap-pop3|Imap/Pop3]]

## SNMP

- Community-string discovery
- Information leakage and device intel
[[Master - Global notes/Information gathering/Services enumeration/Services/snmp|Snmp]]

## MySQL

- Version + auth posture
- Basic enumeration workflow
[[Master - Global notes/Information gathering/Services enumeration/Services/mysql|Mysql]]

## MSSQL

- Auth posture and high-signal checks
- Common enumeration commands
[[Master - Global notes/Information gathering/Services enumeration/Services/mssql|Mssql]]

## IPMI

- Out-of-band management surface
- Enumeration and common pitfalls
[[Master - Global notes/Information gathering/Services enumeration/Services/ipmi|Ipmi]]

## RDP / WinRM / WMI

- Windows remote access/management surfaces
- Fast exposure + credential checks
[[Master - Global notes/Information gathering/Services enumeration/Services/rdp-winrm-wmi/rdp-winrm-wmi|Rdp-winrm-wmi]]

