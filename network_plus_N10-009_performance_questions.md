# CompTIA Network+ N10-009 — Simulated Performance-Based Questions

---

## Question 1 — Multiple Choice
**Domain:** Network Troubleshooting | **Difficulty:** Medium

A network technician receives complaints that users on VLAN 20 cannot reach the internet but can communicate within the VLAN. Users on VLAN 10 have no issues. The technician runs `show ip route` on the router and sees the following:

```
Gateway of last resort is 203.0.113.1 to network 0.0.0.0

C    192.168.10.0/24 is directly connected, GigabitEthernet0/0.10
C    192.168.20.0/24 is directly connected, GigabitEthernet0/0.20
S*   0.0.0.0/0 [1/0] via 203.0.113.1
```

The firewall ACL contains:
```
permit ip 192.168.10.0 0.0.0.255 any
deny   ip 192.168.20.0 0.0.0.255 any
permit ip any any
```

What is the MOST LIKELY cause of the problem?

- A. The default gateway is misconfigured on VLAN 20 hosts
- B. The ACL is explicitly denying outbound traffic from VLAN 20
- C. VLAN 20 is missing a static route in the routing table
- D. The inter-VLAN routing subinterface for VLAN 20 is down

**Answer:** B

**Explanation:** The ACL has an explicit `deny` statement for `192.168.20.0/0.0.0.255` before the final `permit ip any any`. This blocks all traffic sourced from VLAN 20 from passing through the firewall to the internet. The routing table shows VLAN 20 is reachable (directly connected), ruling out C and D. The hosts can communicate within the VLAN, which rules out A as the primary cause.

---

## Question 2 — Drag and Drop
**Domain:** Network Concepts / OSI Model | **Difficulty:** Medium

**Instructions:** Match each network protocol or technology on the LEFT to its correct OSI model layer on the RIGHT. Each layer may be used more than once.

| Protocol / Technology | → | OSI Layer |
|---|---|---|
| TLS/SSL | | Application (Layer 7) |
| IP Addressing | | Presentation (Layer 6) |
| Ethernet MAC addressing | | Session (Layer 5) |
| TCP/UDP port numbers | | Transport (Layer 4) |
| OSPF routing updates | | Network (Layer 3) |
| RJ-45 connector pinouts | | Data Link (Layer 2) |
| NetBIOS session establishment | | Physical (Layer 1) |

**Correct Matches:**

| Protocol / Technology | OSI Layer |
|---|---|
| TLS/SSL | Presentation (Layer 6) |
| IP Addressing | Network (Layer 3) |
| Ethernet MAC addressing | Data Link (Layer 2) |
| TCP/UDP port numbers | Transport (Layer 4) |
| OSPF routing updates | Network (Layer 3) |
| RJ-45 connector pinouts | Physical (Layer 1) |
| NetBIOS session establishment | Session (Layer 5) |

**Explanation:** TLS/SSL handles encryption and data formatting (Presentation). IP operates at Layer 3. MAC addresses are Layer 2 identifiers. Port numbers are Layer 4. OSPF is a Layer 3 routing protocol. Physical connectors belong to Layer 1. NetBIOS manages session setup/teardown at Layer 5.

---

## Question 3 — Command Entry
**Domain:** Network Troubleshooting | **Difficulty:** Hard

**Scenario:** A technician is connected to a Windows workstation and needs to diagnose why `server01.corp.local` (IP: 10.10.5.50) is unreachable from this host (IP: 10.10.1.100). DNS appears to be resolving correctly.

**Task:** Type the commands (in order) that would best help isolate whether the issue is a Layer 3 routing problem or a host/firewall problem. Provide the correct commands for a Windows environment.

**Command 1 — Verify basic IP connectivity to the server:**
```
ping 10.10.5.50
```

**Command 2 — Test connectivity to an intermediate hop (default gateway 10.10.1.1):**
```
ping 10.10.1.1
```

