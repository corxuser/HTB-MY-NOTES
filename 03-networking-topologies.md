# Networking Topologies

> **Source:** Hack The Box Academy, Networking module, Section 3 / 21 ("Networking Topologies")
> **Level:** Foundations
> **Follows:** [Chapter 2: Network Types](02-network-types.md)
> **Legend:** **[Source]** = from the HTB material. **[Added]** = supplementary explanation. **[Correction]** = refinement of a source statement. **[Unclear]** = the source wording is ambiguous.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Core Concepts](#2-core-concepts)
3. [Technical Deep Dive: The Eight Topologies](#3-technical-deep-dive-the-eight-topologies)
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

### What is a network topology?

A **network topology** is a typical arrangement, **physical** or **logical**, of the devices in a network. **[Source]**

The devices include:

| Category | Examples **[Source]** | Role |
|---|---|---|
| **Hosts** | Clients and servers | Actively *use* the network |
| **Network components** | Switches, bridges, routers (covered in later sections) | Have a **distribution function** and ensure all hosts can establish a **logical connection** with each other |

The topology **determines which components are used** and **which access methods are used for the transmission media**. **[Source]**

### Why does it matter?

- It tells you **how traffic flows**, where it can be **observed**, and what happens when something **fails**.
- For an attacker, it shows where to *stand* to see or redirect traffic. For a defender, it shows where to *place controls* and which single points of failure to remove.
- It builds on Chapter 1: the segmentation ideas there (DMZ, admin network, printer network) are *topology decisions*.

---

## 2. Core Concepts

### 2.1 Physical vs. logical topology **[Source]**

| | **Physical topology** | **Logical topology** |
|---|---|---|
| **Definition** | The **transmission medium layout** used to connect devices | How **signals act on the network media**, or how **data is transmitted** from one device to the devices' physical connection |
| **For cable media** | The **cabling plan**, the positions of the **nodes**, and the connections between nodes and cabling | *(not tied to the cabling plan)* |

The source stresses that a topology is a **virtual form or structure** of a network and **does not necessarily correspond to the physical arrangement** of the devices. Example: computers on a LAN may be arranged **in a circle in a bedroom**, but it is very unlikely they form an actual **ring topology**.

> **Analogy [Added]:** a metro map. The map shows how stations connect (logical), not where the tunnels physically run (physical). Two stations can be a short walk apart on the surface yet far apart on the map.

### 2.2 The three areas of topology **[Source]**

#### Area 1: Connections

| Wired | Wireless |
|---|---|
| Coaxial cabling | Wi-Fi |
| Glass fiber cabling | Cellular |
| Twisted-pair cabling | Satellite |
| *and others* | *and others* |

#### Area 2: Nodes (Network Interface Controllers, NICs)

Nodes listed: **Repeaters, Hubs, Bridges, Switches, Router/Modem, Gateways, Firewalls**.

- Network nodes are the **transmission medium's connection points** to the transmitters and receivers of **electrical, optical, or radio signals** in the medium.
- A node **may be connected to a computer**, but certain types may have **only one microcontroller** on a node or **no programmable device at all**.

> **[Correction / clarification]** A **NIC** is the hardware in a device that attaches it to the medium. The devices listed (repeaters, hubs, switches, routers, and so on) are *devices that contain NICs/ports and act as nodes*; they are not NICs themselves. The meaning of the source is unchanged: nodes are the points where devices attach to the medium.

#### Area 3: Classifications

Topologies can be **physical** or **logical**, and are divided into **eight basic types**: **Point-to-Point, Bus, Star, Ring, Mesh, Tree, Hybrid, Daisy Chain**. More complex networks are built as **hybrids** of two or more of these basic topologies. **[Source]**

### 2.3 Summary table of the eight topologies **[Source + Added]**

| # | Topology | Core idea (source) | Central component? | Key strength **[Added]** | Key weakness **[Added]** |
|---|---|---|---|---|---|
| 1 | **Point-to-Point** | Dedicated link between exactly two hosts | No | Simplicity | Only two devices |
| 2 | **Bus** | All hosts share one transmission medium | **No** | Cheap, simple | Shared medium, one sender at a time, single cable fault affects all |
| 3 | **Star** | Every host linked to a central component | **Yes** | Easy to manage; one bad cable affects one host | Central device is a bottleneck and single point of failure |
| 4 | **Ring** | Each node has an incoming and an outgoing cable | Typically no active component | Orderly access (token) | A break can disrupt the ring |
| 5 | **Mesh** | Many nodes decide physical connections and routing | No fixed structure | Resilience, redundancy | Many links, complex and costly |
| 6 | **Tree** | Extended star, hierarchical | Yes (hierarchy) | Scales to large buildings | Upper levels are critical |
| 7 | **Hybrid** | Two or more different topologies interconnected | Depends | Flexible | Complex to document and secure |
| 8 | **Daisy Chain** | Nodes cabled one to the next in series | No | Minimal cabling | Break affects downstream nodes |

---

## 3. Technical Deep Dive: The Eight Topologies

### 3.1 Point-to-Point

- The **simplest topology**: a **dedicated** connection between **two hosts**.
- A direct physical link exists **only between two hosts**, who use it for mutual communication.
- It is the **basic model of traditional telephony**.

> **Warning: do not confuse terms. [Source]** **Point-to-point** (a topology) is **not** **P2P** (Peer-to-Peer *architecture*). One describes cabling; the other describes how applications share data.

### 3.2 Bus

- **All hosts** connect through **one transmission medium**, for example a **coaxial cable**.
- Every host has access to the medium and to the signals sent over it.
- There is **no central network component** controlling the processes.
- Because the medium is shared, **only one host can send** at a time. All others can **only receive and evaluate** the data to see whether it is intended for them.

> **[Added]** "Evaluate whether it is intended for itself" is the key security idea: on a bus, every host physically *receives* every frame. Hosts simply ignore frames not addressed to them. A host that stops ignoring them (promiscuous mode) can read everything. This is the root of why shared media are easy to eavesdrop on.

### 3.3 Star

- A **central network component** keeps a connection to **all hosts**; each host connects to it via a **separate link**.
- The central component is usually a **router, hub, or switch** and performs the **forwarding function**: it **receives** data packets and **forwards** them to the destination.
- **Traffic on the central component can be very high**, since all data and connections go through it. **[Source]**

> **[Added]** The source groups hub, switch and router together. They behave differently inside:
>
> | Device | Forwarding behavior |
> |---|---|
> | **Hub** | Repeats incoming signals to **all** other ports (logically behaves like a bus) |
> | **Switch** | Forwards frames only to the port where the destination **MAC address** was learned |
> | **Router** | Forwards packets between **different networks** based on **IP addresses** |
>
> The details come in later sections of the module. Remember now: **a physical star can behave logically like a bus (hub) or like a set of private links (switch).**

### 3.4 Ring

**Physical ring [Source]:**

- Each host or node is connected to the ring with **two cables**: one for **incoming** and one for **outgoing** signals (one cable arrives at each host, one leaves).
- Typically **no active network component** is required.
- **Control and access** to the medium are regulated by a **protocol** to which all stations adhere.

**Logical ring [Source]:**

- Based on a **physical star** topology, where a **distributor at the node simulates the ring** by forwarding from one port to the next.

**Data flow [Source]:**

- Information moves in a **predetermined direction**.
- Access to the medium is typically **sequential, station to station**, using a **retrieval system from the central station**, or a **token**.
- A **token** is a **bit pattern that continually passes through the ring in one direction**, working according to the **claim token process**.

> **[Added]** A token acts like a "talking stick": only the station holding the token may transmit. This avoids collisions without needing a shared-medium free-for-all as on a bus.

### 3.5 Mesh

**[Source]**

- In meshed networks, many nodes decide on the connections at the **physical** level and on the **routing** at the **logical** level. Therefore, meshed structures have **no fixed topology**.
- Two basic structures: **fully meshed** and **partially meshed**.

| Structure | Description **[Source]** |
|---|---|
| **Fully meshed** | **Each host is connected to every other host.** Used mainly in **WANs or MANs** for **high reliability and bandwidth**. Important nodes (e.g., routers) can be networked together: if one router fails, the others keep working and the network **absorbs the failure**. Each node has the **same routing functions** and knows the neighboring nodes it can use, with regard to proximity to the network gateway and traffic loads. |
| **Partially meshed** | **Specific nodes connect to exactly one other node**, and **some other nodes connect to two or more other nodes** with point-to-point connections. |

> **[Unclear]** The source says that in the partially meshed structure "the endpoints are connected by only one connection." This is best read together with the next sentence: *some* nodes (the endpoints) have a single connection, while *others* have two or more. In other words, not every pair of nodes is directly linked.

> **[Added] Link count for a full mesh:** `n × (n − 1) / 2` links. 4 nodes need 6 links; 6 nodes need 15; 10 nodes need 45. This is why full meshes are reserved for a small number of critical nodes.

**Reading the source diagram [Added interpretation]:** routers A, B, and C are interconnected with each other, router B also connects to router D, and a host hangs off each router. Router D reaches the rest of the network only through router B, so the drawing shows a **partial mesh** of routers, not a full one.

### 3.6 Tree

**[Source]**

- An **extended star topology**, used by more extensive local networks. Especially useful when **several topologies are combined**. Often used in **larger company buildings**.
- There are **logical** tree structures (according to the **spanning tree**) and **physical** ones.
- **Modular modern networks** built on **structured cabling with a hub hierarchy** also have a tree structure.
- Tree topologies are also used for **broadband networks** and **city networks (MAN)**.

> **[Added]** **Spanning Tree Protocol (STP)** is the mechanism that keeps switched networks loop-free by logically blocking redundant links, so a physically looped network behaves as a logical tree.

### 3.7 Hybrid

**[Source]**

- Hybrid networks **combine two or more topologies** so the result does **not present any standard topology**.
- Example: a **tree network** can represent a hybrid topology in which **star networks are connected via interconnected bus networks**.
- However, **a tree network linked to another tree network is still topologically a tree**.
- A hybrid topology is **always created when two different basic network topologies are interconnected**.

**Reading the source diagram [Added interpretation]:** routers A, B and C are interconnected with each other (mesh-like core), and pairs of hosts attach to individual routers (star-like). That combination of two basic topologies is a hybrid.

### 3.8 Daisy Chain

**[Source]**

- Multiple hosts are connected by **placing a cable from one node to another**, forming a **chain** (hardware connected **in series**).
- Often found in **automation technology (CAN)**.
- Daisy chaining is based on the **physical arrangement** of the nodes, **in contrast to token procedures**, which are structural but can be made **independent of the physical layout**.
- The signal is sent to and from a component **via its previous nodes** to the computer system.

> **[Added]** **CAN** here refers to the **Controller Area Network**, an industrial/automotive bus. The source does not expand the abbreviation.

---

## 4. Commands & Practical Usage

> **Note:** The HTB section contains **no commands or terminal output**. Everything below is **[Added]**: standard tools to *observe* topology-related behavior. Sample outputs are **illustrative**. Use them **only on systems and networks you are authorized to test.**

### 4.1 List interfaces and link state

```bash
ip -br link
```

| Part | Meaning |
|---|---|
| `-br` | Brief output |
| `link` | Show Layer 2 (link) information: interface names, state, MAC address |

**Why it matters:** each interface is a **connection point** (node attachment) from the source's "Nodes" area.

### 4.2 See which neighbors are on your Layer 2 segment

```bash
ip neigh
```

**What it does:** shows the neighbor (ARP) table, i.e., the IP/MAC pairs of hosts that responded on your local link.

```text
192.168.1.1 dev eth0 lladdr aa:bb:cc:dd:ee:01 REACHABLE
192.168.1.20 dev eth0 lladdr aa:bb:cc:dd:ee:14 STALE
```

*Illustrative output.* In a **star** with a switch, this tells you who shares your broadcast domain.

### 4.3 Discover the path to a target (logical hops)

```bash
traceroute 10.10.10.1
```

| Part | Meaning |
|---|---|
| `traceroute` | Lists each router (hop) packets cross |
| `10.10.10.1` | Destination |

**Use:** reveals the **logical path** and the **tiers** in a tree or hybrid network. **Common mistake:** a `* * *` line means the hop did not answer (often filtered), not that the path is broken.

### 4.4 Test whether you can observe other hosts' traffic

```bash
sudo tcpdump -i eth0 -n
```

| Part | Meaning |
|---|---|
| `sudo` | Capturing packets requires privileges |
| `-i eth0` | Listen on interface `eth0` |
| `-n` | Do not resolve names (faster, less noise) |

**What you learn:**

| What you see | What it suggests |
|---|---|
| Only your own traffic plus broadcast/multicast | A **switched star** (frames go only to the destination port) |
| Unicast traffic between *other* hosts | A **shared medium** (bus-like or hub-based), or a monitoring port |

### 4.5 Map the logical layout of a local network

```bash
nmap -sn 192.168.1.0/24
```

| Part | Meaning |
|---|---|
| `-sn` | Host discovery only (no port scan) |
| `192.168.1.0/24` | The subnet to probe |

**Use:** identifies live hosts so you can reconstruct the **logical** topology. **Warning:** scanning networks you do not own or are not authorized to test is illegal in many jurisdictions. As Chapter 1 noted, an IDS may flag it.

---

## 5. Visual Learning

### 5.1 Point-to-Point

```mermaid
flowchart LR
    A[Host A] --- B[Host B]
```

### 5.2 Bus

```mermaid
flowchart TB
    subgraph MEDIUM["Shared transmission medium (e.g., coaxial cable)"]
        BUS[=====================================]
    end
    A[Host A] --- BUS
    B[Host B] --- BUS
    C[Host C] --- BUS
    D[Host D] --- BUS
    E[Host E] --- BUS
    F[Host F] --- BUS
```

*No central component. Only one host sends at a time; the others receive and evaluate.*

### 5.3 Star

```mermaid
flowchart TB
    A[Host A] --- R{{"Central component<br/>router / hub / switch"}}
    B[Host B] --- R
    C[Host C] --- R
    D[Host D] --- R
```

### 5.4 Ring (physical) and token passing

```mermaid
flowchart LR
    A[Host A] --> B[Host B] --> C[Host C] --> D[Host D] --> A
```

```mermaid
sequenceDiagram
    participant A as Host A
    participant B as Host B
    participant C as Host C
    participant D as Host D
    Note over A: Holds the token<br/>(may transmit)
    A->>B: Data (if any) + token passed on
    B->>C: Token passed on
    C->>D: Token passed on
    D->>A: Token returns
```

*Illustrative: the token circulates in one direction; only the holder may send.*

### 5.5 Logical ring on a physical star

```mermaid
flowchart TB
    subgraph PHYS["Physical star"]
        HUB{{Distributor}}
        H1[Host 1] --- HUB
        H2[Host 2] --- HUB
        H3[Host 3] --- HUB
        H4[Host 4] --- HUB
    end
    subgraph LOG["Logical ring simulated by the distributor"]
        L1[Host 1] --> L2[Host 2] --> L3[Host 3] --> L4[Host 4] --> L1
    end
```

### 5.6 Mesh: full vs. partial

```mermaid
flowchart LR
    subgraph FULL["Fully meshed (4 nodes, 6 links)"]
        F1((R1)) --- F2((R2))
        F1 --- F3((R3))
        F1 --- F4((R4))
        F2 --- F3
        F2 --- F4
        F3 --- F4
    end
    subgraph PART["Partially meshed (as in the source diagram)"]
        P1((Router A)) --- P2((Router B))
        P2 --- P3((Router C))
        P1 --- P3
        P2 --- P4((Router D))
    end
```

### 5.7 Tree (as in the source diagram)

```mermaid
flowchart TB
    S[Server] --- SW1[Ethernet Switch]
    S --- SW2[Ethernet Switch]
    SW1 --- A[Host A]
    SW1 --- B[Host B]
    SW1 --- C[Host C]
    SW2 --- D[Host D]
    SW2 --- E[Host E]
    SW2 --- F[Host F]
```

### 5.8 Hybrid (as in the source diagram)

```mermaid
flowchart TB
    RA((Router A)) --- RB((Router B))
    RB --- RC((Router C))
    RA --- RC
    HA[Host A] --- RA
    HB[Host B] --- RA
    HC[Host C] --- RB
    HD[Host D] --- RB
    HE[Host E] --- RC
    HF[Host F] --- RC
```

*Triangle-connected routers (mesh-like core) plus hosts fanning out from each router (star-like) make this a hybrid.*

### 5.9 Daisy chain

```mermaid
flowchart LR
    A[Host A] --- B[Host B] --- C[Host C] --- D[Host D] --- E[Host E]
```

### 5.10 Decision guide: which topology am I looking at?

```mermaid
flowchart TD
    Q1{How many devices<br/>are directly linked?} -->|Exactly 2| PTP[Point-to-Point]
    Q1 -->|More than 2| Q2{Is there one<br/>central device?}
    Q2 -->|Yes, one level| STAR[Star]
    Q2 -->|Yes, several levels| TREE[Tree]
    Q2 -->|No| Q3{How are nodes linked?}
    Q3 -->|One shared cable| BUS[Bus]
    Q3 -->|Each node to the next, in a loop| RING[Ring]
    Q3 -->|Each node to the next, open ended| DAISY[Daisy Chain]
    Q3 -->|Many redundant links| MESH[Mesh]
    Q3 -->|Two or more different types combined| HYB[Hybrid]
```

---

## 6. Real-World Cybersecurity Applications

| Role | How topology knowledge is applied |
|---|---|
| **Penetration Tester** | Reconstructs the network layout from `traceroute`, ARP tables, and discovery scans to find paths to high-value segments. Recognizes when a switched star limits sniffing and when it does not. |
| **Red Team Operator** | Targets **central nodes** (the star's switch, the tree's upper tiers) and **bridge points** between segments, since compromising them yields visibility or control over many hosts. |
| **Blue Team Analyst** | Places sensors where traffic converges (central components, tree uplinks). Uses topology diagrams to judge whether a flow is normal. |
| **SOC Analyst** | Uses the topology to interpret alerts: *which segment did this come from, and what should it be able to reach?* |
| **Security Engineer** | Eliminates **single points of failure** (add redundant paths, as in a mesh), segments networks (Chapter 1), and documents physical and logical layouts. |

### Where each topology is commonly encountered **[Source + Added]**

| Topology | Where you meet it |
|---|---|
| Point-to-point | Traditional telephony **[Source]**; dedicated links between two devices |
| Bus | Early coaxial Ethernet **[Added]** |
| Star | Most office and home LANs **[Added]** |
| Ring | Token-passing networks **[Source: token]** |
| Mesh | **WAN / MAN** backbones for reliability and bandwidth **[Source]** |
| Tree | **Larger company buildings**, broadband, MANs **[Source]** |
| Hybrid | Almost every large real-world network **[Source: complex networks are hybrids]** |
| Daisy chain | **Automation technology (CAN)** **[Source]** |

---

## 7. Security Perspective

### 7.1 Offensive implications

- **Shared media expose traffic.** In bus-like or hub-based segments, every host physically receives the traffic. This is why Chapter 1 warned that workstations on the same network as servers make **spoofing** and **man-in-the-middle** much more of an issue. **[Source, Chapter 1]**
- **The central node is the prize.** Control of the star's central device, or of upper tiers in a tree, means visibility over everything behind it. **[Added]**
- **Routing between mesh nodes is attack surface.** Chapter 1 described rogue OSPF advertisements; mesh and hybrid networks rely on routing information being trusted. **[Source, Chapter 1 + Added]**
- **Spanning tree can be abused.** A rogue device that influences the logical tree can redirect traffic through itself. **[Added]**
- **Daisy-chained and industrial buses** (e.g., CAN) were designed for reliability, not security, so devices on the chain often trust each other implicitly. **[Added]**

### 7.2 Defensive implications

- **Redundancy:** a mesh lets "the network absorb the failure" of one router. **[Source]**
- **Single points of failure:** the star's central component carries very high traffic and is critical. Monitor it, harden it, and consider redundancy. **[Source + Added]**
- **Segmentation by function** (Chapter 1) is a topology decision. It makes lateral movement noisy.
- **Document both** physical and logical topology, because they can differ. **[Source]**

### 7.3 Detection opportunities **[Added]**

| Observation | Possible meaning | Where to look |
|---|---|---|
| Unknown device suddenly appears as a neighbor (new ARP entry) | Rogue host or implant | Switch CAM/ARP tables, DHCP logs, NAC |
| Network interface in **promiscuous mode** | Sniffing on a shared segment | Endpoint telemetry |
| **Topology change events** or root-bridge changes | Spanning-tree manipulation or a faulty link | Switch logs |
| **Unexpected routing advertisements** or neighbor adjacencies | Rogue router in a mesh/hybrid | Router logs, IDS |
| Traffic that crosses tiers it should not | Lateral movement | Flow logs, firewall logs |

### 7.4 Checklist

- [x] Maintain current **physical and logical** topology diagrams
- [x] Identify **central nodes** and give them extra protection and redundancy
- [x] Avoid shared media where confidentiality matters; prefer switched links
- [x] Protect routing and spanning-tree control traffic
- [x] Treat industrial/daisy-chained buses as high-trust, low-security zones that need isolation

> **Warning:** A diagram is only as good as its last update. Always verify with observation (tools in section 4) before relying on it.

---

## 8. Common Mistakes & Troubleshooting

| Mistake | Cause | Fix |
|---|---|---|
| Confusing **point-to-point** with **P2P** | Similar abbreviation | Point-to-point = a two-host link; P2P = peer-to-peer application architecture **[Source]** |
| Assuming the physical layout equals the topology | Looking at cables or desks | Physical and logical topologies can differ (e.g., a logical ring on a physical star) **[Source]** |
| Thinking "star" always means private links | Treating hub, switch, router the same | A hub repeats to all ports; a switch does not **[Added]** |
| Calling any two linked trees a hybrid | Misreading "hybrid" | Two trees linked together are still a tree; hybrid requires **two different** basic topologies **[Source]** |
| Expecting every node in a mesh to link to every other | Confusing full and partial mesh | Full = every pair; partial = some nodes have one link, others several **[Source]** |
| Expecting to sniff others' traffic on a switched LAN | Assuming bus behavior | Switches forward unicast only to the destination port; you need other techniques or a monitoring port **[Added]** |
| Reading `* * *` in traceroute as "path down" | Filtered ICMP/UDP at that hop | Try other probe types or test the next hop **[Added]** |
| Treating the central device as just a cable | Ignoring its load | It carries **all** data and connections, so size and monitor it **[Source]** |

---

## 9. Key Takeaways

1. A **topology** is the **physical or logical arrangement** of devices; it determines components and **access methods** to the medium.
2. **Physical** = medium layout and cabling plan. **Logical** = how signals and data actually travel. They can differ.
3. Topology has **three areas**: connections (wired/wireless), nodes, and classifications.
4. There are **eight basic types**: Point-to-Point, Bus, Star, Ring, Mesh, Tree, Hybrid, Daisy Chain.
5. **Point-to-point** is a two-host link and is **not** P2P.
6. **Bus:** shared medium, no central component, **one sender at a time**.
7. **Star:** every host to a central component that forwards packets; heavy traffic concentrates there.
8. **Ring:** two cables per node, controlled by a protocol and a **token**. A **logical ring** can run on a **physical star**.
9. **Mesh:** full (every host to every host, used in WAN/MAN for reliability) or partial. Failures are absorbed by alternate paths.
10. **Tree** = extended star (spanning tree, structured cabling, MAN). **Hybrid** = two or more *different* basic topologies. **Daisy chain** = nodes in series, common in automation (CAN).

---

## 10. Knowledge Check

### Part A: Multiple Choice

**Q1.** Which statement best defines a **logical topology**?

- A) The cabling plan and positions of nodes
- B) How signals act on the network media and how data is transmitted across the network
- C) The brand of switch used
- D) The number of hosts in a LAN

