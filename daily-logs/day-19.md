# Day 19 – Vulnerability Management

**Date:** 2027-01-01
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Learn how security teams find weaknesses, decide which ones to fix first, and check that the fix really worked.

**Topics studied:**

- CVE, CWE and the NVD
- CVSS scores and what they don't tell me
- EPSS and the CISA KEV list
- The vulnerability management cycle
- Types of vulnerability scans
- Choosing what to patch first
- What to do when something can't be patched

---

## 2. Key Terms

| Term | Meaning | Example |
|---|---|---|
| **Vulnerability** | A weakness that could be used in an attack | A flaw in a web server |
| **Exploit** | Code or a method that uses the weakness | A script that attacks the flaw |
| **Patch** | An update that fixes it | A Windows security update |
| **CVE** | A unique ID for one publicly known vulnerability | `CVE-2021-44228` |
| **CWE** | The type of mistake behind it | `CWE-79`, cross-site scripting |
| **NVD** | The US National Vulnerability Database, which adds details to CVEs | Scores and affected versions |
| **Zero-day** | A flaw that is known or used before a fix is available | No patch exists yet |

**Reading a CVE ID:** `CVE-2021-44228` has a year and a number. The year shows when the ID was reserved or made public, not always when the flaw was created.

> Not every weakness has a CVE. A default password or an open file share is a **misconfiguration**, but it can be just as dangerous.

---

## 3. CVSS: How Severe Is It?

**CVSS** (Common Vulnerability Scoring System) gives a score from 0 to 10. The newest version is **4.0**, but many tools and databases still show **3.1**.

| Score | Severity |
|---|---|
| 0.0 | None |
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

**Example:** Log4Shell (`CVE-2021-44228`) scores **10.0** with this CVSS 3.1 vector:

`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H`

| Part | Meaning | Value here |
|---|---|---|
| **AV** | Attack vector | **N**etwork: can be attacked remotely |
| **AC** | Attack complexity | **L**ow: easy to do |
| **PR** | Privileges required | **N**one: no account needed |
| **UI** | User interaction | **N**one: nobody has to click anything |
| **S** | Scope | **C**hanged: it can affect more than the vulnerable part |
| **C / I / A** | Impact on confidentiality, integrity and availability (Day 12) | **H**igh for all three |

> **Severity is not the same as risk.** The CVSS base score doesn't know whether my server faces the internet, holds important data or is even switched on.

---

## 4. CVSS, EPSS and KEV

| Source | Question it answers | Who runs it |
|---|---|---|
| **CVSS** | How bad could it be? | FIRST |
| **EPSS** | How likely is it to be exploited in the next 30 days? (0 to 1) | FIRST |
| **KEV** | Has it already been exploited in real attacks? | CISA (US government) |

**KEV** stands for **Known Exploited Vulnerabilities**. If something is on this list, attackers have used it, so it should usually be near the top of the queue.

A vulnerability with a score of 7.5 that attackers are using today can be more urgent than one with 9.8 that nobody has exploited.

---

## 5. The Vulnerability Management Cycle

| Step | What happens |
|---|---|
| 1. **Discover** | List all devices and software. We can't protect what we don't know about |
| 2. **Scan** | Look for known weaknesses |
| 3. **Prioritise** | Decide what matters most |
| 4. **Fix** | Patch, change a setting, or reduce the risk another way |
| 5. **Verify** | Scan again to check that the fix worked |
| 6. **Report** | Show progress, and repeat the cycle |

This never really ends, because new vulnerabilities are published every day.

### Types of scans

| Type | How it works | Good to know |
|---|---|---|
| **Unauthenticated** | Looks from the outside without logging in | Shows what an attacker might see |
| **Authenticated** | Logs in and checks installed software | Finds much more |
| **Agent-based** | Software on each device reports back | Good for laptops that move around |
| **External** | Scans from the internet | Checks public systems |
| **Internal** | Scans from inside the network | Shows what an attacker could reach after getting in |

**Examples:** Nessus, Qualys, Rapid7 InsightVM, Microsoft Defender Vulnerability Management and the open-source Greenbone/OpenVAS.

**Vulnerability scan vs penetration test:** a scan is mostly automatic and lists possible weaknesses. A penetration test uses people who try to exploit them, with permission.

> Scanners make mistakes, so important results should be checked. I should only scan systems I own or have written permission to scan.

---

## 6. Deciding What to Fix First

**Questions to ask:**

1. Is it being exploited right now?
2. Can it be reached from the internet?
3. How important is the system?
4. How bad would it be if the attack worked?
5. Is something already reducing the risk, such as a WAF or network rule?

**Example deadlines** (every company sets its own):

| Priority | Example | Fix within |
|---|---|---|
| **P1** | On the KEV list and reachable from the internet | 2 days |
| **P2** | On the KEV list, or Critical on an important system | 7 days |
| **P3** | High severity on an internal system | 30 days |
| **P4** | Medium or Low | 90 days |

### If it can't be patched yet

| Option | Example |
|---|---|
| **Turn off the feature** | Disable the vulnerable service |
| **Limit access** | Only allow it from certain IP addresses |
| **Add protection** | A WAF rule or extra monitoring |
| **Separate it** | Move an old system to its own network |
| **Accept the risk** | Written down, approved by the right person, with a review date |

These are called **compensating controls**. They lower the risk, but the weakness is still there.

**Safe patching:** test first, have a backup, plan how to undo it, patch in small groups, then verify.

---

## 7. Example: Log4Shell

In December 2021, a serious flaw was found in **Log4j**, a logging library used by many Java applications.

