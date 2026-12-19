# Day 6 – Wireshark Basics

**Date:** 2026-12-19
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Learn how to capture and read network traffic with Wireshark, and actually see the protocols from Days 2–5 (DNS, ARP, DHCP, TCP handshake) happening on my own network.

**Topics studied:**

- What Wireshark is and what a packet capture (pcap) is
- The Wireshark interface: packet list, packet details and packet bytes
- Capture filters vs display filters
- Useful display filters for DNS, ARP, TCP and HTTP/TLS
- Finding the TCP three-way handshake in a capture
- Follow TCP Stream, Conversations and Protocol Hierarchy
- How SOC analysts use packet captures in investigations

---

## 2. What Is Wireshark?

Wireshark is a free, open-source **packet analyser**. It captures the packets going in and out of a network interface and breaks each one down layer by layer, from Ethernet (MAC) to IP to TCP/UDP to the application protocol.

| Term | Meaning |
|---|---|
| **Packet capture** | Recording the raw network traffic passing through an interface |
| **pcap / pcapng** | The file formats Wireshark saves captures in |
| **Npcap** | The Windows driver Wireshark uses to capture packets (installed together with Wireshark) |
| **Interface** | The network adapter being captured, e.g. Wi-Fi or Ethernet |

> **Ethics rule:** only capture traffic on networks and devices I own or have permission to monitor. Captures can contain private data, so pcap files should never be uploaded to a public repo.

---

## 3. The Wireshark Interface

Wireshark's main window has three panes:

| Pane | What it shows |
|---|---|
| **Packet List** (top) | One line per packet: `No.`, `Time`, `Source`, `Destination`, `Protocol`, `Length`, `Info` |
| **Packet Details** (middle) | The selected packet broken into layers (Frame → Ethernet → IP → TCP/UDP → application), each expandable |
| **Packet Bytes** (bottom) | The raw packet in hexadecimal and ASCII |

The packet details pane is basically the **OSI / TCP-IP model in action**: each expandable section is one layer's header.

**Colouring rules** (default): light purple for TCP, light blue for UDP/DNS, black with red text for TCP problems such as resets or retransmissions. Colours can be checked under *View → Coloring Rules*.

---

## 4. Capture Filters vs Display Filters

| | Capture filter | Display filter |
|---|---|---|
| When it's applied | **Before** capturing: only matching packets are recorded | **After** capturing: hides non-matching packets from view |
| Syntax | BPF syntax (same as tcpdump) | Wireshark's own syntax |
| Can I change it later? | No; anything not captured is gone | Yes; change it any time |
| Example | `port 53` | `dns` |

### Capture filter examples

| Filter | Captures only |
|---|---|
| `host 8.8.8.8` | Traffic to or from 8.8.8.8 |
| `port 53` | DNS traffic |
| `tcp port 443` | HTTPS traffic |
| `not arp` | Everything except ARP |

### Display filter cheat sheet

| Display filter | Shows |
|---|---|
| `dns` | DNS queries and responses |
| `dns.qry.name contains "google"` | DNS lookups for names containing "google" |
| `arp` | ARP requests and replies |
| `dhcp` | DHCP (DORA) packets |
| `icmp` | Ping requests/replies and ICMP errors |
| `ip.addr == 8.8.8.8` | Packets to or from one IP |
| `tcp.port == 443` | Traffic on port 443 (either direction) |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Only the **first SYN** of each handshake (new connection attempts) |
| `tcp.flags.reset == 1` | TCP resets (refused or killed connections) |
| `tls.handshake.type == 1` | TLS **Client Hello** messages (shows which sites HTTPS connections went to) |
| `http` | Unencrypted HTTP traffic |
| `!(arp or dns)` | Everything except ARP and DNS (cuts out noise) |

> Tip: the filter bar turns **green** when the syntax is valid and **red** when it's wrong.

---

## 5. Finding the TCP Three-Way Handshake

1. Start a capture, open a website, then stop the capture.
2. Apply the filter `tcp.port == 443`.
3. Look for three packets in a row between the same two IP/port pairs:

| Packet | Flags shown in the Info column | Direction |
|---|---|---|
| 1 | `[SYN]` | My PC → server |
| 2 | `[SYN, ACK]` | Server → my PC |
| 3 | `[ACK]` | My PC → server |

4. Click a packet and expand **Transmission Control Protocol** in the details pane to see the flags, sequence and acknowledgement numbers.

Wireshark shows **relative sequence numbers** by default (starting from 0) to make them easier to read, even though the real ones are large random numbers.

### Other useful tools in the menus

