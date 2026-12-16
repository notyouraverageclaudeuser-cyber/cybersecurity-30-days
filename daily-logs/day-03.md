# Day 3 – IPv4 Addressing and Subnetting

**Date:** 2026-12-16
**Roadmap:** 30-Day Cybersecurity Roadmap
**Progress:** _To be updated (Completed / Partially Completed)_
**Time Spent:** _To be filled in_

---

## 1. Today's Learning Objectives

- Understand the structure of an IPv4 address.
- Tell the difference between public and private IP addresses.
- Learn the three private IPv4 ranges.
- Understand subnet masks and CIDR notation.
- Find the network address, broadcast address and usable host range of a subnet.
- Practise subnetting with `/24`, `/26`, `/27` and `/30` networks.
- Understand why IP addressing and subnetting matter for a SOC Analyst.
- Check my own IP configuration with Windows commands.

---

## 2. IPv4 Addressing

An IPv4 address is a **32-bit** number that identifies a device on a network. It's written as four **octets** (8 bits each) separated by dots. Each octet can be any value from **0 to 255**.

```text
Decimal:  192      .168      .1        .10
Binary:   11000000 .10101000 .00000001 .00001010
          (8 bits)  (8 bits)  (8 bits)  (8 bits)   = 32 bits
```

Every IPv4 address has two parts:

| Part | What it identifies | Example in `192.168.1.10/24` |
|---|---|---|
| **Network portion** | Which network the device is on | `192.168.1` |
| **Host portion** | Which device on that network | `.10` |

The **subnet mask** (or CIDR prefix) tells you where the network portion ends and the host portion begins.

---

## 3. Public vs Private IP Addresses

| | Private IP | Public IP |
|---|---|---|
| Where it's used | Inside home, office and lab networks | On the internet |
| Reachable from the internet? | No; not routable on the internet | Yes; globally unique |
| Who assigns it | Your router (DHCP) or a network admin | Your ISP / regional internet registries |
| How it reaches the internet | Through **NAT** on the router, which shares one public IP | Directly |

### The three private IPv4 ranges (RFC 1918)

| CIDR block | Address range | Typical use |
|---|---|---|
| `10.0.0.0/8` | `10.0.0.0` – `10.255.255.255` | Large company networks, cloud VPCs |
| `172.16.0.0/12` | `172.16.0.0` – `172.31.255.255` | Medium networks, Docker default networks |
| `192.168.0.0/16` | `192.168.0.0` – `192.168.255.255` | Home and small office networks |

Other special ranges worth recognising:

| Range | Meaning |
|---|---|
| `127.0.0.0/8` | **Loopback**: the device talking to itself (`127.0.0.1` = localhost). |
| `169.254.0.0/16` | **APIPA / link-local**: Windows gives itself one of these when it can't reach a DHCP server. Usually a sign of a network problem. |

---

## 4. Subnet Masks and CIDR Notation

A **subnet mask** is also 32 bits: `1`s mark the network portion and `0`s mark the host portion.

**CIDR notation** is the short way to write the same thing: `/24` means "the first 24 bits are the network".

```text
/24 = 11111111.11111111.11111111.00000000 = 255.255.255.0
/26 = 11111111.11111111.11111111.11000000 = 255.255.255.192
```

| CIDR | Subnet mask | Total addresses | Usable hosts |
|---|---|---|---|
| `/24` | `255.255.255.0` | 256 | 254 |
| `/25` | `255.255.255.128` | 128 | 126 |
| `/26` | `255.255.255.192` | 64 | 62 |
| `/27` | `255.255.255.224` | 32 | 30 |
| `/28` | `255.255.255.240` | 16 | 14 |
| `/29` | `255.255.255.248` | 8 | 6 |
| `/30` | `255.255.255.252` | 4 | 2 |

**Formulas:**

```text
Host bits       = 32 − prefix length
Total addresses = 2^(host bits)
Usable hosts    = Total addresses − 2
```

---