**Command 3 — Trace the path to discover where packets are dropped:**
```
tracert 10.10.5.50
```

**Command 4 — Verify the local routing table to confirm a route exists:**
```
route print
```

**Command 5 — Check if a specific port (e.g., RDP port 3389) is open on the server:**
```
Test-NetConnection -ComputerName 10.10.5.50 -Port 3389
```

**Explanation:** This sequence isolates the fault domain: `ping` tests ICMP reachability, `tracert` reveals where routing fails, `route print` confirms local routing table entries, and `Test-NetConnection` determines if a specific service port is blocked by a firewall.

---

## Question 4 — Multiple Choice (Exhibit)
**Domain:** Network Infrastructure / Subnetting | **Difficulty:** Hard

A network administrator needs to divide the `172.16.32.0/20` network into subnets that support the following departments:

- Engineering: 500 hosts
- Sales: 200 hosts
- HR: 50 hosts
- Management: 10 hosts

Which subnet assignment satisfies ALL department requirements while minimizing wasted addresses?

- A. Engineering: `172.16.32.0/22`, Sales: `172.16.36.0/23`, HR: `172.16.38.0/25`, Management: `172.16.38.128/28`
- B. Engineering: `172.16.32.0/23`, Sales: `172.16.34.0/23`, HR: `172.16.36.0/24`, Management: `172.16.37.0/28`
- C. Engineering: `172.16.32.0/22`, Sales: `172.16.36.0/24`, HR: `172.16.37.0/26`, Management: `172.16.37.64/28`
- D. Engineering: `172.16.32.0/21`, Sales: `172.16.40.0/23`, HR: `172.16.42.0/25`, Management: `172.16.42.128/28`

**Answer:** C

**Explanation:**
- `/22` = 1022 usable hosts → satisfies Engineering (500)
- `/24` = 254 usable hosts → satisfies Sales (200)
- `/26` = 62 usable hosts → satisfies HR (50)
- `/28` = 14 usable hosts → satisfies Management (10)

Option A's Sales `/23` (510 hosts) wastes more than needed. Option B's Engineering `/23` only gives 510 hosts — barely sufficient but the Sales subnet overlaps in address space within `172.16.32.0/20`. Option C uses VLSM efficiently and all subnets fall within the `172.16.32.0/20` range (`172.16.32.0` – `172.16.47.255`).

---

## Question 5 — Drag and Drop
**Domain:** Network Security | **Difficulty:** Medium

**Instructions:** A company is implementing a layered security architecture. Match each security technology on the LEFT to its PRIMARY function on the RIGHT.

| Technology | → | Function |
|---|---|---|
| IDS | | Blocks traffic based on predefined rules without inspecting payload |
| IPS | | Monitors traffic and generates alerts without blocking |
| Stateful Firewall | | Actively blocks malicious traffic inline in real time |
| Packet Filter Firewall | | Tracks connection state and allows return traffic automatically |
| WAF | | Protects web applications by inspecting HTTP/HTTPS traffic |
| NAC | | Controls network access based on device compliance posture |
| SIEM | | Aggregates and correlates logs from multiple security sources |

**Correct Matches:**

| Technology | Function |
|---|---|
| IDS | Monitors traffic and generates alerts without blocking |
| IPS | Actively blocks malicious traffic inline in real time |
| Stateful Firewall | Tracks connection state and allows return traffic automatically |
| Packet Filter Firewall | Blocks traffic based on predefined rules without inspecting payload |
| WAF | Protects web applications by inspecting HTTP/HTTPS traffic |
| NAC | Controls network access based on device compliance posture |
| SIEM | Aggregates and correlates logs from multiple security sources |

**Explanation:** IDS is passive (detect only); IPS is active (detect and block). Stateful firewalls maintain connection tables; packet filters evaluate individual packets in isolation. WAFs operate at Layer 7 for web traffic specifically. NAC enforces endpoint health policies before granting access. SIEMs centralize log management and correlation.

