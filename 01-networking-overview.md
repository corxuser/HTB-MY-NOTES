# Networking Overview

> **Source:** Hack The Box Academy, Networking module, Section 1 / 21 ("Networking Overview")
> **Level:** Foundations
> **Legend:** Content marked **[Source]** comes from the HTB material. Content marked **[Added]** is supplementary explanation added for understanding. Content marked **[Correction]** fixes or refines a technical imprecision in the source.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Core Concepts](#2-core-concepts)
3. [Technical Deep Dive](#3-technical-deep-dive)
4. [Commands & Practical Usage](#4-commands--practical-usage)
5. [Visual Learning](#5-visual-learning)
6. [Real-World Cybersecurity Applications](#6-real-world-cybersecurity-applications)
7. [Security Perspective](#7-security-perspective)
8. [Common Mistakes & Troubleshooting](#8-common-mistakes--troubleshooting)
9. [Key Takeaways](#9-key-takeaways)
10. [Knowledge Check](#10-knowledge-check)
11. [Answers](#11-answers)

---

## 1. Introduction

### What is a network?

A **network** enables two or more computers to communicate with each other. **[Source]** The source notes that there is a wide array of:

| Element | Examples given in the source |
|---|---|
| **Topologies** (the layout of the network) | mesh, tree, star |
| **Mediums** (what carries the signal) | ethernet, fiber, coax, wireless |
| **Protocols** (the rules of communication) | TCP, UDP, IPX |

### Why does it matter to a security professional?

The source gives a blunt reason: when a network fails, **the error may be silent, causing us to miss something.** **[Source]**

> **[Added]** Example: a scan that reports "host is down" may in fact mean "host is on a network I cannot reach." The tool does not distinguish between the two. Only a solid understanding of networking lets you tell them apart. The "Story Time" below is exactly this scenario.

### The central idea: flat networks vs. segmented networks

**[Source]** A **flat network** is easy to build and can be reliable *operationally*. But security-wise, it is like **building a house on a plot of land and considering it secure because the front door has a lock.**

By creating many **smaller networks** and letting them communicate under control, defenders add **layers of defense**. Attackers can still *pivot* (move laterally) between networks, but doing it **quickly and silently** becomes hard, and that slows them down.

---

## 2. Core Concepts

### 2.1 The "House" analogy: three defensive examples **[Source]**

The source uses a house to explain why segmentation and monitoring work. The key point: each control does not make an attack *impossible*, it makes the attack **noisy and detectable**.

| # | House analogy | Network equivalent | The detection question it enables |
|---|---|---|---|
| 1 | A **fence** around the property with specific entry/exit points | Smaller networks with **Access Control Lists (ACLs)** around them | *"Why is the printer network talking to the servers over HTTP?"* |
| 2 | **Lights** around the property so all activity can be seen | **Mapping and documenting** each network's purpose | *"Why is the printer network talking to the internet at all?"* |
| 3 | **Bushes** under windows as a deterrent | **Intrusion Detection Systems** (e.g., **Suricata**, **Snort**) deterring network scans | *"Why did a port scan originate from the printer network?"* |

The source adds that these examples may sound silly because it is common sense to block a printer from doing any of the above. However, if the printer is on a **"flat /24 network"** and receives a **DHCP address**, it becomes challenging to place such restrictions on it. **[Source]**

> **Key insight:** Segmentation turns *normal-looking* traffic into *suspicious* traffic. On a flat network, a printer scanning ports looks like any other host. On a segmented network, it violates policy and triggers an alert.

### 2.2 URL vs. FQDN **[Source + Correction]**

The source describes the website address entered into a browser as a URL, "also known as" an FQDN, then immediately differentiates them:

- An **FQDN** (`www.hackthebox.eu`) only specifies the address of the **"building"**.
- A **URL** (`https://www.hackthebox.eu/example?floor=2&office=dev&employee=17`) also specifies the **"floor"**, **"office"**, **"mailbox"**, and the **"employee"** the package is intended for.

> **[Correction]** The two terms are *not* synonyms. An **FQDN** (Fully Qualified Domain Name) is a complete hostname such as `www.hackthebox.eu`. A **URL** (Uniform Resource Locator) is a *larger structure* that **contains** an FQDN plus other components. The source's own analogy states this correctly; only the "also known as" wording is imprecise.

#### Anatomy of the example URL **[Added]**

```text
https://www.hackthebox.eu/example?floor=2&office=dev&employee=17
└─┬──┘   └───────┬───────┘└──┬───┘└────────────────┬────────────┘
scheme   FQDN (host)       path           query string (parameters)
```

| Component | Value | Analogy from the source |
|---|---|---|
| Scheme | `https` | *(how to deliver, not covered in the source)* |
| FQDN | `www.hackthebox.eu` | The building's address |
| Path | `/example` | *(the resource, not mapped in the source)* |
| Query parameters | `floor=2`, `office=dev`, `employee=17` | Floor, office, and recipient |

The source states that exact representations and definitions will be covered in later sections.

### 2.3 The "Postal System" analogy **[Source]**

| Postal world | Networking world |
|---|---|
| Sending mail or packages | **Networking** (data sent by one computer, received by another) |
| Address on the package | **URL / FQDN** |
| Your local post office | **Router** |
| Main post office | **ISP** (Internet Service Provider) |
| Address register / phonebook | **DNS** (Domain Name Service) |
| Exact geographical coordinates | **IP address** |
| Return address | **Your IP address** |

> **[Correction]** The source writes "Domain Name *Service*". The standard expansion of DNS is **Domain Name *System***. Both appear in common usage, but "System" is the formal name.

---

## 3. Technical Deep Dive

### 3.1 Life of a request: visiting a company website from home **[Source]**

The source walks through this scenario: from the **Home Network** you visit a website located in a **Company Network**.

1. You enter the website address (FQDN/URL) in your browser.
2. You know the *address* but not the *exact location*, so your packet goes to your **router** (the "local post office").
3. The router forwards the packet to the **ISP** (the "main post office").
4. The ISP consults **DNS** (the "phonebook") to find where this address is located, which returns the **IP address**.
5. Knowing the exact location, the packet is sent "directly there by a direct flight" via the ISP.
6. The packet arrives at the Company Network's **router**, then at the **web server**.
7. The web server sends the data for the website back, via the **Company Network's router**, to the **return address** (your IP address).

> **[Added]** In real networks the DNS lookup typically happens *before* the packet is sent to the web server (your device asks a DNS resolver for the IP first). The source simplifies the order for the analogy. The key concept it conveys is unchanged: **names are resolved to IP addresses, and IP addresses are used to route.**

### 3.2 The Work-From-Home reference topology **[Source]**

The source diagram shows these components:

| Zone | Devices shown |
|---|---|
| **Home Network** | Smartphone, Notebook, PC, connected through a **Router** |
| **ISP** | Connects both the home router and the company router; also links to the Internet |
| **Internet** | Reaches the **DNS server** |
| **Company Network** | **Router**, **Switch**, **Webserver**, **IP Phone**, **Printer**, two **Client Hosts** |

"The entire internet is based on many subdivided networks." **[Source]**

### 3.3 Redesigning the company network: five separate networks **[Source]**

In the diagram, the company network is drawn as one block. The author says he would *hope* it actually consists of **five separate networks**. Each one has a security reason:

| # | Network | Why it is separate **[Source]** | Attacks / risks mitigated |
|---|---|---|---|
| 1 | **Web Server: DMZ** (Demilitarized Zone) | Clients on the internet can initiate communication with the website, making it more likely to be compromised. A separate network lets admins place protections between it and other devices. | Compromise of an exposed server spreading inward |
| 2 | **Workstations** | Ideally each workstation has a **host-based firewall** rule preventing it from talking to other workstations. If workstations share a network with servers, **spoofing** and **man-in-the-middle** become a much bigger issue. | Spoofing, MITM, workstation-to-workstation lateral movement |
| 3 | **Switch and Router: Administration Network** | Prevents workstations from snooping on communication between these devices. The author often saw **OSPF** advertisements during pentests; with no trusted network, anyone internal could send a **malicious advertisement** and perform a **MITM** attack against any network. | Routing-protocol abuse, MITM, infrastructure snooping |
| 4 | **IP Phones** | Prevents computers from **eavesdropping** on calls. Also, phones are latency-sensitive, so a dedicated network lets admins **prioritize their traffic** more easily. | Eavesdropping; voice lag |
| 5 | **Printers** | It is "next to impossible to secure a printer." If a printer tells a Windows computer that authentication is required for a print job, the computer attempts an **NTLMv2** authentication, which can lead to **stolen passwords**. Printers are also great for **persistence** and hold lots of **sensitive information**. | Credential theft, persistence, data leakage |

#### Technical notes on the terms **[Added]**

- **DMZ:** a network segment that hosts internet-facing services, isolated from the internal network so that a compromised public server does not give direct access to internal assets.
- **Host-based firewall:** a firewall running on the endpoint itself (e.g., Windows Defender Firewall), enforcing rules even for traffic on the same local network.
- **Spoofing:** forging identity data (such as IP or MAC addresses) to impersonate another device.
- **Man-in-the-Middle (MITM):** the attacker positions themselves between two communicating parties to read or modify traffic.
- **OSPF (Open Shortest Path First):** a routing protocol in which routers advertise network reachability to each other. If these advertisements are not authenticated or restricted to trusted links, a rogue device can inject false routes.
- **NTLMv2:** a Windows challenge-response authentication protocol. The response is derived from the user's password hash, so a captured exchange can be attacked offline or relayed.

---

## 4. Commands & Practical Usage

> **Note:** This section of the HTB material contains **no commands or terminal output**. The only technical artifact is the IP addressing scenario below. The commands in this chapter are **[Added]** supplementary tools for reproducing the concepts. They are standard Linux utilities, but none of them appear in the source.

### 4.1 Subnet mask math behind the "Story Time" **[Source + Added]**

| Prefix | Subnet mask | Hosts per block (usable) | What it means |
|---|---|---|---|
| `/24` | `255.255.255.0` | 254 | Hosts are "on the same network" if the **first three octets** match (e.g., `192.168.1.xxx`) |
| `/25` | `255.255.255.128` | 126 | The `/24` range is **split in half**; a host can only talk directly to hosts on "its half" |

Applied to `10.20.0.0/24` **[Added calculation, consistent with the source]**:

| Half | Range | Network address | Broadcast | Usable hosts |
|---|---|---|---|---|
| Lower `/25` | `10.20.0.0 - 10.20.0.127` | `10.20.0.0` | `10.20.0.127` | `.1 - .126` |
| Upper `/25` | `10.20.0.128 - 10.20.0.255` | `10.20.0.128` | `10.20.0.255` | `.129 - .254` |

### 4.2 Useful commands for checking your own network position **[Added]**

#### View your IP address and prefix

```bash
ip -br addr
```

| Part | Meaning |
|---|---|
| `ip` | Modern Linux networking utility |
| `-br` | **Brief** output, one line per interface |
| `addr` | Show addresses |

**What it does:** Lists interfaces with their IP and prefix length (e.g., `10.20.0.252/24`).
**Why it matters:** The **prefix length is what you check first**. In the Story Time, the entire problem was a `/24` that should have been `/25`.

#### View the routing table

```bash
ip route
```

**What it does:** Shows which destinations are reachable directly (on-link) and which go through a **gateway**.
**Common mistake:** Assuming the default gateway is reachable. If the gateway IP is *not* inside your own subnet/segment, routing will fail.

#### Calculate subnet boundaries

```bash
ipcalc 10.20.0.252/25
```

**What it does:** Prints the network address, broadcast address, and host range for a given IP/prefix.
**Note:** `ipcalc` may need to be installed separately and its output format varies by implementation.

#### Check which neighbors your host can actually see at Layer 2

```bash
ip neigh
```

**What it does:** Shows the neighbor (ARP) table: IP-to-MAC mappings for hosts that answered on your local segment.
**Why it matters:** If a host you expect on your subnet has **no entry** (or shows `FAILED`/`INCOMPLETE`), it is probably **not on your Layer 2 segment**, regardless of what the IP math says.

#### Test reachability

```bash
ping -c 4 10.20.0.10
```

| Part | Meaning |
|---|---|
| `-c 4` | Send 4 packets |
| `10.20.0.10` | Target (the Domain Controller from the story) |

**Real-world caveat:** No reply does **not** prove the host is offline. Firewalls can drop ICMP, and, as the story shows, the target may simply be on a different segment.

#### Resolve a name (DNS check)

```bash
nslookup www.hackthebox.eu
```

**What it does:** Asks DNS for the IP address behind an FQDN, the "phonebook lookup" step from the postal analogy.

---

## 5. Visual Learning

### 5.1 Packet journey: home network to company web server

```mermaid
sequenceDiagram
    autonumber
    participant PC as Your PC (Home Network)
    participant R1 as Home Router<br/>("local post office")
    participant ISP as ISP<br/>("main post office")
    participant DNS as DNS<br/>("phonebook")
    participant R2 as Company Router
    participant WEB as Web Server

    PC->>R1: Request for www.hackthebox.eu
    R1->>ISP: Forward packet
    ISP->>DNS: Where is this address?
    DNS-->>ISP: IP address (coordinates)
    ISP->>R2: Deliver to IP address
    R2->>WEB: Forward to web server
    WEB-->>R2: Website data
    R2-->>ISP: Reply to return address
    ISP-->>R1: Deliver
    R1-->>PC: Website data (to your IP)
```

### 5.2 Flat network vs. segmented network

```mermaid
flowchart LR
    subgraph FLAT["Flat network: one /24"]
        direction TB
        A1[Workstations]
        A2[Servers]
        A3[Printer]
        A4[Switch / Router]
        A5[IP Phones]
        A1 --- A2
        A2 --- A3
        A3 --- A4
        A4 --- A5
    end

    subgraph SEG["Segmented network"]
        direction TB
        FW{{Firewall / ACLs / IDS}}
        S1[DMZ: Web Server]
        S2[Workstation network]
        S3[Admin network: Switch and Router]
        S4[Phone network]
        S5[Printer network]
        FW --- S1
        FW --- S2
        FW --- S3
        FW --- S4
        FW --- S5
    end
```

*In the flat network every device can talk to every other device. In the segmented design every cross-segment flow must pass a control point, which is where logging and detection happen.*

### 5.3 The five recommended networks and their rationale

```mermaid
flowchart TD
    INT((Internet)) --> FW{{Firewall}}

    FW --> DMZ["1. DMZ<br/>Web Server<br/><i>Internet-initiated traffic</i>"]
    FW --> WS["2. Workstations<br/><i>Host firewall blocks WS-to-WS</i>"]
    FW --> ADM["3. Administration<br/>Switch + Router<br/><i>Protects OSPF, anti-MITM</i>"]
    FW --> VOIP["4. IP Phones<br/><i>Anti-eavesdrop + QoS priority</i>"]
    FW --> PRN["5. Printers<br/><i>NTLMv2 leak, persistence</i>"]
```

### 5.4 Comparison: why each device gets its own network

| Network | Primary threat | Primary benefit of isolation |
|---|---|---|
| DMZ (Web Server) | Internet-facing, likely to be compromised | Protections between the server and everything else |
| Workstations | Spoofing / MITM, peer-to-peer movement | Host-firewall rules + isolation from servers |
| Administration | OSPF injection, snooping | Only trusted devices can influence routing |
| IP Phones | Eavesdropping | Privacy + traffic prioritization (low latency) |
| Printers | NTLMv2 credential leakage, persistence | Contain a device that is "next to impossible to secure" |

### 5.5 The Pentester's Oversight: what went wrong **[Source + Added explanation]**

```mermaid
flowchart TB
    subgraph LOWER["10.20.0.0/25 (.0 - .127)  Server side"]
        SG["Server Gateway<br/>10.20.0.1"]
        DC["Domain Controller<br/>10.20.0.10"]
    end

    subgraph UPPER["10.20.0.128/25 (.128 - .255)  Client side"]
        CG["Client Gateway<br/>10.20.0.129"]
        WS["Client Workstation<br/>10.20.0.200"]
        PT["Pentester<br/>10.20.0.252/24<br/>Gateway set to 10.20.0.1"]
    end

    PT -- "Reachable: same segment" --> WS
    PT -. "Not reachable: other segment<br/>(DC looked 'offline')" .-> DC
    PT -. "Gateway unreachable from this side" .-> SG
```

| Host | Address from the source | Which `/25` half |
|---|---|---|
| Server Gateway | `10.20.0.1/25` | Lower |
| Domain Controller | `10.20.0.10/25` | Lower |
| Client Gateway | `10.20.0.129/25` | Upper |
| Client Workstation | `10.20.0.200/25` | Upper |
| Pentester | `10.20.0.252/24` (gateway `10.20.0.1`) | Physically in the **upper** half |

**What the source states:** The pentester reached the Client Workstations and stole a workstation password via **Impacket**, but, due to a failure to understand the network, never got off the Client Network and never reached high-value targets such as database servers. One report even claimed a Domain Controller was **offline** when it was simply on a different network.

**[Added] Why this happens (technical reasoning, inferred from the addressing; the source defers the full explanation to the end of the module):**

1. The pentester configured `/24`, so their host believes **all of `10.20.0.0 - 10.20.0.255` is directly on-link** (same local network). It therefore does **not** send traffic for `10.20.0.10` to a gateway; it tries to reach it directly using ARP.
2. The real network is split into two `/25` segments. The DC at `.10` is on the **other** segment, so it never receives or answers the ARP request. The pentester's tools conclude "host down."
3. The configured gateway `10.20.0.1` also sits in the **other** half, so the pentester has no working way to leave their own segment.
4. Result: the pentester only ever sees the **client side**, and the report incorrectly said the DC was offline.

> **Lesson:** "Host unreachable" is a *finding about your position in the network*, not necessarily a finding about the target.

---

## 6. Real-World Cybersecurity Applications

| Role | How this knowledge is applied |
|---|---|
| **Penetration Tester** | Verify subnet masks and gateways *before* scanning. Map segments to know what is truly unreachable versus what is offline. Treat printers, phones, and admin devices as pivot or credential targets. |
| **Red Team Operator** | Use low-trust devices (e.g., printers) for **persistence** and credential capture. Plan quiet pivots between segments, which the source says is exactly what segmentation makes "tough." |
| **Blue Team Analyst** | Enforce ACLs between segments. Anything that violates the expected-flow model (printer to server over HTTP, printer to internet, printer port-scanning) is a high-confidence alert. |
| **SOC Analyst** | Build detections from the three "why" questions in section 2.1. Baseline normal flows per segment, then alert on deviations. |
| **Security Engineer** | Design the five-network layout, deploy host-based firewalls, restrict OSPF to a trusted administration network, and apply QoS to the phone network. |

### Realistic example: the "Fun Story" **[Source]**

During COVID, with the state under a **stay-at-home order** and minimal staff in the client's office, the author ran a **Physical Penetration Test** remotely:

1. Purchased an expensive printer and **exploited it to plant a reverse shell**, so that once it joined the network it would call back to the tester.
2. Shipped the printer to the company.
3. Sent a **phishing email** thanking staff for coming in and explaining that the printer would let them print/scan faster if they took work home (WFH).
4. The printer was hooked up almost instantly, and the **domain administrator's computer sent the printer his credentials**.

```mermaid
flowchart LR
    A[Attacker preps printer<br/>reverse shell implanted] --> B[Shipped to client]
    B --> C[Phishing email<br/>encourages use of the printer]
    C --> D[Staff connect printer<br/>to the network]
    D --> E[Reverse shell calls out<br/>to attacker]
    D --> F[Domain admin's computer<br/>authenticates to printer]
    F --> G[Credentials obtained]
```

**Why this attack likely would not work on a secure network [Source]:**

| Control that was missing | Which attack step it would have stopped |
|---|---|
| Printer should **not** be able to talk to the internet | The **reverse shell** callout |
| Workstations should **not** reach the printer over **port 445** | The **authentication** sent from the admin's computer |
| Printer should **not** initiate connections to workstations (printer/scanner combos may be allowed to reach a **mail server** to email scans) | Printer-originated attacks against internal hosts |

> **[Added]** Port **445** is the SMB port used by Windows file/printer sharing. Blocking it from workstations to the printer network removes the channel the authentication traveled over. The source does not name the protocol beyond "port 445" and NTLMv2 (mentioned in the Extra Points list).

---

## 7. Security Perspective

### 7.1 Offensive implications

- **Network position determines visibility.** An incorrect subnet mask can silently hide entire segments from you.
- **Printers are valuable.** Credential theft via NTLMv2, persistence, and sensitive data. **[Source]**
- **Routing protocols are attack surface.** If OSPF advertisements are visible and unauthenticated, an internal attacker may inject a **malicious advertisement** and perform a **MITM** attack. **[Source]**
- **Flat networks allow quiet pivoting;** segmented networks force noisy pivots.

### 7.2 Defensive implications

- Segment by **function and trust level** (DMZ, workstations, admin, phones, printers).
- Apply **ACLs** at segment boundaries (the "fence").
- **Document and map** each network's purpose (the "lights").
- Deploy **IDS** such as Suricata or Snort (the "bushes").
- Use **host-based firewalls** to stop workstation-to-workstation traffic.

### 7.3 Detection opportunities

| Observation | Why it is suspicious | Source of signal **[Added]** |
|---|---|---|
| Printer network to servers over **HTTP** | Printers have no legitimate reason to do this | Firewall / flow logs |
| Printer network to the **internet** | Possible reverse shell or exfiltration | Perimeter firewall, proxy, DNS logs |
| **Port scan** from the printer network | Printers do not scan | IDS alerts (Suricata/Snort) |
| Workstation to printer on **445** | Violates recommended policy | Firewall logs |
| Printer initiating connections **to workstations** | Reverse of normal print flow | Firewall / flow logs |
| Unexpected **OSPF advertisements** from non-router hosts | Possible route injection | Router logs, IDS |

### 7.4 Mitigation checklist

- [x] Isolate the web server in a **DMZ**
- [x] Isolate **workstations**; enable **host firewalls** blocking peer traffic
- [x] Put the **switch and router** on an **administration network**
- [x] Place **IP phones** on their own network with traffic prioritization
- [x] Place **printers** on their own network with strict ACLs (no internet, no inbound 445 from workstations, no outbound initiation to workstations, mail server exception where needed)

> **Warning:** The source's "next to impossible to secure a printer" is a statement about the *device*, so the correct defensive posture is to **contain** printers via network design rather than trust them.

---

## 8. Common Mistakes & Troubleshooting

| Mistake | Cause | How to fix / avoid |
|---|---|---|
| Declaring a host "offline" | The host is on a **different segment** | Verify the subnet/prefix and gateway; check `ip route` and `ip neigh` before concluding |
| Setting `/24` by default without checking | Habit: most networks use `/24` **[Source]** | Confirm the target's real mask (e.g., `/25`) from DHCP info or documentation |
| Gateway not in your own segment | Gateway IP copied from the wrong side of the split | Choose the gateway that sits in *your* half of the subnet |
| Treating "URL" and "FQDN" as identical | Loose terminology | FQDN = host name; URL = scheme + FQDN + path + parameters |
| Assuming a printer is harmless | Seen as a low-value device | Treat it as a credential-leak and persistence risk **[Source]** |
| Trusting a flat network as "secure" | "Lock on the door" thinking **[Source]** | Segment and add control points |
| Relying on `ping` alone | ICMP may be filtered | Combine with ARP/neighbor checks and TCP-based probes |

---

## 9. Key Takeaways

1. A **network** lets computers communicate; **topologies, mediums, and protocols** vary widely.
2. Network failures can be **silent**, and that is dangerous for security work.
3. **Flat networks** are operationally easy but offer little defense. **Smaller, controlled networks** add defense layers.
4. Segmentation does not prevent attacks; it makes them **slower, noisier, and detectable**.
5. An **FQDN** identifies a host; a **URL** identifies a specific resource on it. They are not the same thing. **[Correction]**
6. The **router → ISP → DNS → IP** chain is how a name becomes a delivered packet.
7. The ideal company network is split into **five networks**: DMZ web server, workstations, administration (switch/router), IP phones, printers.
8. **Printers** are risky: **NTLMv2** credential theft, persistence, and sensitive data.
9. A wrong **subnet mask** (`/24` vs. `/25`) can make a Domain Controller *appear* offline and trap a pentester on one segment.
10. Understanding the network is a **prerequisite** for accurate pentest reporting.

---

## 10. Knowledge Check

### Part A: Multiple Choice

**Q1.** What is the main security reason the source gives for studying networking?

- A) Networks are always encrypted
- B) When a network fails, the error may be silent and we may miss something
- C) Routers cannot be attacked
- D) DNS is always secure

**Q2.** In the postal analogy, what does the **router** represent?

- A) The main post office
- B) The phonebook
- C) Our local post office, used to connect to the Internet
- D) The return address

**Q3.** Which statement correctly distinguishes an FQDN from a URL?

- A) They are identical
- B) An FQDN includes query parameters; a URL does not
- C) An FQDN specifies only the host's address; a URL can also include path and parameters
- D) A URL is only used for email