**Q2.** In which topology is there **no central network component** and **only one host can send at a time**?

- A) Star
- B) Tree
- C) Bus
- D) Fully meshed

**Q3.** What is a **token** in a ring network?

- A) A password for the switch
- B) A bit pattern that continually passes through the ring in one direction
- C) A type of coaxial cable
- D) A routing table entry

**Q4.** Which statement about hybrid topologies is correct according to the source?

- A) Two tree networks linked together always form a hybrid
- B) A hybrid is always created when two different basic topologies are interconnected
- C) A hybrid can only contain bus networks
- D) A hybrid never contains stars

**Q5.** Where is a **fully meshed** structure primarily used?

- A) Bedroom networks
- B) WAN or MAN, for high reliability and bandwidth
- C) Bluetooth piconets
- D) Daisy-chained automation

### Part B: Technical Understanding

**Q6.** Explain the difference between a **physical** and a **logical** ring topology, and describe how a logical ring can exist on a physical star.

**Q7.** Compare **fully meshed** and **partially meshed** structures, and explain why a mesh can tolerate a router failure.

**Q8.** Why does the source say traffic on the central component of a star topology can be very high, and what does that imply for defenders?

### Part C: Practical Scenarios

**Q9.** You plug into a network, run `tcpdump`, and see only your own traffic and some broadcasts, although you know other hosts are active. What topology/device type does this suggest, and what does it mean for a passive sniffing attack?

