# Parameter & Value Fuzzing (Ffuf)

Web parameter and value fuzzing is the process of identifying unpublished query fields, debugging hooks, or administrative parameters, then brute-forcing valid values to extract internal data or flags.

---

## 1. Scenario & Usage

* **When to use:** Use this when you have found a functional hidden script or endpoint (e.g., `admin.php`), but accessing it manually returns an access denied message, a blank screen, or demands special input.
* **Objective:** Uncover unpublished query fields, debugging hooks (`?debug=1`), or administrative parameters (`?admin=true`), then brute-force valid values to extract internal data or flags.

---

## 2. GET Parameter Discovery

> [!tip] **GET Fuzzing**
> Injects inputs directly into the URL path following the `?` query boundary. Always perform a test scan first to locate the baseline response size, then filter it out with `-fs`.

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ -u http://admin.academy.htb:<PORT>/admin/admin.php?FUZZ=key -fs <BASELINE_SIZE> -c
```

---

## 3. POST Parameter Discovery

> [!info] **POST Fuzzing**
> Injects parameters inside the HTTP request body. 
> 
> **Note:** PHP applications strictly expect form metadata definitions. You must specify the HTTP method (`-X POST`) and pass the standard form `Content-Type` header.

```bash
ffuf -w /opt/useful/seclists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ -u http://admin.academy.htb:<PORT>/admin/admin.php -X POST -d 'FUZZ=key' -H 'Content-Type: application/x-www-form-urlencoded' -fs <BASELINE_SIZE> -c
```

---

## 4. Parameter Value Fuzzing

Run this after you successfully find a valid parameter name (e.g., you discovered the application accepts `id`). You now brute-force the actual data payload value.

### Step A: Generate Custom Sequential Wordlist (Bash)

```bash
# Generates numbers 1 through 1000 and outputs cleanly to a text file
for i in $(seq 1 1000); do echo $i >> ids.txt; done
```

### Step B: Execute the Value Brute-Force Scan

```bash
ffuf -w ids.txt:FUZZ -u http://admin.academy.htb:<PORT>/admin/admin.php -X POST -d 'id=FUZZ' -H 'Content-Type: application/x-www-form-urlencoded' -fs <BASELINE_SIZE> -c
```

---

## 5. Post-Fuzzing Interaction (Curl Verification)

When Ffuf identifies a working parameter and a valid value matching a unique response layout size, use `curl` from your terminal to cleanly display the data or capture the exam flag.

```bash
# Interacting with discovered POST parameters manually
curl http://admin.academy.htb:<PORT>/admin/admin.php -X POST -d 'id=<VALID_FUZZED_VALUE>' -H 'Content-Type: application/x-www-form-urlencoded'
```

---

## 6. CPTS Triage & Lab Notes

> [!tip] **GET vs POST**
> * **GET parameters** are visible within the server log URLs.
> * **POST data** resides strictly within the request payload data stream, making POST fuzzing essential for locating internal API fields or hidden backend administrative dashboards.

> [!warning] **Custom Wordlist Generation**
> Don't limit numerical arrays strictly to 1000. If an exam endpoint returns repetitive "Invalid" flags up to 1000, quickly scale your sequential array to `seq 1 5000` or shift strategies to a generic alphanumeric or username wordlist file.
