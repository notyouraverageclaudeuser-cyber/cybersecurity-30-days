# Day 11 – Windows Event Logs

**Date:** 2026-12-24
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Learn where Windows records what happens on a computer, which Event IDs matter most for security, and how to search the logs with Event Viewer and PowerShell.

**Topics studied:**

- What Windows Event Logs are and where they're stored
- The main logs: Security, System, Application and PowerShell
- The parts of an event
- Key Event IDs for logons, accounts, processes, services and log clearing
- Logon types and failed logon codes
- Audit policy: why some events are missing
- Searching logs with Event Viewer and `Get-WinEvent`
- Reading events together to spot an attack

---

## 2. What Are Windows Event Logs?

Windows writes a record, called an **event**, when something notable happens: a logon, a service being installed, an app crashing. It's the Windows version of `/var/log` from Day 09.

- **Open Event Viewer:** `Win+R` → `eventvwr.msc`
- **Stored in:** `C:\Windows\System32\winevt\Logs\` as `.evtx` files

| Log | What it records | Who can read it |
|---|---|---|
| **Security** | Logons, account changes, process creation, log clearing | Administrators only |
| **System** | Windows components, drivers and services | Normal users too |
| **Application** | Events from installed programs, such as crashes | Normal users too |
| **Microsoft-Windows-PowerShell/Operational** | PowerShell activity, including script contents | Under *Applications and Services Logs* |
| **Microsoft-Windows-Windows Defender/Operational** | Malware detections and Defender setting changes | Under *Applications and Services Logs* |

### Parts of an event

| Field | Meaning |
|---|---|
| **Event ID** | The number for that type of event, e.g. `4625` = failed logon |
| **Time created** | When it happened |
| **Source / Provider** | The component that wrote it |
| **Level** | Information, Warning, Error or Critical. Security events show *Audit Success* or *Audit Failure* instead |
| **Computer** | Which machine it happened on |
| **Description** | The details: account, IP address, process and more |

> An Event ID is only unique within its **source**. Always check the log and the source, not just the number.

---

## 3. Key Event IDs

### Logons (Security log)

| Event ID | Meaning | Why a SOC cares |
|---|---|---|
| **4624** | Successful logon | Who got in, how, and from where |
| **4625** | Failed logon | Many of these can mean password guessing |
| **4634** / **4647** | Logoff / logoff started by the user | Helps work out how long a session lasted |
| **4648** | Logon using explicitly entered credentials (e.g. `runas`) | Can show an attacker using stolen credentials |
| **4672** | Special privileges given to a new logon | An admin-level logon happened |

### Accounts and groups (Security log)

| Event ID | Meaning | Why a SOC cares |
|---|---|---|
| **4720** | User account created | Possible backdoor account |
| **4722** / **4725** | Account enabled / disabled | A dormant account being switched on |
| **4724** | Attempt to reset an account's password | Possible account takeover |
| **4726** | User account deleted | Possible clean-up after an attack |
| **4732** | Member added to a local security group | Someone may have been made an administrator |
| **4740** | Account locked out | Often caused by password guessing |

### Programs, persistence and covering tracks

| Event ID | Log | Meaning |
|---|---|---|
| **4688** | Security | A new process was created |
| **4698** | Security | A scheduled task was created |
| **7045** | System | A new service was installed |
| **4697** | Security | A service was installed (the Security log's version) |
| **4104** | PowerShell/Operational | The contents of a PowerShell script block |
| **1116** | Windows Defender/Operational | Defender detected malware |
| **1102** | Security | **The Security log was cleared** |
| **104** | System | Another event log was cleared |

---

## 4. Logon Types and Failure Codes

Events 4624 and 4625 include a **Logon Type**, which says *how* someone logged on.

| Type | Name | Example |
|---|---|---|
| **2** | Interactive | Signing in at the keyboard |
| **3** | Network | Opening a shared folder on another PC |
| **4** | Batch | A scheduled task running |
| **5** | Service | A service starting |
| **7** | Unlock | Unlocking the screen |
| **10** | RemoteInteractive | Remote Desktop (RDP) |
| **11** | CachedInteractive | Signing in to a domain laptop while offline |

> Type 5 logons happen all the time and are usually normal. Type 10 from an unknown IP address is worth a look. Failed RDP attempts can also appear as type 3, so check both.

Event 4625 also has a **Sub Status** code that gives the reason for the failure:

| Code | Reason | What a lot of them can mean |
|---|---|---|
| `0xC0000064` | The username doesn't exist | Someone is guessing usernames |
| `0xC000006A` | Right username, wrong password | Password guessing, or just a typo |
| `0xC0000072` | The account is disabled | Someone is trying an old account |
| `0xC0000234` | The account is locked out | Too many failed attempts |

---

## 5. Audit Policy: Why Some Events Are Missing

Windows doesn't record everything by default. The **audit policy** decides which Security events get written.

- **4688** (process creation) is normally **off** by default. Recording the full command line needs a second setting. A few 4688 events for early startup processes can still appear at each boot.
- **4698** (scheduled task created) also needs its audit setting turned on.
- Logs have a **maximum size**. When a log is full, the oldest events are overwritten.

```powershell
auditpol /get /category:*      # show the current audit policy (needs admin)
```

> **No event doesn't always mean nothing happened.** It may not have been recorded, or it may have been overwritten. That's one reason companies send their logs to a central **SIEM**.

---

## 6. Searching Logs

### In Event Viewer

1. Open **Windows Logs → Security** (run Event Viewer as administrator).
2. Click **Filter Current Log...** on the right.
3. Type one or more Event IDs, e.g. `4624,4625`, and click **OK**.

### In PowerShell with `Get-WinEvent`

Reading the Security log needs PowerShell opened with **Run as administrator**.

```powershell
# The 5 newest failed logons
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 5

