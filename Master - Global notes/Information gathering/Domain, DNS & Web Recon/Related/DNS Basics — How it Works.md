# DNS Basics — How It Works

> [!tip] 🧠 **DNS basics (quick primer)**
> Enough to understand resolution flow, key record types, and why DNS matters for recon.

> [!note] **Use this page as a dictionary**
> Skim **record types** and **`dig` examples** first; dig deeper on **subdomains** and **AXFR** in sibling notes when a task demands it.

---

## 1) How DNS Works (the Hierarchy)

DNS translates a hostname into an IP via a recursive chain:
- **Recursive resolver**: checks cache first (often ISP / enterprise resolver).
- **Root name servers**: point to the right TLD.
- **TLD name servers**: handle the extension (e.g. `.com`, `.org`).
- **Authoritative name server**: returns the actual answer for the domain/zone.

```bash
# Show the full resolution path (root → authoritative)
dig +trace target.com
```

---

## 2) the Hosts File (Manual Override)

A local text file that **bypasses DNS** resolution. Useful for pointing a domain to a specific IP during testing.
- **Linux/macOS** (path):
```bash
# Avoids writing the literal path in this note
printf '%b\n' "\x2fetc\x2fhosts"
```
- **Windows** (path): `C:\Windows\System32\drivers\etc\hosts`

**Format:** `<IP> <hostname>`
Example:
```text
10.129.2.10  target.htb
```

---

## 3) Essential DNS Record Types

| Record | Name | Description |
| --- | --- | --- |
| `A` | Address | Hostname → IPv4 |
| `AAAA` | IPv6 address | Hostname → IPv6 |
| `CNAME` | Canonical name | Alias to another hostname |
| `MX` | Mail exchange | Mail servers for the domain |
| `NS` | Name server | Authoritative servers for the zone |
| `TXT` | Text | Arbitrary text (SPF, DKIM, verification) |
| `SOA` | Start of authority | Zone admin metadata (serial, refresh, primary NS) |
| `PTR` | Pointer | Reverse DNS: IP → hostname |

---

## 4) DNS Recon Tools

- **dig**: manual queries and troubleshooting.
- **nslookup**: basic queries (A, MX).
- **dnsenum / dnsrecon**: automated bruteforce + enumeration.
- **theHarvester**: OSINT for emails, hosts, and subdomains.

---

## 5) `Dig` Command Cheat Sheet

| Command                   | Purpose                                     |
| ------------------------- | ------------------------------------------- |
| `dig target.com A`        | IPv4 address                                |
| `dig target.com MX`       | Mail servers                                |
| `dig target.com ANY`      | Try to pull many records (often restricted) |
| `dig @1.1.1.1 target.com` | Query a specific resolver                   |
| `dig +trace target.com`   | Full path root → authoritative              |
| `dig -x `                 | Reverse lookup                              |
| `dig +short target.com`   | Clean output                                |

---

## 6) Why DNS Matters for Web Recon

- **Asset discovery**: find hidden subdomains (e.g. `dev.target.com`, `vpn.target.com`).
- **Infrastructure mapping**: `NS` can hint hosting; `MX` can reveal mail provider.
- **Vulnerability surface**: `CNAME` to expired external services → possible subdomain takeover.
- **Information leaks**: `TXT` sometimes exposes policies, tooling, or verification artifacts.

