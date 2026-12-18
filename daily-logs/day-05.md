# Day 5 – TCP vs UDP, the Three-Way Handshake and Connection States

**Date:** 2026-12-18
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Understand in more detail how TCP and UDP move data, how a TCP connection is opened and closed, and what the connection states shown by `netstat` mean.

**Topics studied:**

- TCP vs UDP in more detail
- TCP and UDP headers
- TCP flags (SYN, ACK, FIN, RST, PSH, URG)
- The TCP three-way handshake
- Closing a connection (FIN and RST)
- Common TCP connection states
- How these show up in attacks such as SYN floods and port scans

---

## 2. TCP vs UDP in More Detail

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented: sets up a connection first (handshake) | Connectionless: just sends |
| Reliability | Every byte is acknowledged; lost data is resent | No acknowledgements, no resending |
| Ordering | Uses sequence numbers to put data back in order | No ordering |
| Flow / congestion control | Yes (window size) | No |
| Header size | 20–60 bytes | 8 bytes |
| Speed | Slower, more overhead | Faster, very lightweight |
| Common uses | HTTP/HTTPS (80/443), SSH (22), SMTP (25), RDP (3389) | DNS (53), DHCP (67/68), NTP (123), SNMP (161), VoIP and streaming |

**Simple way to remember:** TCP is like a phone call (you connect first and confirm the other side heard you). UDP is like shouting a message across the room (fast, but no confirmation).

### What's inside the headers

| TCP header (main fields) | UDP header (all fields) |
|---|---|
| Source port, destination port | Source port, destination port |
| Sequence number | Length |
| Acknowledgement number | Checksum |
| Flags (SYN, ACK, FIN, RST, PSH, URG) | |
| Window size | |
| Checksum | |

### TCP flags

| Flag | Name | Meaning |
|---|---|---|
| **SYN** | Synchronise | "I want to start a connection." |
| **ACK** | Acknowledge | "I received your data." |
| **FIN** | Finish | "I'm done sending; let's close politely." |
| **RST** | Reset | "Stop now": abruptly kills or refuses a connection. |
| **PSH** | Push | "Pass this data to the application right away." |
| **URG** | Urgent | Marks urgent data (rarely used today). |

---

## 3. The TCP Three-Way Handshake

Before any data is sent, TCP opens a connection in three steps:

```text
Client                                   Server
  |  ---- 1. SYN (seq = x) --------------->  |   "Can we talk?"
  |  <--- 2. SYN-ACK (seq = y, ack = x+1) -  |   "Yes, and I heard you."
  |  ---- 3. ACK (ack = y+1) ------------->  |   "Great, I heard you too."
  |          Connection ESTABLISHED          |
```

- Each side picks a random starting **sequence number** (`x` and `y`).
- Acknowledging `x+1` / `y+1` proves each side received the other's SYN.

### Closing a connection

**Graceful close (four-way):**

```text
Client  ---- FIN ---->  Server
Client  <--- ACK -----  Server
Client  <--- FIN -----  Server
Client  ---- ACK ---->  Server
```

**Abrupt close:** either side sends **RST**. This also happens when someone connects to a port that has nothing listening on it.

---

## 4. Common TCP Connection States

