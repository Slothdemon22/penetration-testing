# Services Enumeration

> [!note] 🧭 **Services enumeration**
> These notes are for **service enumeration**: quick networking concepts and a short list of common ports with what to check during enumeration.

> [!tip] **Read order**
> Skim **concepts** → pin **common ports** → jump into **[[Master - Global notes/Information gathering/Services enumeration/Services/Services|Services]]** for protocol-specific command recipes.

---

## How to Use This Page

Skim **networking & ports** for vocabulary, use **common ports** as a triage checklist, then open **Services** for deep per-protocol commands.

---

## 1. Essential Networking & Ports

| Concept | One-liner definition |
| --- | --- |
| Shell | Program passing keyboard input to the OS (e.g., Bash). |
| Reverse Shell | Target connects back to you (bypasses firewalls). |
| Bind Shell | Target opens a port and waits for you to connect. |
| Web Shell | Script (PHP/ASP) running OS commands via a browser. |
| TCP | Connection-oriented (handshake) = reliable. |
| UDP | Connectionless (no handshake) = fast. |

## 2. Common Ports

| Port | Protocol | Service | Pentester tip |
| --- | --- | --- | --- |
| 21 | TCP | FTP | Check for anonymous login and cleartext credentials. |
| 22 | TCP | SSH | Brute force (carefully) or look for exposed SSH keys. |
| 23 | TCP | Telnet | Sniff unencrypted credentials. |
| 25 | TCP | SMTP | Enumerate users via VRFY. |
| 80 | TCP | HTTP | Look for CMS exploits and file uploads. |
| 161 | UDP | SNMP | Enumerate info with community strings. |
| 443 | TCP | HTTPS | Test common web vulns (SQLi, XSS). |
| 445 | TCP | SMB | Look for null sessions or known exploits. |
| 3389 | TCP | RDP | Graphical access to Windows (check exposure and creds). |

**Next:** Go to the *Services* page below for per-service enumeration details and commands.

[[Master - Global notes/Information gathering/Services enumeration/Services/Services|Services]]

