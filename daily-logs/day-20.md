# Day 20 – Threat Intelligence

**Date:** 2027-01-02
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Learn how information about attackers becomes useful for defence, where to find it for free, and how to decide whether I can trust it.

**Topics studied:**

- Data, information and intelligence
- The four types of threat intelligence
- The intelligence cycle
- Types of attackers
- Free sources
- Checking an IOC properly
- Judging how reliable a source is
- Sharing safely with TLP

---

## 2. What Is Threat Intelligence?

**Cyber threat intelligence (CTI)** is information about threats that has been checked and explained, so it helps someone make a decision.

| Level | Meaning | Example (made up) |
|---|---|---|
| **Data** | Raw facts | `203.0.113.50` |
| **Information** | Data with some context | This IP address was used as a C2 server last week |
| **Intelligence** | Information that helps me decide what to do | It's used by a group attacking companies like ours, so block it and search our logs for it |

> A long list of bad IP addresses isn't intelligence by itself. It becomes useful when I know **why** it matters and **what to do** about it.

---

## 3. Four Types of Threat Intelligence

| Type | Who uses it | What it covers | Example |
|---|---|---|---|
| **Strategic** | Managers | Big trends and business risk | Ransomware attacks on hospitals are increasing |
| **Operational** | IR teams and threat hunters | Specific attacks or campaigns | A group is sending fake invoice emails this month |
| **Tactical** | SOC and detection engineers | How attackers work (TTPs, Day 17) | They use scheduled tasks to stay on a PC |
| **Technical** | SOC and security tools | IOCs | Hashes, IP addresses and domains |

Technical intelligence goes out of date fastest. Tactical intelligence lasts longer, because changing behaviour is harder than changing an IP address (the Pyramid of Pain, Day 15).

---

## 4. The Intelligence Cycle

| Step | What happens | Example |
|---|---|---|
| 1. **Direction** | Decide what we need to know | Which ransomware groups attack our industry? |
| 2. **Collection** | Gather data | Reports, feeds and our own logs |
| 3. **Processing** | Clean and organise it | Remove duplicates, use the same format |
| 4. **Analysis** | Work out what it means | This group often gets in through VPNs without MFA |
| 5. **Dissemination** | Give it to the right people | A short note for managers, and rules for the SOC |
| 6. **Feedback** | Ask whether it helped | Improve the next report |

---

## 5. Who Are the Attackers?

| Type | Main goal | Typical behaviour |
|---|---|---|
| **Cybercriminals** | Money | Ransomware, fraud, stolen data |
| **Nation-state groups (APTs)** | Spying or disruption | Patient, skilled and well funded |
| **Hacktivists** | A political or social message | DDoS attacks, leaks, defaced websites |
| **Insiders** | Money, revenge or simple mistakes | Misusing access they already have |
| **Script kiddies** | Fun or attention | Using tools made by others |

**APT** stands for **Advanced Persistent Threat**.

**Attribution**, or working out who did it, is difficult. Attackers share tools and can leave false clues, and different companies use different names for the same group. In a SOC, stopping the attack is usually more important than naming the attacker.

---

## 6. Useful Free Sources

| Source | Good for |
|---|---|
| **CISA advisories and KEV** | Trusted warnings and exploited vulnerabilities (Day 19) |
| **MITRE ATT&CK Groups** | How known groups behave (Day 17) |
| **VirusTotal** | Hashes, links, domains and IP addresses |
| **abuse.ch** (URLhaus, MalwareBazaar, ThreatFox) | Malware links, samples and IOCs |
| **AbuseIPDB** | Reports about IP addresses |
| **urlscan.io** | Seeing what a web page does without visiting it |
| **Spamhaus DROP** | Network ranges run by criminals |
| **AlienVault OTX** | IOCs shared by a community |
| **MISP** | An open-source platform for storing and sharing intelligence |
| **Vendor blogs** | Detailed reports about attacks |

