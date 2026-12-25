# Day 12 – Security Fundamentals

**Date:** 2026-12-25
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Learn the core ideas behind almost every security decision: what we're protecting, how we control access, why one defence is never enough, and how common attacks work.

**Topics studied:**

- The CIA triad: confidentiality, integrity and availability
- Threat, vulnerability, risk and control
- Defence in depth
- Least privilege, separation of duties and zero trust
- AAA: authentication, authorisation and accounting
- Multi-factor authentication (MFA)
- Common attack types and how to defend against them

---

## 2. The CIA Triad

The **CIA triad** describes the three goals of security. Every attack breaks at least one of them.

| Goal | Meaning | How it's protected | How it's broken |
|---|---|---|---|
| **Confidentiality** | Only the right people can see the data | Encryption, access control, MFA | A data leak, stolen passwords, sniffed HTTP traffic |
| **Integrity** | Data is accurate and hasn't been secretly changed | Hashing, digital signatures, file permissions | A changed bank record, a tampered download |
| **Availability** | Systems and data work when they're needed | Backups, spare systems, DDoS protection | A DDoS attack, ransomware, a failed disk |

**Example: an online bank**

- Only I can see my balance → **confidentiality**
- The balance shown is correct → **integrity**
- I can log in whenever I need to → **availability**

> The three goals can pull against each other. Very strict security can make a system harder to use, so good security is about balance.

---

## 3. Threat, Vulnerability, Risk and Control

| Term | Meaning | House example | IT example |
|---|---|---|---|
| **Asset** | Something worth protecting | The things in my house | A customer database |
| **Threat** | Something that could cause harm | A burglar | A ransomware group |
| **Vulnerability** | A weakness | An unlocked window | An unpatched server |
| **Risk** | How likely harm is, and how bad it would be | The chance of being burgled and what I'd lose | The chance of the server being hacked and the damage it would cause |
| **Control** | Something that lowers the risk | A window lock | Installing the patch |

A simple way to think about it: **Risk = Likelihood × Impact**

### Four ways to handle a risk

| Option | Meaning | Example |
|---|---|---|
| **Mitigate** | Reduce it | Install the patch |
| **Transfer** | Share the cost with someone else | Buy cyber insurance |
| **Avoid** | Stop doing the risky thing | Switch off the old server |
| **Accept** | Live with it, and write the decision down | Keep a low-risk test machine as it is |

---

## 4. Defence in Depth

**Defence in depth** means using several layers of protection, so that if one fails, another can still stop or spot the attack.

| Layer | Example controls |
|---|---|
| **People** | Security awareness training, reporting suspicious emails |
| **Physical** | Locked server rooms, ID badges, cameras |
| **Network** | Firewalls, network segmentation, IDS/IPS |
| **Endpoint** | Antivirus/EDR, patching, disk encryption |
| **Application** | Input checking, secure coding, WAF |
| **Data** | Encryption, access control, backups |
| **Monitoring** | Logs, SIEM alerts and the SOC team |

**Example: a phishing email**

1. The email filter misses it.
2. The user clicks the link and types in their password.
3. **MFA** stops the attacker from logging in with it.
4. The failed logon creates an alert, and the SOC resets the password.

### Types of controls

| Type | What it does | Example |
|---|---|---|
| **Preventive** | Stops something before it happens | Firewall rule, MFA |
| **Detective** | Spots something happening | SIEM alert, IDS |
| **Corrective** | Fixes the damage afterwards | Restoring a backup |
| **Deterrent** | Discourages people from trying | Warning banner, visible camera |

A SOC works mostly with **detective** controls, then helps start the **corrective** ones.

---

## 5. Access Principles

| Principle | Meaning | Example |
|---|---|---|
| **Least privilege** | Give only the access that's needed, and no more | A standard account for daily work, and admin rights only when required |
| **Need to know** | Only see the information the job requires | HR can see salaries, but other teams can't |
| **Separation of duties** | One person can't do a whole sensitive task alone | One person requests a payment and another approves it |
| **Zero trust** | "Never trust, always verify", even inside the network | Checking the user and the device on every request |

This links back to earlier days: `sudo` on Linux (Day 08) and UAC on Windows (Day 10) both support least privilege.

---

## 6. AAA: Authentication, Authorisation and Accounting

| Part | The question it answers | Example |
|---|---|---|
| **Authentication** | Who are you? | Password, fingerprint, security key |
| **Authorisation** | What are you allowed to do? | File permissions, group membership |
| **Accounting** | What did you do? | Logs such as Event ID 4624 or `/var/log/auth.log` |

**Identification** comes first: I *claim* to be someone by typing a username, and authentication *proves* it.

### Authentication factors

| Factor | Examples |
|---|---|
| Something you **know** | Password, PIN |
| Something you **have** | Phone app, security key, smart card |
| Something you **are** | Fingerprint, face |

**MFA** means using **two or more different types** of factor. A password plus a PIN isn't really MFA, because both are things you *know*.

> Not all MFA is equally strong. SMS codes can be stolen through SIM swapping, and people can be tricked into approving a push message. Security keys and passkeys resist phishing much better.

---

## 7. Common Attack Types

