# Telnet

> [!note] 📟 **telnet**
> Telnet enumeration notes.

> [!note] 📟 Telnet
> Telnet runs on **port 23/TCP** and sends credentials/data in **cleartext**, making it great for **banner grabbing** and **credential sniffing** on the same network.

> [!tip] 🧠 What it does / Why it matters
> **What it does:** Legacy remote terminal access.  
> **Why it matters:** Everything is cleartext, so banners and credentials can be captured on the wire.

## Telnet (Teletype Network) — Port 23

**One-liner:** An old-school remote administration protocol that sends everything (including your password) in **cleartext**.

## 1) Telnet Quick Reference

| Feature | Details | Pentester “Red flag” |
| --- | --- | --- |
| Port | 23 (TCP) | High-value target for credential sniffing |
| Security | None | No encryption. Traffic is easily readable |
| Auth | Username/Password | Often used on old routers and IoT devices |
| Successor | SSH (Port 22) | SSH replaced Telnet to fix the security flaws |

## 2) Telnet Attack Checklist

- **Step 1: Credential sniffing** – If on the same network (MITM), use Wireshark or tcpdump. You can see the password in plaintext.
- **Step 2: Default credentials** – Try common defaults like `admin:admin`, `root:root`, `guest:guest`.
- **Step 3: Information gathering** – Connect and capture the banner to identify device/OS/version.
- **Step 4: Brute force** – Many Telnet services have weak or no lockout controls.

## 3) Essential Telnet Commands

```bash
# 1. Connect to the target
telnet <TARGET_IP> 23

# 2. Grab the banner (identify OS/service)
curl -v telnet://<TARGET_IP>:23

# 3. Basic interaction
# Just type your username and password when prompted.
# Note: You won't see characters move when typing the password.

# 4. Escape the session
# Press Ctrl + ] then type 'quit'
```

## 4) Automation One-liners

| Task | Command |
| --- | --- |
| Banner grabbing | `nmap -sV -p 23 ` |
| Brute force (Hydra) | `hydra -l root -P passwords.txt telnet` |
| Check for defaults | `nmap -p 23 --script telnet-brute ` |

