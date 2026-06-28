# NFS

> [!note] 📦 **nfs**
> NFS (Network File System) enumeration notes.

> [!note] 🛰️ NFS (Network File System)
> NFS is often the “quiet” Linux file-sharing service.
> - **Ports:** 2049 (NFS), 111 (rpcbind)
> - **Protocols:** TCP/UDP (depends on version + config)
> - **Core idea:** access control often comes down to **UID/GID matching**

> [!tip] 🧠 What it does / Why it matters
> **What it does:** Shares Linux/Unix directories over the network.  
> **Why it matters:** UID/GID trust and `no_root_squash` can turn a mount into privilege escalation.

## 🛰️ NFS Overview

**Port:** 2049 (NFS Direct) \| **Port:** 111 (RPCBind) \| **Protocol:** TCP/UDP

## NFS Version Evolution

| Version           | Authentication                | Features / security notes                          |
| ----------------- | ----------------------------- | -------------------------------------------------- |
| **NFSv2 / NFSv3** | IP/Host-based                 | **No real user auth**. Relies on UID/GID matching. |
| **NFSv4**         | User-based (can use Kerberos) | ACLs, stateful ops, improved security model.       |

---

> [!info] 🛠️ NFS Enumeration Toolkit
> When you see port **111** or **2049**, start here.

## 1) Identify Exports (Shares)

| Tool / Command                         | Purpose                                                |
| -------------------------------------- | ------------------------------------------------------ |
| `showmount -e [IP]`                    | Lists all directories exported (shared) by the server. |
| `nmap -sV --script nfs-showmount [IP]` | Nmap method to enumerate available exports.            |
| `rpcinfo -p [IP]`                      | Lists RPC services and the ports they map to.          |

## 2) Mounting & Accessing

| Step | Command |
| --- | --- |
| Create local dir | `mkdir -p /mnt/target_nfs` |
| Mount share | `sudo mount -t nfs [IP]:/shared_folder /mnt/target_nfs -o nolock` |
| Unmount | `sudo umount /mnt/target_nfs` |

---

> [!note] 📄 Configuration reference
> **File:** `/etc/exports`  
> Look for misconfigs that turn NFS into an escalation path.

## 📄 Dangerous `/Etc/Exports` Options

| Option | Security risk / impact |
| --- | --- |
| `rw` | **High:** allows modifying or deleting files on the server. |
| `no_root_squash` | **CRITICAL:** root on attacker machine is treated as root on the share. |
| `all_squash` | Maps all users to anonymous (more restrictive). |
| `insecure` | Allows clients from ports above 1024 (can ease bypassing some firewall rules). |

---

> [!tip] ⚡ Quick Wins & Attack Strategy
> NFSv3-style setups often fall to UID tricks + weak exports.

## ⚡ Quick Wins & Attack Strategy

### 1. “Identity Theft” (UID/GID Manipulation)

- If files are owned by UID `1001` and you cannot read them:

  1. Check numeric owners: `ls -n`
  2. Create local user with that UID: `sudo useradd -u 1001 fakeuser`
  3. Switch user: `sudo su fakeuser`
  4. Re-check access on the mounted share.

### 2. Hunt for Sensitive Data

- Common targets:
  - **SSH keys:**

    ```bash
    ls -laR /mnt/target_nfs | grep id_rsa
    ```

  - **Configs:** `.env`, `config.php`, `.git/`
  - **Scripts:** `backup.sh` (especially juicy with write access)

### 3. SUID Binary Escalation (When `No_root_squash` Is Enabled)

- High-level flow:

  1. Mount the share.
  2. Copy `/bin/bash` onto the share as root.
  3. Set SUID bit on the copied bash.
  4. Execute it on the target with `-p` to preserve privileges.

> [!warning] 🚀 Lab Action Plan (HTB-style)
> 1. `sudo nmap -p 111,2049 -sC -sV [IP]`  
> 2. `showmount -e [IP]`  
> 3. Mount the most interesting export  
> 4. `ls -al` and `ls -n` to spot UID/GID opportunities and keys

