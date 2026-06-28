# Master / Global Notes

> [!tip] 🧠 **Master index**
> Jump hub for all CPTS notes. Each section below matches a phase of an engagement: map the target, prepare access and transfer tooling, then execute and escalate.

> [!info] **Fast path**
> In a hurry? Open **Information gathering** with scan output in hand; open **Pre-Exploitation** when you need shells or file movement; open **Exploitation** when you are escalating or automating with MSF.

---

## Purpose

Use this page when you are mid‑lab or revising: pick the phase you are in, open the section, then follow the linked subpages for commands and checklists.

---

## What Each Section Covers

| Section | Focus |
|---|---|
| **Enumeration (Information gathering)** | DNS/domain recon, service footprinting, and per‑protocol enumeration. |
| **Pre-Exploitation** | Shell choice (bind/reverse), stabilizing sessions, and moving files in/out of targets. |
| **Exploitation** | Privilege escalation (e.g. Linux), framework workflow (Metasploit), and module‑specific notes. |
| **Post-Exploitation** | Context validation, credential opportunities, pivot planning, and evidence collection after foothold. |

---

## Sections

Each block below is a **phase hub**: read the blurb, then open the subpage for drills and copy‑paste commands.

### 🔎 Enumeration (Information Gathering)

DNS, WHOIS, port-led **service enumeration**, and web-style recon. Start here when you are **mapping assets and services** before picking an exploit.
[[Master - Global notes/Information gathering/Information gathering|Information Gathering]]

### 🧩 Pre-Exploitation

Shell choice (bind/reverse), listeners, **TTY / stabilization**, and **file transfer** paths on Windows and Linux. Use when you need a **working channel** or to move tools and loot cleanly.
[[Master - Global notes/Pre-Exploitation/Pre-Exploitation|Pre-Exploitation]]

### 🧨 Exploitation

**Execution and escalation**: Linux privesc patterns, Metasploit workflow, and focused module notes (e.g. SMB). Open when you are **weaponizing** a finding or pushing **privilege**.
[[Master - Global notes/Exploitation/Exploitation|Exploitation]]

### 🧱 Post-Exploitation

Use after initial access to organize **what you have**, **what you can escalate**, and **what evidence to collect** for reporting. This is your bridge between foothold and impact documentation.
[[Master - Global notes/Post-Exploitation/Post-Exploitation|Post-Exploitation]]

