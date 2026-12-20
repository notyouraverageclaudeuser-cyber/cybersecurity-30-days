# Day 7 – Linux Fundamentals I: Filesystem and Navigation

**Date:** 2026-12-20
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Get comfortable with the Linux filesystem and the basic commands for moving around, managing files and finding things from the terminal.

**Topics studied:**

- Why Linux matters in cybersecurity
- The Linux filesystem hierarchy (`/`, `/etc`, `/home`, `/var/log`, `/tmp` and more)
- Absolute vs relative paths and special path shortcuts
- Navigation: `pwd`, `ls`, `cd`
- Managing files: `mkdir`, `touch`, `cp`, `mv`, `rm`
- Searching: `find`
- Reading files: `cat`, `less`, `head`, `tail`
- Getting help: `man` and `--help`

---

## 2. Why Linux Matters for a SOC Analyst

- Most web servers, cloud machines and network devices run Linux.
- Many security tools (SIEMs, IDS like Suricata/Snort, Wireshark's `tshark`, Zeek) run on Linux.
- Security-focused distros like **Kali Linux** and **Security Onion** are Linux-based.
- During investigations I'll need to read Linux logs, check users and look for suspicious files, all from the command line.

### Linux vs Windows: quick differences

| | Windows | Linux |
|---|---|---|
| Top of the filesystem | Drive letters (`C:\`, `F:\`) | One tree starting at `/` (root) |
| Path separator | Backslash `\` | Forward slash `/` |
| Case-sensitive names? | No (`File.txt` = `file.txt`) | **Yes** (`File.txt` ≠ `file.txt`) |
| Hidden files | A file attribute | Name starts with a dot, e.g. `.bashrc` |
| Admin account | Administrator | `root` (or `sudo` for one command) |

---

## 3. The Linux Filesystem Hierarchy

Everything in Linux lives under one root directory: `/`.

| Directory | What it holds | Why it matters for security |
|---|---|---|
| `/` | Root of the whole filesystem | Starting point for every absolute path |
| `/bin`, `/usr/bin` | Everyday user commands (`ls`, `cp`, `cat`) | Replaced binaries here can hide malware |
| `/sbin`, `/usr/sbin` | System/admin commands | Admin tools attackers may misuse |
| `/etc` | System configuration files | `/etc/passwd` (user accounts), `/etc/shadow` (password hashes), `/etc/hosts` |
| `/home` | Personal folders of normal users (`/home/<user>`) | User files, `.bash_history` shows past commands |
| `/root` | Home folder of the `root` user | Should only be accessible by root |
| `/var` | Data that changes often | `/var/log` holds the **log files**, a SOC analyst's best friend |
| `/var/log` | System and application logs | `auth.log` (Debian/Ubuntu) or `secure` (RHEL/CentOS) record logins and `sudo` use |
| `/tmp` | Temporary files, writable by everyone | A favourite spot for attackers to drop scripts and malware |
| `/opt` | Optional / third-party software | Manually installed tools |
| `/dev` | Device files (disks, terminals) | `/dev/null` is the "black hole" that discards output |
| `/proc` | Virtual files with live info about running processes | Useful for checking what a process is doing |
| `/boot` | Files needed to boot (kernel, bootloader) | Tampering here can mean a rootkit |
| `/mnt`, `/media` | Mount points for USB drives and other disks | Removable media investigations |

---

## 4. Paths

| Type | Starts with | Example | Meaning |
|---|---|---|---|
| **Absolute path** | `/` | `/var/log/auth.log` | The full address from root; works from anywhere |
| **Relative path** | Anything else | `logs/today.txt` | Relative to the folder I'm currently in |

### Path shortcuts

| Symbol | Meaning | Example |
|---|---|---|
| `~` | My home directory | `cd ~` |
| `.` | The current directory | `./script.sh` |
| `..` | The parent directory (one level up) | `cd ..` |
| `-` | The previous directory I was in | `cd -` |

---

## 5. Navigation Commands

### `pwd`: print working directory
```bash
pwd
```
Shows the full path of the folder I'm in right now, e.g. `/home/student`.

### `ls`: list files
```bash
ls          # list files in the current folder
ls -l       # long format: permissions, owner, size, date
ls -a       # include hidden files (names starting with .)
ls -lah     # long format + hidden files + human-readable sizes (K, M, G)
ls /etc     # list a different folder without moving there
```

**Reading `ls -l` output:**

```text
-rw-r--r--  1  student  student  220  Dec 20 10:15  notes.txt
│           │  │        │        │    │             └─ name
│           │  │        │        │    └─ last modified
│           │  │        │        └─ size in bytes
│           │  │        └─ group
│           │  └─ owner
│           └─ number of links
└─ type + permissions (first character: - = file, d = directory, l = link)
```

### `cd`: change directory
```bash
cd /var/log     # go to an absolute path
cd Documents    # go into a folder inside the current one
cd ..           # go up one level
cd ~            # go to my home folder (plain `cd` does the same)
cd -            # jump back to the previous folder
```

---

## 6. Managing Files and Folders

| Command | What it does | Example |
|---|---|---|
| `mkdir` | Make a directory | `mkdir labs` |
| `mkdir -p` | Make nested directories in one go | `mkdir -p labs/day07/notes` |
| `touch` | Create an empty file (or update its timestamp) | `touch notes.txt` |
| `cp` | Copy a file | `cp notes.txt backup.txt` |
| `cp -r` | Copy a whole directory | `cp -r labs labs-backup` |
| `mv` | Move **or rename** a file | `mv notes.txt day07.txt` |
| `rm` | Delete a file (no Recycle Bin!) | `rm backup.txt` |
| `rm -i` | Ask before deleting each file | `rm -i *.txt` |
| `rm -r` | Delete a directory and everything in it | `rm -r labs-backup` |
| `rmdir` | Delete an **empty** directory | `rmdir old` |

> ⚠️ **Be careful with `rm -rf`**: it deletes everything without asking and can't be undone. Never run it on `/` or with a path I'm not 100% sure about.

---

## 7. Finding Files with `find`

```bash
find . -name "notes.txt"              # search the current folder and below by exact name
find /home -name "*.txt"              # all .txt files under /home
find / -name "*.log" 2>/dev/null      # search everywhere, hide "Permission denied" errors
find . -type d                        # only directories
find . -type f -size +10M             # files bigger than 10 MB
find /tmp -mtime -1                   # files in /tmp modified in the last 24 hours
```

- `2>/dev/null` sends error messages to the "black hole" so only real results show.
- `-mtime -1` is really useful in investigations to see what changed recently.

---

## 8. Reading Files and Getting Help

| Command | What it does | Example |
|---|---|---|
| `cat` | Print a whole file | `cat /etc/hostname` |
| `less` | Scroll through a long file (`q` to quit, `/word` to search) | `less /var/log/syslog` |
| `head` | First 10 lines (or `-n 20` for 20) | `head -n 20 notes.txt` |
| `tail` | Last 10 lines | `tail /var/log/auth.log` |
| `tail -f` | Follow a file live as new lines are added (`Ctrl+C` to stop) | `tail -f /var/log/auth.log` |
| `man` | Full manual page for a command | `man ls` |
| `--help` | Quick usage summary | `ls --help` |
| `history` | List my previous commands | `history` |
| `clear` | Clear the terminal screen | `clear` (or `Ctrl+L`) |

---

## 9. How This Is Used in SOC Work

| Task | Command example |
|---|---|
| Check recent login attempts | `tail -n 50 /var/log/auth.log` |
| Watch logins live during an incident | `tail -f /var/log/auth.log` |
| List all user accounts | `cat /etc/passwd` |
| Look for recently dropped files | `find /tmp -mtime -1` |
| Find hidden files in a user's home | `ls -la /home/<user>` |
| See what a user ran | `cat /home/<user>/.bash_history` |

---

## 10. Practical Activities

Where to practise: an **Ubuntu VM**, **WSL** (Windows Subsystem for Linux), or **Git Bash** on Windows. Git Bash supports most of these commands, but it isn't a real Linux system, so folders like `/var/log` and `/etc/passwd` won't match a real Linux machine.

Practice exercise:

```bash
pwd
ls -la ~
mkdir -p ~/labs/day07
cd ~/labs/day07
touch notes.txt
cp notes.txt backup.txt
mv backup.txt old-notes.txt
ls -l
find ~/labs -name "*.txt"
rm old-notes.txt
cd ..
pwd
```

On a real Linux system, also try:

```bash
ls /
ls -l /etc/passwd
tail -n 20 /var/log/auth.log     # may need: sudo tail -n 20 /var/log/auth.log
```

---

## 11. Practical Observations

> ⚠️ **To be filled in by me after practising.** No results have been recorded yet.

- Where I practised (Ubuntu VM / WSL / Git Bash): _To be filled_
- My home directory path from `pwd`: _To be filled_
- One hidden file I found with `ls -la ~`: _To be filled_
- Files found by `find ~/labs -name "*.txt"`: _To be filled_
- Something new I noticed in the `/` (root) folder listing: _To be filled_

---

## 12. Knowledge Check

1. What is the root directory in Linux?
   - _My answer:_ `/`, the very top folder that everything else lives under.
2. What's the difference between an absolute and a relative path?
   - _My answer:_ An absolute path starts from `/` and works from anywhere; a relative path starts from wherever I am right now.
3. What does `cd ..` do?
   - _My answer:_ It moves me up one folder, to the parent directory.
4. How do I see hidden files?
   - _My answer:_ `ls -a` (or `ls -la` for the detailed view), since hidden files start with a dot.
5. How do I rename a file in Linux?
   - _My answer:_ With `mv`, e.g. `mv old.txt new.txt`; there's no separate rename command.
6. Where are log files usually stored?
   - _My answer:_ In `/var/log`.
7. Why is `/tmp` interesting to a SOC analyst?
   - _My answer:_ Anyone can write to it, so attackers often drop their scripts or malware there.
8. Which command finds files modified in the last day?
   - _My answer:_ `find <folder> -mtime -1`, e.g. `find /tmp -mtime -1`.

---

## 13. What I Learned

1. Linux has one big folder tree starting at `/`, and folders like `/etc`, `/home`, `/var/log` and `/tmp` each have a clear job.
2. `pwd`, `ls` and `cd` are how I find my way around, and `cp`, `mv`, `rm` and `find` handle files, with `rm` deleting things for good.
3. For SOC work, knowing where logs, user accounts and temp files live makes it much quicker to investigate a Linux machine.

---

## 14. Challenges Faced

_To be filled in: anything that was confusing about the Linux filesystem or commands._

---

## 15. Tomorrow's Goal

**Day 08 — Linux Fundamentals II** _(suggested)_: users, groups and file permissions (`chmod`, `chown`, `sudo`).
