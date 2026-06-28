# Project Notes Tree

This is a full project-wide map of your markdown notes, plus short section summaries.

```text
Master - Global notes/
├── Master - Global notes.md
├── tree.md
├── Exploitation/
│   ├── Exploitation.md
│   ├── Linux Privilege Escalation/
│   │   └── Linux Privilege Escalation.md
│   └── Web Attacks/
│       ├── Web Attacks.md
│       ├── Command Injection/
│       │   ├── Command Injection.md
│       │   └── Subpages/
│       │       ├── Bypassing Blacklisted Commands.md
│       │       └── Filter Evasion.md
│       ├── SQLMap/
│       │   ├── SQLMap.md
│       │   └── Subpages/
│       │       ├── Bypassing Web Application Protections.md
│       │       ├── SQLMap Attacks.md
│       │       ├── SQLMap Database Enumeration.md
│       │       └── SQLMap Output Description.md
│       ├── SQL Injection/
│       │   ├── SQL Injection.md
│       │   └── Subpages/
│       │       ├── Database Enumeration SQL Injection.md
│       │       ├── File Read-Write.md
│       │       └── SQL Injection Techniques.md
│       ├── XSS Attacks/
│       │   ├── XSS Attacks.md
│       │   └── Subpages/
│       │       ├── DOM-Based XSS.md
│       │       ├── Phishing & Session Hijacking.md
│       │       ├── Reflected XSS.md
│       │       └── Stored XSS.md
│       ├── File Inclusion/
│       │   ├── File Inclusion.md
│       │   └── Subpages/
│       │       ├── Automated LFI Scanning.md
│       │       ├── LFI Basic Bypasses.md
│       │       ├── Local File Inclusion.md
│       │       ├── Log Poisoning RCE.md
│       │       ├── PHP Filters Source Disclosure.md
│       │       ├── PHP Wrappers.md
│       │       └── Remote File Inclusion.md
│       ├── File Uploads/
│       │   ├── File Uploads.md
│       │   └── Subpages/
│       │       └── Backend Filter Evasion.md
│       └── IDOR/
│           ├── IDOR.md
│           └── Subpages/
│               ├── Advanced IDOR - Encoded References & Insecure APIs.md
│               └── Basic IDOR Enumeration.md
├── Information gathering/
│   ├── Information gathering.md
│   ├── Domain, DNS & Web Recon/
│   │   ├── Domain, DNS & Web Recon.md
│   │   └── Related/
│   │       ├── Automated Recon (FinalRecon).md
│   │       ├── Directory & File Fuzzing (Ffuf).md
│   │       ├── DNS Basics — How it Works.md
│   │       ├── Page Fuzzing (Ffuf).md
│   │       ├── Parameter & Value Fuzzing (Ffuf).md
│   │       ├── Subdomain Enumeration.md
│   │       ├── Web Content Discovery.md
│   │       └── Zone Transfers (AXFR) & Virtual Hosts (VHosts).md
│   └── Services enumeration/
│       ├── Services enumeration.md
│       └── Services/
│           ├── Services.md
│           ├── SMTP.md
│           ├── dns.md
│           ├── ftp.md
│           ├── imap-pop3.md
│           ├── ipmi.md
│           ├── mssql.md
│           ├── mysql.md
│           ├── nfs.md
│           ├── rdp-winrm-wmi/
│           │   └── rdp-winrm-wmi.md
│           ├── smb.md
│           ├── snmp.md
│           ├── ssh.md
│           └── telnet.md
├── Post-Exploitation/
│   ├── Post-Exploitation.md
│   ├── Common Shell Upgrades.md
│   └── password_attacks_central/
│       ├── password_attacks_central.md
│       ├── 01_cracking_basics/
│       │   ├── 01_cracking_basics.md
│       │   ├── john the ripper.md
│       │   ├── hash cat/
│       │   │   └── hash cat.md
│       │   ├── custom wordlists and rules/
│       │   │   ├── Custom Wordlists & Credential Brute-Forcing.md
│       │   │   └── custom wordlists and rules.md
│       │   ├── cracking protected files and ssh/
│       │   │   └── cracking protected files and ssh.md
│       │   ├── archive and bit locker file/
│       │   │   └── archive and bit locker file.md
│       ├── 02_windows_secrets/
│       │   ├── 02_windows_secrets.md
│       │   ├── Credential_Manager_and_Vaults/
│       │   │   └── Credential_Manager_and_Vaults.md
│       │   ├── credential hunting/
│       │   │   └── credential hunting.md
│       │   └── windows auth and storage/
│       │       ├── windows auth and storage.md
│       │       ├── sam system security/
│       │       │   └── sam system security.md
│       │       └── lsass memory dumping/
│       │           └── lsass memory dumping.md
│       ├── 03_linux_secrets/
│       │   ├── 03_linux_secrets.md
│       │   ├── Linux_Authentication_Basics/
│       │   │   └── Linux_Authentication_Basics.md
│       │   └── Linux_Credential_Hunting/
│       │       └── Linux_Credential_Hunting.md
│       ├── 04_network_secrets/
│       │   ├── 04_network_secrets.md
│       │   └── network credential hunting/
│       │       └── network credential hunting.md
│       │   └── network traffic credential hunting/
│       │       └── network traffic credential hunting.md
│       ├── 05_lateral_movement/
│       │   └── 05_lateral_movement.md
│       ├── Active_Directory_Attacks/
│       │   ├── Active_Directory_Attacks.md
│       │   └── Attacking_AD_and_NTDS/
│       │       └── Attacking_AD_and_NTDS.md
│       └── network services/
│           ├── network services.md
│           ├── service brute forcing/
│           │   └── service brute forcing.md
│           └── spraying stuffing and defaults/
│               └── spraying stuffing and defaults.md
└── Pre-Exploitation/
    ├── Pre-Exploitation.md
    ├── Exploitation_Repository/
    │   ├── Exploitation_Repository.md
    │   ├── web apps and cms/
    │   │   ├── web apps and cms.md
    │   │   ├── Exploit: rConfig 3.9.6 (RCE).md
    │   │   └── PHP 8.1.0-dev Backdoor (User-Agentt RCE).md
    │   └── network service exploits/
    │       ├── network service exploits.md
    │       ├── Automated SMB Authenticated PsExec.md
    │       └── EternalBlue_Exploit_Windows_7_2008_2012_2016.md
    ├── File Transfers/
    │   ├── File Transfers.md
    │   └── Subpages/
    │       ├── Linux File Transfer — Downloads (Inbound).md
    │       ├── Linux File Transfer — Uploads (Exfiltration).md
    │       ├── Windows File Transfer.md
    │       └── Windows File Transfer — Uploads (Exfiltration).md
    └── Shells/
        ├── Shells.md
        ├── Bind Shells/
        │   └── Bind Shells.md
        ├── Reverse Shells/
        │   └── Reverse Shells.md
        └── Shells & Payloads/
            ├── Shells & Payloads.md
            └── Subpages/
                ├── Creating Stageless vs Staged Payloads MSFvenom.md
                ├── Reverse Shells — Execution Context.md
                ├── Webshells.md
                ├── Webshells/
                │   ├── Antak_Windows_PowerShell_Web_Shell.md
                │   └── Laudanum_Ready_Made_Web_Shells.md
                ├── Metasploit Framework (MSF) & Payloads.md
                └── Metasploit Framework (MSF) & Payloads/
                    ├── 01. Search & Discovery (searchsploit)/
                    │   ├── Search & Discovery (searchsploit).md
                    │   └── Searchsploit to Metasploit Workflow/
                    │       └── Searchsploit to Metasploit Workflow.md
                    ├── 02. Payload Generation (msfvenom)/
                    │   ├── Payload Generation (msfvenom).md
                    │   ├── 00. Introduction to MSFVenom/
                    │   │   └── Introduction to MSFVenom.md
                    │   ├── Encoders & Evasion/
                    │   │   └── Encoders & Evasion.md
                    │   └── Payload Types: Singles, Stagers, and Stages/
                    │       └── Payload Types: Singles, Stagers, and Stages.md
                    ├── 03. Framework Console (msfconsole)/
                    │   ├── Framework Console (msfconsole).md
                    │   ├── Database Management & Workspaces/
                    │   │   └── Database Management & Workspaces.md
                    │   ├── Importing & Writing Modules/
                    │   │   └── Importing & Writing Modules.md
                    │   ├── Module Management & Search/
                    │   │   └── Module Management & Search.md
                    │   ├── Plugins & Mixins/
                    │   │   └── Plugins & Mixins.md
                    │   └── Target Selection & OS Identification/
                    │       └── Target Selection & OS Identification.md
                    ├── 04. Session Management/
                    │   ├── Session Management.md
                    │   ├── 01. Session Handling & Job Control/
                    │   │   └── 01. Session Handling & Job Control.md
                    │   └── 02. Meterpreter Basics/
                    │       └── 02. Meterpreter Basics.md
                    └── 05. Pivoting & Lateral Movement/
                        ├── Pivoting & Lateral Movement.md
                        └── File & Tool Transfer & Credential Harvesting/
                            └── File & Tool Transfer & Credential Harvesting.md
```

## Compact Content Map

- `Information gathering`: DNS/domain recon + per-service enumeration playbooks.
- `Pre-Exploitation`: shells, file transfer, exploit repository, payload workflows.
- `Exploitation`: exploitation phase notes + Linux privesc + separate MSF track.
- `Post-Exploitation`: post-access actions and follow-on operations.
- `Shells & Payloads > Metasploit Framework (MSF) & Payloads`: deep MSF sub-curriculum (search, payloads, console, sessions, pivoting).