**Q10.** A client's building has a server connected to two Ethernet switches, each serving three workstations. Name the topology, explain why it is that and not a plain star, and identify the most critical node from a security and availability standpoint.

---

## 11. Answers

### Part A: Multiple Choice

| Q | Answer | Explanation |
|---|---|---|
| 1 | **B** | Logical topology is how signals act on the media and how data is transmitted. |
| 2 | **C** | In a bus all hosts share one medium with no central component; only one can send. |
| 3 | **B** | A token is a bit pattern passing continually in one direction (claim token process). |
| 4 | **B** | Hybrid arises when two different basic topologies are interconnected; two linked trees remain a tree. |
| 5 | **B** | Full mesh is used primarily in WANs or MANs for high reliability and bandwidth. |

### Part B: Technical Understanding

**Q6.** A **physical ring** has each node connected with two cables (one incoming, one outgoing), typically with no active network component, and access regulated by a protocol. A **logical ring** is based on a **physical star**: a distributor at the node simulates the ring by forwarding from one port to the next, so signals still travel in a predetermined direction.

**Q7.** In a **fully meshed** network each host is connected to every other host. In a **partially meshed** network specific nodes connect to exactly one other node, while others connect to two or more, using point-to-point links. A mesh tolerates a router failure because the remaining routers keep working and traffic can use other connections ("the network can absorb the failure due to the many connections").

**Q8.** All data and connections pass through the central component, so it handles all forwarding. For defenders it is a **bottleneck and single point of failure** and also a **high-value monitoring and attack point**: it should be hardened, monitored, sized properly, and possibly made redundant.

### Part C: Practical Scenarios

**Q9.** It suggests a **switched star** (a switch forwarding unicast frames only to the destination port) rather than a hub/bus. Passive sniffing will therefore capture only your own traffic plus broadcast/multicast, so an attacker would need another technique or a monitoring/mirror port to see others' traffic.

**Q10.** A **tree topology** (an extended star). It is not a plain star because there is a **hierarchy**: switches act as sub-centers connected upward to another node (the server). The most critical node is the **upstream element**, here the server and the **uplinks/switches feeding it**: its failure or compromise affects every workstation behind it, and switch failure isolates its three hosts.

---

*End of Chapter 3: Networking Topologies (Section 3 / 21).*
