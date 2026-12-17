# Day 4 – DNS, DHCP and ARP

**Date:** 2026-12-17
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / In Progress)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objective

Understand how devices get an IP address, resolve domain names, and talk to other devices on a local network.

**Topics studied:**

- DNS and domain name resolution
- Common DNS record types (A, AAAA, MX, CNAME and TXT)
- DNS port 53
- DHCP and the DORA process
- DHCP ports 67 and 68
- ARP and IP-to-MAC address resolution
- ARP requests and replies
- DNS spoofing, rogue DHCP servers and ARP poisoning

---

## 2. DNS – Domain Name System

DNS translates human-friendly names like `google.com` into IP addresses that computers use to connect.

### How a name gets resolved

1. The computer checks its own **DNS cache** (and the `hosts` file).
2. If the name isn't there, it asks its configured **DNS resolver**, usually the router, the ISP, or a public resolver like `8.8.8.8`.
3. If the resolver doesn't know either, it asks the **root servers** → the **TLD servers** (e.g. `.com`) → the domain's **authoritative server**.
4. The answer comes back and is **cached** for as long as its **TTL** (time to live) allows.

### Common DNS record types

| Record | What it stores | Example use |
|---|---|---|
| **A** | Domain → IPv4 address | `example.com → 93.184.216.34` |
| **AAAA** | Domain → IPv6 address | `example.com → 2606:2800:...` |
| **MX** | Mail server for the domain (with a priority number) | Where email for `@example.com` should be delivered |
| **CNAME** | Alias pointing one name to another name | `www.example.com → example.com` |
| **TXT** | Free text attached to a domain | SPF/DKIM/DMARC email security, domain ownership verification |

### DNS port

| Port | Protocol | When |
|---|---|---|
| **53** | UDP | Normal DNS queries (fast, small) |
| **53** | TCP | Large responses and zone transfers |

---

## 3. DHCP – Dynamic Host Configuration Protocol

DHCP automatically gives a device the network settings it needs: **IP address, subnet mask, default gateway, DNS servers** and a **lease time**.

### The DORA process

| Step | Message | Who sends it | What happens |
|---|---|---|---|
| **D** | Discover | Client (broadcast) | "Is there a DHCP server out there?" |
| **O** | Offer | Server | "You can use this IP address." |
| **R** | Request | Client (broadcast) | "I'd like to take that offered IP." |
| **A** | Acknowledge | Server | "Confirmed: it's yours for the lease time." |

### DHCP ports

| Port | Protocol | Used by |
|---|---|---|
| **67** | UDP | DHCP server |
| **68** | UDP | DHCP client |

If DHCP fails, Windows gives itself an **APIPA** address (`169.254.x.x`). That's a sign it couldn't reach a DHCP server.

---

## 4. ARP – Address Resolution Protocol

ARP finds the **MAC address** that belongs to an **IPv4 address** on the **local network**. Switches deliver frames using MAC addresses, so a device needs the MAC address before it can send anything locally.

### ARP request and reply

| Step | Type | Sent to | Message |
|---|---|---|---|
| 1 | **ARP request** | Broadcast (`FF:FF:FF:FF:FF:FF`), every device on the LAN | "Who has `192.168.1.1`? Tell `192.168.1.10`." |
| 2 | **ARP reply** | Unicast, only back to the asker | "`192.168.1.1` is at `AA:BB:CC:DD:EE:FF`." |

The answer is saved in the **ARP cache** so the device doesn't have to ask every time. `arp -a` shows this cache.

> ARP has **no authentication**: devices believe any reply they receive. That's what makes ARP poisoning possible.

---

## 5. Attacks: DNS Spoofing, Rogue DHCP and ARP Poisoning

| Attack | How it works | Impact | Defences / what a SOC looks for |
|---|---|---|---|
| **DNS spoofing / cache poisoning** | Fake DNS answers point a real domain to an attacker's IP | Users land on phishing or malware sites without noticing | DNSSEC, trusted resolvers, alerts on domains resolving to unexpected IPs |
| **Rogue DHCP server** | An unauthorised device answers DHCP requests first and hands out its own gateway/DNS | All traffic can be routed through the attacker (man-in-the-middle) | DHCP snooping on switches, alerts on DHCP offers from unknown servers |
| **ARP poisoning / spoofing** | Attacker sends fake ARP replies claiming to be the gateway | Traffic flows through the attacker (MitM, sniffing, session hijacking) | Dynamic ARP Inspection, static ARP for critical hosts, alerts when the gateway's MAC suddenly changes or one MAC claims many IPs |

---

## 6. How DHCP, DNS and ARP Work Together

