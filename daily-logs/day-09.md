# Day 9 – Linux Fundamentals III: Processes, Services and Logs

**Date:** 2026-12-22
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Learn how to see what's running on a Linux machine, control processes and services, and read the logs that record what happened. These are core skills for investigating a Linux system.

**Topics studied:**

- Processes, PIDs and parent processes
- Viewing processes: `ps`, `top`, `pstree`, `pgrep`
- Stopping processes: `kill`, `pkill` and signals
- Foreground and background jobs
- The `/proc` directory
- Services with `systemd` and `systemctl`
- Logs with `journalctl` and `/var/log`
- Searching logs with `grep`
- What suspicious processes, services and log entries look like

---

## 2. Processes

A **process** is a running program. Every process has:

| Property | Meaning |
|---|---|
| **PID** | Process ID: a unique number for the process |
| **PPID** | Parent process ID: the process that started it |
| **User** | The account it runs as, which decides what it's allowed to do |
| **State** | What it's doing right now (see below) |
| **Command** | The program and arguments that started it |

**PID 1** is `systemd` (the init system). It starts first and is the ancestor of almost every other process.

### Process states (`STAT` column)

| Code | State | Meaning |
|---|---|---|
| `R` | Running | Using the CPU or ready to |
| `S` | Sleeping | Waiting for something (most processes, most of the time) |
| `D` | Uninterruptible sleep | Waiting on disk/hardware; can't be killed until it finishes |
| `T` | Stopped | Paused, e.g. with `Ctrl+Z` |
| `Z` | Zombie | Finished, but its parent hasn't collected its exit status yet |

---

## 3. Viewing Processes

### `ps`: snapshot of processes

```bash
ps                         # processes in my current terminal
ps aux                     # every process on the system
ps -ef                     # every process, including the parent PID (PPID)
ps aux --sort=-%cpu | head # top CPU users
ps aux | grep ssh          # find processes with "ssh" in them
```

**`ps aux` columns:**

| Column | Meaning |
|---|---|
| `USER` | Who owns the process |
| `PID` | Process ID |
| `%CPU` / `%MEM` | CPU and memory use |
| `STAT` | Process state |
| `START` / `TIME` | When it started / total CPU time used |
| `COMMAND` | The command that started it |

### Other process tools

| Command | What it does |
|---|---|
| `top` | Live, updating view of processes. In `top`: `P` sort by CPU, `M` sort by memory, `k` kill, `q` quit |
| `htop` | Friendlier, colourful version of `top` (may need installing: `sudo apt install htop`) |
| `pstree -p` | Shows processes as a tree, making parent → child relationships easy to see |
| `pgrep sshd` | Prints the PIDs of processes named `sshd` |

---

## 4. Stopping Processes and Signals

`kill` sends a **signal** to a process. The default is a polite "please stop".

| Signal | Number | Meaning |
|---|---|---|
| `SIGHUP` | 1 | Hang up: many services reload their config on this |
| `SIGINT` | 2 | Interrupt: what `Ctrl+C` sends |
| `SIGKILL` | 9 | Kill immediately; the process can't refuse or clean up |
| `SIGTERM` | 15 | Terminate politely (the **default**); lets the process clean up first |

```bash
kill 1234           # send SIGTERM to PID 1234
kill -9 1234        # force kill if it won't stop
pkill firefox       # kill processes by name
killall python3     # kill every process with that exact name
```

> Try `SIGTERM` first and only use `kill -9` if needed. In an incident, a SOC team often **isolates** a machine instead of killing a malicious process straight away, so evidence isn't lost.

### Foreground and background jobs

| Command / key | What it does |
|---|---|
| `command &` | Start a command in the background |
| `Ctrl+Z` | Pause the current foreground job |
| `jobs` | List background/paused jobs |
| `bg` | Resume a paused job in the background |
| `fg` | Bring a job back to the foreground |
| `nohup command &` | Keep a command running even after logging out |

---

## 5. The `/proc` Directory

`/proc` isn't real files on disk. It's a live view into the kernel. Each running process has a folder named after its PID:

| Path | What it shows |
|---|---|
| `/proc/<PID>/cmdline` | The full command line the process was started with |
| `/proc/<PID>/exe` | A link to the actual program file being run |
| `/proc/<PID>/cwd` | The process's current working directory |
| `/proc/<PID>/fd/` | Files and network sockets the process has open |
| `/proc/<PID>/environ` | Environment variables of the process |

```bash
sudo ls -l /proc/1234/exe     # which file is PID 1234 really running?
```

> If `exe` points to a file marked **`(deleted)`**, the program was deleted after it started. That's a classic sign of malware trying to hide.

---

## 6. Services with `systemd`

A **service** (or **daemon**) is a background process that usually starts at boot, such as `ssh`, `cron` or a web server. On most modern Linux systems, services are managed by **systemd** using `systemctl`.

| Command | What it does |
|---|---|
| `systemctl status ssh` | Is the service running? Shows recent log lines too |
| `sudo systemctl start ssh` | Start it now |
| `sudo systemctl stop ssh` | Stop it now |
| `sudo systemctl restart ssh` | Stop then start (e.g. after a config change) |
| `sudo systemctl enable ssh` | Start it automatically at boot |
| `sudo systemctl disable ssh` | Don't start it at boot |
| `systemctl is-enabled ssh` | Check whether it starts at boot |
| `systemctl list-units --type=service --state=running` | All running services |
| `systemctl list-unit-files --type=service --state=enabled` | All services set to start at boot |

The SSH service is called `ssh` on Ubuntu/Debian and `sshd` on RHEL/CentOS.

**Service files** (unit files) live in:

- `/lib/systemd/system/` or `/usr/lib/systemd/system/`: installed by packages
- `/etc/systemd/system/`: added or changed by admins, and also a place attackers create services for **persistence**

---

## 7. Logs

### `journalctl`: the systemd journal

```bash
journalctl                       # all logs (oldest first; q to quit)
journalctl -r                    # newest first
journalctl -f                    # follow live, like tail -f
journalctl -u ssh                # logs for one service
journalctl -p err                # only errors and worse
journalctl --since "1 hour ago"  # recent logs only
journalctl -b                    # logs since the last boot
```

### Important files in `/var/log`

| File | Contains |
|---|---|
| `/var/log/syslog` (Debian/Ubuntu) or `/var/log/messages` (RHEL) | General system messages |
| `/var/log/auth.log` (Debian/Ubuntu) or `/var/log/secure` (RHEL) | Logins, SSH, `sudo` and `su` use. The most important one for security |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/dpkg.log`, `/var/log/apt/history.log` | Software installed or removed (Ubuntu/Debian) |
| `/var/log/apache2/access.log` or `/var/log/nginx/access.log` | Web server requests |
| `/var/log/wtmp` and `/var/log/btmp` | Successful and failed logins (binary files: read with `last` and `sudo lastb`) |

### Searching logs with `grep`

```bash
grep "Failed password" /var/log/auth.log            # failed SSH logins
grep -c "Failed password" /var/log/auth.log         # count them
grep -i "sudo" /var/log/auth.log                    # sudo use (case-insensitive)
grep "Accepted" /var/log/auth.log                   # successful SSH logins