These are the states you see in `netstat -ano` (Windows names in brackets for PowerShell's `Get-NetTCPConnection`).

| State | Meaning |
|---|---|
| **LISTENING** (`Listen`) | A program is waiting for incoming connections on this port. |
| **SYN_SENT** (`SynSent`) | I sent a SYN and am waiting for a SYN-ACK. |
| **SYN_RECEIVED** (`SynReceived`) | A SYN arrived and I replied with SYN-ACK; waiting for the final ACK. |
| **ESTABLISHED** (`Established`) | The handshake is done and data can flow. |
| **FIN_WAIT_1** (`FinWait1`) | I sent a FIN and am waiting for it to be acknowledged. |
| **FIN_WAIT_2** (`FinWait2`) | My FIN was acknowledged; waiting for the other side's FIN. |
| **CLOSE_WAIT** (`CloseWait`) | The other side closed; waiting for my application to close too. |
| **LAST_ACK** (`LastAck`) | I sent my FIN after theirs; waiting for the final ACK. |
| **TIME_WAIT** (`TimeWait`) | The connection is closed, but kept briefly so late packets don't confuse a new connection. |
| **CLOSED** (`Closed`) | No connection. |

UDP has **no connection states**. `netstat` just lists UDP ports as open endpoints, with no state.

---

## 5. Why This Matters for a SOC Analyst

| What I see | What it might mean |
|---|---|
| Lots of **SYN_RECEIVED** connections on a server | Possible **SYN flood** (DoS): an attacker sends SYNs and never finishes the handshake, filling up the server's queue. |
| One source sending SYNs to many ports, getting RSTs back | **Port scan**. With a SYN ("half-open") scan, the attacker sends RST instead of the final ACK so the connection never fully opens. |
| Port scan replies | **SYN-ACK** = port open, **RST** = port closed, **no reply** = probably filtered by a firewall. |
| **ESTABLISHED** connection to an unknown external IP on an unusual port | Could be malware talking to a command-and-control (C2) server. |
| A **LISTENING** port I don't recognise | Could be a backdoor. Check which process owns the PID. |
| Many **CLOSE_WAIT** entries | Usually a buggy application not closing connections. More of a health issue than an attack. |
| Many **TIME_WAIT** entries | Normal on a busy machine. Not suspicious by itself. |
| UDP traffic to odd ports, or large DNS responses | Could be UDP floods, DNS tunnelling or amplification attacks. |

---

## 6. Practical Activities

Windows commands for practice:

### `netstat -ano`
```cmd
netstat -ano
```
- **What it does:** Lists all TCP connections and UDP endpoints with their state and owning process ID (PID).
- **Look for:** `LISTENING`, `ESTABLISHED`, `TIME_WAIT` and the PIDs behind them.

### `netstat -ano | findstr ESTABLISHED`
```cmd
netstat -ano | findstr ESTABLISHED
```
- **What it does:** Shows only active, fully opened connections.
- **Why it's useful:** A quick view of what my machine is talking to right now.

### `netstat -ano -p UDP`
```cmd
netstat -ano -p UDP
```
- **What it does:** Shows only UDP endpoints. Notice that they have no state column value, because UDP is connectionless.

### `Get-NetTCPConnection -State Established`
```powershell
Get-NetTCPConnection -State Established
```
- **What it does:** PowerShell version of the netstat view, filtered to established connections.
- **Shows:** `LocalAddress`, `LocalPort`, `RemoteAddress`, `RemotePort`, `State`, `OwningProcess`.

### `Get-NetTCPConnection -State Listen`
```powershell
Get-NetTCPConnection -State Listen
```
- **What it does:** Lists every port a program is listening on.
- **Why it's useful:** A good way to spot unexpected services or backdoors.

### `Test-NetConnection google.com -Port 443`
```powershell
Test-NetConnection google.com -Port 443
```
- **What it does:** Tries to complete a TCP handshake with `google.com` on port 443.
- **Shows:** `TcpTestSucceeded : True` if the handshake worked, `False` if it didn't.

### Matching a PID to a program
```cmd
tasklist /FI "PID eq <PID>"
```
- **What it does:** Shows which program owns a PID found in `netstat`. Replace `<PID>` with the actual number.

---

## 7. Practical Observations

> Results from running the commands on my Windows PC on 2026-12-18 (IP addresses left out on purpose).

- Number of ESTABLISHED connections I saw: 18 at the moment I checked.
- One LISTENING port and the program that owns it: Port 135 is held by `svchost` (Windows RPC), and 445 (SMB) by the `System` process.
- One connection in TIME_WAIT (if any): Yes, 4 of them, all to remote port 443, so they're just recently closed HTTPS connections.
- One UDP endpoint from `netstat -ano -p UDP`: Port 5353 (mDNS) used by my Brave browser, with `*:*` as the foreign address and no state, since UDP doesn't connect.
- Result of `Test-NetConnection google.com -Port 443` (`TcpTestSucceeded`): `True`, so the TCP handshake with Google on 443 worked.

> Before publishing, double-check that nothing sensitive (e.g. public IP address, hostnames, internal IPs) is shared unless I'm comfortable with it.

---

## 8. Knowledge Check

1. What is the main difference between TCP and UDP?
   - _My answer:_ TCP makes a connection and makes sure everything arrives in order; UDP just sends data fast without checking.
2. What are the three steps of the TCP handshake?
   - _My answer:_ SYN, SYN-ACK, ACK.
3. What does the RST flag do?
   - _My answer:_ It instantly kills or refuses a connection, for example when nothing is listening on that port.
4. What does the ESTABLISHED state mean?
   - _My answer:_ The handshake is finished and the two sides can send data.
5. What does LISTENING mean in `netstat`?
   - _My answer:_ A program is waiting for someone to connect to that port.
6. What is a SYN flood?
   - _My answer:_ An attack that sends tons of SYNs without finishing the handshake, so the server runs out of room for real connections.
7. Why does UDP have no connection states?
   - _My answer:_ Because UDP never sets up a connection; it just fires off packets.
8. Name two protocols that use UDP.
   - _My answer:_ DNS (port 53) and DHCP (ports 67/68).

---

## 9. What I Learned

1. TCP is reliable because of the handshake, sequence numbers and ACKs, while UDP trades that reliability for speed.
2. A TCP connection opens with SYN → SYN-ACK → ACK and closes with FIN/ACK, or suddenly with RST.
3. Connection states like LISTENING, ESTABLISHED and SYN_RECEIVED can help spot scans, SYN floods and suspicious connections.

---

## 10. Challenges Faced

_To be filled in: anything that was confusing about TCP, UDP, the handshake or connection states._

---

## 11. Tomorrow's Goal

**Day 06 — Wireshark Basics** _(suggested)_: capture my own traffic and actually see the SYN, SYN-ACK, ACK handshake happen.
