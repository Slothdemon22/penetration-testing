# SSH

> [!note] 🔐 **ssh**
> SSH (Secure Shell) quick notes.

> [!note] 🔐 SSH (Secure Shell)
> SSH runs on **port 22/TCP** and encrypts traffic, so the usual wins are **weak creds**, **exposed private keys**, or **misconfigurations**.

> [!tip] 🧠 What it does / Why it matters
> **What it does:** Encrypted remote login and command execution.  
> **Why it matters:** You hunt for weak creds, exposed keys, and misconfigurations rather than sniffing traffic.

## SSH (Secure Shell) — Port 22

**One-liner:** A cryptographic network protocol for operating network services securely over an unsecured network; it replaces Telnet and FTP for remote management.

## 1) SSH Quick Reference

| Feature | Details | Pentester “Red flag” |
| --- | --- | --- |
| Port | 22 (TCP) | Default port for Linux remote access |
| Security | Encrypted | Impossible to sniff passwords on the wire |
| Auth | Passwords / Keys | `id_rsa` files (private keys) can act like “master keys” |
| Banner | Version info | Can reveal distro/version (Ubuntu/Debian) and OpenSSH build |

## 2) SSH Attack Checklist

- **Step 1: Banner grabbing** – Check version (some versions like `OpenSSH 7.2p2` have user enumeration issues).
- **Step 2: Key hunting** – If you have any shell, check `~/.ssh/` for keys like `id_rsa`.
- **Step 3: Brute force** – If creds are weak, try Hydra (be mindful of lockouts).
- **Step 4: Persistence** – With high privileges, add your public key to `authorized_keys` for passwordless login.

## 3) Essential SSH Commands

```bash
# 1. Connect with a password
ssh username@<TARGET_IP>

# 2. Connect using a private key (identity file)
# Note: permissions must be 600 or SSH will refuse it.
chmod 600 id_rsa
ssh -i id_rsa username@<TARGET_IP>

# 3. Connect on a non-standard port
ssh username@<TARGET_IP> -p 2222

# 4. Copy a file FROM the target TO your machine
scp username@<TARGET_IP>:/home/user/flag.txt .

# 5. Check the version (banner grab)
nc -vn <TARGET_IP> 22
```

## 4) Automation One-liners

| Task | Command |
| --- | --- |
| User enumeration / algorithms | `nmap -p 22 --script ssh-auth-methods,ssh2-enum-algos ` |
| Brute force (Hydra) | `hydra -l root -P passwords.txt ssh` |
| Audit host key | `nmap -p 22 --script ssh-hostkey ` |

