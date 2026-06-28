# MSSQL

> [!note] 🪟 **mssql**
> Microsoft SQL Server enumeration notes.

> [!note] 🛰️ Microsoft SQL (MSSQL)
> - **Ports:** 1433/TCP (default instance), 1434/UDP (SQL Browser)  
> - **Key concept:** Often uses **Windows Authentication**, so compromising a Windows account can grant DB access.

> [!tip] 🧠 What it does / Why it matters
> **What it does:** Microsoft’s relational database for Windows environments.  
> **Why it matters:** Cred reuse, Windows auth, and features like `xp_cmdshell` can turn DB access into OS-level execution.

## 🛠️ Service Enumeration & Footprinting

### 1) Nmap “Power Scan”

```bash
sudo nmap -p 1433 --script ms-sql-info,ms-sql-empty-password,ms-sql-xp-cmdshell,ms-sql-ntlm-info [IP]
```

### 2) Metasploit “Ping”

```text
use auxiliary/scanner/mssql/mssql_ping
set RHOSTS [IP]
run
```

### 3) the Pentester’s Choice: `Mssqlclient.py` (Impacket)

- **Windows auth**

  ```bash
  python3 mssqlclient.py DOMAIN/User@[IP] -windows-auth
  ```

- **SQL auth (`sa`)**

  ```bash
  python3 mssqlclient.py sa@[IP]
  ```

---

## 📋 Default System Databases

| Database | Role | Pentesting value |
| --- | --- | --- |
| **master** | The “brain” | Tracks all other DBs and server-level metadata. |
| **model** | The template | If modified, new DBs inherit changes. |
| **msdb** | The scheduler | SQL Agent jobs. Can be used for persistence. |
| **tempdb** | The workspace | Temporary objects. Cleared on restart. |
| **resource** | The library | Read-only system objects. |

---

> [!danger] ⚠️ Dangerous settings & misconfigurations

| Setting | Risk / impact |
| --- | --- |
| `xp_cmdshell` enabled | **Critical:** execute OS commands directly via SQL. |
| Empty `sa` password | Full administrative control of the SQL instance. |
| No encryption | Credentials and data can be sniffed on the wire. |
| Named Pipes enabled | Can aid lateral movement and impersonation in Windows environments. |

---

## ⚡ Essential Commands (T-SQL)

| Command | Action |
| --- | --- |
| `SELECT name FROM sys.databases;` | List all databases. |
| `SELECT name FROM sys.tables;` | List tables in the current database. |
| `SELECT * FROM [table_name];` | Dump table data. |
| `SELECT @@version;` | Get detailed version and OS info. |
| `EXEC sp_configure 'show advanced options', 1; RECONFIGURE;` | First step before checking/enabling `xp_cmdshell`. |

---

> [!tip] 🔍 Pro-Tips for HTB labs

1. **Check `sa` first:** try blank passwords, then common patterns like `sa:password` or `sa:P@ssw0rd`.

2. **Impersonation:** a low-priv user may be allowed to impersonate higher-priv users.

   - Check power level:

     ```sql
     SELECT is_srvrolemember('sysadmin');
     ```

3. **Web entry:** MSSQL is a common target behind Windows-based SQL injection. If you find a web injection, it may be possible to pivot into `xp_cmdshell` and obtain a shell.