# Successful logons in the last 24 hours, counted by logon type
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624; StartTime=(Get-Date).AddDays(-1)} |
  Group-Object { $_.Properties[8].Value } | Sort-Object Count -Descending | Select-Object Count, Name

# Services installed in the last 30 days
Get-WinEvent -FilterHashtable @{LogName='System'; Id=7045; StartTime=(Get-Date).AddDays(-30)} |
  Select-Object TimeCreated, @{n='Service';e={$_.Properties[0].Value}}, @{n='Path';e={$_.Properties[1].Value}}

# Has the Security log been cleared?
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=1102}

# Read a saved log file
Get-WinEvent -Path .\sample.evtx -MaxEvents 10
```

- `-FilterHashtable` is much faster than getting everything and filtering with `Where-Object`.
- **"No events were found that match the specified selection criteria"** isn't a crash. It means there were no matches.

---

## 7. Putting Events Together

One event rarely proves an attack. The **order** of events tells the story. This is a made-up example:

| Order | Event | What it suggests |
|---|---|---|
| 1 | Many **4625** from one IP address | Password guessing |
| 2 | **4624** type 10 from the same IP | A guess worked, and they're in over RDP |
| 3 | **4672** | The account has admin-level rights |
| 4 | **4720**, then **4732** | A new account was created and added to a group |
| 5 | **7045** | A service was installed so they can stay in |
| 6 | **1102** | The Security log was cleared to hide the evidence |

**Brute force vs password spraying:**

| Attack | Pattern in the logs |
|---|---|
| **Brute force** | Many failures against **one** account |
| **Password spraying** | A few failures each against **many** accounts |

---

## 8. Why This Matters for a SOC Analyst

| What I might see | Possible meaning | Possible harmless reason |
|---|---|---|
| A burst of 4625 events | Password guessing | An old saved password on a phone or app |
| 4624 at 3 a.m. | A stolen account in use | A scheduled job or a night shift |
| 4720 with no request behind it | A backdoor account | IT setting up a new starter |
| 7045 with a path in `Temp` or `AppData` | Malware persistence | A badly made installer |
| 4104 with encoded or download commands | A malicious script | An admin's automation script |
| 1102 | Covering tracks | Planned maintenance |

A good analyst checks **who, what, when, where and how** before deciding if an alert is real.

---

## 9. Practical Activities

Commands for practice, in PowerShell opened with **Run as administrator**:

```powershell
Get-WinEvent -ListLog Security, System, Application | Select-Object LogName, RecordCount, MaximumSizeInBytes
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 5
Get-WinEvent -FilterHashtable @{LogName='System'; Id=7045} -MaxEvents 5
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=1102} -MaxEvents 5
auditpol /get /category:*
```

**Make a failed logon on purpose (on my own PC only):**

1. Run `runas /user:fakeuser cmd` and type any made-up password. It should fail, because `fakeuser` doesn't exist. If `runas` says the service can't be started, use `net use \\localhost\IPC$ made-up-password /user:fakeuser` instead.
2. Look for the new event:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 1 | Format-List TimeCreated, Message
```