When I open `www.google.com` on a freshly connected laptop:

1. **DHCP:** the laptop gets its IP address, subnet mask, default gateway and DNS server.
2. **DNS:** the laptop asks the DNS server for `www.google.com` and gets back Google's IP address.
3. **ARP:** Google is on a different network, so the laptop uses ARP to find the **MAC address of the default gateway** (router), not Google's MAC.
4. The laptop sends the request to the router's MAC address, and the router forwards it across the internet to Google's IP.

**In one line:** DHCP sets me up on the network, DNS finds the website's IP, and ARP finds the local MAC address to send the traffic to.

---

## 7. Practical Activities

Windows commands executed:

### `nslookup google.com`
```cmd
nslookup google.com
```
- **What it does:** Asks my default DNS server for the IP address of `google.com`.
- **Shows:** Which DNS server answered, and the IPv4/IPv6 addresses returned.

### `nslookup google.com 8.8.8.8`
```cmd
nslookup google.com 8.8.8.8
```
- **What it does:** Asks Google's public DNS server (`8.8.8.8`) directly instead of my default one.
- **Why it's useful:** Comparing both answers helps spot a DNS server that's giving wrong or suspicious results.

### `ipconfig /displaydns`
```cmd
ipconfig /displaydns
```
- **What it does:** Shows the Windows DNS cache.
- **Shows:** Recently resolved names, record type, TTL and the IP each name resolved to.
- **SOC use:** The cache can reveal domains a machine recently contacted, which is handy during an investigation.

### `ipconfig /flushdns`
```cmd
ipconfig /flushdns
```
- **What it does:** Clears the DNS cache, so the next lookups go to the DNS server fresh.
- **Note:** In an investigation, look at (or save) the cache with `/displaydns` **before** flushing, since flushing deletes that evidence.

### `arp -a`
```cmd
arp -a
```
- **What it does:** Shows the ARP cache.
- **Shows:** IP addresses, their MAC ("physical") addresses, and whether each entry is `dynamic` or `static`.
- **SOC use:** If two IPs share the same MAC, or the gateway's MAC changes unexpectedly, that can point to ARP spoofing.

### `ipconfig /all`
```cmd
ipconfig /all
```
- **What it does:** Shows full adapter details.
- **Shows:** Whether DHCP is enabled, the DHCP server, lease times, DNS servers, MAC address.

---

## 8. Practical Observations

> ⚠️ **To be filled in by me from my command output.** No results have been recorded yet.

- DNS server used by my system: _To be filled_
- IP address returned by nslookup: _To be filled_
- One domain found in my DNS cache: _To be filled_
- One IP-to-MAC mapping found using `arp -a`: _To be filled_
- DHCP enabled on my system: _To be filled_
- DHCP server address: _To be filled_

> Before publishing, double-check that nothing sensitive (e.g. public IP address, hostnames, MAC addresses) is shared unless I'm comfortable with it.

---

## 9. Knowledge Check

1. What does DNS do?
   - _My answer:_ It turns website names like google.com into IP addresses so my computer knows where to connect.
2. What are the four steps of DHCP (DORA)?
   - _My answer:_ Discover, Offer, Request, Acknowledge.
3. Which ports does DHCP use?
   - _My answer:_ UDP 67 for the server and UDP 68 for the client.
4. What does ARP resolve?
   - _My answer:_ It finds the MAC address that matches an IP address on the local network.
5. What is ARP spoofing?
   - _My answer:_ An attacker sends fake ARP replies pretending to be another device (usually the router) so traffic goes through them instead.
6. What is the difference between DNS and DHCP?
   - _My answer:_ DHCP gives my device its IP settings; DNS turns names into IP addresses.
7. Why is DNS monitoring useful for a SOC Analyst?
   - _My answer:_ Almost everything, including malware, uses DNS, so DNS logs show which domains a machine talks to and can expose phishing sites, C2 servers or data being sneaked out.

---

## 10. What I Learned

1. DHCP hands out IP settings automatically using the DORA steps over UDP 67/68.
2. DNS turns names into IPs, and different record types (A, AAAA, MX, CNAME, TXT) store different info.
3. ARP links IPs to MAC addresses on the LAN, and because it has no authentication it can be abused for man-in-the-middle attacks.

---

## 11. Challenges Faced

_To be filled in: anything that was confusing while understanding DNS, DHCP or ARP._

---

## 12. Tomorrow's Goal

**Day 05 — TCP vs UDP in Depth**

- [ ] TCP vs UDP in more detail
- [ ] The TCP three-way handshake
- [ ] Common network connection states
