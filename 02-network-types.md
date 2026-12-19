# Network Types

> **Source:** Hack The Box Academy, Networking module, Section 2 / 21 ("Network Types")
> **Level:** Foundations
> **Follows:** [Chapter 1: Networking Overview](01-networking-overview.md)
> **Legend:** **[Source]** = from the HTB material. **[Added]** = supplementary explanation. **[Correction]** = a refinement of a source statement.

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

### What are network types?

Each network is structured differently and can be set up individually. For this reason, so-called **types** and **topologies** have been developed to **categorize** networks. **[Source]**

A *type* usually answers: **how large is the network, and what is it used for?** Many types are defined by **geographical range**.

### Why does it matter?

- It gives you a **shared vocabulary** when reading documentation, scoping a pentest, or reading a network diagram.
- The type tells you what to *expect*: which addressing scheme, which protocols, which trust assumptions, and which attacks are realistic.

### How the source organizes the material

The source warns that reading about all network types can be **information overload**. Some of them are rarely heard in practice, so it splits them in two: **[Source]**

| Category | Meaning | What the source says about it |
|---|---|---|
| **Common Terms** | Used constantly in practice | Learn these well |
| **Book Terms** | Rarely used outside textbooks and exams | Good to know, but "don't be expected to recite them on demand unless you are studying for a networking exam" |

> **[Source, humor]** The author adds that "book terms" are good to know because there has been *a single documented case* of an email server failing to deliver emails over **500 miles**. This is a joke: geography can occasionally matter in unexpected ways, but you will almost never need distance-based definitions in daily work. (The source does not elaborate on the case.)

---

## 2. Core Concepts

### 2.1 Common terminology **[Source]**

| Network type | Definition (as given) |
|---|---|
| **Wide Area Network (WAN)** | Internet |
| **Local Area Network (LAN)** | Internal networks (ex: home or office) |
| **Wireless Local Area Network (WLAN)** | Internal networks accessible over Wi-Fi |
| **Virtual Private Network (VPN)** | Connects multiple network sites to one LAN |

### 2.2 Book terminology **[Source]**

| Network type | Definition (as given) |
|---|---|
| **Global Area Network (GAN)** | Global network (the Internet) |
| **Metropolitan Area Network (MAN)** | Regional network (multiple LANs) |
| **Wireless Personal Area Network (WPAN)** | Personal network (Bluetooth) |

### 2.3 Scale at a glance **[Added synthesis]**

| Type | Typical scope | Wired / wireless | Typical owner |
|---|---|---|---|
| **PAN / WPAN** | A few meters | Cable (PAN) / Bluetooth or Wireless USB (WPAN) | An individual |
| **LAN / WLAN** | A home, office, building | Wired / Wi-Fi | One organization or household |
| **MAN** | A city or region | Leased fiber lines | Network operators / companies |
| **WAN** | Many LANs, countries | Mixed | Carriers, large organizations |
| **GAN** | Worldwide | Fiber, undersea cables, satellite | Carriers, multinationals |

> **Concept map:** `PAN → LAN → MAN → WAN → GAN`. Each level is built by joining many of the level below it. The source states this explicitly: a WAN is just a **large number of LANs joined together**.

---

## 3. Technical Deep Dive

### 3.1 WAN (Wide Area Network)

**[Source]** The WAN is commonly referred to as **The Internet**. Networking equipment typically has **two addresses**:

| Address | Meaning |
|---|---|
| **WAN address** | The address generally accessed *by the Internet* (outside-facing) |
| **LAN address** | The address on the internal network (inside-facing) |

**A WAN is not exclusive to the Internet.** It is "just a large number of LANs joined together." Large companies and government agencies often have an **"Internal WAN"**, also called an **Intranet**, **Airgap Network**, etc.

#### How to identify a WAN **[Source]**

The primary way to tell whether a network is a WAN:

1. It uses a **WAN-specific routing protocol**, such as **BGP**, **and**
2. The **IP schema** in use is **not** within **RFC 1918**.

