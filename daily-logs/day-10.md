# Day 10 – Windows Fundamentals for Defenders

**Date:** 2026-12-23
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Understand the parts of Windows a defender checks most: users and groups, processes, services, the registry, important folders and basic PowerShell. Most company workstations run Windows, so these are the places a SOC analyst looks first.

**Topics studied:**

- Windows users, groups, SIDs and built-in accounts
- User Account Control (UAC)
- Processes: Task Manager and normal vs suspicious processes
- Services and start types
- The registry and its hives
- Persistence locations: Run keys, Startup folder and scheduled tasks
- Important Windows folders
- PowerShell basics: cmdlets, `Get-Help` and the pipeline

---

## 2. Users, Groups and SIDs

| Concept | Meaning |
|---|---|
| **Local user** | An account that exists only on this computer |
| **Domain user** | An account managed centrally by Active Directory (common in companies) |
| **Group** | A set of users sharing permissions, e.g. `Administrators`, `Users`, `Remote Desktop Users` |
| **SID** | Security Identifier: a unique ID Windows uses internally for every user and group, e.g. `S-1-5-21-...-1001` |

### Built-in and special accounts

| Account | What it is |
|---|---|
| **Administrator** | Built-in admin account (SID ends in `-500`); disabled by default on Windows 10/11 |
| **Guest** | Very limited account; disabled by default |
| **SYSTEM** (`S-1-5-18`) | The most powerful account on the machine; used by the OS and many services |
| **LOCAL SERVICE** / **NETWORK SERVICE** | Lower-privilege accounts that services run as |

### UAC: User Account Control

Even an admin normally runs with **standard rights**. When something needs admin power, Windows shows the UAC prompt ("Do you want to allow this app to make changes?"). This follows the **least privilege** idea from Day 08's `sudo`.

### User and group commands

| Command | What it shows |
|---|---|
| `whoami` | Which account I'm using |
| `whoami /groups` | All groups my account belongs to |
| `whoami /priv` | Special privileges my account has |
| `net user` | All local user accounts |
| `net localgroup administrators` | Who is in the local Administrators group |
| `Get-LocalUser` | PowerShell: local users and whether they're enabled |
| `Get-LocalGroupMember Administrators` | PowerShell: members of the Administrators group |

---

## 3. Processes

Open **Task Manager** with `Ctrl+Shift+Esc`. The **Details** tab shows PID, status, user and memory for every process.

### Normal Windows processes to know

| Process | What it does | What "normal" looks like |
|---|---|---|
| `System` | The Windows kernel | Always **PID 4** |
| `smss.exe` | Session Manager: starts user sessions | Runs from `C:\Windows\System32` |
| `csrss.exe` | Client/Server Runtime: handles windows and consoles | Usually one per session |
| `wininit.exe` | Starts key system processes at boot | Only one instance |
| `services.exe` | Service Control Manager: starts and stops services | Only one; parent of `svchost.exe` |
| `lsass.exe` | Handles logins and passwords | **Only one**, started by `wininit.exe`; attackers target it to steal credentials |
| `svchost.exe` | Hosts Windows services | Many copies is normal, but **parent should be `services.exe`** and path `C:\Windows\System32` |
| `winlogon.exe` | Handles logon and logoff | One per session |
| `explorer.exe` | The desktop, taskbar and File Explorer | One per logged-in user, from `C:\Windows` |

> **Red flags:** misspelled names (`scvhost.exe`, `lsas.exe`), system processes running from the wrong folder (e.g. `svchost.exe` in `AppData`), more than one `lsass.exe`, or a wrong parent process.

### Process commands

```powershell
Get-Process                                              # all running processes
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10   # top CPU users
Get-CimInstance Win32_Process | Select-Object ProcessId, ParentProcessId, Name, CommandLine
tasklist /v                                              # cmd: processes with user and window title
```

`Get-CimInstance Win32_Process` is useful because it shows the **parent process ID** and the **full command line**, which Task Manager doesn't show by default.

---

## 4. Services

A **service** is a background program, like Linux daemons from Day 09. Open the Services window with `services.msc`.

| Start type | Meaning |
|---|---|
| **Automatic** | Starts at boot |
| **Automatic (Delayed Start)** | Starts shortly after boot |
| **Manual** | Starts only when something needs it |
| **Disabled** | Can't start |

