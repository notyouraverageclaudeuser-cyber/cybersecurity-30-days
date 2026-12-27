# Day 14 – Web Basics and the OWASP Top 10

**Date:** 2026-12-27
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Understand how a browser and a website talk to each other, learn the most common web security risks, and see what web attacks look like in server logs.

**Topics studied:**

- Parts of a URL
- HTTP requests, responses and methods
- Status codes
- Cookies and sessions
- Security headers
- The OWASP Top 10 (2025)
- Spotting web attacks in access logs

---

## 2. Parts of a URL

Example: `https://shop.example.com:443/products/search?item=laptop&page=2#reviews`

| Part | Value | Meaning |
|---|---|---|
| **Scheme** | `https` | The protocol to use |
| **Host** | `shop.example.com` | The server, found using DNS (Day 04) |
| **Port** | `443` | Usually hidden, because 443 is the default for HTTPS |
| **Path** | `/products/search` | The page or resource |
| **Query string** | `item=laptop&page=2` | Extra data sent to the server |
| **Fragment** | `reviews` | A place on the page. The browser doesn't send this to the server |

> Attackers often put their input in the **query string**, so it's one of the first places to look in a web log. Passwords should never go there, because URLs are saved in logs and browser history.

---

## 3. HTTP Requests and Responses

The browser sends a **request**, and the server sends back a **response**.

**A simple request:**

```text
GET /products?item=laptop HTTP/1.1
Host: shop.example.com
User-Agent: Mozilla/5.0
Cookie: session=<random value>
```

**A simple response:**

```text
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: session=<random value>; Secure; HttpOnly; SameSite=Lax

<html>...</html>
```

### Common methods

| Method | What it does | Example |
|---|---|---|
| **GET** | Asks for data | Open a page |
| **POST** | Sends data | Log in or submit a form |
| **PUT** | Replaces something | Update a whole profile |
| **PATCH** | Changes part of something | Change only an email address |
| **DELETE** | Removes something | Delete a comment |
| **HEAD** | Like GET, but only returns the headers | Check whether a page exists |

---

## 4. Status Codes

| Group | Meaning | Common examples |
|---|---|---|
| **2xx** | Success | `200` OK, `201` Created |
| **3xx** | Redirect | `301` Moved permanently, `302` Found (temporary) |
| **4xx** | Problem with the request | `400` Bad request, `401` Not logged in, `403` Not allowed, `404` Not found, `429` Too many requests |
| **5xx** | Problem on the server | `500` Internal server error, `503` Service unavailable |

**What patterns can mean in a log:**

| Pattern | Possible reason |
|---|---|
| Many `404`s from one IP address | Scanning for hidden pages |
| Many `401`s, then a `200` | Password guessing that may have worked |
| Several `403`s | Someone trying pages they aren't allowed to see |
| Sudden `500`s | A broken app, or strange input causing errors |

---

## 5. Cookies and Sessions

HTTP doesn't remember who I am between requests. After I log in, the website gives my browser a **session cookie**, and the browser sends it back with every request.

> A stolen session cookie can let an attacker in **without a password or an MFA code**, because the login has already happened.

| Cookie setting | What it does |
|---|---|
| **Secure** | Only sends the cookie over HTTPS |
| **HttpOnly** | Stops JavaScript from reading it, which limits cookie theft through XSS |
| **SameSite** | Limits when the cookie is sent from other websites, which helps against CSRF |

**CSRF (cross-site request forgery)** tricks a logged-in user's browser into sending a request the user didn't intend.

### Security headers

| Header | What it does |
|---|---|
| **Strict-Transport-Security (HSTS)** | Tells the browser to always use HTTPS for this site |
| **Content-Security-Policy (CSP)** | Controls where scripts and other content can load from |
| **X-Frame-Options** | Stops other sites from putting the page in a frame (clickjacking) |
| **X-Content-Type-Options** | Stops the browser from guessing file types |

---

## 6. The OWASP Top 10 (2025)

**OWASP** is a non-profit that helps people build safer software. Its **Top 10** is a list of the most important web application security risks.

| # | Risk | Simple meaning | Example |
|---|---|---|---|
| **A01** | Broken Access Control | Users can reach things they shouldn't | Changing `id=101` to `id=102` shows someone else's order |
| **A02** | Security Misconfiguration | Unsafe settings | Default passwords or an open admin page |
| **A03** | Software Supply Chain Failures | A problem in third-party code, tools or updates | Using a library with a known flaw or hidden malware |
| **A04** | Cryptographic Failures | Sensitive data isn't protected properly | Passwords stored with MD5 (Day 13) |
| **A05** | Injection | User input is treated as a command | SQL injection and XSS |
| **A06** | Insecure Design | The idea itself is unsafe, not just the code | A password reset that relies on easy questions |
| **A07** | Authentication Failures | Weak login or session handling | No limit on password guesses |
| **A08** | Software or Data Integrity Failures | Trusting code or data without checking it | Installing an update without checking its signature |
| **A09** | Security Logging and Alerting Failures | Attacks aren't recorded or noticed | Failed logins never create an alert |
| **A10** | Mishandling of Exceptional Conditions | Errors are handled badly | An error page that shows system details, or a check that lets people in when it fails |

> Older guides may still show the **2021** list, where the order and some names are different.

### Looking closer at SQL injection

A login page might build its database query by joining text together:

```sql
SELECT * FROM users WHERE name = '<user input>';
```

If someone types `' OR '1'='1`, the query becomes:

```sql
SELECT * FROM users WHERE name = '' OR '1'='1';
```

`'1'='1'` is always true, so the query returns every user. **Parameterised queries** fix this by keeping the input as data, so it never becomes part of the command.

