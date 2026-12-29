# Day 16 – SIEM Basics

**Date:** 2026-12-29
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Understand what a SIEM does, how logs get into it, how searches and alerts work, and how an analyst decides whether an alert is real.

**Topics studied:**

- What a SIEM is and why a SOC needs one
- How a log travels from a PC to an alert
- Useful log sources
- Simple searches in Splunk (SPL) and Microsoft Sentinel (KQL)
- Detection rules and correlation
- True positives, false positives and false negatives
- Triaging an alert

---

## 2. What Is a SIEM?

**SIEM** stands for **Security Information and Event Management**. It collects logs from many systems in one place, so analysts can search them and get alerts.

| Without a SIEM | With a SIEM |
|---|---|
| Log in to every machine to read its logs | Search everything in one place |
| Logs may be deleted by an attacker | Copies are stored somewhere else |
| Hard to connect events on different systems | Events can be linked together |
| Someone has to notice the problem | Rules create alerts automatically |

**Examples:** Splunk Enterprise Security, Microsoft Sentinel, IBM QRadar, Elastic Security and Wazuh.

### SIEM, EDR and SOAR

| Tool | Main job |
|---|---|
| **SIEM** | Collects and searches logs from everywhere |
| **EDR** | Watches endpoints closely and can isolate a PC |
| **SOAR** | Automates response steps using **playbooks** |

> A SIEM only knows what it's sent. If a system isn't sending logs, the SIEM can't see an attack on it.

---

## 3. From Log to Alert

| Step | What happens | Example |
|---|---|---|
| 1. **Collect** | An agent, syslog or an API sends the logs | A Windows PC forwards its Security log |
| 2. **Parse** | The text is split into fields | `user`, `source IP`, `event ID` |
| 3. **Normalise** | Different names for the same thing are made to match | `src`, `client_ip` and `IpAddress` become `source_ip` |
| 4. **Enrich** | Extra details are added | Country, asset owner, known bad IP address |
| 5. **Store and index** | Logs are saved so searches are fast | Kept for 90 days or longer |
| 6. **Correlate** | Rules look for patterns across events | Many failed logons, then a success |
| 7. **Alert** | An analyst is told to look | "Possible brute force" |

> **Time matters.** If clocks don't match, events appear in the wrong order. Systems should sync using NTP, and many teams store times in **UTC**.

---

## 4. Useful Log Sources

| Source | What it helps me see | Covered in |
|---|---|---|
| **Windows Security log** | Logons, new accounts, new processes | Day 11 |
| **Linux auth log** | SSH logins and `sudo` use | Days 08 and 09 |
| **Firewall** | Allowed and blocked connections | Day 05 |
| **DNS** | Which domains a PC looked up | Day 04 |
| **Web server / WAF** | Web attacks and scanning | Day 14 |
| **Email gateway** | Phishing emails and attachments | Day 15 |
| **EDR / antivirus** | Malware and suspicious behaviour | Days 10 and 15 |
| **Cloud and identity** | Sign-ins, MFA changes, admin actions | Day 12 |

Collecting everything is expensive and noisy, so teams start with the sources that answer the most important questions.

---

## 5. Simple Searches

Different SIEMs use different languages, but the idea is the same: **choose the data, filter it, count it, then sort it.**

**Splunk (SPL):** failed Windows logons in the last hour, counted by IP address

```text
index=windows EventCode=4625 earliest=-1h
| stats count by src_ip
| where count >= 5
| sort - count
```

**Microsoft Sentinel (KQL):** the same question

```text
SecurityEvent
| where TimeGenerated > ago(1h)
| where EventID == 4625
| summarize FailedLogons = count() by IpAddress
| where FailedLogons >= 5
| sort by FailedLogons desc
```

> Index and field names can be different in every company, so these are examples to adapt and not something to copy blindly.

**Good search habits:**

- Start with a short time range, then widen it
- Filter early, so the search is faster
- Look at a few raw events before trusting the counts
- Write down the search I used, so someone else can repeat it

---

## 6. Detection Rules

| Rule type | How it works | Example |
|---|---|---|
| **Match** | One event is enough | The Security log was cleared (1102) |
| **Threshold** | Too many of something in a short time | 5 failed logons from one IP address in 5 minutes |
| **Correlation** | Several events linked together | Many failed logons followed by a success |
| **Anomaly** | Different from normal | A user logs in at 03:00 for the first time |

**Sigma** is an open format for writing detection rules once and converting them for different SIEMs. Rules are often linked to **MITRE ATT&CK**, a public list of attacker techniques.

### Was the alert right?

| | An attack happened | No attack happened |
|---|---|---|
| **Alert** | **True positive**: investigate and respond | **False positive**: wasted time, so tune the rule |
| **No alert** | **False negative**: the most dangerous one, because nobody knows | **True negative**: all good |

**Tuning** is about balance. If a rule is too sensitive, analysts get **alert fatigue** and may miss a real attack. If it's too strict, attacks slip through.

---

## 7. Triaging an Alert

**Triage** means deciding quickly what an alert is and how urgent it is.

1. **Read** the alert: which rule fired, and why?
2. **Check the evidence** in the raw logs.
3. **Add context**: who is the user, what is the system, and is this normal for them?
4. **Look around**: what happened before and after, and on other systems?
5. **Decide**: true positive, false positive or not sure yet.
6. **Act**: close it with a reason, or escalate it.
7. **Write it down** clearly.

**A good ticket answers:** who, what, when, where, how I know, what I did, and what should happen next.

| Severity | Example |
|---|---|
| **Low** | One blocked port scan from the internet |
| **Medium** | Many failed logons with no success |
| **High** | Many failed logons, then a success |
| **Critical** | Ransomware spreading, or an attacker using a domain admin account |

