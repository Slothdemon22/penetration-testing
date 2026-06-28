# RDP, WinRM & WMI

> [!note] 🖥️ **rdp-winrm-wmi**
> Remote management notes for Windows: RDP, WinRM, and WMI.

> [!note] 🖥️ Remote management
> Remote management is the backbone of Windows administration.  
> Most Windows servers are managed over the network using GUI access (RDP) or scripting/automation (WinRM/WMI).

> [!tip] 🧠 What it does / Why it matters
> **What it does:** Provides remote GUI access and remote command execution to Windows systems.  
> **Why it matters:** Valid creds can turn these services into stable shells and strong lateral movement primitives.

---

## 🖥️ Remote Desktop Protocol (RDP)

**Port:** 3389 (TCP/UDP)  
**Core concept:** Full graphical user interface (GUI) to a remote machine.

### ⚠️ Security Features & Flaws

- **NLA (Network Level Authentication):** requires auth before the full session. Reduces BlueKeep-style risk and resource exhaustion.
- **Self-signed certificates:** default behavior trains users to click through warnings, enabling MITM opportunities.
- **Restricted Admin Mode:** helps prevent plaintext creds being stored in LSASS, reducing Pass-the-Hash impact.

### 🛠️ Footprinting & Access

- **Nmap enumeration**

  ```bash
  nmap -p 3389 --script rdp-enum-encryption,rdp-ntlm-info [IP]
  ```

  Value: leaks computer name and whether NLA is required.

- **Connect (Linux)**

  ```bash
  xfreerdp /u:[user] /p:[pass] //dynamic-resolution +clipboard /cert:ignore
  ```

  Pro-tip: map local files into the session:

  ```bash
  xfreerdp /u:[user] /p:[pass] /v:[IP] /drive:share,/home/user
  ```

---

## 🐚 Windows Remote Management (WinRM)

**Ports:** 5985 (HTTP), 5986 (HTTPS)  
**Core concept:** Command-line equivalent of RDP. Primary engine for **Remote PowerShell**.

### 🚩 Pentesting Perspective

If 5985/5986 is exposed and creds work, you often get a stable PowerShell session that is faster and stealthier than RDP.

### Tool: `Evil-winrm`

```bash
evil-winrm -i [IP] -u [user] -p [pass]
```
Why it’s great: supports pass-the-hash (`-H [hash]`), in-memory script loading, and easy file transfer.

---

## 🔍 Windows Management Instrumentation (WMI)

**Port:** 135 (TCP RPC Endpoint Mapper) + random dynamic ports  
**Core concept:** Management framework covering processes, registry, services, hardware, and more.

### ⚡ Remote Execution

WMI is commonly used for lateral movement because it is a legitimate admin channel and can bypass basic monitoring.

Tool: Impacket `wmiexec.py`
```bash
impacket-wmiexec [domain]/[user]:[pass]@[IP]
```
(Executes via WMI and returns output over SMB `ADMIN$`.)

---

## 📊 Quick Reference

| Protocol | Default port | UI type | Best tool |
| --- | --- | --- | --- |
| RDP | 3389 | GUI | `xfreerdp` |
| WinRM | 5985 / 5986 | PowerShell | `evil-winrm` |
| WMI | 135 + dynamic | Command / script | `wmiexec.py` |

---

> [!tip] 🔍 Pro-Tips for HTB labs
1. If Nmap shows 3389 as `ms-wbt-server`, RDP is active. If it returns a product version like `10.0.17763`, that hints at Windows Server 2019.
2. If WinRM is only listening locally, forward it using a tunnel tool (WinRM is often more stable than a reverse shell).
3. Even without creds, `rdp-ntlm-info` can leak the internal domain name and server time (useful for Kerberos attacks).


