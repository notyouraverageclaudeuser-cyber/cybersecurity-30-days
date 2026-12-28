# Day 15 – Malware Basics and Phishing Analysis

**Date:** 2026-12-28
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Learn the main types of malware, how an infection usually starts, and how to check a suspicious email, link or file without putting my PC at risk.

**Topics studied:**

- Malware types
- How an infection happens, step by step
- Indicators of compromise (IOCs)
- Types of phishing and common warning signs
- Reading email headers: SPF, DKIM and DMARC
- Checking links and files safely
- Responding to a phishing report

---

## 2. Malware Types

**Malware** means "malicious software". One piece of malware can fit more than one type.

| Type | What it does |
|---|---|
| **Virus** | Attaches itself to files and spreads when they're opened |
| **Worm** | Spreads by itself across a network, often through an unpatched flaw |
| **Trojan** | Pretends to be something useful |
| **Ransomware** | Encrypts files and demands money, and often steals data first |
| **Spyware / keylogger** | Secretly watches the user or records what they type |
| **Infostealer** | Grabs saved passwords, session cookies and crypto wallets |
| **RAT (Remote Access Trojan)** | Gives an attacker remote control of the PC |
| **Loader / dropper** | Its job is to bring in other malware |
| **Rootkit** | Hides deep in the system to avoid being found |
| **Botnet malware** | Makes the PC part of a group controlled by an attacker |
| **Cryptominer** | Uses the PC's power to mine cryptocurrency |
| **Fileless malware** | Runs mostly in memory using built-in tools such as PowerShell |

> Infostealers link back to Day 14: a stolen session cookie can let an attacker in without a password or an MFA code.

---

## 3. How an Infection Usually Happens

| Step | What happens | What a SOC might see |
|---|---|---|
| 1. **Delivery** | A phishing email, fake download or infected USB drive arrives | An email gateway alert |
| 2. **Execution** | The user opens a file or runs a command | Word starting PowerShell (Event 4688 or Sysmon 1) |
| 3. **Persistence** | The malware makes sure it starts again | A new Run key, scheduled task or service (Days 10 and 11) |
| 4. **Command and control (C2)** | It contacts the attacker's server | Regular connections to an unknown domain |
| 5. **Action** | It steals data, spreads or encrypts files | Large uploads, or many files changed quickly |

**Common ways in:**

- Phishing emails with links or attachments
- Fake or cracked software
- Fake "prove you're human" pages that ask the user to paste a command into the Run box (known as **ClickFix**)
- Unpatched software that faces the internet
- Stolen passwords, especially for remote access

> A real CAPTCHA never asks anyone to press **Win + R** and paste a command.

---

## 4. Indicators of Compromise (IOCs)

An **IOC** is a clue that a system may have been attacked.

| Type | Example (made up) | How easily can an attacker change it? |
|---|---|---|
| **File hash** | A SHA-256 value | Very easily: changing one byte is enough |
| **IP address** | `203.0.113.50` | Easily |
| **Domain** | `login-update.example` | Fairly easily |
| **File name or path** | `invoice.pdf.exe` in `AppData` | Easily |
| **Behaviour** | Word starting PowerShell | Much harder |

This idea is called the **Pyramid of Pain**: the harder something is for attackers to change, the more useful it is to detect. That's why behaviour matters more than a list of hashes.

**Defanging** means changing a link so nobody can click it by accident:

| Original | Defanged |
|---|---|
| `http://bad.example/login` | `hxxp://bad[.]example/login` |
| `203.0.113.50` | `203[.]0[.]113[.]50` |

---

## 5. Phishing

| Type | Meaning |
|---|---|
| **Phishing** | Fake messages sent to many people |
| **Spear phishing** | Aimed at one person or team, using real details about them |
| **Whaling** | Aimed at senior people such as a CEO |
| **Smishing** | Phishing by SMS or a messaging app |
| **Vishing** | Phishing by phone call |
| **Quishing** | Phishing with a QR code |
| **BEC (Business Email Compromise)** | Pretending to be a boss or supplier to get money or data, often with no link or malware |

**Warning signs:**

