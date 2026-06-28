# SNMP

> [!note] 📡 **snmp**
> SNMP enumeration notes.

> [!note] 🛰️ SNMP (Simple Network Management Protocol)
> - **Ports:** 161/UDP (queries), 162/UDP (traps)  
> - **Core concept:** uses a **community string** like a password to query a device’s info tree

> [!tip] 🧠 What it does / Why it matters
> **What it does:** Exposes device and system telemetry via an OID tree.  
> **Why it matters:** Weak community strings can dump users, processes, and software, sometimes including creds.

## 🌳 MIB & OID (How SNMP Stores Data)

- **MIB (Management Information Base):** the “map” that defines what can be queried.
- **OID (Object Identifier):** the “address” for a specific value (dot notation).
    - Example: `.1.3.6.1.2.1.1.5.0` → system name

---

> [!info] 🛠️ SNMP Enumeration Toolkit
> Find a working community string, then dump data.

## 1) Identify Community Strings (Brute Force)

Common defaults: `public`, `private`, `manager`
| Tool | Command | Purpose |
| --- | --- | --- |
| **onesixtyone** | `onesixtyone -c /path/to/wordlist.txt [IP]` | Fast scanner for finding valid community strings. |

## 2) Dump Data (SNMPwalk)

```bash
# -v2c: version 2c | -c: community string
snmpwalk -v2c -c public [IP]
```

## 3) Mass Enumeration (Braa)

```bash
braa [string]@[IP]:.1.3.6.*
```

---

## 📄 SNMP Version Comparison & Security

| Version | Authentication | Encryption | Risk level |
| --- | --- | --- | --- |
| v1 | Community string (plaintext) | None | **Critical** |
| v2c | Community string (plaintext) | None | **Critical** (most common in labs) |
| v3 | User/pass | DES/AES | Low (harder to misconfigure, more secure) |

---

> [!danger] ⚠️ Dangerous configurations (`snmpd.conf`)
> If you get local access, these lines are high-signal.

## ⚠️ Dangerous `Snmpd.conf` Settings

| Setting | Impact |
| --- | --- |
| `rwcommunity public` | **Full read/write** access for anyone with `public`. |
| `rwuser noauth` | Full access to the OID tree without authentication. |
| `rocommunity public 0.0.0.0/0` | Anyone from any IP can read sensitive system data. |

---

> [!tip] 💎 High-value OIDs
> These branches often leak the best recon intel.

## ⚡ High-Value OIDs to Watch

| OID | Data revealed |
| --- | --- |
| `.1.3.6.1.2.1.1.1.0` | **System description:** OS version, kernel, hostname. |
| `.1.3.6.1.2.1.25.4.2.1.2` | **Running processes:** what apps are active. |
| `.1.3.6.1.2.1.25.6.3.1.2` | **Installed software:** package list. |
| `.1.3.6.1.4.1.77.1.2.25` | **User accounts:** local user list. |

---

> [!tip] 🔍 HTB lab tips
> Community strings + process args can reveal creds.

## 🔍 Pro-Tips for HTB Labs

1. **Try “internal” strings:** if `public` fails, try company names or environment keywords.

2. **Look for creds in processes:** SNMP may leak command-line args (example: scripts invoked with `--pass ...`).

3. **Use `snmp-check` for readability:**

   ```bash
   snmp-check [IP]
   ```

