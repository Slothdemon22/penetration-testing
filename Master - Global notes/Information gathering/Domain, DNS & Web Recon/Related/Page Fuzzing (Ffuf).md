# Page Fuzzing (Ffuf)

Page fuzzing is the process of identifying specific scripts, hidden application pathways, or backend files (`.php`, `.aspx`, `.html`) after an active directory has been discovered.

---

## 1. Step 1: Identifying the Server Stack (Extension Fuzzing)

### 📋 Scenario & Usage

* **When to use:** Use this when you have found a valid directory (e.g., `/blog`), but it returns an empty or plain page. Before you can search for files, you must figure out the language the application is written in.
* **The Trick:** Brute-force common web extensions against a baseline global file like `index`. 
* **Note:** The `web-extensions.txt` wordlist naturally contains the leading dot (`.`), so do not add a period before the `FUZZ` keyword in your target URL.

### 🔧 Command Playbook

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/web-extensions.txt:FUZZ -u http://<TARGET_IP>:<PORT>/blog/indexFUZZ -c
```

### 🔍 Results Analysis

| Status / Indicator | Result Meaning |
| --- | --- |
| **Status 200 OK** | Confirms the exact extension to target (e.g., `index.php`). |
| **Status 403 Forbidden** | If a tech stack like `.phps` or `.config` returns a 403, it still proves that technology environment is actively running on the backend. |

---

## 2. Step 2: Brute-Forcing Scripts (Page Fuzzing)

### 📋 Scenario & Usage

* **When to use:** Run this once you have verified the backend language extension (e.g., `.php`) from Step 1. This scan attempts to guess hidden administration utilities, diagnostic tools, or functional scripts within that folder.

### 🔧 Command Playbook

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://<TARGET_IP>:<PORT>/blog/FUZZ.php -c
```

---

## 3. Advanced: Dual-Injected Combo Fuzzing

### 📋 Scenario & Usage

* **When to use:** Use this if you want to bypass Step 1 and Step 2 entirely. This technique uses two separate wordlists simultaneously to guess both the filename and the extension dynamically in a single scan.

### 🔧 Command Playbook

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/directory-list-2.3-small.txt:DIR -w /opt/useful/seclists/Discovery/Web-Content/web-extensions.txt:EXT -u http://<TARGET_IP>:<PORT>/DIR_EXT -c
```

---

## 4. Scenario: Recursive Fuzzing (Automated Depth Scanning)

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

## 6. CPTS Exam Execution & Triage Tips

> [!warning] **Don't Guess Matchers**
> Never blindly guess a specific page size using `-ms` because you cannot predict what a valid hidden dashboard's code size will be. Always filter out the bad sizes (`-fs`) instead of matching in guessed sizes.

> [!tip] **Size 0 Triage & Verification**
> * If `ffuf` discovers a file that returns a Status 200 but has a `Size: 0`, the script exists but output nothing to the screen. Prioritize files that return a non-zero size first, as they contain actionable code, text, or application interfaces.
> * If your filter uncovers a path with a `Size: 0`, the web application layer processed the custom header cleanly but served an empty response. This verifies a different configuration container exists entirely. Always test directories beneath these specific structural hits.

> [!warning] **Watch out for Resource Spikes**
> Recursive scans can scale exponentially. If you find a massive directory structure, do not run high recursion depths with huge thread counts (`-t 200`) against a fragile remote target or you might trigger an unintended Denial of Service (DoS) condition.

> [!tip] **Reading Recursive Output**
> Keep an eye out for lines marked with `[INFO] Adding a new job to the queue:`. This informs you exactly which subdirectory paths Ffuf has prioritized for its follow-up deep scans.

> [!warning] **Clean the Noise**
> If the server routes bad file requests back to an index page or a custom error page (resulting in thousands of fake 200 OK hits), observe the constant size or word count of those bad responses, press `Ctrl+C`, and append the filter flag:
> ```bash
> # Filter by response size
> -fs <SIZE_NUMBER>
> 
> # Filter by response word count
> -fw <WORD_COUNT>
> ```
