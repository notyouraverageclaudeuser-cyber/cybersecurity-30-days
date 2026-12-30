# Day 17 – MITRE ATT&CK and the Cyber Kill Chain

**Date:** 2026-12-30
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Learn two common ways to describe an attack, and use them to turn separate alerts into one clear story.

**Topics studied:**

- The Cyber Kill Chain
- MITRE ATT&CK: tactics, techniques and procedures
- The 15 ATT&CK tactics
- Mapping alerts from earlier days to techniques
- Following an attack from start to finish
- Finding gaps in detection

---

## 2. The Cyber Kill Chain

The **Cyber Kill Chain** was created by Lockheed Martin. It describes an attack as seven steps, and the idea is that **breaking any one step can stop the attack**.

| Step | What the attacker does | How defenders can break it |
|---|---|---|
| 1. **Reconnaissance** | Researches the target | Limit public information, watch for scanning |
| 2. **Weaponization** | Prepares the malicious file or link | Hard to see, because it happens on the attacker's side |
| 3. **Delivery** | Sends it, often by email | Email filtering, user training |
| 4. **Exploitation** | The code runs or a flaw is used | Patching, blocking macros |
| 5. **Installation** | Makes sure it stays on the system | EDR, watching for new services and Run keys |
| 6. **Command and Control (C2)** | Controls the system remotely | DNS and firewall monitoring |
| 7. **Actions on Objectives** | Steals, changes or encrypts data | Segmentation, backups, fast response |

> **Limits:** real attacks don't always follow these steps in order. The model also fits malware attacks better than insider threats or stolen cloud accounts.

---

## 3. What Is MITRE ATT&CK?

**MITRE ATT&CK** is a free, public knowledge base of what attackers do, based on real attacks. These notes use the **Enterprise** matrix, **version 20.2**.

| Term | Question it answers | Example |
|---|---|---|
| **Tactic** | *Why* is the attacker doing this? | Credential Access (`TA0006`) |
| **Technique** | *How* are they doing it? | Brute Force (`T1110`) |
| **Sub-technique** | Which exact way? | Password Spraying (`T1110.003`) |
| **Procedure** | What did a real attacker do? | Trying one common password on every account in a company |

Together, these are often called **TTPs**: tactics, techniques and procedures.

**On each technique's page, I can find:** a description, real examples, mitigations and ideas for detecting it.

---

## 4. The 15 Tactics

| # | Tactic | ID | The attacker wants to... |
|---|---|---|---|
| 1 | **Reconnaissance** | `TA0043` | Learn about the target |
| 2 | **Resource Development** | `TA0042` | Get domains, accounts and tools ready |
| 3 | **Initial Access** | `TA0001` | Get in |
| 4 | **Execution** | `TA0002` | Run code |
| 5 | **Persistence** | `TA0003` | Stay in |
| 6 | **Privilege Escalation** | `TA0004` | Get more permissions |
| 7 | **Stealth** | `TA0005` | Hide and look normal |
| 8 | **Defense Impairment** | `TA0112` | Break security tools and logs |
| 9 | **Credential Access** | `TA0006` | Steal passwords and accounts |
| 10 | **Discovery** | `TA0007` | Learn about the network |
| 11 | **Lateral Movement** | `TA0008` | Move to other systems |
| 12 | **Collection** | `TA0009` | Gather useful data |
| 13 | **Command and Control** | `TA0011` | Control the systems remotely |
| 14 | **Exfiltration** | `TA0010` | Steal the data |
| 15 | **Impact** | `TA0040` | Damage or disrupt |

> **Older guides look different.** They usually show **14** tactics, with one called **Defense Evasion**. The current version has **Stealth** and **Defense Impairment** instead. Some technique IDs changed too, so I should check the ATT&CK website and not rely on an old cheat sheet.

An attacker doesn't have to use every tactic, and can go back and repeat some of them.

### Kill Chain vs ATT&CK

| | Cyber Kill Chain | MITRE ATT&CK |
|---|---|---|
| **Detail** | 7 broad steps | 15 tactics and hundreds of techniques |
| **Order** | Step by step | No fixed order |
| **Best for** | Explaining an attack simply | Detection, hunting and detailed reports |

---

## 5. Mapping What I've Already Learned

