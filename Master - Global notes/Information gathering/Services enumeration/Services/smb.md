# SMB / Samba

> [!note] 🗂️ **smb**
> SMB (Server Message Block) / Samba enumeration notes.

> [!note] 🛰️ SMB (Server Message Block) / Samba
> - **Ports:** 445/TCP (direct SMB), 137–139 (UDP/TCP legacy NetBIOS)  
> - **Key concept:** aim for a **Null Session** to query users, shares, and policies without creds.

> [!tip] 🧠 What it does / Why it matters
> **What it does:** Windows/Linux file and printer sharing over the network.  
> **Why it matters:** Null sessions, share permissions, and leaked creds make it a common lateral movement path.

## 🛰️ SMB / Samba Overview

**Ports:** 445 (TCP), 137–139 (UDP/TCP legacy)

> [!warning] 🎯 Lab reality check
> In many HTB “Hard” labs, the early win condition is a working **Null Session**. If you get it, you can often pull **usernames + RIDs + share paths**.

---

## 🛠️ 1) Initial Discovery & Share Listing

| Tool | Full command syntax | Purpose / variation |
| --- | --- | --- |
| **Nmap** | `sudo nmap -p445 --script smb-enum-shares,smb-enum-users [IP]` | Best for a hands-off first look at shares/users. |
| **SMBMap** | `smbmap -H [IP]` | Quickest way to see permissions (READ/WRITE). |
| **SMBMap (Guest)** | `smbmap -H [IP] -u guest -p \"\"` | Try specifically with the guest account. |
| **smbclient** | `smbclient -L //[IP] -N` | List shares using a null session (`-N`). |
| **CrackMapExec** | `crackmapexec smb [IP] --shares -u '' -p ''` | Great for checking SMB signing and null session share access. |

---

> [!info] 🧠 `rpcclient` — Deep Dive
> Connect first, then run internal MS-RPC queries from the `rpcclient $>` prompt.

## 🛠️ 2) `Rpcclient`

### A) Connection Variations (Try in This Order)

| Method | Full command | When to use |
| --- | --- | --- |
| Null session | `rpcclient -U \"\" -N [IP]` | Default first try. No username, no password. |
| Anonymous | `rpcclient -U \"%\" [IP]` | Use if strict null session is rejected. |
| Guest | `rpcclient -U \"guest%\" [IP]` | Use if guest access is enabled but null is not. |
| Authenticated | `rpcclient -U \"user%pass\" [IP]` | Use once you obtain credentials from files or other services. |

### B) Internal Commands (Once Connected)

| Command | Action | Why it’s useful |
| --- | --- | --- |
| `srvinfo` | Get server info | Helps confirm Windows vs Linux Samba and version hints. |
| `netshareenumall` | List all shares | Shows hidden shares and **local paths**. |
| `enumdomusers` | Dump users | Returns usernames and RIDs (ideal for spraying). |
| `queryuser [RID]` | Inspect a user | More detail on a specific RID (example: `queryuser 0x3e8`). |
| `enumdomgroups` | List groups | Find high-value groups like admins or IT staff. |
| `getdompwinfo` | Password policy | Min length and policy hints (impacts brute force strategy). |

---

> [!danger] 🔨 When to brute force
> Brute forcing is noisy and can lock accounts. Use it only with a reason.

## 🔨 3) When to Brute Force?

Only move to brute forcing when:

1. **The Wall:** You can connect, but `enumdomusers` returns `NT_STATUS_ACCESS_DENIED`.

   - Action: **RID cycling** (individual queries).

2. **The User List:** You dumped usernames but have no passwords.

   - Action: **Password spraying** (one common password across many users).

3. **The Policy:** `getdompwinfo` shows no lockout policy or very short requirements.

   - Action: targeted brute force on a high-value user.

### The “RID Cycling” Brute Force (Automated)

```bash
for i in $(seq 500 1100); do
    rpcclient -N -U "" [IP] -c "queryuser 0x$(printf '%x\n' $i)" | grep "User Name"
done
```

---

## 📂 4) Interacting with Files

If you find a share with **READ** access:

### Method a: Interactive (`Smbclient`)

```bash
smbclient //[IP]/notes -N
smb: \> ls
smb: \> get creds.txt
```

### Method B: Mounting (Best for Searching Many Files)

```bash
sudo mkdir -p /mnt/samba
sudo mount -t cifs //[IP]/notes /mnt/samba -o guest,vers=2.0
cd /mnt/samba
grep -r "password" .
```

---

> [!tip] 🔍 Pro-tip: “username = password”
> Fast check that often works in labs and weak real environments.

## 🔍 Pro-tip: Username = Password Trick

```bash
crackmapexec smb [IP] -u users.txt -p users.txt --no-bruteforce --continue-on-success
```
*(The **`--no-bruteforce`** flag tries only each user’s own username as their password.)*

