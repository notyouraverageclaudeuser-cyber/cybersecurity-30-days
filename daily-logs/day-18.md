# Day 18 – Incident Response

**Date:** 2026-12-31
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Learn how a team handles a security incident from the first alert to the final report, and how to protect evidence along the way.

**Topics studied:**

- Events, alerts and incidents
- The steps of incident response
- Containment choices
- Collecting evidence and the order of volatility
- Chain of custody
- Response plans for common incidents
- Measuring response times
- Writing an incident report

---

## 2. Event, Alert and Incident

| Term | Meaning | Example |
|---|---|---|
| **Event** | Something that happened on a system | A user logged on |
| **Alert** | A warning that an event may be a problem | 6 failed logons, then a success |
| **Incident** | Something that harms, or is likely to harm, the organisation's security | An attacker is using a stolen account |

Most events are normal, and many alerts turn out to be false positives (Day 16). **Incident response (IR)** starts when an alert looks real.

---

## 3. The Steps of Incident Response

A common way to remember them is **PICERL**, from SANS:

| Step | What happens | Example |
|---|---|---|
| 1. **Preparation** | Get ready before anything happens | Plans, contact lists, backups, logging, practice exercises |
| 2. **Identification** | Decide whether it's a real incident, and how big it is | Check the alert and find affected users and PCs |
| 3. **Containment** | Stop it from spreading | Isolate the PC, disable the account |
| 4. **Eradication** | Remove the cause | Delete the malware, close the hole it used |
| 5. **Recovery** | Return to normal safely | Restore from a clean backup and watch closely |
| 6. **Lessons Learned** | Improve for next time | Add a new detection rule, update the plan |

> These steps aren't always a straight line. If another infected PC is found during recovery, the team goes back to containment.

### What about NIST?

| Version | How it describes incident response |
|---|---|
| **SP 800-61 Rev. 2** (2012) | Four phases: Preparation; Detection and Analysis; Containment, Eradication and Recovery; Post-Incident Activity |
| **SP 800-61 Rev. 3** (April 2025) | Replaces Rev. 2 and links incident response to the six functions of **CSF 2.0**: Govern, Identify, Protect, Detect, Respond and Recover |

Rev. 2 has been withdrawn, but its four phases are still widely taught, so it's useful to know both.

---

## 4. Containment Choices

| Action | Good for | Watch out for |
|---|---|---|
| **Isolate the PC** using EDR | Malware on one machine | Better than turning it off, because memory is kept |
| **Disable the account** | Stolen passwords | Also end active sessions, or the attacker may stay logged in |
| **Block an IP address or domain** | C2 traffic or phishing | Attackers can change these quickly |
| **Separate part of the network** | Fast-spreading malware | May stop important business systems |
| **Turn the system off** | Last resort, such as active encryption that can't be isolated | Evidence in memory is lost |

**Short-term containment** stops the damage now. **Long-term containment** keeps things safe while the real fix is prepared.

> A SOC analyst shouldn't take big actions alone. The response plan should say who can approve isolating a server or disabling an important account.

**Common mistakes:**

- Wiping the PC before collecting evidence
- Resetting the password but not ending active sessions
- Fixing one PC without checking for others
- Discussing the incident in an email account the attacker may be reading
- Restoring a backup that was already infected

---

## 5. Collecting Evidence

### Order of volatility

Collect the evidence that disappears fastest first:

| Order | Evidence | Lost when... |
|---|---|---|
| 1 | Memory (RAM), running processes, network connections | The PC is turned off or a process ends |
| 2 | Temporary files | They're cleaned up or overwritten |
| 3 | Files on disk and local logs | They're overwritten or deleted |
| 4 | Logs stored elsewhere, such as in a SIEM | The storage time runs out |
| 5 | Backups and archives | They're replaced or expire |

### Keeping evidence trustworthy

- **Hash it** (Day 13) as soon as it's collected, so any change can be spotted
- **Work on a copy**, never on the original
- **Save the hash separately** from the evidence
- **Write down** the time, time zone and tool used