- Pressure to act fast: "Your account closes today"
- The display name looks right, but the email address doesn't
- A lookalike domain, such as `paypa1` with the number 1
- A link that goes somewhere different from what the text says
- An unexpected attachment, invoice or QR code
- A request for a password, an MFA code or a payment change

> Good spelling doesn't mean an email is safe. Attackers can write perfect messages, including with AI tools.

---

## 6. Reading Email Headers

Headers show the technical details of an email. This one is **made up for practice**:

```text
Return-Path: <bounce@mailer.example.net>
Received: from mailer.example.net (203.0.113.50) by mx.example.com; Mon, 28 Dec 2026 09:14:02 +0000
Authentication-Results: mx.example.com;
    spf=pass smtp.mailfrom=mailer.example.net;
    dkim=none;
    dmarc=fail header.from=example.org
From: "IT Support" <support@example.org>
Reply-To: it-helpdesk@example.net
To: user@example.com
Subject: Urgent: your password expires today
```

| Header | What it tells me |
|---|---|
| **From** | The sender the user sees. It can be faked |
| **Return-Path** | Where bounced messages go |
| **Reply-To** | Where a reply goes. A different domain here is a warning sign |
| **Received** | The servers the email passed through. Read them from **bottom to top** |
| **Authentication-Results** | The SPF, DKIM and DMARC results |

### SPF, DKIM and DMARC

| Check | The question it answers |
|---|---|
| **SPF** | Is this server allowed to send email for the Return-Path domain? |
| **DKIM** | Is there a valid digital signature (Day 13), so the signed parts weren't changed? |
| **DMARC** | Does SPF or DKIM pass **and** match the From domain? If not, what should happen to the email? |

| DMARC policy | Meaning |
|---|---|
| `p=none` | Only monitor |
| `p=quarantine` | Treat it as suspicious, usually by sending it to spam |
| `p=reject` | Refuse it |

**What's wrong with the example?** SPF passes, but only for `mailer.example.net`. The From address says `example.org`, so the domains don't match and DMARC fails. The Reply-To goes to another domain, and the subject creates pressure.

> A pass doesn't prove an email is safe. An attacker can set up SPF, DKIM and DMARC for their own domain, or send from a real account they've hacked.

---

## 7. Checking Links and Files Safely

| Item | Safer way to check it |
|---|---|
| **Link** | Hover to see the real address, don't click, and look it up in a tool such as VirusTotal or urlscan.io |
| **File** | Get its SHA-256 hash and search for the hash first |
| **Unknown program** | Only run it in an isolated **sandbox**, never on my normal PC |
| **Sender** | Contact the person another way, not by replying to the email |

**Risky file types:** `.exe`, `.scr`, `.js`, `.vbs`, `.hta`, `.lnk`, `.iso`, `.bat`, `.ps1`, Office files with macros such as `.docm`, and password-protected `.zip` files.

**Read the domain from right to left.** In `https://microsoft.com.login.example.net/reset`, the real domain is `example.net`, not `microsoft.com`.

> Public scanning tools can make submissions visible to others. Never upload private files or links that contain personal details or login tokens.

### Static and dynamic analysis

| | Static analysis | Dynamic analysis |
|---|---|---|
| **Meaning** | Look at the file without running it | Run it in a sandbox and watch what it does |
| **Shows** | Hash, signature, text inside the file | Processes, network connections, changed files |
| **Weakness** | Malware can be packed or scrambled | Some malware notices the sandbox and stays quiet |

---

## 8. Why This Matters for a SOC Analyst

**A simple plan for a reported phishing email:**

1. **Look** at the sender, headers, links and attachments.
2. **Decide** if it's safe, spam or malicious.
3. **Scope** it: who else received it, who clicked, and who entered a password?
4. **Contain** it: remove the email from inboxes, and block the sender, domain or link.
5. **Recover**: reset passwords, end active sessions and check MFA settings for anyone affected.
6. **Record** the IOCs and what was done, and thank the person who reported it.

| If the user... | Priority |
|---|---|
| Only received the email | Low: remove it and block the sender |
| Clicked the link | Medium: check what the page did or downloaded |
| Entered a password | High: reset it and end all sessions quickly |
| Opened the attachment or ran a command | High: isolate the PC and investigate |