### Service commands

```powershell
Get-Service                                              # all services and their status
Get-Service | Where-Object Status -eq 'Running'          # only running services
Get-Service -Name WinDefend                              # check Microsoft Defender's service
Get-CimInstance Win32_Service | Select-Object Name, StartMode, State, PathName   # include the program path
sc query                                                 # cmd: list running services
```

> Attackers often install a **new service** so their malware starts automatically. A service with a strange name, or a `PathName` pointing to `AppData`, `Temp` or `ProgramData`, is worth investigating.

---

## 5. The Registry

The **registry** is Windows' central database of settings. Open it with `regedit`.

| Hive | Short name | Holds |
|---|---|---|
| `HKEY_LOCAL_MACHINE` | `HKLM` | Settings for the whole computer (hardware, software, services) |
| `HKEY_CURRENT_USER` | `HKCU` | Settings for the logged-in user |
| `HKEY_USERS` | `HKU` | Settings for all user profiles |
| `HKEY_CLASSES_ROOT` | `HKCR` | File associations (which program opens which file type) |
| `HKEY_CURRENT_CONFIG` | `HKCC` | Current hardware profile |

### Reading the registry

```powershell
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run'
Get-ItemProperty 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Run'
reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run     # cmd version
```

> ⚠️ Only **read** the registry while learning. Changing the wrong value can break Windows.

---

## 6. Common Persistence Locations

**Persistence** = how malware makes sure it runs again after a reboot. These are the first places to check:

| Location | How to check |
|---|---|
| **Run / RunOnce registry keys** (`HKCU` and `HKLM` `...\CurrentVersion\Run`) | `Get-ItemProperty` (above) |
| **Startup folder** | `Win+R` → `shell:startup` (current user) or `shell:common startup` (all users) |
| **Scheduled tasks** | `Get-ScheduledTask`, `schtasks /query /fo LIST /v`, or Task Scheduler (`taskschd.msc`) |
| **Services** | `Get-CimInstance Win32_Service` (check `PathName`) |
| **Task Manager → Startup apps** | Quick list of programs that start at login |

---

## 7. Important Windows Folders

| Folder | What's there | Why it matters |
|---|---|---|
| `C:\Windows\System32` | Core Windows programs and DLLs | Legit system processes run from here; fakes elsewhere are suspicious |
| `C:\Program Files` / `C:\Program Files (x86)` | Installed 64-bit / 32-bit programs | Needs admin to write, so less abused |
| `C:\ProgramData` | Shared app data (hidden) | Writable by programs; sometimes used by malware |
| `C:\Users\<name>\AppData\Local` and `\Roaming` | Per-user app data (hidden) | A very common place for malware to hide, since no admin is needed |
| `%TEMP%` (`C:\Users\<name>\AppData\Local\Temp`) | Temporary files | Downloaded malware often runs from here, like `/tmp` on Linux |
| `C:\Users\<name>\Downloads` | Downloaded files | Where phishing attachments usually land |

---

## 8. PowerShell Basics

PowerShell commands are called **cmdlets** and follow a **Verb-Noun** pattern: `Get-Process`, `Get-Service`, `Stop-Process`.

| Command | What it does |
|---|---|
| `Get-Help Get-Process -Examples` | Shows examples for a cmdlet |
| `Get-Command *service*` | Finds cmdlets with "service" in the name |
| `Get-Member` | Shows the properties of an object, e.g. `Get-Process \| Get-Member` |
| `Where-Object` | Filters results, e.g. `Where-Object Status -eq 'Running'` |
| `Select-Object` | Picks columns or the first N items |
| `Sort-Object` | Sorts results |
| `Export-Csv` | Saves results to a CSV file for a report |

The **pipeline** (`|`) passes **objects** (not just text, unlike Linux) from one cmdlet to the next:

```powershell
Get-Service | Where-Object Status -eq 'Running' | Sort-Object DisplayName | Select-Object -First 5
```

> Attackers also love PowerShell. Long **encoded commands** (`powershell -enc <base64>`) or PowerShell downloading files from the internet are classic warning signs in SOC alerts.

---

## 9. Why This Matters for a SOC Analyst