**Chain of custody** is the record of who had the evidence, when and why:

| Item | Collected by | Date and time (UTC) | SHA-256 | Given to | Reason |
|---|---|---|---|---|---|
| Memory image, PC-21 | Analyst A | 2026-12-30 09:55 | `<hash>` | Analyst B | Analysis |

_(Made-up example.)_

---

## 6. Response Plans (Playbooks)

A **playbook** is a checklist for one type of incident, so nobody has to invent the steps under pressure.

| Incident | First actions |
|---|---|
| **Phishing with a stolen password** | Reset the password, end sessions, check MFA and mailbox rules, find other people who got the email |
| **Malware on a PC** | Isolate it, collect evidence, look for the same hash or behaviour on other PCs, then rebuild it |
| **Ransomware** | Isolate affected systems, protect the backups, call in the IR team and management, find how it got in |
| **Brute force with a success** | Disable the account, end sessions, review what it did, block the source |
| **Lost laptop** | Lock or wipe it remotely, reset passwords, check whether the disk was encrypted |

**Mailbox rules matter:** attackers sometimes create a rule that forwards or hides emails, and it keeps working after a password reset.

**Who may need to know:** the IR lead, IT, management, legal, HR and communications. Some laws also set short deadlines for reporting a data breach, so the legal team should be told early.

---

## 7. A Short Incident Report

This continues the **made-up attack** from Day 17, but this time the team reacts to the first alert and stops it early.

| Section | Example |
|---|---|
| **Title** | Malware infection from a phishing email on PC-21 |
| **Severity** | High |
| **Status** | Closed |
| **Summary** | A user opened a harmful attachment. It started PowerShell and contacted an unknown domain. The PC was isolated 47 minutes after the first alert, and no other systems were affected. |
| **Impact** | One PC was unavailable for part of the day. No sign that data was stolen. |
| **Root cause** | The email filter missed the attachment, and macros were allowed. |
| **Actions taken** | Isolated the PC, reset the user's password, ended sessions, blocked the domain and rebuilt the PC. |
| **Recommendations** | Block macros in files from the internet, and add alerts for new Run keys and internal port scans. |

**Timeline:**

| Time | Event |
|---|---|
| 09:02 | Attachment opened |
| 09:03 | Alert: Word started PowerShell |
| 09:25 | Analyst started investigating |
| 09:50 | PC-21 isolated |
| 14:30 | Rebuilt PC returned to the user |

**Good report habits:**

- Separate **facts** from **guesses**
- Write "no evidence of data theft was found", not "no data was stolen", unless it's proven
- Start with a short summary that a manager can understand
- Blame the process, not the person

---

## 8. Why This Matters for a SOC Analyst

| Measure | Meaning |
|---|---|
| **MTTD** (mean time to detect) | How long attacks go unnoticed, on average |
| **MTTA** (mean time to acknowledge) | How long until someone starts working on an alert |
| **MTTC** (mean time to contain) | How long until the attack is stopped from spreading |
| **MTTR** (mean time to recover or respond) | How long until things are back to normal. Teams define this differently, so check which one is meant |

A junior analyst usually works on **identification**: checking alerts, collecting facts, and escalating quickly with clear notes. Good notes at the start make every later step easier.

---

## 9. Practical Activities

I'll practise collecting evidence on **my own PC**. Run the exercises in the same window. They only read information and create a small practice folder.

**Exercise 1: save a snapshot of processes and connections**

```powershell
$case = "$env:TEMP\ir-practice"
New-Item -ItemType Directory -Path $case -ErrorAction Stop | Out-Null
Get-Process | Select-Object Id, ProcessName, StartTime | Export-Csv "$case\processes.csv" -NoTypeInformation
Get-NetTCPConnection | Select-Object State, LocalPort, RemoteAddress, RemotePort, OwningProcess | Export-Csv "$case\connections.csv" -NoTypeInformation
"Collected at (UTC): " + (Get-Date).ToUniversalTime().ToString("yyyy-MM-dd HH:mm:ss") | Set-Content "$case\notes.txt"
(Get-ChildItem $case).Name
```

