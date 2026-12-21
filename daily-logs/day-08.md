# Day 8 – Linux Fundamentals II: Users, Groups and Permissions

**Date:** 2026-12-21
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Understand how Linux controls **who** can do **what**: users, groups, file permissions, and running commands as an administrator with `sudo`.

**Topics studied:**

- Users, groups and UIDs (including `root`)
- `/etc/passwd`, `/etc/shadow` and `/etc/group`
- User and group commands (`whoami`, `id`, `useradd`, `usermod`, `passwd`)
- Read, write and execute permissions
- Symbolic and octal (numeric) permissions
- `chmod`, `chown` and `chgrp`
- `sudo` and the `sudoers` file
- Special permissions: SUID, SGID and the sticky bit
- Why permissions matter for detecting attacks and privilege escalation

---

## 2. Users and Groups

Every process and file in Linux belongs to a **user** and a **group**. Linux checks these to decide what's allowed.

| Type | UID range (typical) | Example | Notes |
|---|---|---|---|
| **root** | `0` | `root` | The superuser: can do anything. Any account with UID 0 has full root power. |
| **System / service users** | `1–999` | `www-data`, `sshd`, `mysql` | Run background services; usually can't log in (shell set to `/usr/sbin/nologin`) |
| **Regular users** | `1000+` | `student` | Normal people who log in |

A **group** is a set of users who share permissions. Each user has one **primary group** and can be in many **supplementary groups**, e.g. `sudo` on Ubuntu or `wheel` on RHEL/CentOS for admin rights.

---

## 3. The Account Files

### `/etc/passwd`: user accounts (readable by everyone)

```text
student:x:1000:1000:Student,,,:/home/student:/bin/bash
│       │ │    │    │           │             └─ login shell
│       │ │    │    │           └─ home directory
│       │ │    │    └─ comment / full name
│       │ │    └─ primary group ID (GID)
│       │ └─ user ID (UID)
│       └─ x = password is stored in /etc/shadow
└─ username
```

### `/etc/shadow`: password hashes (root only)

```text
student:$y$j9T$...:20076:0:99999:7:::
│       │          │     │ │     └─ warn days before expiry
│       │          │     │ └─ max days before password must change
│       │          │     └─ min days between changes
│       │          └─ last password change (days since 1 Jan 1970)
│       └─ password hash ($6$ = SHA-512, $y$ = yescrypt); ! or * = locked / no password
└─ username
```

### `/etc/group`: groups

```text
sudo:x:27:student
│      │  └─ members
│      └─ group ID (GID)
└─ group name
```

---

## 4. User and Group Commands