| What I saw in earlier days | Technique | ID | Tactic |
|---|---|---|---|
| Scanning for open ports (Day 05) | Network Service Discovery | `T1046` | Discovery |
| A strange Run key (Day 10) | Registry Run Keys / Startup Folder | `T1547.001` | Persistence, Privilege Escalation |
| A new service, 7045 (Day 11) | Windows Service | `T1543.003` | Persistence, Privilege Escalation |
| A new local account, 4720 (Day 11) | Local Account | `T1136.001` | Persistence |
| Security log cleared, 1102 (Day 11) | Clear Windows Event Logs | `T1685.005` | Defense Impairment |
| SQL injection on a website (Day 14) | Exploit Public-Facing Application | `T1190` | Initial Access |
| A stolen session cookie (Day 14) | Steal Web Session Cookie | `T1539` | Credential Access |
| A phishing attachment (Day 15) | Spearphishing Attachment | `T1566.001` | Initial Access |
| Encoded PowerShell (Days 10 and 15) | PowerShell | `T1059.001` | Execution |
| Password spraying (Day 16) | Password Spraying | `T1110.003` | Credential Access |

**Mapping tips:**

- Map what the evidence **shows**, not what I guess happened
- One technique can belong to more than one tactic
- If I'm not sure about the sub-technique, use the main technique
- A match doesn't prove an attack. Admins use PowerShell and scheduled tasks every day

---

## 6. How a SOC Uses ATT&CK

| Use | How it helps |
|---|---|
| **Alerts** | Many tools add technique IDs, so I can quickly look up what an alert means |
| **Investigation** | After finding one technique, I can ask what usually comes before and after it |
| **Detection gaps** | Shows which techniques we have no rule for |
| **Threat hunting** | Gives ideas for what to search for |
| **Reports** | Everyone uses the same names for the same behaviour |

**ATT&CK Navigator** is a free tool for colouring in the techniques a team can detect. **MITRE D3FEND** is a related project about defensive techniques.

> Covering every box isn't the goal. It's better to detect the techniques most likely to be used against us, and to test that the rules really work.

---

## 7. Following an Attack from Start to Finish

This story is **made up for practice**:

| Time | What happened | Technique | Kill Chain step |
|---|---|---|---|
| 09:02 | A user opened `invoice.docm` from an email | `T1566.001` | Delivery |
| 09:03 | Word started PowerShell with an encoded command | `T1059.001` | Exploitation |
| 09:05 | A new Run key was added | `T1547.001` | Installation |
| 09:06 | Regular HTTPS connections to an unknown domain began | `T1071.001` | Command and Control |
| 09:40 | The PC scanned many internal ports | `T1046` | Actions on Objectives |
| 10:15 | Suspicious access to `lsass.exe` | `T1003.001` | Actions on Objectives |
| 10:30 | RDP logon to a server with an admin account | `T1021.001` | Actions on Objectives |
| 10:50 | The server's Security log was cleared | `T1685.005` | Actions on Objectives |
| 11:20 | A large upload to the same domain | `T1041` | Actions on Objectives |
| 11:45 | Hundreds of files were encrypted | `T1486` | Actions on Objectives |

The Kill Chain puts six different events into its last step, while ATT&CK separates them. That shows why ATT&CK is better for detailed work.

---

## 8. Why This Matters for a SOC Analyst

| Question during an investigation | How ATT&CK helps |
|---|---|
| **What is this alert?** | The technique page explains it |
| **What happened before it?** | Look for Initial Access and Execution |
| **What could happen next?** | Look for Credential Access and Lateral Movement |
| **How bad is it?** | Credential theft or lateral movement is usually more urgent than scanning |
| **How do I explain it?** | Use the tactic for managers and the technique ID for technical teams |

---

## 9. Practical Activities

These exercises use the **made-up attack** from Section 7. Run exercises 1 to 4 in the same window, because they share the same data.

**Exercise 1: load the events and put them in time order**

```powershell
$events = @'
Time,Computer,Technique,Alerted,Event
10:50,SRV-01,T1685.005,Yes,Security log cleared
09:03,PC-21,T1059.001,Yes,Word started PowerShell
11:45,SRV-01,T1486,Yes,Files encrypted
09:02,PC-21,T1566.001,No,Email attachment opened
10:15,PC-21,T1003.001,Yes,Suspicious access to lsass.exe
09:06,PC-21,T1071.001,No,Regular HTTPS to unknown domain
11:20,SRV-01,T1041,No,Large upload
09:40,PC-21,T1046,No,Internal port scan
10:30,SRV-01,T1021.001,No,RDP logon from PC-21
09:05,PC-21,T1547.001,No,New Run key
'@ | ConvertFrom-Csv | Sort-Object Time
$events | Format-Table
```