## 5. Network Address, Broadcast Address and Usable Hosts

Every subnet reserves two addresses that can't be given to devices:

| Address | Rule | Purpose |
|---|---|---|
| **Network address** | First address (all host bits = `0`) | Identifies the subnet itself |
| **Broadcast address** | Last address (all host bits = `1`) | Sends a message to every device in the subnet |
| **Usable host range** | Everything in between | Assigned to PCs, servers, printers, routers |

That's why **usable hosts = total − 2**.

**Finding the network address:** do a bitwise AND of the IP and the mask. Example: `192.168.10.37/27`.

```text
Last octet of IP:    37  = 00100101
Last octet of mask: 224  = 11100000
AND result:              = 00100000 = 32  →  Network address 192.168.10.32
```

---

## 6. Subnetting Examples

All examples use the `192.168.10.0` network.

### `/24`: one big network

| Network | Usable range | Broadcast | Usable hosts |
|---|---|---|---|
| `192.168.10.0` | `192.168.10.1` – `192.168.10.254` | `192.168.10.255` | 254 |

### `/26`: splitting the `/24` into 4 subnets (block size 64)

| Subnet | Network | Usable range | Broadcast |
|---|---|---|---|
| 1 | `192.168.10.0` | `.1` – `.62` | `.63` |
| 2 | `192.168.10.64` | `.65` – `.126` | `.127` |
| 3 | `192.168.10.128` | `.129` – `.190` | `.191` |
| 4 | `192.168.10.192` | `.193` – `.254` | `.255` |

### `/27`: 8 subnets of 32 addresses (block size 32)

Subnets start at `.0`, `.32`, `.64`, `.96`, `.128`, `.160`, `.192`, `.224`.

**Example:** which subnet is `192.168.10.37/27` in?

| Network | Usable range | Broadcast | Usable hosts |
|---|---|---|---|
| `192.168.10.32` | `192.168.10.33` – `192.168.10.62` | `192.168.10.63` | 30 |

### `/30`: the smallest common subnet (block size 4)

**Example:** `192.168.10.4/30`

| Network | Usable range | Broadcast | Usable hosts |
|---|---|---|---|
| `192.168.10.4` | `192.168.10.5` – `192.168.10.6` | `192.168.10.7` | 2 |

`/30` subnets are used for **point-to-point links**, like the connection between two routers, where only two addresses are needed.

> **Quick trick:** block size = `256 − last mask octet`. For `/27`: `256 − 224 = 32`, so subnets go up in steps of 32.

---

## 7. Why IP Addressing and Subnetting Matter to a SOC Analyst

- **Internal vs external:** knowing the private ranges lets me tell at a glance whether an alert involves an internal host or an outside IP.
- **Scoping incidents:** if a scan hits every IP in `10.1.5.0/24`, I can tell it's targeting one specific subnet (e.g. a server VLAN).
- **Spotting lateral movement:** a workstation connecting to many hosts in other internal subnets can be a sign of an attacker moving around the network.
- **Firewall rules and ACLs:** rules are written with CIDR blocks, so I need to read them to know what is allowed or blocked.
- **SIEM searches:** queries often filter by CIDR (e.g. all traffic from `192.168.10.0/24`).
- **Threat intelligence:** blocklists often list whole CIDR ranges, not just single IPs.
- **Troubleshooting clues:** a `169.254.x.x` address means the host couldn't get an IP from DHCP.

---

## 8. Windows Practical Exercises

### `ipconfig`
```cmd
ipconfig
```
- **What it does:** Shows the basic IP settings of each network adapter.
- **Displays:** IPv4 address, subnet mask, default gateway.
- **Why it's useful:** The quickest way to see my IP and subnet mask, and so work out which network I'm on.

### `ipconfig /all`
```cmd
ipconfig /all
```
- **What it does:** Shows the full configuration of every adapter.
- **Displays:** Hostname, MAC address, whether DHCP is enabled, DHCP server, lease times, DNS servers.
- **Why it's useful:** Confirms whether the IP came from DHCP or was set manually, and which DNS servers the machine trusts.