**STIX** is a standard format for describing threat intelligence, and **TAXII** is a way to send it between systems.

> MalwareBazaar holds **real malware**. I can search it, but I shouldn't download samples onto my normal PC.

---

## 7. Checking an IOC and Its Source

**Questions to ask before I act:**

1. **Who** reported it, and do they have a good record?
2. **When** was it last seen? Old IP addresses may now belong to someone else.
3. **Why** is it considered bad?
4. **Do other independent sources agree?** Many lists copy each other.
5. **Is it shared?** One IP address can host hundreds of innocent websites.
6. **Have we seen it** in our own logs?

| Common trap | Why it's a problem |
|---|---|
| "0 detections on VirusTotal, so it's safe" | It may simply be new |
| "1 detection, so it's malware" | It could be a false positive |
| Blocking an IP address used by a large cloud or CDN | Could break many normal websites |
| Using IOCs that are years old | Creates noise and false positives |

### Rating a source

The **Admiralty Code** uses a letter for the source and a number for the information:

| Source reliability | Information credibility |
|---|---|
| **A** – Completely reliable | **1** – Confirmed by other sources |
| **B** – Usually reliable | **2** – Probably true |
| **C** – Fairly reliable | **3** – Possibly true |
| **D** – Not usually reliable | **4** – Doubtful |
| **E** – Unreliable | **5** – Improbable |
| **F** – Can't be judged | **6** – Can't be judged |

So **B2** means a usually reliable source and information that's probably true.

### Sharing with TLP 2.0

The **Traffic Light Protocol** shows how far information may be shared:

| Label | Who can see it |
|---|---|
| **TLP:RED** | Only the people it was given to |
| **TLP:AMBER+STRICT** | My organisation only, if they need to know |
| **TLP:AMBER** | My organisation and its clients, if they need to know |
| **TLP:GREEN** | The wider security community, but not in public |
| **TLP:CLEAR** | Anyone |

> Searching for an IOC on a public site can also give information away. If an attacker is watching, they may learn that they've been found.

---

## 8. Why This Matters for a SOC Analyst

| Task | How intelligence helps |
|---|---|
| **Alert triage** | Adds context, such as a known C2 server or a domain registered yesterday |
| **Investigation** | Suggests what else to look for from the same attacker |
| **Threat hunting** | Turns a report into a search of our own logs |
| **Detection** | Helps choose which rules to build first |
| **Reporting** | Explains why an alert matters |

**How to write a conclusion:** say what I know, how sure I am, and why.

> Example: "We assess with **moderate confidence** that this is a phishing domain. It was registered two days ago and copies our login page, but we haven't seen any emails that link to it."

---

## 9. Practical Activities

Exercises 1 and 2 read public information. Exercises 3 and 4 use **made-up data** and share the same window.

**Exercise 1: check how old a domain is** (new domains are more suspicious)

```powershell
$domain = curl.exe -s -L https://rdap.org/domain/github.com | ConvertFrom-Json
$registered = [datetime]($domain.events | Where-Object eventAction -eq 'registration').eventDate
"Registered: $($registered.ToString('yyyy-MM-dd'))"
"Age in years: $([math]::Floor(((Get-Date) - $registered).TotalDays / 365.25))"
```

**Exercise 2: see how many network ranges are on the Spamhaus DROP list**

```powershell
$drop = curl.exe -s -L https://www.spamhaus.org/drop/drop_v4.json | ForEach-Object { $_ | ConvertFrom-Json }
@($drop | Where-Object cidr).Count
```

**Exercise 3: search the logs for known IOCs**