| Command | What it does |
|---|---|
| `whoami` | Shows which user I am |
| `id` | Shows my UID, GID and all my groups |
| `groups` | Lists the groups I belong to |
| `who` / `w` | Who is logged in right now (`w` also shows what they're doing) |
| `last` | History of logins |
| `sudo lastb` | History of **failed** logins |
| `sudo useradd -m -s /bin/bash bob` | Create user `bob` with a home folder and bash shell (`adduser bob` is a friendlier version on Ubuntu) |
| `sudo passwd bob` | Set or change bob's password |
| `sudo usermod -aG sudo bob` | **Add** bob to the `sudo` group (`-a` = append; without it, bob loses his other groups!) |
| `sudo groupadd analysts` | Create a new group |
| `sudo userdel -r bob` | Delete bob and his home folder |
| `su - bob` | Switch to bob's account |

---

## 5. File Permissions

Running `ls -l` shows permissions as 10 characters:

```text
-rwxr-xr--  1  student  analysts  512  Dec 21 10:00  script.sh
│└┬┘└┬┘└┬┘
│ │  │  └─ others (everyone else):  r--  = read only
│ │  └──── group (analysts):        r-x  = read + execute
│ └─────── user/owner (student):    rwx  = read + write + execute
└───────── type: - file, d directory, l link
```

### What r, w and x mean

| Permission | On a file | On a directory |
|---|---|---|
| **r** (read) | View the contents | List the files inside (`ls`) |
| **w** (write) | Change the contents | Create, delete or rename files inside |
| **x** (execute) | Run it as a program or script | Enter it (`cd`) and access files inside |

### Octal (numeric) permissions

Each permission has a number: **r = 4, w = 2, x = 1**. Add them up for each of user, group and others.

| Octal | Symbolic | Meaning | Common use |
|---|---|---|---|
| `755` | `rwxr-xr-x` | Owner full; everyone else read + execute | Scripts, programs, directories |
| `644` | `rw-r--r--` | Owner read/write; everyone else read | Normal files |
| `700` | `rwx------` | Only the owner can do anything | Private folders like `~/.ssh` |
| `600` | `rw-------` | Only the owner can read/write | Private keys, `~/.ssh/authorized_keys` |
| `640` | `rw-r-----` | Owner read/write; group read; others nothing | Config files shared with a group |
| `777` | `rwxrwxrwx` | Everyone can do everything | ⚠️ Almost always a security risk |

**Default permissions:** the `umask` (usually `022`) removes write from group and others, so new files are `644` and new folders `755`.

---

## 6. Changing Permissions and Ownership

### `chmod`: change permissions

```bash
chmod 755 script.sh        # octal: rwxr-xr-x
chmod 600 secret.txt       # only I can read/write it
chmod u+x script.sh        # symbolic: add execute for the user/owner
chmod g-w notes.txt        # remove write from the group
chmod o-r notes.txt        # remove read from others
chmod a+r readme.txt       # give read to all (user, group, others)
chmod -R 750 project/      # apply to a folder and everything inside
```

Symbolic letters: `u` = user/owner, `g` = group, `o` = others, `a` = all; `+` add, `-` remove, `=` set exactly.

### `chown` and `chgrp`: change owner and group

```bash
sudo chown bob notes.txt             # owner becomes bob
sudo chown bob:analysts notes.txt    # owner bob, group analysts
sudo chgrp analysts notes.txt        # only change the group
sudo chown -R bob:bob /home/bob      # apply to everything inside
```

---

## 7. `sudo`: Running Commands as Root

- `sudo <command>` runs one command with root privileges, after asking for **my own** password.
- Only users allowed in `/etc/sudoers` (or in the `sudo`/`wheel` group) can use it.
- `/etc/sudoers` should only be edited with `sudo visudo`, which checks for mistakes before saving.
- `sudo -l` lists what I'm allowed to run with sudo.
- Every sudo use is logged: in `/var/log/auth.log` on Ubuntu/Debian, `/var/log/secure` on RHEL/CentOS.

**Why not just log in as root?** `sudo` follows least privilege (admin power only when needed), and it leaves an audit trail of who ran what.

---

## 8. Special Permissions

| Permission | Octal | Looks like | What it does | Example |
|---|---|---|---|---|
| **SUID** | `4000` | `s` in the **user** execute spot | The program runs with the **file owner's** permissions (often root) | `/usr/bin/passwd` → `-rwsr-xr-x` |
| **SGID** | `2000` | `s` in the **group** execute spot | Runs with the file's group, or new files in a folder inherit its group | Shared team folders |
| **Sticky bit** | `1000` | `t` in the **others** execute spot | In a shared folder, users can only delete their **own** files | `/tmp` → `drwxrwxrwt` |

> SUID is why a normal user can change their password: `passwd` runs as root to write to `/etc/shadow`. But a misconfigured SUID program is a classic **privilege escalation** path for attackers.

---

## 9. Why This Matters for a SOC Analyst

| What to check | Command | Why it's suspicious |
|---|---|---|
| Extra accounts with UID 0 | `awk -F: '$3 == 0' /etc/passwd` | Only `root` should have UID 0; another one is a hidden root backdoor |
| New or unknown users | `tail /etc/passwd` | Attackers create accounts to keep access (persistence) |
| Who has admin rights | `getent group sudo` | Unexpected members = possible privilege escalation |
| sudo activity | `grep sudo /var/log/auth.log` | Shows who ran what as root, and failed sudo attempts |
| SUID files | `find / -perm -4000 -type f 2>/dev/null` | Unusual SUID programs can be used to become root |
| World-writable files | `find / -type f -perm -o+w 2>/dev/null` | Anyone could modify them, e.g. a script that root runs |
| Shadow file permissions | `ls -l /etc/shadow` | If normal users can read it, password hashes can be stolen and cracked |
| SSH key permissions | `ls -la ~/.ssh` | Keys readable by others can be stolen; SSH may also refuse to use them |

---

## 10. Practical Activities

Where to practise: an **Ubuntu VM** or **WSL**. Git Bash on Windows doesn't support Linux users, groups, `sudo` or real `chmod` permissions, so it's not suitable for today.

Practice exercise:

```bash
whoami
id
groups
head -5 /etc/passwd
ls -l /etc/passwd /etc/shadow
mkdir -p ~/labs/day08 && cd ~/labs/day08
touch notes.txt
ls -l notes.txt
chmod 600 notes.txt && ls -l notes.txt
echo 'echo "Hello from my script"' > hello.sh
./hello.sh                     # should fail: permission denied
chmod u+x hello.sh && ./hello.sh
chmod 755 hello.sh && ls -l hello.sh
ls -ld /tmp                    # look for the sticky bit (t)
ls -l /usr/bin/passwd          # look for SUID (s)
sudo -l
```

---

## 11. Practical Observations

> ⚠️ **To be filled in by me after practising.** No results have been recorded yet.

- Where I practised (Ubuntu VM / WSL): _To be filled_
- My UID and groups from `id`: _To be filled_
- Permissions shown for `/etc/passwd` and `/etc/shadow`: _To be filled_
- What happened when I ran `./hello.sh` before `chmod u+x`: _To be filled_
- Permissions on `/tmp` (did I see the `t`?): _To be filled_
- Permissions on `/usr/bin/passwd` (did I see the `s`?): _To be filled_

---

## 12. Knowledge Check

1. What is the UID of the root user?
   - _My answer:_ 0. Any account with UID 0 is basically root.
2. Where are password hashes stored in Linux?
   - _My answer:_ In `/etc/shadow`, which only root can read.
3. What does `chmod 755` mean?
   - _My answer:_ The owner can read, write and run it; group and others can only read and run it (`rwxr-xr-x`).
4. What does the `x` permission mean on a directory?
   - _My answer:_ It lets you go into the folder with `cd` and get to the files inside.
5. What's the difference between `chmod` and `chown`?
   - _My answer:_ `chmod` changes what people can do with a file; `chown` changes who owns it.
6. Why use `sudo` instead of logging in as root?
   - _My answer:_ You only get admin power when you actually need it, and every sudo command gets logged.
7. What does the SUID bit do, and why is it risky?
   - _My answer:_ It makes a program run as its owner (often root), so a buggy SUID program can let an attacker become root.
8. Why is `chmod 777` usually a bad idea?
   - _My answer:_ It lets literally anyone read, change and run the file, which is an easy way in for an attacker.

---

## 13. What I Learned

1. Linux decides access using users, groups and the `rwx` permissions for owner, group and others.
2. Permissions can be set with numbers like `755`/`644`/`600` or with letters like `u+x`, and `chown` changes who owns a file.
3. For SOC work, things like extra UID 0 accounts, odd SUID files, world-writable files and sudo logs are big clues to an attack or privilege escalation.

---

## 14. Challenges Faced

_To be filled in: anything that was confusing about users, groups, permissions or sudo._

---

## 15. Tomorrow's Goal

**Day 09 — Linux Fundamentals III** _(suggested)_: processes, services and logs (`ps`, `top`, `kill`, `systemctl`, `journalctl`, `/var/log`).