> **[Added]** **BGP (Border Gateway Protocol)** is the routing protocol that carriers and large organizations use to exchange routes between independently administered networks. It is the protocol that holds the global Internet together.

#### RFC 1918 private ranges **[Source + Added calculation]**

| Block | CIDR | Address range **[Added]** | Number of addresses |
|---|---|---|---|
| Class A-sized | `10.0.0.0/8` | `10.0.0.0 - 10.255.255.255` | 16,777,216 |
| Class B-sized | `172.16.0.0/12` | `172.16.0.0 - 172.31.255.255` | 1,048,576 |
| Class C-sized | `192.168.0.0/16` | `192.168.0.0 - 192.168.255.255` | 65,536 |

> **[Added]** The `/12` is the one people get wrong. It covers `172.16.x.x` through **`172.31.x.x`**, not all of `172.x.x.x`. For example, `172.32.1.1` is a **public** address.

These addresses are **not routable on the public Internet**. They are reserved for private use.

### 3.2 LAN / WLAN

**[Source]**

- LANs and WLANs typically assign **IP addresses designated for local use** (RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`).
- In some cases (e.g., some **colleges or hotels**) you may be assigned a **routable (Internet) IP address** just by joining their LAN. This is much less common.
- There is **nothing different** between a LAN and a WLAN, other than that a WLAN adds the ability to **transmit data without cables**. The distinction is **mainly a security designation**.

> **Why "a security designation"? [Added]** Wireless signals travel through the air and can be received by anyone in range, so a WLAN brings extra threats (eavesdropping, rogue access points, attacks on Wi-Fi authentication) that a cabled LAN does not have. The IP layer is the same; the *physical access* risk is different.

### 3.3 VPN (Virtual Private Network)

**[Source]** There are **three main types** of VPN, but all share one goal: **making the user feel as if they were plugged into a different network.**

#### 3.3.1 Site-to-Site VPN

- **Both client and server are network devices**, typically **routers** or **firewalls**.
- They **share entire network ranges**.
- Most commonly used to **join company networks together over the Internet**, so multiple locations can communicate **as if they were local**.

#### 3.3.2 Remote Access VPN

- The **client's computer creates a virtual interface** that behaves as if it is on the target network.
- **Hack The Box uses OpenVPN**, which creates a **TUN adapter** that lets us access the labs.
- Key thing to analyze: **the routing table created when joining the VPN.**

| Mode | What the VPN routes | Source's assessment |
|---|---|---|
| **Split-tunnel VPN** | Only **specific networks** (ex: `10.10.10.0/24`). Your **Internet connection does not go through the VPN**. | **Good for HTB:** access to the labs without the privacy concern of having your Internet connection monitored. **Typically not ideal for a company:** if the machine is infected with malware, **network-based detection methods will most likely not work**, because that traffic goes out over the Internet directly. |
| **Full-tunnel VPN** **[Added, implied]** | *All* traffic, including the default route | Lets the company inspect and filter all traffic of the remote host |

> **[Added]** The source only names "split-tunnel". "Full-tunnel" is the standard term for the opposite configuration and is added here for contrast.

> **[Added]** A **TUN** device is a virtual **Layer 3** (IP) network interface handled by software instead of a physical NIC. Packets written to it are picked up by the VPN software, encrypted, and carried to the VPN server.

#### 3.3.3 SSL VPN

- Essentially **a VPN done within the web browser**; increasingly common as browsers become capable of doing almost anything.
- Typically **streams applications or entire desktop sessions to your web browser**.
- Example from the source: the **HackTheBox Pwnbox**.

> **[Added]** In industry, "SSL VPN" is also used for products that tunnel traffic over TLS (the successor to SSL). The source uses the term in the browser-delivered sense, so keep that meaning for this module.

### 3.4 GAN (Global Area Network) **[Source]**

- A **worldwide network such as the Internet** is known as a GAN.
- The Internet is **not the only** network of this kind: internationally active companies maintain **isolated networks that span several WANs** and connect company computers worldwide.
- GANs use the **glass-fiber infrastructure of wide-area networks** and interconnect them via **international undersea cables** or **satellite transmission**.

> **[Correction / clarification]** The source calls the Internet a **WAN** in the common terms and a **GAN** in the book terms. Both are used, and the boundary is blurry. In practice, say **"the Internet"** for the public global network, and use **WAN** for any network interconnecting multiple LANs. A **GAN** is essentially a WAN at global scale.

### 3.5 MAN (Metropolitan Area Network) **[Source]**

- A **broadband telecommunications network** connecting **several LANs in geographical proximity**.
- Typically **individual branches of a company** connected to a MAN via **leased lines**.
- Uses **high-performance routers** and **glass-fiber connections**, giving **much higher throughput than the Internet**.
- Speed between two remote nodes is **comparable to communication within a LAN**.
- **Internationally operating network operators** provide the infrastructure.
- **Cities wired as MANs** can be integrated **supra-regionally into WANs** and **internationally into GANs**.

### 3.6 PAN / WPAN **[Source]**

| Term | Meaning |
|---|---|
| **PAN** (Personal Area Network) | Devices (smartphones, tablets, laptops, desktops) connected **ad hoc** to exchange data, done **by cable** |
| **WPAN** (Wireless PAN) | The wireless variant, based on **Bluetooth** or **Wireless USB** |
| **Piconet** | A WPAN established via **Bluetooth** |

- PANs and WPANs usually extend **only a few meters**, so they are not suitable for connecting devices in **separate rooms or buildings**.
- In the context of the **Internet of Things (IoT)**, WPANs communicate **control and monitoring applications with low data rates**.
- Protocols **explicitly designed for smart homes and home automation**: **Insteon**, **Z-Wave**, **ZigBee**.

---

## 4. Commands & Practical Usage

> **Note:** The HTB section contains **no commands or terminal output**. Everything below is **[Added]**: standard Linux utilities that let you *observe* the concepts above. Sample outputs are **illustrative**, not taken from the source.

### 4.1 Classify an IP as private (RFC 1918) or public

You can do this by eye using the table in section 3.1:

```text
10.10.10.5      -> within 10.0.0.0/8       -> private
172.20.4.9      -> within 172.16.0.0/12    -> private
172.32.4.9      -> OUTSIDE 172.16.0.0/12   -> public
192.168.1.77    -> within 192.168.0.0/16   -> private
8.8.8.8         -> none of the above       -> public
```

### 4.2 Inspect your interfaces

```bash
ip -br addr
```

| Part | Meaning |
|---|---|
| `ip` | Modern Linux networking tool |
| `-br` | Brief output, one line per interface |
| `addr` | Show addresses |

**Illustrative output after joining a VPN:**

```text
lo       UNKNOWN   127.0.0.1/8
eth0     UP        192.168.1.50/24
tun0     UNKNOWN   10.10.14.7/23
```

**How to read it:** `eth0` is your **LAN** address (private, RFC 1918). `tun0` is the **TUN adapter** created by the VPN client.

### 4.3 Start an OpenVPN connection

```bash
sudo openvpn --config <your-file>.ovpn
```

| Part | Meaning |
|---|---|
| `sudo` | Creating a virtual network interface needs elevated privileges |
| `openvpn` | The OpenVPN client |
| `--config <file>` | The connection profile supplied by the VPN provider (for HTB, downloaded from the platform) |

**Common mistake:** closing the terminal (or pressing Ctrl+C) stops the tunnel, so the lab becomes unreachable.

### 4.4 Determine split-tunnel vs. full-tunnel from the routing table

```bash
ip route
```

**Illustrative output, split tunnel** (only lab networks go through the tunnel):

```text
default via 192.168.1.1 dev eth0
10.10.10.0/24 via 10.10.14.1 dev tun0
10.10.14.0/23 dev tun0 proto kernel scope link src 10.10.14.7
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.50
```

**Illustrative output, full tunnel** (the default route goes through the tunnel):

```text
default via 10.10.14.1 dev tun0
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.50
```

| What to look for | What it tells you |
|---|---|
| `default` route via the **physical** interface | **Split tunnel**: Internet traffic bypasses the VPN |
| `default` route via the **tun** interface | **Full tunnel**: all traffic goes through the VPN |
| Specific routes like `10.10.10.0/24 dev tun0` | Only those networks are tunneled |

> **Why this matches the source:** the author says that when analyzing VPNs, "an important piece to consider is the routing table that is created when joining the VPN." This is the command that shows it.

### 4.5 See your public (WAN) address from the outside

```bash
curl -s https://ifconfig.me
```

| Part | Meaning |
|---|---|
| `curl` | Command-line HTTP client |
| `-s` | Silent mode (no progress meter) |
| `https://ifconfig.me` | Third-party service that echoes the IP it sees you connecting from |

**Use:** compare the result to your `eth0` address. The first is your **WAN** (public) address; the second is your **LAN** address. With a **full tunnel**, this will show the VPN's address instead. **Caution:** this contacts a third-party service, so avoid it in environments where outbound requests must not leave the network.

---

## 5. Visual Learning

### 5.1 Network types by scale

```mermaid
flowchart TB
    PAN["PAN / WPAN<br/>a few meters<br/>Bluetooth, USB, cable"]
    LAN["LAN / WLAN<br/>home, office<br/>RFC 1918 addresses"]
    MAN["MAN<br/>city / region<br/>leased fiber lines"]
    WAN["WAN<br/>many LANs<br/>BGP, non-RFC 1918"]
    GAN["GAN<br/>worldwide<br/>undersea cable, satellite"]

    PAN -->|"devices join"| LAN
    LAN -->|"several LANs in proximity"| MAN
    MAN -->|"supra-regional integration"| WAN
    WAN -->|"international integration"| GAN
```

### 5.2 Is this network a WAN? (decision flow from the source)

```mermaid
flowchart TD
    A[Observe the network] --> B{Uses a WAN-specific<br/>routing protocol, e.g. BGP?}
    B -- No --> L[Likely a LAN / internal network]
    B -- Yes --> C{IP schema outside<br/>RFC 1918?}
    C -- No --> L
    C -- Yes --> W[Identified as a WAN]
```

> **[Added caveat]** The source describes these two signals as the *primary* way to identify a WAN, not an absolute rule. Use it as a heuristic.

### 5.3 The three VPN types compared

| | **Site-to-Site** | **Remote Access** | **SSL VPN** |
|---|---|---|---|
| **Endpoints** | Network device to network device (routers/firewalls) | A client computer to a VPN server | A web browser to a service |
| **What is shared** | Entire network ranges | A virtual interface on the client | Streamed apps or desktops |
| **Typical use** | Join company sites over the Internet | Employee or tester joins a remote network | Browser-delivered access (e.g., Pwnbox) |
| **Source example** | Company sites | HTB's OpenVPN with a TUN adapter | HackTheBox Pwnbox |
| **Client needs software?** **[Added]** | No (devices are configured) | Yes (VPN client) | No (browser only) |

### 5.4 Split-tunnel vs. full-tunnel traffic paths

```mermaid
flowchart LR
    subgraph Split["Split tunnel (HTB lab style)"]
        direction LR
        U1[Your PC] -->|"10.10.10.0/24"| V1[VPN tunnel] --> LAB1[Lab network]
        U1 -->|"all other traffic"| NET1[Internet directly]
    end

    subgraph Full["Full tunnel"]
        direction LR
        U2[Your PC] -->|"all traffic"| V2[VPN tunnel] --> C2[Company network] --> NET2[Internet via company]
    end
```

### 5.5 Site-to-Site VPN topology

```mermaid
flowchart LR
    subgraph HQ["HQ LAN"]
        H1[Hosts] --- FW1[Firewall / Router]
    end
    subgraph BR["Branch LAN"]
        B1[Hosts] --- FW2[Firewall / Router]
    end
    FW1 <== "VPN tunnel over the Internet" ==> FW2
```

*Hosts on each side do not run VPN software. The two network devices build the tunnel, and the hosts communicate as if they were on one network.*

### 5.6 Personal-area and IoT context

```mermaid
flowchart TD
    WPAN["WPAN (wireless)"] --> BT["Bluetooth, forming a Piconet"]
    WPAN --> WUSB["Wireless USB"]
    WPAN --> IOT["IoT / home automation protocols"]
    IOT --> INS[Insteon]
    IOT --> ZW[Z-Wave]
    IOT --> ZB[ZigBee]
    PAN["PAN (cable)"] --> CAB["Ad hoc cabled connection<br/>between end devices"]
```

---

## 6. Real-World Cybersecurity Applications

| Role | How network-type knowledge is applied |
|---|---|
| **Penetration Tester** | Uses RFC 1918 ranges to quickly tell **internal** from **external** targets when scoping. Reads the routing table after connecting to a client VPN to understand what is actually reachable. Recognizes that a **WLAN** is an extra entry point. |
| **Red Team Operator** | Looks for **site-to-site VPN** links that provide a path from a weakly defended branch into the main network. Considers **split-tunnel** endpoints as places where malware traffic can escape monitoring. |
| **Blue Team Analyst** | Prefers (or compensates for the absence of) **full-tunnel** policies so remote-host traffic can be inspected. Treats WLANs as a separate trust zone. |
| **SOC Analyst** | Uses addressing knowledge to interpret alerts: a *private* source reaching a *public* destination, a *public* source reaching an RFC 1918 destination, or unexpected BGP/WAN-type behavior. |
| **Security Engineer** | Chooses VPN architecture (site-to-site for sites, remote access for staff, SSL VPN or streamed desktops for limited-trust access), and decides full- vs. split-tunnel. |

### Realistic example: why Hack The Box uses split-tunnel **[Source]**

| Perspective | Reasoning |
|---|---|
| **HTB user** | Only lab routes (e.g., `10.10.10.0/24`) go through the VPN. Your normal Internet browsing stays private and is **not monitored** by HTB. |
| **A company** | The same design is **less ideal**: an infected laptop's malicious traffic goes straight to the Internet, so **network-based detection will likely miss it**. |

The same technical setting is the *right* choice in one context and a *risk* in another, which is why you analyze the routing table instead of assuming.

---

## 7. Security Perspective

### 7.1 Offensive implications

- **Addressing reveals context.** RFC 1918 addresses imply an internal network; a routable address on a LAN (as in some colleges or hotels **[Source]**) means hosts may be directly reachable from the Internet.
- **Site-to-site VPNs connect trust zones.** Compromising one site can provide a path to every site sharing the tunnel. **[Added]**
- **Split-tunnel clients** can carry command-and-control traffic outside corporate inspection. **[Source, inference]**
- **WLANs** remove the need for physical cabling to reach the network. **[Source: "mainly a security designation"]**
- **Wireless personal networks and IoT protocols** (Bluetooth, ZigBee, Z-Wave, Insteon) are attack surface in smart-home and device contexts. **[Added]**

### 7.2 Defensive implications

- Know each network's **type and purpose**, and document it (ties back to Chapter 1: the "lights").
- Prefer **full-tunnel** for corporate laptops where network-based detection matters, or compensate with endpoint-based detection when split-tunnel is required. **[Source + Added]**
- Treat **WLAN** as its own trust zone with separate access rules and monitoring. **[Added]**
- Protect **BGP-speaking WAN edges** carefully, since they influence global routing. **[Added]**

### 7.3 Detection opportunities **[Added]**

| Observation | Why it matters | Where to look |
|---|---|---|
| Remote host with **no corporate-visible traffic** while infected | Possible split-tunnel evasion | Endpoint telemetry, VPN logs |
| **Public IP** assigned to an internal-looking host | Misconfiguration or unexpected exposure | DHCP/asset inventory, firewall |
| **New or unexpected VPN tunnel** between sites | Possible unauthorized link | Firewall/router configs and logs |
| **Unknown Wi-Fi access point** in a building | Possible rogue AP on the WLAN | Wireless controller / WIDS |
| **Unexpected BGP session or route changes** | Possible route manipulation | Router logs, BGP monitoring |

### 7.4 Security checklist

- [x] Identify whether each network is a LAN, WLAN, MAN, WAN, or GAN
- [x] Confirm address ranges against RFC 1918 to separate internal from external
- [x] Decide full- vs. split-tunnel deliberately, and review the routing table
- [x] Restrict and monitor wireless access
- [x] Inventory all site-to-site VPN links

> **Warning:** "Private address" does not mean "secure." RFC 1918 only says the address is not routable on the public Internet. It says nothing about who can reach it internally. See Chapter 1 on flat networks.

---

## 8. Common Mistakes & Troubleshooting

| Mistake | Cause | Fix |
|---|---|---|
| Treating *every* `172.x.x.x` address as private | Misremembering the `/12` | Private range is only `172.16.0.0 - 172.31.255.255` |
| Assuming a WAN is "just the Internet" | Textbook shorthand | A WAN is many LANs joined; **internal WANs** (intranets, airgap networks) exist **[Source]** |
| Assuming LAN = secure and WLAN = insecure by nature | Confusing the *designation* with the *protocol* | Same IP behavior; the difference is wireless exposure **[Source]** |
| Expecting all traffic to go through the VPN | Split tunnel routes only specific networks | Check `ip route` for the default route |
| Browsing the Internet and wondering why it is not "protected" by the lab VPN | Same cause | Expected behavior for HTB's split tunnel **[Source]** |
| Lab unreachable after closing the terminal | OpenVPN process ended | Restart the VPN and confirm `tun0` exists |
| Memorizing every book term | Information overload | Prioritize common terms **[Source]** |
| Confusing PAN with WPAN | Same abbreviation family | PAN is the concept (cable shown in the source); **W**PAN is the wireless variant |

---

## 9. Key Takeaways

1. Network **types** categorize networks mainly by **size/geography and purpose**.
2. **Common terms:** WAN, LAN, WLAN, VPN. **Book terms:** GAN, MAN, WPAN. Focus on the first group.
3. A **WAN** is a large number of LANs joined together. It can be the Internet **or** an internal WAN (intranet, airgap network).
4. WAN heuristics: **BGP** routing and an IP schema **outside RFC 1918**.
5. **RFC 1918:** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
6. **LAN vs. WLAN:** nothing different besides wireless transmission. It is mostly a **security designation**.
7. **Three VPN types:** site-to-site (devices share entire ranges), remote access (virtual interface, e.g., OpenVPN's TUN adapter), SSL VPN (browser-based, e.g., Pwnbox).
8. **Split-tunnel** routes only specific networks. It is good for HTB privacy but risky for companies because network-based detection may miss malware traffic.
9. **MAN** connects LANs in a city over high-speed leased fiber; **GAN** spans WANs worldwide via undersea cables and satellite.
10. **PAN/WPAN** cover a few meters; WPANs (Bluetooth piconets, Insteon, Z-Wave, ZigBee) power IoT and home automation.

---

## 10. Knowledge Check

### Part A: Multiple Choice

**Q1.** Which pair of signals does the source give as the *primary* way to identify a WAN?

- A) Wi-Fi and DHCP
- B) A WAN-specific routing protocol such as BGP, and an IP schema outside RFC 1918
- C) Use of Bluetooth and a piconet
- D) Presence of a TUN adapter