---

## Question 6 — Command Entry
**Domain:** Network Configuration | **Difficulty:** Hard

**Scenario:** You are configuring a Cisco switch. VLAN 30 must be created, named "SERVERS", and assigned to interface GigabitEthernet0/3 as an access port. Additionally, the management VLAN (VLAN 1) must be assigned IP address `10.0.0.10/24` with a default gateway of `10.0.0.1`.

**Task:** Enter the complete Cisco IOS commands required to accomplish this configuration.

**Correct Answer:**
```
enable
configure terminal

vlan 30
 name SERVERS
exit

interface GigabitEthernet0/3
 switchport mode access
 switchport access vlan 30
 no shutdown
exit

interface vlan 1
 ip address 10.0.0.10 255.255.255.0
 no shutdown
exit

ip default-gateway 10.0.0.1

end
write memory
```

**Explanation:** VLANs must be created in the VLAN database before being assigned to ports. `switchport mode access` prevents trunk negotiation. `interface vlan 1` creates the Layer 3 SVI for management. `ip default-gateway` (not `ip route`) is used on a Layer 2 switch for out-of-band management traffic. `write memory` saves the configuration.

---

## Question 7 — Multiple Choice
**Domain:** Wireless Networking | **Difficulty:** Medium

A wireless network administrator is troubleshooting reports of slow Wi-Fi performance and intermittent disconnections in a conference room. A Wi-Fi analyzer shows the following:

- The corporate AP is operating on **2.4 GHz, Channel 6**
- A neighboring company's AP is on **2.4 GHz, Channel 4**
- A cordless phone base station is detected on **2.4 GHz**
- Bluetooth devices are active in the room

Which TWO actions would MOST effectively resolve the interference issues? (Choose TWO)

- A. Switch the corporate AP to 5 GHz 802.11ac
- B. Change the corporate AP from Channel 6 to Channel 11
- C. Enable band steering to move clients to 5 GHz
- D. Disable 802.11b/g compatibility mode on the AP
- E. Increase the AP transmit power to overcome interference

**Answer:** A and C

**Explanation:** Moving to 5 GHz (A) eliminates interference from 2.4 GHz devices entirely, including the cordless phone, neighboring AP, and Bluetooth overlap. Band steering (C) migrates capable clients to 5 GHz automatically. Option B (Channel 11) would reduce overlap with Channel 4, but 2.4 GHz only has three non-overlapping channels (1, 6, 11), and the cordless phone/Bluetooth would still cause interference. Increasing TX power (E) can worsen co-channel interference by widening the interference radius.

---

## Question 8 — Drag and Drop
**Domain:** Network Protocols / Ports | **Difficulty:** Easy

**Instructions:** Match each protocol on the LEFT to its correct default port number on the RIGHT. Each port is used only once.

| Protocol | → | Port |
|---|---|---|
| HTTPS | | 22 |
| SSH | | 25 |
| SMTP | | 53 |
| DNS | | 67 |
| DHCP (Server) | | 80 |
| HTTP | | 110 |
| POP3 | | 143 |
| IMAP | | 443 |
| SNMP | | 161 |
| RDP | | 3389 |

**Correct Matches:**

| Protocol | Port |
|---|---|
| HTTPS | 443 |
| SSH | 22 |
| SMTP | 25 |
| DNS | 53 |
| DHCP (Server) | 67 |
| HTTP | 80 |
| POP3 | 110 |
| IMAP | 143 |
| SNMP | 161 |
| RDP | 3389 |

**Explanation:** These are fundamental well-known port numbers every Network+ candidate must memorize. DHCP server listens on UDP 67 (clients use UDP 68). DNS uses both UDP and TCP port 53. SNMP uses UDP 161 for polling/traps.

---

