# Day 2 – OSI Model and TCP/IP Networking

**Date:** 2026-12-15
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / Partially Completed)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objectives

- Understand the seven layers of the OSI model.
- Understand the four layers of the TCP/IP model.
- Learn the differences between TCP and UDP.
- Understand IP addresses and MAC addresses.
- Learn the roles of routers and switches.
- Understand ports and network protocols.
- Learn the basics of DNS.
- Practise fundamental networking commands on Windows.

---

## 2. The OSI Model

The OSI (Open Systems Interconnection) model splits network communication into seven layers. Each layer serves the one above it and relies on the one below. For a SOC analyst, it gives a shared vocabulary: an alert can be described as a "Layer 3 issue" (IP routing / spoofing) or a "Layer 7 attack" (malicious HTTP request).

Mnemonic (Layer 1 → 7): **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way.

### Layer 1 – Physical
- **Function:** Transmits raw bits (electrical signals, light or radio waves) over a medium.
- **Technologies:** Ethernet cables (Cat5e/Cat6), fibre optics, Wi-Fi radio, hubs, repeaters.
- **Example:** A network cable plugged into a laptop's Ethernet port.
- **Security relevance:** Physical access attacks: cable tapping, rogue devices plugged into open ports, signal jamming. Physical security is the first layer of defence.

### Layer 2 – Data Link
- **Function:** Moves frames between devices on the same local network using **MAC addresses**. It also detects transmission errors.
- **Technologies:** Ethernet (IEEE 802.3), Wi-Fi (802.11), switches, ARP, VLANs.
- **Example:** A switch forwarding a frame to the port where the destination MAC address lives.
- **Security relevance:** ARP spoofing / poisoning (man-in-the-middle), MAC flooding, MAC spoofing, VLAN hopping. Unexpected ARP changes on a LAN are a classic indicator.

### Layer 3 – Network
- **Function:** Logical addressing and **routing** of packets between different networks using **IP addresses**.
- **Protocols:** IPv4, IPv6, ICMP, routing protocols (OSPF, BGP). Device: router.
- **Example:** A home router sending a packet from your PC to a server on the internet.
- **Security relevance:** IP spoofing, ICMP-based reconnaissance (ping sweeps), routing attacks. Firewall rules and SIEM alerts very often use source/destination IPs.

### Layer 4 – Transport
- **Function:** End-to-end delivery between applications using **ports**. It provides reliability (TCP) or speed (UDP).
- **Protocols:** TCP, UDP.
- **Example:** A browser opening a TCP connection to port 443 on a web server.
- **Security relevance:** Port scanning, SYN flood (DoS), session hijacking. Unusual destination ports or many connection attempts are common SOC detections.

### Layer 5 – Session
- **Function:** Opens, manages and closes communication sessions between applications.
- **Technologies:** NetBIOS sessions, RPC, SMB session setup, SQL sessions.
- **Example:** Keeping a logged-in file-share session open between a PC and a file server.
- **Security relevance:** Session hijacking and replay. Abnormal session activity (e.g. many SMB sessions from one host) can indicate lateral movement.

### Layer 6 – Presentation
- **Function:** Translates data formats so that applications can understand them. Handles encoding, compression and encryption.
- **Technologies:** Character encoding (ASCII, UTF-8), file formats (JPEG, PNG), encryption/decryption (TLS is often mapped here).
- **Example:** Data being encrypted by TLS before being sent, and decrypted on arrival.
- **Security relevance:** Weak or outdated encryption, malicious content hidden by encoding (e.g. Base64-encoded payloads that analysts must decode during investigations).

### Layer 7 – Application
- **Function:** The network services that applications and users interact with directly.
- **Protocols:** HTTP/HTTPS, DNS, SMTP, FTP, SSH, RDP.
- **Example:** A web browser requesting a page via HTTPS.
- **Security relevance:** Where most attacks are visible: phishing, SQL injection, XSS, malicious DNS queries, brute-force logins. WAFs, proxy logs and DNS logs are key SOC data sources.

---

## 3. The TCP/IP Model

The TCP/IP model is the practical four-layer model the internet actually uses.