| Lesson | Why |
|---|---|
| **Know what's inside your software** | Many companies didn't know they were using Log4j, because it was hidden inside other products |
| **An SBOM helps** | A Software Bill of Materials lists the parts inside a program, like ingredients on food |
| **One update may not be enough** | More fixes followed after the first patch |
| **Patching doesn't remove an attacker** | If someone got in before the patch, they may still be there |

It's also a good example of OWASP **A03: Software Supply Chain Failures** (Day 14).

---

## 8. Why This Matters for a SOC Analyst

| Situation | How vulnerability data helps |
|---|---|
| **An exploit alert** | If the target isn't vulnerable, it may be less urgent. If it is, I should escalate quickly |
| **A new critical CVE** | Check which systems have it, and search the logs for attempts |
| **A system that can't be patched** | Add extra monitoring for it |
| **After an incident** | Helps find how the attacker got in |
| **After patching** | Look for signs of an attack from before the patch |

---

## 9. Practical Activities

These exercises only read public information or use **made-up findings**. They don't scan anything.

**Exercise 1: check whether Log4Shell is on the KEV list**

```powershell
$kev = curl.exe -s -L https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json | ConvertFrom-Json
$kev.count
$kev.vulnerabilities | Where-Object cveID -eq 'CVE-2021-44228' | Format-List vulnerabilityName, dateAdded, dueDate, knownRansomwareCampaignUse
```

**Exercise 2: get its EPSS score**

```powershell
(curl.exe -s "https://api.first.org/data/v1/epss?cve=CVE-2021-44228" | ConvertFrom-Json).data | Format-List cve, epss, percentile, date
```

**Exercise 3: sort the same findings in two ways** (keep the window open for Exercise 4)

```powershell
$findings = @'
Finding,System,CVSS,KEV,Internet,Found,FixDays
A,Test PC,9.8,No,No,2026-12-20,30
B,VPN gateway,8.1,Yes,Yes,2026-12-28,2
C,File server,7.5,Yes,No,2026-12-27,7
D,Website,6.1,No,Yes,2026-12-15,90
E,HR laptop,7.8,No,No,2026-11-25,30
'@ | ConvertFrom-Csv
"By CVSS only: " + (($findings | Sort-Object { [double]$_.CVSS } -Descending).Finding -join ', ')
"By risk:      " + (($findings | Sort-Object @{ E = 'KEV'; Descending = $true }, @{ E = 'Internet'; Descending = $true }, @{ E = { [double]$_.CVSS }; Descending = $true }).Finding -join ', ')
```

**Exercise 4: find what's overdue on 1 January 2027**

```powershell
$today = [datetime]'2027-01-01'
$findings | ForEach-Object {
    $due = ([datetime]$_.Found).AddDays([int]$_.FixDays)
    if ($due -lt $today) { "$($_.Finding) ($($_.System)) is $(($today - $due).Days) days overdue" }
}
```

**Exercise 5: look for updates on my own PC.** Open **Settings → Windows Update**, and use this command to list apps that have updates. It only lists them and doesn't install anything.

```powershell
winget upgrade
```

> I shouldn't publish which programs on my PC are out of date. That's useful information for an attacker.

---

## 10. Practical Observations

> Results from running exercises 1 to 4 on my Windows PC on 2027-01-01. Exercise 5 is still to be filled in by me.

- Number of vulnerabilities on the KEV list: 1,883 (this keeps growing).
- When Log4Shell was added, and whether ransomware groups used it: 10 December 2021, and yes, its ransomware use is listed as "Known".
- Log4Shell's EPSS score: 0.99999, which is almost the maximum even five years later.
- First finding to fix by CVSS only, and by risk: CVSS only puts the test PC (9.8) first. Sorting by risk puts the VPN gateway (8.1) first, because it's being exploited and faces the internet.
- Overdue findings: The VPN gateway by 2 days and the HR laptop by 7 days. The VPN gateway is still more urgent, even though it's less overdue.
- Have I installed the updates my PC needed? (yes or no only) _To be filled_

---

## 11. Knowledge Check

1. What is a CVE?
   - _My answer:_ A unique ID for a publicly known vulnerability.
2. What's the difference between CVE and CWE?
   - _My answer:_ A CVE is one specific flaw, while a CWE is the type of mistake that causes it.
3. Is a high CVSS score the same as high risk?
   - _My answer:_ No, risk also depends on the system, who can reach it and whether it's being exploited.
4. What does the KEV list tell me?
   - _My answer:_ Which vulnerabilities attackers have already used in real attacks.
5. What does EPSS estimate?
   - _My answer:_ How likely a vulnerability is to be exploited in the next 30 days.
6. Why is an authenticated scan usually more accurate?
   - _My answer:_ It logs in, so it can see the installed software and settings.
7. What is a compensating control?
   - _My answer:_ Another way to lower the risk when I can't patch straight away.
8. What should happen after a patch is installed?
   - _My answer:_ Scan again to check it worked, and look for signs that someone got in before it.

---

## 12. What I Learned

1. Nobody can fix everything at once, so choosing what to fix first is the real skill.
2. Whether attackers are really using a flaw can matter more than its score.
3. The job isn't finished when the patch is installed. It's finished when the fix has been checked.

---

## 13. Challenges Faced

_To be filled in: anything that was confusing about CVE, CVSS, EPSS, KEV or choosing priorities._

---

## 14. Tomorrow's Goal

**Day 20 — Threat Intelligence** _(suggested)_: types of threat intelligence, useful free sources, checking IOCs, and judging how reliable a source is.
