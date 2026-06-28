# Zone Transfers (AXFR) & Virtual Hosts

> [!warning] 📂 **AXFR + VHosts**
> Zone transfer misconfigs can leak full DNS zones; virtual hosts can hide sites behind the HTTP `Host` header.

> [!tip] **When to read this**
> Reach for **AXFR** when you have any **authoritative NS** to query; reach for **vhost** tricks when one IP serves many **Host**-routed sites.

---

## DNS Zone Transfers (AXFR)

A Zone Transfer is a mechanism intended for replicating DNS records between a Primary and Secondary name server. If misconfigured, it allows an attacker to dump the entire DNS database for a domain.

### 1) The Vulnerability
* **The “goldmine”**: A successful transfer reveals every record in the zone: subdomains (including hidden/dev), IP addresses, MX records, and sensitive TXT data.
* **Misconfiguration**: AXFR is allowed from any IP instead of only trusted secondary servers.

### 2) How to Exploit
```bash
# Syntax: dig axfr @<Authoritative_NS> <target_domain>
dig axfr @nsztm1.digi.ninja zonetransfer.me
```
* `@nsztm1...`: the name server you are querying
* `axfr`: request type for a full zone transfer

### 3) Remediation
* Restrict zone transfers to specific, trusted secondary servers.
* Use **TSIG** keys to authenticate transfer requests.

---

## 📂 Virtual Hosting (VHosts)

Virtual Hosting allows a single web server (Apache, Nginx, IIS) to host multiple websites on one IP address.

### 1) VHosts vs. Subdomains

> [!info] **Key Distinction**
> * **Subdomains**: Handled by DNS servers (DNS-level entries like `dev.example.com`). If there is no public DNS record, the connection fails instantly.
> * **Virtual Hosts (VHosts)**: Handled by the Web Server configuration (e.g., Apache/Nginx) using the HTTP `Host` header. VHosts can exist without a public DNS record. The IP addresses remain identical; the server routes your request to the correct folder based on the header.

### 2) Types of Virtual Hosting

| Type | Description |
| --- | --- |
| **Name-based** | Uses the Host header (most common). |
| **IP-based** | Each website gets a unique IP address. |
| **Port-based** | Sites separated by port numbers. |

---

## 3. Active VHost Fuzzing (Ffuf)

### 📋 Scenario & Usage
* **When to use:** Use this when a target uses a private/internal network environment (like HackTheBox or internal corporate scopes) where subdomains are **not** published in public DNS records.
* **How it works:** Instead of changing the URL address, the request hits a known static IP address or root domain, and Ffuf dynamically swaps the HTTP `Host` header using the `FUZZ` keyword.
* **The Baseline Catch:** Because every single request hits a live web server page (e.g., `academy.htb`), almost every guess will return a `200 OK` response. To find actual valid VHosts, you must analyze the initial output to spot the standard false-positive **response size** and filter it out.

---

### 🔧 Command Playbook

#### A. Identify the False-Positive Baseline
Run a small sample or a quick scan to see what size/word count every regular page returns by default. Standard non-existent VHosts often return a repetitive identical size (e.g., `Size: 900`).

#### B. Run the Filtered VHost Scan
Pass the baseline size to the `-fs` flag. This drops all the junk data and forces Ffuf to output only when a VHost returns a genuinely unique web page layout.

```bash
ffuf -w /opt/useful/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u http://<TARGET_IP_OR_DOMAIN>:<PORT>/ -H 'Host: FUZZ.<TARGET_DOMAIN>' -fs <BASELINE_SIZE> -c
```

#### C. Example Exam Execution
```bash
ffuf -w /opt/useful/seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u http://academy.htb:31337/ -H 'Host: FUZZ.academy.htb' -fs 900 -c
```

### 💡 CPTS Triage & Lab Notes

> [!warning] **Don't Guess Matchers**
> Never blindly guess a specific page size using `-ms` because you cannot predict what a valid hidden dashboard's code size will be. Always filter out the bad sizes (`-fs`) instead of matching in guessed sizes.

> [!tip] **Size 0 Verification**
> If your filter uncovers a path with a `Size: 0`, the web application layer processed the custom header cleanly but served an empty response. This verifies a different configuration container exists entirely. Always test directories beneath these specific structural hits.

* **Alternative Filters:** If response sizes vary slightly but the word count stays identical for false positives, swap `-fs <size>` with `-fw <word_count>` to clean up your terminal output.

---