**Exercise 2: hash the evidence**

```powershell
$before = Get-ChildItem $case | Get-FileHash -Algorithm SHA256
$before | ForEach-Object { "$(Split-Path $_.Path -Leaf)  $($_.Hash.Substring(0,16))..." }
```

**Exercise 3: change one file, then find out which one changed**

```powershell
Add-Content "$case\notes.txt" "one extra line"
$after = Get-ChildItem $case | Get-FileHash -Algorithm SHA256
Compare-Object $before $after -Property Path, Hash | ForEach-Object { Split-Path $_.Path -Leaf } | Sort-Object -Unique
```

**Exercise 4: work out the response times from the report**

```powershell
$t = @{ Start = '09:02'; Alert = '09:03'; Acknowledged = '09:25'; Contained = '09:50'; Recovered = '14:30' }
"Detect:      $((New-TimeSpan $t.Start $t.Alert).TotalMinutes) min"
"Acknowledge: $((New-TimeSpan $t.Alert $t.Acknowledged).TotalMinutes) min"
"Contain:     $((New-TimeSpan $t.Alert $t.Contained).TotalMinutes) min"
"Recover:     $((New-TimeSpan $t.Alert $t.Recovered).TotalMinutes) min"
```

**Exercise 5: delete the practice files**

```powershell
Remove-Item "$case\processes.csv", "$case\connections.csv", "$case\notes.txt"
Remove-Item $case
Test-Path $case
```

**Exercise 6: write my own short report** for the `admin` logon on `SRV-01` from Day 16, using the table in Section 7.

> The snapshot files list my programs and network connections, so they should never be uploaded to this repo.

---

## 10. Practical Observations

> Results from running exercises 1 to 5 on my Windows PC on 2026-12-31. Exercise 6 is still to be filled in by me.

- Evidence files created: `processes.csv`, `connections.csv` and `notes.txt`.
- File that showed a different hash after the change: `notes.txt`. The other two stayed the same.
- Time to detect, acknowledge, contain and recover: 1, 22, 47 and 327 minutes, using the made-up report. The first is counted from the start of the attack, and the others from the alert.
- Was the practice folder removed? Yes, `Test-Path` returned `False`.
- My report for the Day 16 incident: _To be filled_

---

## 11. Knowledge Check

1. What's the difference between an event and an incident?
   - _My answer:_ An event is anything that happens; an incident harms, or is likely to harm, security.
2. What does PICERL stand for?
   - _My answer:_ Preparation, identification, containment, eradication, recovery and lessons learned.
3. Why is isolating a PC usually better than turning it off?
   - _My answer:_ It stops the attack from spreading but keeps the evidence in memory.
4. What evidence should be collected first?
   - _My answer:_ The kind that disappears fastest, like memory and network connections.
5. Why do we hash evidence?
   - _My answer:_ To show that it hasn't changed since it was collected.
6. What is chain of custody?
   - _My answer:_ A record of who had the evidence, when and why.
7. Why isn't a password reset always enough?
   - _My answer:_ The attacker may still have an active session or a hidden mailbox rule.
8. What's the point of a lessons learned meeting?
   - _My answer:_ To improve for next time, not to blame someone.

---

## 12. What I Learned

1. Preparation is the most important step, because it's too late to plan in the middle of an attack.
2. Containment is a balance between stopping the attack, keeping evidence and keeping the business running.
3. Clear notes with times are just as important as technical skills.

---

## 13. Challenges Faced

_To be filled in: anything that was confusing about the response steps, containment, evidence or reporting._

---

## 14. Tomorrow's Goal

**Day 19 — Vulnerability Management** _(suggested)_: CVE, CVSS, scanning, choosing what to patch first, and checking that a fix worked.
