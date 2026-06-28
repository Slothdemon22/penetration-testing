# IMAP & POP3

> [!note] 📥 **imap/pop3**
> IMAP / POP3 enumeration notes.

> [!note] 📥 IMAP + POP3
> - **IMAP:** mail stays on server (folders, sync)  
> - **POP3:** mail is downloaded (often deleted from server)  
> - **Ports:** IMAP 143/993, POP3 110/995

> [!tip] 🧠 What it does / Why it matters
> **What it does:** Lets users download and manage mailbox contents.  
> **Why it matters:** Cred reuse often grants mailbox access, which can leak reset links, creds, and internal docs.

## 🛰️ IMAP vs POP3 (Core Difference)

| Feature | IMAP (Internet Message Access Protocol) | POP3 (Post Office Protocol v3) |
| --- | --- | --- |
| Port | 143 (clear) / **993** (SSL/TLS) | 110 (clear) / **995** (SSL/TLS) |
| Storage | Stays on the server | Usually downloaded (often deleted from server) |
| Sync | Multi-device sync | Best for single-device access |
| Structure | Multiple folders | Single mailbox (usually INBOX) |

---

> [!info] 🛠️ Service Enumeration & Interaction
> Start with scans and TLS info, then interact.

## 1) Initial Scanning (Nmap)

```bash
sudo nmap [IP] -sV -p110,143,993,995 -sC
```

> [!warning] 🔍 Tip
> banners and SSL certificates often leak internal hostnames (example: `mail1.inlanefreight.htb`).

## 2) the `Curl` Shortcut

```bash
# List folders via IMAPS
curl -k 'imaps://[IP]' --user user:pass

# List emails via POP3S
curl -k 'pop3s://[IP]' --user user:pass -v
```

## 3) Encrypted Interaction (OpenSSL)

| Protocol | Command |
| --- | --- |
| IMAPS | `openssl s_client -connect [IP]:993` |
| POP3S | `openssl s_client -connect [IP]:995` |

---

## 📋 Interactive Command Cheat Sheet

### IMAP (143 / 993)

> IMAP commands require a **tag** first (examples: `A01`, `1`, `abc`).
1. Login: `1 LOGIN username password`
2. List folders: `1 LIST "" *`
3. Select inbox: `1 SELECT INBOX`
4. Read mail: `1 FETCH [ID] body[]` (example: `1 FETCH 1 all`)
5. Logout: `1 LOGOUT`

### POP3 (110 / 995)

1. User: `USER username`
2. Pass: `PASS password`
3. Stats: `STAT`
4. List IDs: `LIST`
5. Retrieve: `RETR [ID]` (example: `RETR 1`)
6. Quit: `QUIT`

---

> [!note] 📄 Configuration & dangerous settings (Dovecot)
> If you find Dovecot configs, these are high-signal misconfigs.

## 📄 Dovecot: Dangerous Settings to Look for

| Setting | Security impact |
| --- | --- |
| `auth_debug_passwords = yes` | **Critical:** passwords used to log in may be written to logs in plaintext. |
| `auth_anonymous_username` | If set, anonymous logins may be possible (depends on config). |
| `disable_plaintext_auth = no` | Allows plaintext auth without TLS enforcement (sniffing risk on clear channels). |

---

> [!tip] 🔍 HTB Lab Tips
> Credential reuse and certificate intel are the big pivots.

## 🔍 Pro-Tips for HTB Labs

1. **Credential stuffing:** try creds found via leaks, SMB, or SQLi on IMAP/POP3. People reuse passwords.
2. **If you get mailbox access:** look for welcome emails, password reset notifications, and internal docs.
3. **Self-signed certs:** compare certificate Subject/CN to the target domain. A mismatch can hint at hidden vhosts or related domains.