```powershell
$iocs = @'
Indicator,Source,Confidence,LastSeen,Note
203.0.113.50,Vendor report,High,2026-12-30,C2 server
198.51.100.20,Free list,Low,2025-02-11,Scanner
login-update.example,Partner company,High,2026-12-29,Phishing page
192.0.2.80,Free list,Medium,2026-12-31,Shared web hosting
'@ | ConvertFrom-Csv
$logs = @'
Time,Computer,Destination,Action
09:12,PC-07,203.0.113.50,Allowed
09:20,PC-11,198.51.100.20,Blocked
09:31,PC-14,login-update.example,Allowed
09:40,PC-02,files.example.com,Allowed
09:55,PC-19,192.0.2.80,Allowed
'@ | ConvertFrom-Csv
$hits = foreach ($l in $logs) {
    $ioc = $iocs | Where-Object Indicator -eq $l.Destination
    if ($ioc) { [pscustomobject]@{ Computer = $l.Computer; Action = $l.Action; Confidence = $ioc.Confidence; LastSeen = $ioc.LastSeen; Note = $ioc.Note } }
}
$hits | Format-Table
```

**Exercise 4: keep only the matches that need attention first** (high confidence, seen in the last 90 days and not blocked)

```powershell
$today = [datetime]'2027-01-02'
$hits | Where-Object { $_.Confidence -eq 'High' -and $_.Action -eq 'Allowed' -and ($today - [datetime]$_.LastSeen).Days -le 90 } | Format-Table Computer, Note
```

**Exercise 5: read about a real group.** Open [MITRE ATT&CK Groups](https://attack.mitre.org/groups/), pick one, and write down its main targets and two techniques it uses.

**Exercise 6: choose the right TLP label.** Then check the answers in the Knowledge Check section.

1. A public blog post about a new phishing campaign.
2. Details of a live investigation, meant only for the people in the meeting.
3. IOCs that our own company and its clients may use.

---

## 10. Practical Observations

> Results from running exercises 1 to 4 on my Windows PC on 2027-01-02. Exercises 5 and 6 are still to be filled in by me.

- When `github.com` was registered, and its age: 9 October 2007, so it's 19 years old.
- Number of ranges on the Spamhaus DROP list: 1,768 IPv4 ranges (this changes often).
- How many log lines matched an IOC: 4 of 5, using the made-up data.
- Computers to check first, and why: `PC-07` (C2 server) and `PC-14` (phishing page), because both matches are recent, high confidence and weren't blocked. `PC-11` was blocked and its IOC is old, while `PC-19` reached shared web hosting, so it needs more context.
- The group I read about, its targets and two techniques: _To be filled_
- How many of the 3 TLP labels I got right: _To be filled_

---

## 11. Knowledge Check

1. What's the difference between data and intelligence?
   - _My answer:_ Data is just a fact; intelligence has been checked and helps me decide what to do.
2. What are the four types of threat intelligence?
   - _My answer:_ Strategic, operational, tactical and technical.
3. Why do IP address IOCs go out of date quickly?
   - _My answer:_ Attackers change them easily, and the address may later belong to someone else.
4. Does zero detections on VirusTotal mean a file is safe?
   - _My answer:_ No, it might just be new.
5. What does APT stand for?
   - _My answer:_ Advanced Persistent Threat.
6. Why is attribution difficult?
   - _My answer:_ Attackers share tools, hide their tracks and can leave false clues.
7. What does the Admiralty Code rating B2 mean?
   - _My answer:_ The source is usually reliable and the information is probably true.
8. What are the answers to Exercise 6?
   - _My answer:_ 1 is TLP:CLEAR, 2 is TLP:RED, and 3 is TLP:AMBER.

---

## 12. What I Learned

1. Threat intelligence is only useful if it helps someone make a decision.
2. Matching an IOC is a starting point, not proof. Its age, source and context matter.
3. Being honest about how sure I am is part of doing the job well.

---

## 13. Challenges Faced

_To be filled in: anything that was confusing about intelligence types, sources, IOCs or TLP._

---

## 14. Tomorrow's Goal

**Day 21 — Digital Forensics Basics** _(suggested)_: disk and memory evidence, Windows artefacts, file times, and building a timeline.
