# Automated Recon (FinalRecon)

> [!info] 🤖 **Automated recon**
> Run a structured, all-in-one workflow to collect DNS/SSL/headers/crawl/subdomains/history quickly.

> [!tip] **Best time to run**
> After basic **scope** checks and a **rough** mental model of the target—so modules are not firing blindly.

---

## FinalRecon Overview

FinalRecon is a modular, Python-based “all-in-one” web reconnaissance tool. It follows a structured workflow, gathering everything from SSL details to historical crawl data.

---

## 1) Installation & Setup

```bash
# Clone the repository
git clone https://github.com/thewhiteh4t/FinalRecon.git

# Move into the directory
cd FinalRecon

# Install dependencies
pip3 install -r requirements.txt

# Make the script executable
chmod +x ./finalrecon.py
```

---

## 2) Essential Commands

| Feature    | Flag        | Description                                               |
| ---------- | ----------- | --------------------------------------------------------- |
| Full scan  | `--full`    | Runs all modules against the target (good initial recon). |
| Headers    | `--headers` | Server info, OS, technology stack hints.                  |
| WHOIS      | `--whois`   | Domain registration and ownership lookup.                 |
| SSL info   | `--sslinfo` | Certificate validity + issuer details.                    |
| Crawler    | `--crawl`   | Extract links/JS/images and check `robots.txt`.           |
| DNS        | `--dns`     | Queries many record types (incl. DMARC).                  |
| Subdomains | `--sub`     | Uses multiple sources/APIs to find subdomains.            |
| Directory  | `--dir`     | Bruteforce hidden files/folders using a wordlist.         |
| Wayback    | `--wayback` | Pull historical URLs (multi-year).                        |

---

## 3) Advanced Usage & Tuning

- **Specify target**: use `--url <URL>` for every command.
- **Custom wordlist**: use `-w <wordlist>` for directory searches.
- **Multi-threading**: use `-dt` (directory threads) or `-pt` (port scan threads).
- **API keys**: use `-k shodan@key` to enable deeper subdomain discovery.
- **Output**: exported to `~/.local/share/finalrecon/dumps/`.

---

## 4) Example Workflow

```bash
# Quick check of headers and owner
./finalrecon.py --url http://target.htb --headers --whois

# Deep dive into subdomains and history
./finalrecon.py --url http://target.htb --sub --wayback --dns

# "Set and forget" for CPTS labs
./finalrecon.py --url http://target.htb --full
```