**Q2.** Which of the following is a **public** (non-RFC 1918) address?

- A) `10.200.5.1`
- B) `172.20.1.1`
- C) `192.168.44.9`
- D) `172.32.1.1`

**Q3.** What is the key difference between a LAN and a WLAN according to the source?

- A) WLANs use different IP protocols
- B) WLANs introduce the ability to transmit data without cables, and the distinction is mainly a security designation
- C) LANs can only use public addresses
- D) WLANs always use BGP

**Q4.** Why does the source say split-tunnel VPNs are typically not ideal for companies?

- A) They are slower than every other VPN
- B) They cannot connect to routers
- C) If the machine is infected with malware, network-based detection will most likely not work because that traffic goes out over the Internet
- D) They require browsers

**Q5.** Which technology builds a **Piconet**?

- A) ZigBee
- B) Bluetooth
- C) OpenVPN
- D) BGP

### Part B: Technical Understanding

**Q6.** Describe the three main VPN types from the source and give the example the source associates with each (where one is given).

**Q7.** Explain how a WAN can exist without being "the Internet," and name two terms the source uses for such networks.

**Q8.** How would you use `ip route` to tell whether a VPN connection is split-tunnel or full-tunnel?

### Part C: Practical Scenarios

**Q9.** You join a client's VPN and notice that `ip route` shows only `10.50.0.0/16 dev tun0` plus your normal default route via `eth0`. Your Internet browsing still works normally. What type of VPN setup is this, and what is one security concern for the client's SOC?