## Question 9 — Multiple Choice (Scenario)
**Domain:** Network Troubleshooting / Cable Plant | **Difficulty:** Medium

A technician installs a new Cat6 cable run from a patch panel to a wall jack (approximately 80 meters). After termination, the technician connects a laptop and sees a link light, but network performance is severely degraded with high packet loss. A cable certifier reports the following:

```
Test: WIREMAP       — PASS
Test: LENGTH        — PASS (82m)
Test: ATTENUATION   — PASS
Test: NEXT          — FAIL  (margin: -4.2 dB)
Test: RETURN LOSS   — FAIL
```

What is the MOST LIKELY cause of the failures?

- A. The cable exceeds the maximum length for Cat6 at 100 Mbps
- B. One or more pairs are split between T568A and T568B terminations
- C. Near-End Crosstalk failure indicates improper cable termination with too much jacket removed
- D. The cable has a broken conductor causing impedance mismatch

**Answer:** C

**Explanation:** NEXT (Near-End Crosstalk) failure with passing wiremap and length indicates that the untwisted portion of the pairs near the termination point is too long. When too much jacket is stripped, the pairs lose their twist that cancels electromagnetic interference between pairs. Return loss failure corroborates an impedance discontinuity at the termination. A split pair (B) would cause wiremap failure. A broken conductor (D) would cause wiremap and continuity failures. Cat6 supports 1 Gbps up to 100m, so length (A) is not the issue.

---

## Question 10 — Command Entry
**Domain:** Network Troubleshooting / DNS | **Difficulty:** Medium

**Scenario:** A help desk technician reports that `www.company.com` resolves to an unexpected IP address `198.51.100.25` on a workstation, while other workstations on the same network correctly resolve it to `203.0.113.10`. You suspect either a DNS cache poisoning issue or a local hosts file modification.

**Task:** Enter the Windows commands (in order) to investigate and resolve this issue.

**Command 1 — Check the current DNS resolution and which server responded:**
```
nslookup www.company.com
```

**Command 2 — Display the local DNS resolver cache to check for poisoned entries:**
```
ipconfig /displaydns
```

**Command 3 — Inspect the hosts file for unauthorized static entries:**
```
type C:\Windows\System32\drivers\etc\hosts
```

**Command 4 — Flush the local DNS cache to remove poisoned entries:**
```
ipconfig /flushdns
```

**Command 5 — Verify the resolution is now correct after flushing:**
```
nslookup www.company.com 203.0.113.53
```
*(where `203.0.113.53` is the known-good corporate DNS server)*

**Explanation:** `nslookup` reveals which DNS server is being queried and what it returns. `ipconfig /displaydns` shows cached records that may contain poisoned entries. Checking the `hosts` file identifies static overrides that bypass DNS entirely. `ipconfig /flushdns` clears the resolver cache. The final `nslookup` query against a specific known-good server confirms whether the issue was local cache or a compromised upstream resolver.

---

## Summary Table

| # | Question Type | Domain | Difficulty |
|---|---|---|---|
| 1 | Multiple Choice | Network Troubleshooting / ACLs | Medium |
| 2 | Drag and Drop | OSI Model | Medium |
| 3 | Command Entry | Connectivity Troubleshooting (Windows) | Hard |
| 4 | Multiple Choice | Subnetting / VLSM | Hard |
| 5 | Drag and Drop | Network Security Technologies | Medium |
| 6 | Command Entry | Cisco Switch Configuration | Hard |
| 7 | Multiple Choice | Wireless Interference | Medium |
| 8 | Drag and Drop | Protocols and Ports | Easy |
| 9 | Multiple Choice | Cable Plant / Troubleshooting | Medium |
| 10 | Command Entry | DNS Troubleshooting (Windows) | Medium |

---

*Questions aligned to CompTIA Network+ N10-009 exam objectives.*
*Exam domains covered: Networking Concepts, Network Implementation, Network Operations, Network Security, Network Troubleshooting.*