| What I might see | Why it's suspicious |
|---|---|
| A new user added to the Administrators group | Attacker giving themselves admin rights |
| A process with a misspelled system name, or running from `AppData`/`Temp` | Malware pretending to be a Windows process |
| `svchost.exe` whose parent isn't `services.exe` | Fake `svchost.exe` |
| Anything accessing `lsass.exe` memory | Credential dumping (e.g. Mimikatz) |
| A new service or scheduled task with a random name | Persistence |
| Unknown entries in the Run registry keys | Malware set to start at login |
| `powershell -enc ...` in a command line | Hidden or obfuscated attacker commands |
| Microsoft Defender's service stopped or disabled | Attackers often switch off antivirus first |

---

## 10. Practical Activities

Run these in **Windows PowerShell**. None of them change anything; they only read information.

```powershell
whoami
whoami /groups
Get-LocalUser
Get-LocalGroupMember Administrators
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-CimInstance Win32_Process -Filter "Name='svchost.exe'" | Select-Object ProcessId, ParentProcessId -First 3
Get-Process -Name lsass
Get-Service | Where-Object Status -eq 'Running' | Measure-Object
Get-Service -Name WinDefend
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run'
Get-ScheduledTask | Where-Object State -eq 'Ready' | Measure-Object
```

Also open **Task Manager** (`Ctrl+Shift+Esc`) → **Details** and **Startup apps**, and **`services.msc`**.

---

## 11. Practical Observations

> Results from running the commands on my Windows PC on 2026-12-23 (account and computer names left out on purpose).

- My account and whether it's in the Administrators group: Yes, my everyday account is a local admin, and the Administrators group has 2 members in total.
- Number of local user accounts (and which are disabled): 6 accounts. The built-in Administrator, Guest, DefaultAccount and WDAGUtilityAccount are all disabled; only my account and a `postgres` account (created by PostgreSQL) are enabled.
- Process using the most CPU: `System` (PID 4), followed by my Brave browser and `MsMpEng` (Microsoft Defender's scanner).
- Parent process of `svchost.exe` (should be `services.exe`): `services.exe`, for all 40 copies, and every one runs from `C:\Windows\System32`, so they all look legit. There's only 1 `lsass.exe`, which is normal too.
- Number of running services: 96.
- Status of the `WinDefend` service: Running, with start type Automatic, so Defender is on.
- One program in my HKCU Run key or Startup apps: Discord. There are 10 entries in total, including Google Drive and NVIDIA Broadcast.

> Remove usernames or computer names I don't want public before writing them here.

---

## 12. Knowledge Check

1. What is a SID?
   - _My answer:_ A unique ID number Windows gives every user and group behind the scenes.
2. What does UAC do?
   - _My answer:_ It asks for permission before something gets admin rights, so programs can't quietly take over.
3. Which process handles logins and is a favourite target for stealing passwords?
   - _My answer:_ `lsass.exe`.
4. How can you tell a fake `svchost.exe` from a real one?
   - _My answer:_ The real one runs from `C:\Windows\System32` and its parent is `services.exe`; anything else is suspicious.
5. What's the difference between HKLM and HKCU?
   - _My answer:_ HKLM holds settings for the whole computer, HKCU only for the user who's logged in.
6. Name two places malware uses to start automatically.
   - _My answer:_ The Run keys in the registry and scheduled tasks (services and the Startup folder too).
7. What pattern do PowerShell cmdlet names follow?
   - _My answer:_ Verb-Noun, like `Get-Process` or `Stop-Service`.
8. Why is `powershell -enc` suspicious?
   - _My answer:_ It runs a Base64-encoded command, which attackers use to hide what they're really doing.

---

## 13. What I Learned

1. Windows controls access with users, groups and SIDs, and UAC keeps even admins on normal rights until they really need more.
2. Knowing what normal processes look like (`lsass.exe`, `svchost.exe`, `services.exe`) makes fake or misplaced ones easy to spot.
3. Run keys, scheduled tasks, services and folders like `AppData` and `Temp` are the first places to look for malware persistence.

---

## 14. Challenges Faced

_To be filled in: anything that was confusing about Windows users, processes, services, the registry or PowerShell._

---

## 15. Tomorrow's Goal

**Day 11 — Windows Event Logs** _(suggested)_: Event Viewer, key Event IDs (4624, 4625, 4688, 4720, 7045) and `Get-WinEvent`.