# Which IPs failed to log in the most? (brute-force check)
grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr | head
```

In a `Failed password ... from <IP> port <N> ssh2` line, the IP is the 4th field from the end, which is what `$(NF-3)` picks out.

---

## 8. Why This Matters for a SOC Analyst

| What I might see | Why it's suspicious | How to check |
|---|---|---|
| Unknown process using ~100% CPU | Could be a **cryptominer** | `top`, `ps aux --sort=-%cpu` |
| Process running from `/tmp` or `/dev/shm` | Malware often runs from world-writable folders | `ls -l /proc/<PID>/exe` |
| Program file shows `(deleted)` | Malware deleted itself to hide after starting | `ls -l /proc/<PID>/exe` |
| Odd parent → child chain (e.g. web server starting `bash`) | A sign of a web shell or remote code execution | `pstree -p`, `ps -ef` |
| A process pretending to be a system process (e.g. `kworker` run by a normal user) | Malware disguising its name | `ps aux` (check the `USER`) |
| New or unknown enabled service | Attacker **persistence** that survives reboot | `systemctl list-unit-files --state=enabled`, `ls /etc/systemd/system` |
| Many `Failed password` lines from one IP | **SSH brute-force** attack | `grep` + `awk` + `uniq -c` |
| `Accepted password` right after many failures | The brute force may have **succeeded** | `grep "Accepted" /var/log/auth.log` |
| Gaps in logs or empty log files | Someone may have **cleared logs** to cover their tracks | `ls -l /var/log`, `journalctl` |
| Unknown cron jobs | Another persistence method | `crontab -l`, `ls /etc/cron.d`, `cat /etc/crontab` |

---

## 9. Practical Activities

Where to practise: an **Ubuntu VM** (best) or **WSL**. On WSL, `systemd` and files like `/var/log/auth.log` may not be set up by default, so some commands might not work the same.

Practice exercise:

```bash
ps aux | head
ps -ef | head
pstree -p | head -20
top                                 # press P, then M, then q
sleep 300 &                         # start a background job
jobs
pgrep sleep
kill <PID-of-sleep>                 # replace with the PID from pgrep
systemctl list-units --type=service --state=running
systemctl status ssh                # or cron if ssh isn't installed
journalctl -r | head -20
journalctl -p err -b | head
sudo tail -n 20 /var/log/auth.log
sudo grep -c "sudo" /var/log/auth.log
last | head
```

---

## 10. Practical Observations

> ⚠️ **To be filled in by me after practising.** No results have been recorded yet.

- Where I practised (Ubuntu VM / WSL): _To be filled_
- Process using the most CPU (`ps aux --sort=-%cpu`): _To be filled_
- What PID 1 is on my system: _To be filled_
- Number of running services: _To be filled_
- Status of `ssh` (or `cron`) from `systemctl status`: _To be filled_
- One interesting line from `auth.log` or `journalctl`: _To be filled_

> Remove usernames, hostnames or IP addresses I don't want public before writing them here.

---

## 11. Knowledge Check

1. What is a PID?
   - _My answer:_ A unique number Linux gives every running process so it can be tracked and controlled.
2. What's the difference between `ps` and `top`?
   - _My answer:_ `ps` gives a one-time snapshot, while `top` keeps updating live.
3. What's the difference between `kill` and `kill -9`?
   - _My answer:_ `kill` politely asks the process to stop (SIGTERM); `kill -9` forces it to die instantly (SIGKILL).
4. Which command checks if a service is running?
   - _My answer:_ `systemctl status <service>`, e.g. `systemctl status ssh`.
5. What does `systemctl enable` do?
   - _My answer:_ It makes the service start automatically every time the machine boots.
6. Which log file shows SSH logins and sudo use on Ubuntu?
   - _My answer:_ `/var/log/auth.log` (it's `/var/log/secure` on RHEL/CentOS).
7. How can I spot an SSH brute-force attack in the logs?
   - _My answer:_ Look for loads of "Failed password" lines from the same IP in `auth.log`.
8. Why is a process running from `/tmp` suspicious?
   - _My answer:_ Normal programs don't run from there, but attackers love it because anyone can write to it.

---

## 12. What I Learned

1. Every running program is a process with a PID, owner and parent, and `ps`, `top` and `pstree` show me what's going on.
2. `systemctl` controls services (start, stop, enable at boot), and `journalctl` plus `/var/log` hold the logs of what happened.
3. For SOC work, weird processes, unknown services and lots of failed logins in `auth.log` are some of the first things to check on a Linux box.

---

## 13. Challenges Faced

_To be filled in: anything that was confusing about processes, services or logs._

---

## 14. Tomorrow's Goal

**Day 10 — Windows Fundamentals for Defenders** _(suggested)_: users and groups, services, the registry, Task Manager and basic PowerShell (`Get-Process`, `Get-Service`, `Get-LocalUser`).
