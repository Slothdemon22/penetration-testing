# FTP & TFTP

> [!note] 📁 **ftp**
> This page covers File Transfer Protocol (FTP) and TFTP enumeration notes.

> [!note] 📂 **File Transfer Protocol (FTP)**
> - **Ports:** 21/TCP (Control), 20/TCP (Data)  
> - **Security:** Cleartext by default (credentials + data can be sniffed)

> [!tip] 🧠 **What it does / Why it matters**
> **What it does:** Moves files between a client and server.  
> **Why it matters:** Often misconfigured with anonymous or writable shares, and traffic is cleartext unless FTPS.

## 📂 File Transfer Protocol (FTP)

**Port:** 21 (Control), 20 (Data) \| **Protocol:** TCP (connection-oriented)

> [!warning] ⚠️ Reality check
> FTP is **unencrypted** unless explicitly configured for **FTPS (TLS)**.

## Core FTP Commands & Operations

| Command | Description |
| --- | --- |
| `ftp [IP]` | Initiate a connection to the FTP server. |
| `user anonymous` | Attempt login with the anonymous account (password is usually blank or any email). |
| `status` | Displays current connection settings and transfer mode. |
| `debug` / `trace` | Enables detailed output to see the raw client-server interaction (responses/codes). |
| `ls -R` | **Recursive listing:** shows all files in the current directory and all subdirectories. |
| `get [file]` | Download a specific file from the server to your local machine. |
| `put [file]` | Upload a file from your local machine to the server (requires write permissions). |
| `exit` / `quit` | Gracefully close the FTP session. |

## Advanced Enumeration & Automation

| Tool / Command                                    | Purpose                                                                                                  |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `wget -m ftp://anonymous:anonymous@[IP]`          | **Mirror:** downloads the entire available directory structure locally.                                  |
| `nmap -sV -sC -A -p21 [IP]`                       | Standard Nmap scan for version detection and default vulnerability scripts.                              |
| `nmap --script ftp-anon -p21 [IP]`                | Checks for anonymous login and lists root files.                                                         |
| `openssl s_client -connect [IP]:21 -starttls ftp` | Connects to FTP over SSL/TLS. Useful for grabbing the **SSL certificate** (may reveal emails/hostnames). |

---

> [!note] 📄 **Trivial File Transfer Protocol (TFTP)**
> - **Port:** 69/UDP  
> - **No auth by design** and **no directory listing**

## 📄 Trivial File Transfer Protocol (TFTP)

**Port:** 69 \| **Protocol:** UDP (connectionless/unreliable)

## Core TFTP Commands

| Command | Description |
| --- | --- |
| `tftp [IP]` | Enter the TFTP interactive shell. |
| `connect [IP]` | Set the remote host for the session. |
| `get [file]` | Download a file. **You must know the exact filename** (there is no `ls`). |
| `put [file]` | Upload a file to the remote host. |
| `status` | Shows the current transfer mode and connection status. |
| `verbose` | Provides additional feedback during the transfer process. |

---

> [!info] 🛠️ Configuration reference (vsFTPd)
> **File:** `/etc/vsftpd.conf`

## 🛠️ Configuration Reference (VsFTPd)

| Setting | Security impact |
| --- | --- |
| `anonymous_enable=YES` | **High risk:** allows anyone to log in without a unique account. |
| `anon_upload_enable=YES` | **Critical risk:** allows anonymous users to upload files (possible RCE if a web root is writable). |
| `write_enable=YES` | Allows filesystem changes (upload/delete/rename). |
| `hide_ids=YES` | **Security feature:** displays all UIDs/GIDs as \"ftp\" to hide local usernames. |
| `ls_recurse_enable=YES` | **Enumeration aid:** allows an attacker to map the whole drive with one command. |
| `/etc/ftpusers` | **Blacklist:** usernames specifically banned from using FTP. |

---

> [!tip] ⚡ Quick Wins & Attack Summary
> When you see FTP/TFTP, check these in order.

## ⚡ Quick Wins & Attack Summary

### 1. the Anonymous Check

- Try `anonymous:anonymous`.
- If successful, use `ls -R` and hunt for `*.config`, backups, creds, and keys.

### 2. the Write Permission Test

- Try uploading a benign file first.

  ```bash
  echo test > test.txt
  # then inside ftp:
  put test.txt
  ```

- If upload works in a web root (e.g., `/var/www/html`), you may be able to achieve code execution.

### 3. Footprinting via SSL (FTPS / STARTTLS)

- Use `openssl s_client` and inspect certificate fields like **CN** and **O** for internal domains and admin emails.

### 4. TFTP Blind Grab

- Since there is no `ls`, try common paths:

  - `get /etc/passwd`
  - `get /etc/shadow` (often blocked by permissions)
  - `get config.php`