---

## 7. Spotting Web Attacks in Logs

These log lines are **made up for practice** and use IP addresses reserved for documentation:

```text
203.0.113.10 - - [27/Dec/2026:10:01:12] "GET /products?id=5 HTTP/1.1" 200
203.0.113.25 - - [27/Dec/2026:10:02:40] "GET /products?id=5%27%20OR%20%271%27=%271 HTTP/1.1" 500
203.0.113.25 - - [27/Dec/2026:10:03:05] "GET /search?q=%3Cscript%3Ealert(1)%3C/script%3E HTTP/1.1" 200
198.51.100.7 - - [27/Dec/2026:10:04:19] "GET /download?file=../../../../etc/passwd HTTP/1.1" 403
198.51.100.7 - - [27/Dec/2026:10:04:20] "GET /.env HTTP/1.1" 404
```

| Clue | What it may be |
|---|---|
| `%27`, `OR '1'='1`, `UNION SELECT` | SQL injection |
| `%3Cscript%3E` or `<script>` | Cross-site scripting (XSS) |
| `../../` | **Path traversal**: trying to reach files outside the website's folder |
| `/.env`, `/.git/`, `/backup.zip` | Looking for exposed secrets or files |
| `;`, `&&` or `\|` followed by a system command | Command injection |

Attackers often **URL-encode** their input, so `%27` is `'`, `%20` is a space and `%3C` is `<`. Decoding it makes the attack easier to see.

> A `200` doesn't prove that an attack worked, and a `404` doesn't mean it can be ignored. The next step is to check what the server returned and what else that IP address did.

---

## 8. Why This Matters for a SOC Analyst

| Situation | What I'd check |
|---|---|
| **SQL injection alert** | The decoded request, the status code, the response size and any database errors |
| **Many failed logins on a website** | One account or many? Did any login succeed afterwards? |
| **Suspicious uploaded file** | Whether the web server started an unusual process, such as `w3wp.exe` starting `cmd.exe` |
| **WAF alert** | Whether the request was blocked or only logged |
| **Possible stolen session** | The same session used from a new country or browser |

A **WAF (Web Application Firewall)** checks web requests and can block common attacks, but it doesn't replace fixing the code.

---

## 9. Practical Activities

> Only test websites I own or have permission to test. These exercises just send normal requests, like a browser does. To practise real attacks safely, use a legal lab such as **PortSwigger Web Security Academy**, **OWASP Juice Shop** or **DVWA**.

**Exercise 1: see a website's response headers**

```powershell
curl.exe -s -I https://example.com
```

**Exercise 2: watch HTTP redirect to HTTPS**

```powershell
curl.exe -s -I http://github.com
```

**Exercise 3: get the status code of a page that doesn't exist**

```powershell
curl.exe -s -o NUL -w "%{http_code}\n" https://github.com/this-page-should-not-exist-soc-test/nope
```

**Exercise 4: look for security headers**

```powershell
curl.exe -s -I https://github.com | Select-String "^(strict-transport|content-security|x-frame|x-content-type)"
```

**Exercise 5: decode a suspicious request**

```powershell
[Uri]::UnescapeDataString("/products?id=5%27%20OR%20%271%27=%271")
```

**Exercise 6: look at cookies in the browser.** Press **F12**, then open **Application → Cookies** (Chrome, Edge or Brave) and find the Secure, HttpOnly and SameSite columns.

> Never share or screenshot cookie values. A session cookie can work like a password.

---

## 10. Practical Observations

> Results from running exercises 1 to 5 on my Windows PC on 2026-12-27. Exercise 6 is still to be filled in by me.

- Status code from `example.com`: `200 OK`.
- What happened with `http://github.com`: It returned `301 Moved Permanently` and pointed to `https://github.com/`.
- Status code for the page that doesn't exist: `404`.
- Security headers found on GitHub: All four: HSTS, CSP, X-Frame-Options and X-Content-Type-Options.
- The decoded request: `/products?id=5' OR '1'='1`, which is a SQL injection attempt.
- Cookie settings I saw in the browser (no values): _To be filled_

---

## 11. Knowledge Check

1. What's the difference between GET and POST?
   - _My answer:_ GET asks for data, while POST sends data, like a login form.
2. What's the difference between 401 and 403?
   - _My answer:_ 401 means I'm not logged in properly; 403 means I'm not allowed, even if the server knows who I am.
3. Why is a stolen session cookie dangerous?
   - _My answer:_ The attacker can use my logged-in session without needing my password or MFA code.
4. What does HttpOnly do?
   - _My answer:_ It stops JavaScript from reading the cookie.
5. What is the OWASP Top 10?
   - _My answer:_ A list of the most important security risks for web applications.
6. Which risk is number one in the 2025 list?
   - _My answer:_ Broken Access Control, where users can reach things they shouldn't.
7. How do you prevent SQL injection?
   - _My answer:_ Use parameterised queries, so user input is never run as a command.
8. What could `../../../../etc/passwd` in a web log mean?
   - _My answer:_ Someone may be trying path traversal to read files outside the website's folder.

---

## 12. What I Learned

1. Status codes tell a story, especially when I look at many requests from one IP address together.
2. Many web attacks come from the same mistake: trusting user input or not checking what a user is allowed to do.
3. URL-encoded attacks look confusing at first, but decoding them often makes them obvious.

---

## 13. Challenges Faced

_To be filled in: anything that was confusing about HTTP, cookies, the OWASP Top 10 or reading web logs._

---

## 14. Tomorrow's Goal

**Day 15 — Malware Basics and Phishing Analysis** _(suggested)_: malware types, how infections start, reading email headers, and checking suspicious links and files safely.
