# Directory & File Fuzzing (Ffuf)

> [!info] 🧪 **Active discovery**
> Ffuf brute-forces the server root to discover hidden items that crawling cannot find.

---

## 1. Scenario & Usage

* **When to use:** Use this immediately after passive crawling. If a directory or file isn't explicitly linked anywhere on the website, crawling won't find it.
* **Why Ffuf:** It is written in Go, exceptionally fast, and allows precise keyword injection via the `FUZZ` placeholder.

---

## 2. Command Playbook

### A. Standard Directory Fuzzing

> [!tip] **Directory brute-forcing**
> Brute-force the web root folder to find hidden directories.

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://<TARGET_IP>:<PORT>/FUZZ -c
```

### B. File & Extension Fuzzing

Look for specific file types (like configuration backups, setup files, or scripts) by appending extensions.

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://<TARGET_IP>:<PORT>/FUZZ -e .php,.txt,.html,.bak -c
```

### C. High-Speed / Aggressive Fuzzing

Use this during time-restricted environments (like labs or exams) to speed up results. Warning: Do not use this rate on production clients.

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://<TARGET_IP>:<PORT>/FUZZ -t 200 -c
```

---

## 3. Scenario: Recursive Fuzzing (Automated Depth Scanning)

### 📋 Scenario & Usage

> [!info] **Operational Flow**
> * **When to use:** Use this when a target has a deep, sprawling tree of nested subdirectories (e.g., `/assets/js/vendor/...`), and manually fuzzing each discovered folder piece by piece would take too long.
> * **How it works:** Ffuf scans the web root. If it hits a directory (e.g., `/forum`), it automatically queues up a brand-new fuzzing job targeting that subdirectory (`/forum/FUZZ`).

#### 🎛️ Critical Recursive Flags

| Flag | Purpose / Operation | Why It Matters |
| --- | --- | --- |
| `-recursion` | Dynamic cascade scanning | Instructs Ffuf to automatically trigger new fuzzing runs inside discovered directories. |
| `-recursion-depth <N>` | Depth ceiling | Caps nested jobs. Depth `1` scans the root and one subdirectory level down (e.g., `/dir/subdir`). |
| `-e <.ext>` | Site-wide extensions | Allows scanning for files and folders simultaneously; extension list (e.g., `.php`) runs concurrently. |
| `-v` | Verbose output | **Mandatory.** Prints full, expanded target URLs. Without `-v`, you cannot tell where a file is nested. |

### 🔧 Command Playbook

#### A. Standard Recursive Fuzzing (Depth 1)

> [!tip] **Standard recursion**
> Recursively map out the target up to one subdirectory deep while checking for native application extensions simultaneously.

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://<TARGET_IP>:<PORT>/FUZZ -recursion -recursion-depth 1 -e .php -v -c
```

#### B. Aggressive / Deep Tree Recursive Fuzzing (Depth 2+)

Use this only when you know the web app uses heavily nested content delivery strategies or framework roots. Warning: This will massively multiply the total request counts and duration.

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://<TARGET_IP>:<PORT>/FUZZ -recursion -recursion-depth 2 -e .php -t 100 -v -c
```

### 💡 CPTS Triage & Lab Notes

> [!warning] **Watch out for Resource Spikes**
> Recursive scans can scale exponentially. If you find a massive directory structure, do not run high recursion depths with huge thread counts (`-t 200`) against a fragile remote target or you might trigger an unintended Denial of Service (DoS) condition.

> [!tip] **Reading the Output**
> Keep an eye out for lines marked with `[INFO] Adding a new job to the queue:`. This informs you exactly which subdirectory paths Ffuf has prioritized for its follow-up deep scans.

---

## 4. Ffuf Basic Reference

| Flag | Purpose | Example Syntax / Notes |
| --- | --- | --- |
| `-w` | Wordlist path linked to a custom keyword. | `/path/to/wordlist.txt:FUZZ` |
| `-u` | Target URL with the injection placeholder. | `http://10.10.10.10/FUZZ` |
| `-e` | Comma-separated list of extensions to append. | `-e .php,.txt,.log` |
| `-t` | Concurrent threads (Default is 40). | `-t 100` |
| `-c` | Colorized terminal output for faster visual scanning. | Highly recommended. |

---

## 5. Advanced Filtering: Filters vs. Matchers

### 🎛️ Reference Matrix: Filters vs. Matchers

| Target Property | Filter Out Flag (Hide Noise) | Match Only Flag (Isolate Hits) | Usage Scenario |
| --- | --- | --- | --- |
| **HTTP Status Code** | `-fc <codes>` | `-mc <codes>` | Hide custom 403 alerts or match only unique 302 redirects. |
| **Response Size** | `-fs <sizes>` | `-ms <sizes>` | Crucial for VHosts. Drops default generic landing page responses. |
| **Word Count** | `-fw <words>` | `-mw <words>` | Use when response sizes fluctuate slightly but the exact text length remains static. |
| **Line Count** | `-fl <lines>` | `-ml <lines>` | Filter out template-driven framework errors by total layout line numbers. |
| **Regex Pattern** | `-fr <regex>` | `-mr <regex>` | Match or drop targets containing specific raw text strings (e.g., "SQL Error"). |

---

## 6. Troubleshooting & Triage

> [!warning] **Don't Guess Matchers**
> Never blindly guess a specific page size using `-ms` because you cannot predict what a valid hidden dashboard's code size will be. Always filter out the bad sizes (`-fs`) instead of matching in guessed sizes.

> [!tip] **Size 0 Verification**
> If your filter uncovers a path with a `Size: 0`, the web application layer processed the custom header cleanly but served an empty response. This verifies a different configuration container exists entirely. Always test directories beneath these specific structural hits.

> [!tip] **Every request returns status 200?**
> The server might have a custom "404 Page Not Found" that returns a 200 OK status code. Look at the Size column for those responses, cancel the scan, and re-run it adding `-fs <THAT_SIZE>`.

> [!warning] **No results at all?**
> Verify connectivity, ensure you specified the right port, and double-check if the application requires `https://` instead of `http://`.