**Q4.** Why should the **web server** be placed in a **DMZ**?

- A) Printers require it
- B) Internet clients initiate communication with it, making compromise more likely, so it needs protections around it
- C) It improves phone call quality
- D) It prevents DHCP from working

**Q5.** Which protocol did the author say can lead to stolen passwords when a Windows computer authenticates to a printer?

- A) OSPF
- B) NTLMv2
- C) DNS
- D) HTTP

### Part B: Technical Understanding

**Q6.** Explain how a `/25` mask differs from a `/24` mask in terms of which hosts can communicate directly, using the `192.168.1.xxx` example.

**Q7.** Why does the source recommend putting the **switch and router** on an **administration network**, and which routing protocol did the author mention?

**Q8.** List the three reasons the "Fun Story" printer attack would likely have failed on a securely designed network.

### Part C: Practical Scenarios

**Q9.** You are scanning `10.20.0.10` and every probe times out. Your interface is `10.20.0.252/24`. The client says the Domain Controller is online. What do you check, and what might be wrong?

**Q10.** Your IDS reports a **port scan originating from the printer network** and an outbound connection from a printer to the internet. Describe what this likely indicates and which three controls could have prevented or limited the damage.

---

## 11. Answers

### Part A: Multiple Choice

| Q | Answer | Explanation |
|---|---|---|
| 1 | **B** | The source says failures may be silent, causing us to miss something. |
| 2 | **C** | The router is "our post office" used to connect to the Internet. |
| 3 | **C** | The FQDN gives only the "building" address; a URL adds floor, office, mailbox, and employee. |
| 4 | **B** | Internet clients can initiate communication, raising compromise likelihood, so protections are placed between it and other devices. |
| 5 | **B** | The computer attempts an **NTLMv2** authentication when the printer says authentication is required. |

