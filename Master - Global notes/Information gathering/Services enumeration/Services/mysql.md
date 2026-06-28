# MySQL / MariaDB

> [!note] 🐬 **mysql**
> MySQL / MariaDB enumeration notes.

> [!note] 🛰️ MySQL / MariaDB
> - **Port:** 3306/TCP  
> - **Key concept:** DB is often bound to `localhost`, but misconfigs can expose it for direct data access.

> [!tip] 🧠 What it does / Why it matters
> **What it does:** Relational database used in many web stacks (LAMP).  
> **Why it matters:** Exposed 3306 + weak creds can mean direct data exfiltration and hash dumping.

## 🛠️ Service Enumeration & Footprinting

### 1) Nmap Scanning

```bash
sudo nmap [IP] -sV -sC -p3306 --script mysql-empty-password,mysql-enum,mysql-info
```

> [!warning] ⚠️ Warning
> Nmap may claim “valid credentials” for an empty root password as a false positive. Always verify manually.

### 2) Manual Connection

```bash
mysql -u [user] -p[password] -h [IP]
```
*Note: there is no space between **`-p`** and the password.*

---

## 📋 Essential SQL Command Cheat Sheet

| Command | Action |
| --- | --- |
| `show databases;` | Lists all databases on the server. |
| `use [db_name];` | Switches to a specific database. |
| `show tables;` | Lists all tables in the current database. |
| `describe [table];` | Shows columns and data types (useful for finding password-like fields). |
| `select * from [table];` | Dumps all data from a table. |
| `select version();` | Shows the exact version (useful for CVEs/exploit research). |

---

> [!note] 📄 Configuration & dangerous settings
> Config file commonly: `/etc/mysql/mysql.conf.d/mysqld.cnf`

## 📄 Dangerous Settings to Watch

| Setting | Security impact |
| --- | --- |
| `bind-address = 0.0.0.0` | Risk: DB listens on all interfaces, not just [Localhost](http://localhost). |
| Root password stored in config | Risk: if readable (LFI/SSH), you gain full DB control. |
| `secure_file_priv = \"\"` | High risk: DB may read/write files on the OS (can lead to RCE in some paths). |
| `sql_warnings = ON` | Info leak: verbose errors may reveal table names and query logic. |

---

> [!tip] ⚡ High-value databases
> System schemas can expose metadata and account hashes.

## ⚡ High-Value Databases

1. **information_schema:** the “map” of the entire server (tables + columns).
2. **mysql:** contains DB users and password hashes (high value).
3. **sys:** performance and admin metadata.

---

> [!tip] 🔍 Pro-Tips for HTB labs
> Validate creds fast, then pivot to hashes and reuse.

## 🔍 Pro-Tips for HTB Labs

1. **Root with no password:** try `mysql -u root -h [IP]`.

2. **Exfiltrate hashes (when permitted):**

   ```sql
   select user, authentication_string from mysql.user;
   ```

   Take hashes to Hashcat/John and try them on other services.

3. **Web pivot:** if 3306 is closed, look for **phpMyAdmin** on 80/443 (same DB, web UI).

