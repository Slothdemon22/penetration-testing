# SMTP

> [!note] 📧 **SMTP**
> SMTP enumeration notes.

> [!note] 📧 SMTP (Simple Mail Transfer Protocol)
> - **Ports:** 25 (default), 465 (SMTPS), 587 (submission / STARTTLS)  
> - **Why it matters:** username enumeration, open relay misconfigs, banner hostname leaks

> [!tip] 🧠 What it does / Why it matters
> **What it does:** Sends email between clients and mail servers.  
> **Why it matters:** VRFY/EXPN and open relays can enable user enumeration and phishing pivots.

## 🛰️ SMTP Overview

**Ports:** 25 (Default), 465 (SMTPS), 587 (Modern Submission/STARTTLS)

## The Email Delivery Chain

1. **MUA (Mail User Agent):** The client (Outlook, Thunderbird, or your Telnet session).
2. **MSA (Mail Submission Agent):** Receives mail from the MUA.
3. **MTA (Mail Transfer Agent):** The relay server (Postfix, Exim) that routes mail.
4. **MDA (Mail Delivery Agent):** Delivers mail to the user’s mailbox.

---

> [!info] 🛠️ SMTP Enumeration Toolkit
> Talk to the service manually first. Then automate checks.

## 1) Manual Interaction (Telnet / Netcat)

```bash
telnet [IP] 25
# or
nc -nv [IP] 25
```
Once connected, try:
| Command | Action | Security impact |
| --- | --- | --- |
| `HELO` / `EHLO` | Identify client | Shows server capabilities (STARTTLS, AUTH, extensions). |
| `VRFY [user]` | Verify user | **Enumeration:** confirms if a username exists (if enabled). |
| `EXPN [list]` | Expand mailing list | **Enumeration:** reveals list members (if enabled). |
| `MAIL FROM:` | Set sender | Used in spoofing tests and open relay checks. |
| `RCPT TO:` | Set recipient | Helps test if server relays to external domains. |

---

## 2) Automated Enumeration

| Tool | Command | Purpose |
| --- | --- | --- |
| **Nmap** | `nmap -p25 --script smtp-commands [IP]` | Lists allowed commands (check VRFY/EXPN/STARTTLS). |
| **Nmap (relay)** | `nmap -p25 --script smtp-open-relay [IP]` | Tests multiple methods for **open relay** behavior. |
| **smtp-user-enum** | `smtp-user-enum -M VRFY -U users.txt -t [IP]` | Brute forces valid users via VRFY (when not catch-all). |

---

> [!note] 📄 Configuration reference (Postfix)
> **File:** `/etc/postfix/main.cf`

## 📄 Postfix Misconfigurations to Watch

| Setting | Risk / impact |
| --- | --- |
| `mynetworks = 0.0.0.0/0` | **Critical:** turns the server into an **open relay** (spam/phishing). |
| `disable_vrfy_command = no` | Allows harvesting usernames with `VRFY`. |
| `smtpd_banner` | Can leak OS and mail server version (info leak). |

---

> [!warning] ⚡ The Open Relay Attack
> If the server relays to external domains, it can be abused for spam/phishing.

## ⚡ Open Relay Test (Concept)

- If you can set an external recipient (like a Gmail address) and receive `250 OK`, it may be an open relay.
- Misconfigured relays are high impact but also noisy.

---

> [!tip] 🔍 Pro-Tips for HTB labs
> Banner + VRFY behavior usually decides your next move.

## 🔍 Pro-Tips for HTB Labs

1. **Banner grabbing:** note the `220` banner. It often reveals an internal hostname (add it to `/etc/hosts` when needed).
2. **VRFY false positives:** if `VRFY` always returns `252` (even for nonsense), it’s a catch-all response. Do not rely on VRFY for enumeration.
3. **Spoofing angle:** if the server is an open relay, try delivering to internal users while spoofing a “trusted” internal sender (useful for phishing-style lab pivots).

