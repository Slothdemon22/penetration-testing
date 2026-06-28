# DNS

> [!note] 🛰️ **dns**
> DNS enumeration notes.

> [!note] 🛰️ DNS (Domain Name System)
> - **Port:** 53/UDP (queries), 53/TCP (zone transfers, large responses)  
> - **Why it matters:** DNS leaks your **attack surface map** (hosts, environments, mail, internal naming)

> [!tip] 🧠 What it does / Why it matters
> **What it does:** Resolves hostnames to IPs (and supports mail + service discovery records).  
> **Why it matters:** AXFR and subdomain brute force can reveal internal hosts like `dev`, `vpn`, and `mail`.

## 🛰️ DNS Overview

**Port:** 53 (UDP for queries, TCP for zone transfers)

## Critical DNS Records

| Record | Function | Security significance |
| --- | --- | --- |
| **A / AAAA** | Maps name → IPv4/IPv6 | Identifies the IP of a specific host. |
| **MX** | Mail exchange | Points to mail servers (often a way into the network). |
| **NS** | Nameserver | Reveals other DNS servers that might be less secure. |
| **TXT** | Arbitrary text | SPF/DMARC, verifications, and sometimes leaks (tokens, clues). |
| **SOA** | Start of authority | Contains admin email (formatted with a dot) and zone serial number. |
| **PTR** | Reverse lookup (IP → name) | Helps identify what an IP “does” (role naming patterns). |
| **CNAME** | Alias | Can reveal dev/staging environments (example: `dev.target.com`). |

---

> [!info] 🛠️ DNS Enumeration Toolkit
> Start manual, then go for the big win: AXFR.

## 1) Basic Digging (Manual Queries)

| Command | Purpose |
| --- | --- |
| `dig ns [domain] @[IP]` | Find nameservers for the domain. |
| `dig any [domain] @[IP]` | Attempt to pull many common record types at once (may be restricted). |
| `dig txt [domain] @[IP]` | Look for info leaks in TXT records (SPF/DMARC, verifications, hints). |
| `dig -x [IP] @[IP]` | Reverse lookup for an IP address (PTR). |
| `dig CH TXT version.bind @[IP]` | Try to fingerprint BIND version (CHAOS query). |

---

> [!warning] 🏆 The “Holy Grail”: Zone Transfer (AXFR)
> If misconfigured, you can download the entire zone.

## 2) Zone Transfers (AXFR)

A zone transfer should only happen between master and slave DNS servers. If `allow-transfer` is too permissive, you get the **full host list**.
```bash
dig axfr [domain] @[DNS_IP]
```
- **Success:** you get every hostname and IP (often includes `internal`, `dev`, `vpn`).
- **Failure:** `Transfer failed` or `REFUSED`.

---

> [!note] 📄 Configuration reference (`named.conf`)
> BIND9 settings that commonly cause leaks.

## 📄 Configuration Reference (Bind9)

If you find a Bind server, check `/etc/bind/named.conf.local` for:
| Setting | Risk |
| --- | --- |
| `allow-query { any; };` | Anyone can ask this server about any domain it knows. |
| `allow-recursion { any; };` | Can be abused for amplification and may enable cache attacks. |
| `allow-transfer { any; };` | **Critical:** allows anyone to do AXFR (full zone dump). |

---

> [!tip] ⚡ Brute forcing & automation
> If AXFR fails, you must guess subdomains.

## ⚡ Brute Forcing & Automation

### 1) Bash One-liner (Fast & Dirty)

```bash
for sub in $(cat wordlist.txt); do
    dig ${sub}.[domain] @[IP] | grep -v ';\|SOA' | grep "IN" | tee -a found.txt
done
```

### 2) Using `Dnsenum`

```bash
dnsenum --dnsserver [IP] --enum -f /path/to/wordlist.txt [domain]
```
### 3) Using `Nslookup` (Interactive)

```bash
nslookup
> server [IP]
> set type=any
> [domain]
```

---

> [!tip] 🔍 Pro-tip for HTB labs
> Try AXFR early, then pivot based on what you learn.

## 🔍 Pro-Tips for HTB Labs

1. **Always try AXFR first.** It’s the fastest way to get full scope.

2. **Check for internal subdomains.** If you see `internal.inlanefreight.htb`, try:

   ```bash
   dig axfr internal.inlanefreight.htb @[IP]
   ```

3. **Read TXT records carefully.** They can leak API keys, provider hints, and verification strings.