| Feature | Where | What it's for |
|---|---|---|
| **Follow TCP Stream** | Right-click a packet → *Follow → TCP Stream* | Shows the whole conversation between two hosts in order; readable if unencrypted (e.g. HTTP) |
| **Conversations** | *Statistics → Conversations* | Which hosts talked to each other and how much data moved |
| **Protocol Hierarchy** | *Statistics → Protocol Hierarchy* | Percentage breakdown of protocols in the capture |
| **Expert Information** | *Analyze → Expert Information* | Warnings like retransmissions, resets and malformed packets |
| **Export Objects** | *File → Export Objects → HTTP* | Pulls files out of unencrypted HTTP traffic |

---

## 6. Why Wireshark Matters for a SOC Analyst

| Situation | How Wireshark helps |
|---|---|
| Investigating an alert | Packet captures show exactly what was sent, not just a log summary. |
| Spotting port scans | Lots of `[SYN]` packets to many ports from one source, with `[RST, ACK]` replies. |
| Finding cleartext credentials | Protocols like HTTP, FTP and Telnet send passwords that can be read with Follow TCP Stream, which shows why they're dangerous. |
| Detecting malware beaconing | Regular, repeating connections to the same external IP at fixed intervals. |
| Checking suspicious DNS | Strange or very long domain names, or huge numbers of DNS queries, can point to DNS tunnelling or malware. |
| Spotting ARP spoofing | Two different MAC addresses claiming the same IP (Wireshark often flags "duplicate IP address detected"). |
| Pulling out evidence | Export Objects can recover files downloaded over HTTP, such as malware samples. |

---

## 7. Practical Activities

Steps for practice:

1. Install **Wireshark** (with **Npcap**) from the official site: https://www.wireshark.org/download.html
2. Open Wireshark and start a capture on my active interface (Wi-Fi or Ethernet).
3. While it's capturing, generate some traffic:

```cmd
ipconfig /flushdns
nslookup google.com
ping 8.8.8.8
```

and open `https://www.google.com` in the browser.

4. Stop the capture and try these display filters one by one:

```text
dns
icmp
arp
tcp.flags.syn == 1 && tcp.flags.ack == 0
tls.handshake.type == 1
```

5. Find one full TCP three-way handshake and right-click → *Follow → TCP Stream*.
6. Check *Statistics → Protocol Hierarchy* and *Statistics → Conversations*.

---

## 8. Practical Observations

> ⚠️ **To be filled in by me after doing the capture.** No results have been recorded yet.

- Interface I captured on: _To be filled_
- Total number of packets captured: _To be filled_
- Most common protocol in Protocol Hierarchy: _To be filled_
- Domain seen in a DNS query (filter `dns`): _To be filled_
- Did I find a SYN → SYN-ACK → ACK handshake? _To be filled_
- One thing I noticed with `arp` or `icmp`: _To be filled_

> Don't commit the `.pcapng` file to this repo, and remove any IPs, MAC addresses or hostnames I don't want to make public before writing them here.

---

## 9. Knowledge Check

1. What is Wireshark used for?
   - _My answer:_ It captures network packets and lets me look inside them layer by layer to see what's really going on.
2. What's the difference between a capture filter and a display filter?
   - _My answer:_ A capture filter decides what gets recorded in the first place; a display filter just hides packets I don't want to see after capturing.
3. Which display filter shows only DNS traffic?
   - _My answer:_ `dns`
4. Which filter shows the start of new TCP connections?
   - _My answer:_ `tcp.flags.syn == 1 && tcp.flags.ack == 0`, which shows only the first SYN of each handshake.
5. What does "Follow TCP Stream" do?
   - _My answer:_ It puts the whole conversation between two hosts together in order, so I can read it like a chat.
6. Why is HTTP risky compared to HTTPS when seen in Wireshark?
   - _My answer:_ HTTP is plain text, so anyone capturing the traffic can read pages and even passwords, while HTTPS is encrypted.
7. What are the three panes in Wireshark?
   - _My answer:_ Packet List, Packet Details and Packet Bytes.
8. How could Wireshark help spot a port scan?
   - _My answer:_ You'd see one IP firing SYN packets at lots of different ports and getting RST replies back from the closed ones.

---

## 10. What I Learned

1. Wireshark shows each packet broken into its layers, so all the OSI/TCP-IP theory finally becomes something you can see.
2. Capture filters limit what gets recorded, while display filters like `dns`, `arp` and `tcp.flags.syn == 1` help find things fast in a big capture.
3. For a SOC analyst, packet captures are hard evidence: they can reveal scans, cleartext passwords, beaconing and suspicious DNS.

---

## 11. Challenges Faced

_To be filled in: anything that was confusing about Wireshark, filters or reading packets._

---

## 12. Tomorrow's Goal

**Day 07 — Linux Fundamentals I** _(suggested)_: the Linux filesystem and basic navigation commands (`ls`, `cd`, `pwd`, `cp`, `mv`, `rm`, `find`).