---

## 8. Why This Matters for a SOC Analyst

| Task | How the SIEM helps |
|---|---|
| **Alert triage** | Shows the event and what happened around it |
| **Investigation** | Builds a timeline across several systems |
| **Threat hunting** | Lets analysts search for attacks that no rule caught |
| **Reporting** | Shows trends, such as the most common alerts |
| **Compliance** | Keeps logs for the required time |

The tool finds patterns, but the analyst still has to decide what they mean.

---

## 9. Practical Activities

I'll build a tiny "SIEM" in PowerShell using **made-up logs**. Run all the exercises in the same window, because they share the `$logs` data.

**Exercise 1: load the logs and count each event type**

```powershell
$logs = @'
Time,EventId,User,SourceIp,Computer
09:00:05,4624,amina,10.0.0.21,PC-21
09:01:10,4625,ben,10.0.0.34,PC-34
09:01:22,4625,ben,10.0.0.34,PC-34
09:01:40,4624,ben,10.0.0.34,PC-34
09:05:01,4625,admin,203.0.113.25,SRV-01
09:05:04,4625,admin,203.0.113.25,SRV-01
09:05:07,4625,admin,203.0.113.25,SRV-01
09:05:10,4625,admin,203.0.113.25,SRV-01
09:05:13,4625,admin,203.0.113.25,SRV-01
09:05:16,4625,admin,203.0.113.25,SRV-01
09:05:19,4624,admin,203.0.113.25,SRV-01
09:10:00,4625,amina,198.51.100.7,SRV-02
09:12:00,4625,ben,198.51.100.7,SRV-02
09:14:00,4625,chloe,198.51.100.7,SRV-02
09:16:00,4625,dev,198.51.100.7,SRV-02
09:20:00,4624,chloe,10.0.0.45,PC-45
'@ | ConvertFrom-Csv
$logs | Group-Object EventId | Select-Object Name, Count
```

**Exercise 2: a threshold rule** (5 or more failed logons from one IP address)

```powershell
$logs | Where-Object EventId -eq 4625 | Group-Object SourceIp | Where-Object Count -ge 5 | Select-Object Name, Count
```

**Exercise 3: a correlation rule** (a success after 5 or more failures from the same IP address)

```powershell
$noisy = $logs | Where-Object EventId -eq 4625 | Group-Object SourceIp | Where-Object Count -ge 5
foreach ($n in $noisy) {
    $lastFail = ($n.Group | Select-Object -Last 1).Time
    $logs | Where-Object { $_.EventId -eq 4624 -and $_.SourceIp -eq $n.Name -and $_.Time -gt $lastFail }
}
```

**Exercise 4: make the threshold too low** (2 instead of 5) and see who else appears

```powershell
$logs | Where-Object EventId -eq 4625 | Group-Object SourceIp | Where-Object Count -ge 2 | Select-Object Name, Count
```

**Exercise 5: find password spraying** (one IP address failing on 3 or more different users)

```powershell
$logs | Where-Object EventId -eq 4625 | Group-Object SourceIp | ForEach-Object {
    [pscustomobject]@{ SourceIp = $_.Name; Users = @($_.Group.User | Sort-Object -Unique).Count }
} | Where-Object Users -ge 3
```

**Exercise 6: write a short ticket** for the most serious alert, using the questions in Section 7.

---

## 10. Practical Observations

> Results from running exercises 1 to 5 on my Windows PC on 2026-12-29, using the made-up logs above. Exercise 6 is still to be filled in by me.

- Successful and failed logons in the sample: 4 successful (4624) and 12 failed (4625).
- IP address caught by the threshold rule: `203.0.113.25`, with 6 failed logons.
- Did the correlation rule find a success afterwards? Yes, `admin` logged on to `SRV-01` at 09:05:19, just 3 seconds after the last failure.
- Extra IP addresses when the threshold was 2: `10.0.0.34`, which looks like Ben mistyping a password (a false positive), and `198.51.100.7`, which needed a closer look.
- Password spraying found: `198.51.100.7` failed on 4 different users. The first rule missed it because there were only 4 failures, so that was a false negative.
- My ticket for the most serious alert: _To be filled_

---

## 11. Knowledge Check

1. What does a SIEM do?
   - _My answer:_ It collects logs in one place so they can be searched and turned into alerts.
2. Why do logs need to be normalised?
   - _My answer:_ Different systems use different names for the same thing, so they need to match before I can search them together.
3. What's the difference between a threshold rule and a correlation rule?
   - _My answer:_ A threshold counts one kind of event; correlation links different events together.
4. What is a false positive?
   - _My answer:_ An alert for something that turned out not to be an attack.
5. Why is a false negative dangerous?
   - _My answer:_ A real attack happened and nobody was alerted.
6. What is alert fatigue?
   - _My answer:_ Getting so many alerts that real ones are easier to miss.
7. Why do clocks need to match across systems?
   - _My answer:_ Otherwise the events look out of order and the timeline is wrong.
8. Which is more urgent: 50 failed logons, or 6 failed logons followed by a success?
   - _My answer:_ Usually the 6 followed by a success, because the attacker may already be in.

---

## 12. What I Learned

1. A SIEM is only as good as the logs it receives and the rules it runs.
2. One rule can't catch everything, so different attacks need different rules.
3. Finding an alert is only the start. The real work is checking the evidence and adding context.

---

## 13. Challenges Faced

_To be filled in: anything that was confusing about log collection, searches, rules or triage._

---

## 14. Tomorrow's Goal

**Day 17 — MITRE ATT&CK and the Cyber Kill Chain** _(suggested)_: tactics and techniques, mapping alerts to them, and following an attack from start to finish.