| TCP/IP Layer | Role | Examples |
|---|---|---|
| **Application** | Services and data formats used by applications | HTTP, HTTPS, DNS, SMTP, SSH, FTP |
| **Transport** | Process-to-process delivery using ports | TCP, UDP |
| **Internet** | Logical addressing and routing between networks | IP, ICMP, ARP* |
| **Network Access** | Physical transmission on the local link | Ethernet, Wi-Fi, MAC addresses |

\*ARP works between the Internet and Network Access layers; it maps IP addresses to MAC addresses.

### OSI ↔ TCP/IP mapping

| OSI Layer | TCP/IP Layer |
|---|---|
| 7 – Application | Application |
| 6 – Presentation | Application |
| 5 – Session | Application |
| 4 – Transport | Transport |
| 3 – Network | Internet |
| 2 – Data Link | Network Access |
| 1 – Physical | Network Access |

---

## 4. Networking Fundamentals

| Concept | Explanation |
|---|---|
| **IP address** | A logical address that identifies a device on a network (Layer 3). IPv4 example format: `192.0.2.10`. It can change when a device moves between networks. |
| **MAC address** | A hardware address burned into a network interface (Layer 2), e.g. format `AA-BB-CC-DD-EE-FF`. It is used only within the local network segment. |
| **Public vs private IP** | Private IPs are used inside local networks and are not routable on the internet: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. A public IP is globally reachable. A router uses **NAT** to let many private devices share one public IP. |
| **Router** | Connects *different* networks and forwards packets based on IP addresses (Layer 3), e.g. your home network ↔ the internet. |
| **Switch** | Connects devices *within the same* network and forwards frames based on MAC addresses (Layer 2). |
| **Port** | A number (0–65535) that identifies a specific service or process on a host. IP address = the building; port = the apartment number. |
| **DNS** | Domain Name System: translates human-readable names (`google.com`) into IP addresses. It's often called the "phone book of the internet". |

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (3-way handshake: SYN → SYN-ACK → ACK) | Connectionless |
| Reliability | Guaranteed delivery, ordering, retransmission | No delivery guarantee |
| Speed / overhead | Slower, more overhead | Faster, lightweight |
| Typical uses | Web (HTTP/HTTPS), email, SSH, file transfer | DNS queries, video streaming, VoIP, online gaming |
| Security angle | SYN floods, port scans (SYN scan), session hijacking | UDP floods, DNS amplification / reflection attacks |

---

## 5. Common Ports and Protocols

| Port | Protocol/Service | What it does | Security considerations |
|---|---|---|---|
| 20/21 | FTP | File transfer (21 = control, 20 = data in active mode) | Sends credentials in **cleartext**; prefer SFTP/FTPS. Watch for anonymous login. |
| 22 | SSH | Encrypted remote command-line access | Common brute-force target; use key-based auth and disable root login. |
| 23 | Telnet | Unencrypted remote command-line access | Everything, including passwords, is cleartext; should be disabled. |
| 25 | SMTP | Sending email between mail servers | Abused for spam, spoofing and phishing; SPF, DKIM and DMARC help. |
| 53 | DNS | Name resolution (mainly UDP; TCP for large responses/zone transfers) | DNS tunnelling, data exfiltration, malicious domains; DNS logs are valuable for SOC. |
| 80 | HTTP | Unencrypted web traffic | Traffic can be read or modified in transit; web attacks (SQLi, XSS). |
| 443 | HTTPS | HTTP encrypted with TLS | Encrypts content, but malware also uses 443 to blend in; inspect certificates/domains. |
| 3389 | RDP | Windows Remote Desktop | Frequent brute-force and ransomware entry point; never expose directly to the internet; use MFA/VPN. |

---

## 6. Windows Practical Exercises

Run these in **Command Prompt** or **PowerShell**.

### `ipconfig`
```cmd
ipconfig
```
- **What it does:** Shows the basic IP configuration of each network adapter.
- **Displays:** IPv4/IPv6 address, subnet mask, default gateway.
- **SOC use:** Quickly confirms a host's IP address when matching it to alerts or logs.