---

## 9. Practical Activities

> These exercises are safe and don't use real malware. I should never download live malware onto my normal PC.

**Exercise 1: check a domain's SPF and DMARC records**

```powershell
Resolve-DnsName google.com -Type TXT | Where-Object { $_.Strings -like "v=spf1*" } | Select-Object -ExpandProperty Strings
Resolve-DnsName _dmarc.google.com -Type TXT | Select-Object -ExpandProperty Strings
```

**Exercise 2: defang a link**

```powershell
"http://bad.example/login" -replace "^http", "hxxp" -replace "\.", "[.]"
```

**Exercise 3: find the real host in a tricky link**

```powershell
([Uri]"https://microsoft.com.login.example.net/reset").Host
```

**Exercise 4: decode an encoded PowerShell command without running it**

```powershell
$encoded = "VwByAGkAdABlAC0ATwB1AHQAcAB1AHQAIAAiAEgAZQBsAGwAbwAgAFMATwBDACIA"
[Text.Encoding]::Unicode.GetString([Convert]::FromBase64String($encoded))
```

PowerShell's `-enc` option uses **UTF-16** text, which is why this uses `Unicode` and not `UTF8` like Day 13.

**Exercise 5: check a file without opening it**

```powershell
Get-FileHash C:\Windows\System32\notepad.exe -Algorithm SHA256 | Select-Object Algorithm, Hash
(Get-AuthenticodeSignature C:\Windows\System32\notepad.exe).Status
```

**Exercise 6: look at a real email's headers.** In Gmail, open an email, then choose **More (⋮) → Show original** and find the SPF, DKIM and DMARC results.

> Email headers contain names, addresses and IP addresses, so I shouldn't paste them here.

---

## 10. Practical Observations

> Results from running exercises 1 to 5 on my Windows PC on 2026-12-28. Exercise 6 is still to be filled in by me.

- Google's SPF record ends with: `~all`, a "soft fail". Mail from servers that aren't on the list should be treated as suspicious.
- Google's DMARC policy: `p=reject`, the strictest option.
- The defanged link: `hxxp://bad[.]example/login`.
- The real host in the tricky link: `microsoft.com.login.example.net`, so it belongs to `example.net` and not Microsoft.
- What the encoded command says: `Write-Output "Hello SOC"`, which is harmless.
- Signature status of `notepad.exe`: Valid.
- SPF, DKIM and DMARC results from one of my own emails (pass or fail only): _To be filled_

---

## 11. Knowledge Check

1. What's the difference between a virus and a worm?
   - _My answer:_ A virus needs someone to open an infected file, while a worm spreads by itself.
2. What is a trojan?
   - _My answer:_ Malware that pretends to be something useful.
3. What is an IOC?
   - _My answer:_ A clue that a system may have been attacked, like a bad hash, IP address or domain.
4. Why do analysts defang links?
   - _My answer:_ So nobody clicks a dangerous link by accident.
5. What does DMARC add to SPF and DKIM?
   - _My answer:_ It checks that they match the From address and says what to do if they don't.
6. Does passing SPF, DKIM and DMARC mean an email is safe?
   - _My answer:_ No, an attacker can set them up for their own domain or use a hacked account.
7. What's the difference between static and dynamic analysis?
   - _My answer:_ Static looks at a file without running it; dynamic runs it in a sandbox and watches it.
8. A user typed their password into a phishing page. What should happen first?
   - _My answer:_ Reset the password and end all active sessions, then check for suspicious logins.

---

## 12. What I Learned

1. Most infections follow a pattern, so there are several chances to spot one before real damage is done.
2. The sender name in an email can be faked, so the headers and the real domain matter more.
3. Behaviour is a stronger clue than a file hash, because a hash is so easy to change.

---

## 13. Challenges Faced

_To be filled in: anything that was confusing about malware types, email headers, SPF, DKIM or DMARC._

---

## 14. Tomorrow's Goal

**Day 16 — SIEM Basics** _(suggested)_: what a SIEM does, how logs are collected, simple searches, alerts and false positives.