**Q10.** During a pentest at a hotel, your laptop receives an address `203.0.113.40` just by connecting to the guest Wi-Fi. What does the source say about this situation, and what should it change about how you treat the network?

---

## 11. Answers

### Part A: Multiple Choice

| Q | Answer | Explanation |
|---|---|---|
| 1 | **B** | The source: a WAN-specific routing protocol such as BGP, and an IP schema not within RFC 1918. |
| 2 | **D** | `172.16.0.0/12` ends at `172.31.255.255`, so `172.32.x.x` is public. |
| 3 | **B** | There is nothing different besides wireless transmission; it is mainly a security designation. |
| 4 | **C** | Traffic goes out over the Internet, so network-based detection will most likely not work. |
| 5 | **B** | A WPAN established via Bluetooth is called a Piconet. |

### Part B: Technical Understanding

**Q6.**
- **Site-to-Site VPN:** both ends are network devices (routers or firewalls) sharing entire network ranges; used to join company networks over the Internet so sites communicate as if local.
- **Remote Access VPN:** the client computer creates a virtual interface that behaves as if it is on the target network. Source example: **OpenVPN** with a **TUN adapter** (Hack The Box).
- **SSL VPN:** a VPN done within the web browser, typically streaming applications or entire desktop sessions. Source example: the **HackTheBox Pwnbox**.

**Q7.** A WAN is "just a large number of LANs joined together," so private organizations can build one. Large companies and government agencies often have an **Internal WAN**, also called an **Intranet** or **Airgap Network**.

**Q8.** Run `ip route` and look at the **default route**. If the default route goes via the physical interface (e.g., `eth0`) and only specific networks route via the tunnel interface (`tun0`), it is **split-tunnel**. If the default route goes via `tun0`, it is **full-tunnel**.

### Part C: Practical Scenarios

**Q9.** A **split-tunnel** configuration: only `10.50.0.0/16` is routed through the tunnel and everything else goes out directly. Concern for the SOC: if the laptop were infected, its malicious Internet traffic would bypass the company's network-based detection, because it does not pass through the VPN. (For a pentest, this behavior is typical and generally fine; the point is the visibility trade-off.)

**Q10.** The source says that in some cases, such as **some colleges or hotels**, you may be assigned a **routable (Internet) IP address** by joining their LAN, though this is much less common. Practical impact: your laptop (and other guests' devices) may be **directly reachable from the Internet**, so you should check scope and rules of engagement, avoid assuming the network is "internal and protected," and review exposure of local services.

---

*End of Chapter 2: Network Types (Section 2 / 21).*