### `ipconfig /all`
```cmd
ipconfig /all
```
- **What it does:** Shows the full adapter configuration.
- **Displays:** Hostname, MAC address ("Physical Address"), DHCP status and lease times, DNS servers.
- **SOC use:** Links an IP to a MAC address and hostname during an investigation; checks whether DNS servers have been changed (a sign of DNS hijacking malware).

### `ping 8.8.8.8`
```cmd
ping 8.8.8.8
```
- **What it does:** Sends ICMP Echo Requests to a host (here, Google's public DNS server) and waits for replies.
- **Displays:** Reply time (latency), TTL, packets sent/received/lost.
- **SOC use:** Basic reachability testing. Large volumes of ICMP from one host can indicate network scanning (ping sweeps).

### `nslookup google.com`
```cmd
nslookup google.com
```
- **What it does:** Queries a DNS server to resolve a domain name.
- **Displays:** The DNS server used and the IP address(es) returned for the domain.
- **SOC use:** Investigating suspicious domains from alerts or phishing emails: what they resolve to and whether that IP is known-malicious.

### `tracert google.com`
```cmd
tracert google.com
```
- **What it does:** Traces the route packets take to a destination by sending packets with increasing TTL values.
- **Displays:** Each router hop along the path and the response time for each.
- **SOC use:** Troubleshooting connectivity and understanding the network path traffic takes. Can reveal unexpected routing.

### `netstat -ano`
```cmd
netstat -ano
```
- **What it does:** Lists all active network connections and listening ports.
- **Displays:** Protocol, local address:port, foreign address:port, connection state (e.g. `LISTENING`, `ESTABLISHED`) and the **PID** of the owning process.
- **SOC use:** One of the most useful triage commands. It spots unknown listening ports, or connections to suspicious external IPs. The PID can be matched to a program with `tasklist /FI "PID eq <PID>"`, for example to identify malware calling out to a C2 server.

---

## 7. Practical Observations

> ⚠️ **To be filled in by me after running the commands.** No results have been recorded yet.

- My local IPv4 address: _To be filled_
- My default gateway: _To be filled_
- My DNS server: _To be filled_
- IP address returned by nslookup: _To be filled_
- One observation from tracert: _To be filled_
- One observation from netstat: _To be filled_

> Before publishing, double-check that nothing sensitive (e.g. public IP address, hostnames, MAC addresses) is shared unless I'm comfortable with it.

---

## 8. Learning Outcomes

After completing Day 2, I should be able to:

- Name the seven OSI layers in order and describe what each one does.
- Map OSI layers to the four TCP/IP layers.
- Explain the differences between TCP and UDP and give use cases for each.
- Distinguish between IP and MAC addresses, and between public and private IPs.
- Explain the roles of routers, switches, ports and DNS.
- Recognise common ports and their security risks.
- Use basic Windows networking commands and explain how a SOC analyst would use their output.

---

## 9. Self-Assessment

1. What are the seven OSI layers?
   - _My answer:_ Physical, Data Link, Network, Transport, Session, Presentation, Application (bottom to top).
2. Which OSI layer handles IP addressing?
   - _My answer:_ Layer 3, the Network layer.
3. What is the difference between TCP and UDP?
   - _My answer:_ TCP sets up a connection and makes sure data arrives complete and in order; UDP just sends it fast without checking.
4. What is the difference between an IP address and a MAC address?
   - _My answer:_ An IP address is a logical address that can change between networks; a MAC address is the network card's fixed hardware address, used only on the local network.
5. What does DNS do?
   - _My answer:_ It turns names like google.com into IP addresses that computers can connect to.
6. Which port does HTTPS use?
   - _My answer:_ Port 443.
7. What does `netstat -ano` show?
   - _My answer:_ All active connections and listening ports, with the PID of the process using each one.

---

## 10. Challenges Faced

_To be filled in._

## 11. Learning Reflection

_To be filled in._

---

## 12. Tomorrow's Plan

**Day 03 — IPv4 Addressing and Subnetting**

Planned topics:
- [ ] IPv4 addressing
- [ ] Subnet masks
- [ ] CIDR notation
- [ ] Private vs public IP addresses
- [ ] Basic subnetting
- [ ] Default gateways