3. Find the account name, logon type and Sub Status code in the message.

---

## 10. Practical Observations

> Results from running the checks on my Windows PC on 2026-12-24 (names, SIDs and IP addresses left out on purpose).

- Number of events in my Security log: 32,327, going back to 12 December. The log's maximum size is 20 MB.
- Most common logon type in the last 24 hours: Type 5 (service) with 228 logons, compared with only 10 of type 2 (interactive).
- Number of failed logons (4625) in the last 7 days: 7 before the test. Six were a wrong password for a real account and one was for a disabled account, and all came from this PC.
- Sub Status code from my `fakeuser` test: `0xC0000064` (the username doesn't exist), logon type 3. `runas` couldn't be used because the Secondary Logon service is disabled on this PC, so the test used `net use` instead.
- Newest service installed (7045): `EasyAntiCheat_EOSSys`, a game anti-cheat driver in `Program Files (x86)`, installed the same day.
- Has my Security log ever been cleared (1102)? No 1102 events in the current log, which only goes back to 12 December.
- Is process creation auditing (4688) turned on? No, it's set to "No Auditing". The recent 4688 events I checked were all startup processes like `smss.exe` and `csrss.exe`.

> Remove usernames, computer names, SIDs and IP addresses before writing results here, and don't upload `.evtx` files to this repo.

---

## 11. Knowledge Check

1. What does Event ID 4625 mean?
   - _My answer:_ Someone tried to log on and failed.
2. What's the difference between 4624 and 4672?
   - _My answer:_ 4624 is any successful logon; 4672 shows that the logon got admin-level privileges.
3. Which logon type is Remote Desktop?
   - _My answer:_ Type 10.
4. Which event shows that a new service was installed?
   - _My answer:_ 7045 in the System log.
5. Why is Event ID 1102 a big deal?
   - _My answer:_ It means the Security log was cleared, which attackers do to hide what they did.
6. Why might there be few or no 4688 events on a PC?
   - _My answer:_ Process creation auditing is normally off, so Windows only records a few at startup.
7. How are brute force and password spraying different in the logs?
   - _My answer:_ Brute force is lots of failures on one account; spraying is a few failures on lots of accounts.
8. Why do companies send logs to a SIEM?
   - _My answer:_ So the logs are all in one place, and there's still a copy if an attacker clears them on the PC.

---

## 12. What I Learned

1. Windows keeps its records in different logs, and the Security log is the main one for logons and account changes.
2. Event IDs are quick clues, but the logon type, the account and the order of events tell the real story.
3. A missing event doesn't prove nothing happened, because auditing might be off or the log might have been overwritten or cleared.

---

## 13. Challenges Faced

_To be filled in: anything that was confusing about Event Viewer, Event IDs or `Get-WinEvent`._

---

## 14. Tomorrow's Goal

**Day 12 — Security Fundamentals** _(suggested)_: the CIA triad, defence in depth, least privilege, AAA and common attack types.
