# Web Content Discovery

Content discovery is the process of mapping out all visible and hidden resources hosted on a web server. This file combines passive link analysis (Crawling/Spidering) with active brute-forcing (Directory Fuzzing).

---

## 1. Passive Discovery: Crawling & Spidering

### 📋 Scenario & Usage

* **When to use:** Run this first. It maps the web application by following existing links, parsing HTML tags, and reading files like `robots.txt` or `sitemap.xml`.
* **Advantage:** Completely quiet and highly unlikely to trigger security alerts or firewalls.

### 🛠️ Common Tools & Logic

* **Burp Suite Spider / Crawler:** Built-in tool to map endpoints visually.
* **OWASP ZAP:** Great open-source alternative for automated spidering.
* **Manual Inspection:** Always check `/robots.txt`, `/sitemap.xml`, and the browser Developer Tools (Network/Sources tabs) for hidden comments or developer paths.

---

## 2. Active Discovery: Directory & File Fuzzing (Ffuf)

### Directory & File Fuzzing (Ffuf)

Active brute-forcing using Ffuf to discover hidden directories, files, and backups that crawling cannot find.
[Open Directory & File Fuzzing (Ffuf)](<./Directory & File Fuzzing (Ffuf).md>)

### Page Fuzzing (Ffuf)

Identifying specific scripts, hidden application pathways, and backend files after an active directory has been discovered.
[Open Page Fuzzing (Ffuf)](<./Page Fuzzing (Ffuf).md>)

### Parameter & Value Fuzzing (Ffuf)

Identifying unpublished query fields, debugging hooks, administrative parameters, and brute-forcing their values.
[Open Parameter & Value Fuzzing (Ffuf)](<./Parameter & Value Fuzzing (Ffuf).md>)