### `Get-NetIPAddress -AddressFamily IPv4`
```powershell
Get-NetIPAddress -AddressFamily IPv4
```
- **What it does:** PowerShell command that lists every IPv4 address on the machine.
- **Displays:** `IPAddress`, `InterfaceAlias` (adapter name), `PrefixLength` (the CIDR number, e.g. `24`), `PrefixOrigin` (`Dhcp`, `Manual` or `WellKnown`).
- **Why it's useful:** Shows the prefix length directly in CIDR form, and its output can be filtered or exported in scripts.

### `Get-NetIPConfiguration`
```powershell
Get-NetIPConfiguration
```
- **What it does:** PowerShell summary of each connected adapter's network settings.
- **Displays:** `InterfaceAlias`, `IPv4Address`, `IPv4DefaultGateway`, `DNSServer`, and the network profile name.
- **Why it's useful:** Gives the address, gateway and DNS in one clean view, which is handy when checking a host during an investigation.

---

## 9. Practical Observations

> ⚠️ **To be filled in by me after running the commands.** No results have been recorded yet.

- My IPv4 address: _To be filled_
- My subnet mask: _To be filled_
- My CIDR prefix (`PrefixLength`): _To be filled_
- My default gateway: _To be filled_
- My network address (worked out from IP + mask): _To be filled_
- Is my IP private or public? _To be filled_
- Did my IP come from DHCP or Manual (`PrefixOrigin`)? _To be filled_
- One observation from `Get-NetIPConfiguration`: _To be filled_

> Before publishing, double-check that nothing sensitive (e.g. public IP address, hostname, MAC address) is shared unless I'm comfortable with it.

---

## 10. Learning Outcomes

After completing Day 3, I should be able to:

- Explain that an IPv4 address is 32 bits split into four octets.
  - _In my words:_ An IP is just 32 bits written as four numbers from 0 to 255.
- Tell whether an IP is private or public.
  - _In my words:_ If it starts with 10, 172.16–31 or 192.168, it's private; most other normal addresses are public.
- Convert between CIDR notation and subnet masks.
  - _In my words:_ The `/` number is how many 1s are in the mask, so `/24` is `255.255.255.0`.
- Find the network address, broadcast address and usable range of a subnet.
  - _In my words:_ The first address is the network, the last is the broadcast, and everything in between can be used by devices.
- Calculate total and usable hosts for any prefix.
  - _In my words:_ Total is 2 to the power of the host bits, and usable is that minus 2.
- Explain why subnetting matters for SOC work.
  - _In my words:_ It helps me quickly see which network an alert is from and how big the affected area is.

---

## 11. Subnetting Questions

1. How many total IP addresses are in a `/24` network?
   - _My answer:_ 256, because 8 host bits gives 2⁸ addresses.
2. How many usable host addresses are in a `/24`?
   - _My answer:_ 254, since the network and broadcast addresses can't be used by devices.
3. What is the subnet mask for `/26`?
   - _My answer:_ `255.255.255.192`.
4. How many total addresses are in a `/26`?
   - _My answer:_ 64 in total, so 62 usable hosts.
5. Is `192.168.10.5` private or public?
   - _My answer:_ Private, because it's in the `192.168.0.0/16` range.
6. Is `8.8.8.8` private or public?
   - _My answer:_ Public; it's Google's public DNS server.
7. How many bits are in an IPv4 address?
   - _My answer:_ 32 bits, split into four 8-bit octets.
8. What is the broadcast address of `192.168.10.0/24`?
   - _My answer:_ `192.168.10.255`, the last address in the range.
9. Why is `/30` used for router-to-router links?
   - _My answer:_ It gives exactly 2 usable addresses, one for each router, so no addresses are wasted.

---

## 12. Challenges Faced

_To be filled in._

## 13. Learning Reflection

_To be filled in._

---

## 14. Tomorrow's Plan

_To be decided._