**Exercise 2: add the tactic to each event**

```powershell
$tactics = @{
    'T1566.001' = 'Initial Access';    'T1059.001' = 'Execution'
    'T1547.001' = 'Persistence';       'T1071.001' = 'Command and Control'
    'T1046'     = 'Discovery';         'T1003.001' = 'Credential Access'
    'T1021.001' = 'Lateral Movement';  'T1685.005' = 'Defense Impairment'
    'T1041'     = 'Exfiltration';      'T1486'     = 'Impact'
}
$events | Select-Object Time, Computer, Technique, @{ Name = 'Tactic'; Expression = { $tactics[$_.Technique] } }, Alerted | Format-Table
```

**Exercise 3: find the detection gaps**

```powershell
$events | Where-Object Alerted -eq 'No' | ForEach-Object { "$($_.Technique)  $($tactics[$_.Technique])" }
```

**Exercise 4: how long was there to stop the attack after the first alert?**

```powershell
$firstAlert = ($events | Where-Object Alerted -eq 'Yes' | Select-Object -First 1).Time
$encrypted  = ($events | Where-Object Technique -eq 'T1486').Time
(New-TimeSpan -Start $firstAlert -End $encrypted).TotalMinutes
```

**Exercise 5: read a technique page.** Open [Password Spraying (T1110.003)](https://attack.mitre.org/techniques/T1110/003/) and find one mitigation and one way to detect it.

**Exercise 6: map these without looking at the notes.** Then check the answers in the Knowledge Check section.

1. An attacker opens a remote desktop session from one PC to another.
2. An attacker guesses passwords for one account again and again.
3. Ransomware encrypts a file server.

---

## 10. Practical Observations

> Results from running exercises 1 to 4 on my Windows PC on 2026-12-30, using the made-up attack above. Exercises 5 and 6 are still to be filled in by me.

- First and last events in the timeline: The email attachment opened at 09:02, and the files were encrypted at 11:45.
- How many of the 10 events created an alert: Only 4.
- Tactics with no alert: Initial Access, Persistence, Command and Control, Discovery, Lateral Movement and Exfiltration.
- Minutes between the first alert and the encryption: 162, so a quick response to the PowerShell alert could have stopped the attack.
- One mitigation and one detection idea for `T1110.003`: _To be filled_
- How many of the 3 events in Exercise 6 I mapped correctly: _To be filled_

---

## 11. Knowledge Check

1. What's the difference between a tactic and a technique?
   - _My answer:_ A tactic is why the attacker does something; a technique is how they do it.
2. What are the seven steps of the Cyber Kill Chain?
   - _My answer:_ Reconnaissance, weaponization, delivery, exploitation, installation, command and control, and actions on objectives.
3. What does TTP stand for?
   - _My answer:_ Tactics, techniques and procedures.
4. Do attackers always follow the tactics in order?
   - _My answer:_ No, they can skip some and repeat others.
5. Can one technique belong to more than one tactic?
   - _My answer:_ Yes, a Run key can be used for both persistence and privilege escalation.
6. Does matching an ATT&CK technique prove there's an attack?
   - _My answer:_ No, admins use some of the same tools, so I still need context.
7. Why should I check the ATT&CK version?
   - _My answer:_ Names and IDs can change, so old guides may be out of date.
8. What are the answers to Exercise 6?
   - _My answer:_ 1 is Remote Desktop Protocol (`T1021.001`, Lateral Movement), 2 is Password Guessing (`T1110.001`, Credential Access), and 3 is Data Encrypted for Impact (`T1486`, Impact).

---

## 12. What I Learned

1. The Kill Chain is good for telling the story simply, while ATT&CK gives the detail needed to investigate.
2. One alert is usually part of a bigger story, so I should always look at what came before and after it.
3. Frameworks change over time, so it's worth checking the official source.

---

## 13. Challenges Faced

_To be filled in: anything that was confusing about tactics, techniques or mapping events._

---

## 14. Tomorrow's Goal

**Day 18 — Incident Response** _(suggested)_: the steps of handling an incident, containment choices, keeping evidence safe, and writing a short incident report.