### Part B: Technical Understanding

**Q6.** With `/24` (`255.255.255.0`), hosts communicate directly if the **first three octets match** (e.g., `192.168.1.xxx`). A `/25` (`255.255.255.128`) **divides that range in half**, so a host can talk directly only to the hosts on "its half" (`.0-.127` or `.128-.255`).

**Q7.** To prevent workstations from **snooping** on communication between the switch and router. The author saw **OSPF** advertisements during pentests; with no trusted network, anyone on the internal network could send a **malicious advertisement** and perform a **man-in-the-middle** attack against any network.

**Q8.** (1) The printer should not be able to talk to the **internet**. (2) Workstations should not be able to communicate with the printer over **port 445**. (3) The printer should not be able to **initiate connections to workstations** (with a possible exception for a mail server to email scans).

### Part C: Practical Scenarios

**Q9.** Check `ip -br addr` and `ip route` to confirm your prefix and gateway, and `ip neigh` to see whether `10.20.0.10` ever answered ARP. Likely problem: your host uses `/24` but the real network is split into `/25` segments; the DC is in the other half (`10.20.0.0/25`) while you are in the upper half. Your assumed-direct ARP gets no reply, and your gateway `10.20.0.1` is also in the other half. Fix: use the correct mask and a gateway on your own segment, and verify the topology before declaring the DC offline.

**Q10.** It strongly suggests a **compromised printer** (e.g., a reverse shell or an attacker using it as a pivot). Controls that would have prevented or limited it: (1) block printer-to-**internet** traffic; (2) block workstation-to-printer **port 445** and printer-initiated connections to workstations; (3) place printers on their **own isolated network** with ACLs and IDS monitoring (and document the network so deviations are obvious).

---

*End of Chapter 1: Networking Overview (Section 1 / 21).*
