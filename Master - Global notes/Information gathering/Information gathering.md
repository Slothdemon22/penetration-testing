# Information Gathering

> [!info] 🔎 **Information gathering**
> The recon phase: turn **domains, IPs, and open ports** into evidence-backed next steps. Work **name-led** (DNS/WHOIS/web) or **port-led** (service scripts and cheatsheets)—often both.

> [!abstract] **Two tracks**
> **Port-led:** follow **[[Master - Global notes/Information gathering/Services enumeration/Services enumeration|Services Enumeration]]** from `nmap` outward. **Name-led:** follow **[[Master - Global notes/Information gathering/Domain, DNS & Web Recon/Domain, DNS & Web Recon|Domain, DNS & Web Recon]]** when DNS/WHOIS shapes the attack surface.

---

## Purpose

Build a solid picture of the target: what resolves where, what ports talk, and which protocols deserve deeper manual or scripted checks.

---

## At a Glance

| Track | What you get | When to use it |
|---|---|---|
| **Services & ports** | Network primer, common-port triage, then **per‑protocol** cheatsheets (FTP through RDP/WinRM/WMI). | You have scan output (e.g. `nmap`) and need **high-signal next steps** per open port. |
| **Domain & web surface** | WHOIS/DNS, subdomains, AXFR, vhosts, crawling, and bundled recon (e.g. FinalRecon). | You start from a **domain/hostname** (or IPs tied to names) and need a broader **asset map**. |

---

## Suggested Workflow

1. **Anchor scope** — Know what you are allowed to hit (IPs, domains, wildcards) before noisy scans.
2. **Map basics** — Quick DNS/WHOIS + a structured port scan so services are real, not assumed.
3. **Branch** — Open **[[Master - Global notes/Information gathering/Services enumeration/Services enumeration|Services Enumeration]]** for port-led work; open **[[Master - Global notes/Information gathering/Domain, DNS & Web Recon/Domain, DNS & Web Recon|Domain, DNS & Web Recon]]** when names and DNS records drive the next pivot.
4. **Log proof** — Paste useful command output into the relevant child page so revision before labs/exam is frictionless.

---

## Topics in This Section

### Service Enumeration & Protocol Deep Dives

Start with the **ports + networking** primer, then use the **Services** index for protocol-specific tooling (`rpcclient`, `snmpwalk`, Impacket patterns, etc.).
[[Master - Global notes/Information gathering/Services enumeration/Services enumeration|Services Enumeration]]

### Domain, DNS & Web Recon

Chain **WHOIS → DNS records → subdomains**; try **AXFR** early when authorized; use **vhost** fuzzing and **crawl** tactics when HTTP is in scope. Automated **FinalRecon**-style passes can glue multiple steps together.
[[Master - Global notes/Information gathering/Domain, DNS & Web Recon/Domain, DNS & Web Recon|Domain, DNS & Web Recon]]