| Attack | How it works | Mainly affects | Main defences |
|---|---|---|---|
| **Phishing** | A fake message tricks someone into clicking or sharing details | Confidentiality | Training, email filtering, MFA |
| **Malware** | Harmful software such as trojans, worms and spyware | All three | EDR, patching, blocking unknown apps |
| **Ransomware** | Encrypts files and demands money, and often steals data too | Availability, confidentiality | Offline backups, patching, segmentation |
| **Brute force / password spraying** | Guessing passwords, as seen in Day 11 | Confidentiality | MFA, lockout rules, strong passwords |
| **Credential stuffing** | Trying leaked passwords on other websites | Confidentiality | A different password for every site, MFA |
| **DoS / DDoS** | Floods a service until it can't respond | Availability | DDoS protection, rate limiting |
| **Man-in-the-middle** | Secretly sits between two sides, e.g. with ARP poisoning (Day 04) | Confidentiality, integrity | TLS/HTTPS, VPN, Dynamic ARP Inspection |
| **SQL injection** | Puts database commands into an input box | Confidentiality, integrity | Parameterised queries, input checking |
| **Cross-site scripting (XSS)** | Makes a website run an attacker's script in a visitor's browser | Confidentiality, integrity | Output encoding, Content Security Policy |
| **Zero-day exploit** | Uses a flaw before a fix is available | Any | Defence in depth, monitoring, fast patching |
| **Insider threat** | Someone with real access misuses it or makes a mistake | Any | Least privilege, separation of duties, logging |
| **Supply chain attack** | Attacks a trusted supplier or software update | Any | Checking suppliers, verifying signatures, monitoring |

---

## 8. Why This Matters for a SOC Analyst

| Idea | How it helps with a real alert |
|---|---|
| **CIA triad** | Shows what is at stake: is data being stolen, changed or made unavailable? |
| **Risk** | Helps decide what to handle first. An attack on a key server matters more than one on an empty test PC |
| **Defence in depth** | If one control failed, I can check what the other layers saw |
| **Least privilege** | Tells me how much an attacker could do with a stolen account |
| **Accounting** | Without logs, there's nothing to investigate |

---

## 9. Practical Activities

**Exercise 1: sort these incidents into the CIA triad.** Decide first, then check the answers in the Knowledge Check section.

1. A laptop with unencrypted customer data is stolen.
2. An attacker changes the prices on an online shop.
3. A website goes offline because of a traffic flood.
4. Ransomware encrypts a hospital's files after copying them.
5. Someone reads private emails using a stolen password.

**Exercise 2: see integrity in action with hashing.**

```powershell
Set-Content "$env:TEMP\hash-test.txt" "Hello SOC"
Get-FileHash "$env:TEMP\hash-test.txt" -Algorithm SHA256
Set-Content "$env:TEMP\hash-test.txt" "Hello SOC!"
Get-FileHash "$env:TEMP\hash-test.txt" -Algorithm SHA256
Remove-Item "$env:TEMP\hash-test.txt"
```

Only one character changes, but the two hashes should look completely different.

**Exercise 3: check some of the defence layers on my PC** (these commands only read information):

```powershell
Get-MpComputerStatus | Select-Object AntivirusEnabled, RealTimeProtectionEnabled, AntivirusSignatureAge
Get-NetFirewallProfile | Select-Object Name, Enabled
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 3 HotFixID, InstalledOn
```

---

## 10. Practical Observations

> Command results are from my Windows PC on 2026-12-25. The remaining fields are still to be filled in by me.

- How many of the 5 incidents I sorted correctly: _To be filled_
- Did the SHA-256 hash change after adding one character? Yes, completely. It went from `FE3F5A2D...` to `B8331E9F...` just by adding `!`.
- Is real-time protection turned on? Yes, Microsoft Defender's real-time protection is on.
- Which firewall profiles are enabled: All three: Domain, Private and Public.
- An account where I use MFA (type of service only): _To be filled_
- One place I could apply least privilege: _To be filled_

> If I find a weakness on my own PC, I should fix it before writing about it in a public repo.

---

## 11. Knowledge Check

1. What does the CIA triad stand for?
   - _My answer:_ Confidentiality, integrity and availability.
2. What's the difference between a threat and a vulnerability?
   - _My answer:_ A threat is what could cause harm; a vulnerability is the weakness it could use.
3. What is defence in depth?
   - _My answer:_ Using several layers of security, so one failure doesn't mean game over.
4. What does least privilege mean?
   - _My answer:_ Only giving people the access they need to do their job.
5. What's the difference between authentication and authorisation?
   - _My answer:_ Authentication proves who I am; authorisation decides what I'm allowed to do.
6. Is a password plus a PIN real MFA?
   - _My answer:_ No, because both are things I know. MFA needs two different types.
7. Which part of the CIA triad does a DDoS attack hit?
   - _My answer:_ Availability, because people can't use the service.
8. What are the answers to Exercise 1?
   - _My answer:_ 1 is confidentiality, 2 is integrity, 3 is availability, 4 is availability and confidentiality, and 5 is confidentiality.

---

## 12. What I Learned

1. The CIA triad is a quick way to explain what an attack actually damages.
2. No single control is perfect, so layers like MFA, patching, backups and monitoring need to back each other up.
3. AAA ties a lot together: prove who you are, get only the access you need, and leave a log of what you did.

---

## 13. Challenges Faced

_To be filled in: anything that was confusing about the CIA triad, risk, AAA or the attack types._

---

## 14. Tomorrow's Goal

**Day 13 — Cryptography Basics** _(suggested)_: hashing vs encryption, symmetric and asymmetric keys, digital signatures, certificates and TLS.
