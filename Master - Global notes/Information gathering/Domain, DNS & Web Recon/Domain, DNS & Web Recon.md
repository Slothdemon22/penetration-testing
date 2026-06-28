# Domain, DNS & Web Recon

> [!info] 🔍 **Domain, DNS & Web Recon**
> Map ownership, registration history, and name-server infrastructure before deeper recon.

> [!abstract] **How to read this hub**
> Start with **WHOIS** for ownership signals, then **DNS** for where names actually resolve; use child pages for **records**, **subdomains**, **AXFR**, **vhosts**, **crawling**, and **bundled recon**.

---

## WHOIS Enumeration

### Quick Start

```bash
sudo apt update && sudo apt install whois -y
whois facebook.com
```

> [!tip] **Scope reminder**
> Replace `facebook.com` with your **authorized target domain** during an engagement.

### Analysis — Key Points

| Signal | What to look for |
| --- | --- |
| **Registration date** | Domains registered **very recently** (days) can be red flags for phishing; **older** names often look more established (context matters). |
| **Registrant** | Identifies the owner (e.g. a known company). **Privacy** or anonymous contact can be normal—or suspicious when combined with other signals. |
| **Name servers (NS)** | Large orgs often run **branded** NS (e.g. `A.NS.FACEBOOK.COM`). Malicious infra may use **reseller** or **bulletproof**-style hosting. |
| **Domain status** | Flags like `clientTransferProhibited` or `serverDeleteProhibited` mean the name is **locked** and harder to transfer or delete. |
| **Expiry date** | **Far-future** expiry can suggest long-term intent (not a hard rule by itself). |

---

## Use Case Scenarios

| Scenario | Indicators |
| --- | --- |
| **Phishing** | New registration, **hidden** registrant info, **suspicious** or unusual name servers. |
| **Malware / C2** | Anonymous email services, registrars in **high-abuse** jurisdictions, **weak** abuse policies. |
| **Threat intel** | **Clusters** of domains registered together, **shared** NS or infrastructure, similar **aliases** or TTPs. |

---

## DNS — Quick Orientation

> [!note] **WHOIS vs DNS**
> **WHOIS** tells you **who registered** the name; **DNS** tells you **where it points** (hosts, mail, TXT proofs).

**Record types to care about first:** `A` / `AAAA` (hosts), `MX` (mail), `TXT` (SPF, DKIM hints, verification), `NS` (delegation), `CNAME` (aliases).

**Example (read-only lookup):**
```bash
dig +short NS facebook.com
dig +short A facebook.com
```

> [!warning] **Authorization**
> Use the same commands only against **in-scope** targets.

---

## Related Notes

### DNS Basics — How It Works

A quick primer on DNS resolution flow, key record types, and why DNS matters for reconnaissance.
[Open DNS Basics — How It Works](<./Related/DNS Basics — How it Works.md>)

### Subdomain Enumeration

Techniques for active and passive subdomain discovery to identify staging, development, or legacy applications.
[Open Subdomain Enumeration](<./Related/Subdomain Enumeration.md>)

### Zone Transfers (AXFR) & Virtual Hosts (VHosts)

Explains how DNS zone transfer misconfigurations leak records and how virtual hosts route multiple sites on a single IP.
[Open Zone Transfers (AXFR) & Virtual Hosts (VHosts)](<./Related/Zone Transfers (AXFR) & Virtual Hosts (VHosts).md>)

### Web Content Discovery

Mapping a web application's structure at the HTTP layer to extract endpoints, assets, forms, and developer comments.
[Open Web Content Discovery](<./Related/Web Content Discovery.md>)

### Automated Recon (FinalRecon)

Running an all-in-one automated Python recon script to collect headers, WHOIS, SSL details, DNS records, and crawler data.
[Open Automated Recon (FinalRecon)](<./Related/Automated Recon (FinalRecon).md>)

