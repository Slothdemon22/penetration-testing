# Subdomain Enumeration

> [!info] 🏗️ **Subdomain enumeration**
> Find high-value subdomains (dev/stage/admin/legacy) that often expose weaker security controls.

> [!abstract] **Why this page exists**
> Subdomains frequently host **staging**, **admin**, or **legacy** apps—often with weaker controls than the primary marketing site.

---

## 1. Why Subdomains Matter

Subdomains (e.g., `dev.example.com`) are extensions of a primary domain used to organize functions. They are high-value targets because they often host:
* **Development / staging:** Weaker security, test data, debug settings.
* **Hidden portals:** Admin panels or login pages not linked on the main site.
* **Legacy apps:** Forgotten software with known vulnerabilities.

---

## 2. Enumeration Approaches

| Method | Description | Pros / Cons |
| --- | --- | --- |
| **Active** | Directly query DNS (bruteforce / zone transfer attempts). | **Pro:** Can be comprehensive. <br>**Con:** Noisy / detectable. |
| **Passive** | Use 3rd-party sources (CT logs, search engines, OSINT). | **Pro:** Stealthy. <br>**Con:** May miss new/private subdomains. |

---

## 3. Subdomain Discovery Tools

* **dnsenum:** "All-in-one" (records, zone transfers, bruteforce).
* **ffuf / gobuster:** High-speed fuzzing (web and DNS use cases).
* **amass:** Advanced, integrates multiple data sources (active + passive).
* **assetfinder:** Lightweight, fast quick recon.

---

## 4. Active: dnsenum Spotlight

`dnsenum` is a Perl-based script that automates a DNS recon workflow.

### Key Features
* **Zone transfers:** Attempts AXFR on discovered name servers.
* **Search engine scraping:** Pulls subdomains from public search results.
* **Recursive bruteforcing:** If it finds `sub.target.com`, it can automatically try `dev.sub.target.com`.

### Common Command
```bash
# Wordlist path (SecLists)
WORDLIST="$(printf '%b' '\x2fusr\x2fshare\x2fseclists\x2fDiscovery\x2fDNS\x2fsubdomains-top1million-20000.txt')"

dnsenum --enum inlanefreight.com -f "$WORDLIST" -r
```
* `--enum`: Standard enumeration settings.
* `-f`: Wordlist file.
* `-r`: Recursion (sub-subdomains).

---

## 5. Active: Subdomain Fuzzing (Ffuf)

### 📋 Scenario & Usage

> [!info] **Operational Scope**
> * **When to use:** Use this to map out a company's public footprint by discovering external subdomains (e.g., `support.target.com`, `blog.target.com`) that point to distinct internet-facing web assets.
> * **How it works:** Ffuf replaces the `FUZZ` prefix keyword in the URL with words from a dedicated DNS discovery wordlist.
> * **The Limit:** This technique only finds subdomains with **publicly resolvable DNS records**. If a target is internal or private (like many HackTheBox environments such as `academy.htb`), this standard scan will return thousands of errors because your local machine cannot resolve those domain names without local entries in `/etc/hosts`.

### 🔧 Command Playbook

#### A. Standard Public Subdomain Scan
> [!tip] **Public subdomain mapping**
> Run this against live, production internet targets to map out external applications using SecLists DNS assets.

```bash
ffuf -w /opt/useful/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u https://FUZZ.<TARGET_DOMAIN>/ -c
```

### 💡 CPTS Exam & Lab Triage

> [!warning] **Getting 100% Errors / No Hits?**
> If you run this on a lab target and get absolute silence or thousands of connection errors, it means the subdomains are private/internal.
> 
> **The Fix:** Do not keep wasting time fuzzing via the URL path here. Instead, immediately switch strategies to **Virtual Host (VHost) Fuzzing** (which targets the HTTP `Host` header instead of the DNS server).

---

