# NetBird: A Complete Learning Guide

> **A textbook-style deep dive into NetBird — the open-source WireGuard-based overlay network that combines mesh VPN, Zero Trust access, and peer-to-peer connectivity.**

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Networking Background](#2-networking-background)
3. [Why NetBird?](#3-why-netbird)
4. [High-Level Architecture](#4-high-level-architecture)
5. [Connection Workflow](#5-connection-workflow)
6. [WireGuard Integration](#6-wireguard-integration)
7. [NAT Traversal](#7-nat-traversal)
8. [Security Model](#8-security-model)
9. [Internal Component Communication](#9-internal-component-communication)
10. [Installation on Linux](#10-installation-on-linux)
11. [Configuration](#11-configuration)
12. [Hands-On Example](#12-hands-on-example)
13. [Networking Deep Dive: Packet Journey](#13-networking-deep-dive-packet-journey)
14. [Comparison with Alternatives](#14-comparison-with-alternatives)
15. [Performance](#15-performance)
16. [Troubleshooting](#16-troubleshooting)
17. [Best Practices](#17-best-practices)
18. [Limitations](#18-limitations)
19. [Lessons Learned](#19-lessons-learned)
20. [Key Takeaways](#20-key-takeaways)
21. [Frequently Asked Questions](#21-frequently-asked-questions)
22. [Further Reading](#22-further-reading)
23. [References](#23-references)

---

## 1. Introduction

### 1.1 What is NetBird?

**NetBird** is an open-source (BSD-3-Clause) networking platform that combines a **WireGuard-based overlay mesh** with **identity-aware access control**, **Single Sign-On (SSO)** integration, and **automatic NAT traversal**. In essence, it lets you connect machines, servers, containers, and devices into a single private network — without the operational pain of manual VPN configuration.

Think of it as **"WireGuard + identity provider + smart NAT traversal + Zero Trust ACLs"** in a single package.

### 1.2 Why Was NetBird Created?

Two trends converged in the 2020s:

1. **The rise of distributed infrastructure.** Workloads now run across AWS, GCP, on-prem, home offices, and edge nodes. Classic hub-and-spoke VPNs do not scale.
2. **The rise of Zero Trust.** Traditional VPNs grant *network access*; modern security demands *identity-aware, per-resource authorization*.

NetBird was created to bridge WireGuard's cryptographic elegance with the operational automation that enterprise networks need.

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    A[Developer laptop<br/>home WiFi] -->|WireGuard| NB{{NetBird Overlay}}
    B[Production server<br/>AWS us-east-1] -->|WireGuard| NB
    C[On-prem DB<br/>behind NAT] -->|WireGuard| NB
    D[Container<br/>on Kubernetes] -->|WireGuard| NB
    NB -->|Direct P2P| A
    NB -->|Direct P2P| B
    NB -->|via TURN| C
    NB -->|Direct P2P| D
```

### 1.3 What Problems Does It Solve?

| Problem | NetBird's answer |
|---|---|
| Manual WireGuard peer management | Centralized peer registry with auto-key rotation |
| VPN configuration drift | Single source of truth (Management server) |
| Public IPs not always available | P2P with TURN relay fallback |
| Identity not tied to network access | SSO-integrated (Google, Azure AD, Okta, GitHub, OIDC) |
| Per-resource ACLs needed | Policy-based Zero Trust rules |
| Multi-cloud connectivity | Single overlay spans all clouds and on-prem |

### 1.4 Real-World Use Cases

- **DevOps teams** connecting bastion hosts, jump boxes, and internal services across regions.
- **Homelab enthusiasts** linking multiple sites without static IPs.
- **Startups** building Zero Trust access without standing up a Cisco AnyConnect fleet.
- **Multi-cloud deployments** providing private connectivity between AWS, GCP, and Azure VPCs.
- **Kubernetes clusters** running NetBird as a CNI sidecar for pod-to-pod encryption.

---

## 2. Networking Background

Before understanding NetBird, you need five foundational concepts.

### 2.1 Traditional Networking

A *packet* travels from **source IP:port** to **destination IP:port**. Routers along the way examine the destination and forward the packet hop by hop.

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    A[Host A<br/>10.0.0.5] --> R1[Router 1] --> R2[Router 2] --> B[Host B<br/>192.168.1.10]
```

> **NOTE** — This works because every host has a *routable* IP address. In modern networks, that assumption is broken.

### 2.2 VPN Fundamentals

A **Virtual Private Network (VPN)** creates an *encrypted tunnel* over an untrusted network (the public Internet). The tunnel makes remote hosts behave as if they were on the same local network.

```mermaid
%%{init: {"theme": "neutral"}}%%
sequenceDiagram
    participant App as Application
    participant WG as WireGuard tunnel
    participant Net as Internet
    participant Remote as Remote host
    App->>WG: sendto(192.168.5.10:80)
    Note over WG: Encrypt with ChaCha20
    WG->>Net: UDP packet (encrypted payload)
    Net->>Remote: UDP packet
    Note over Remote: Decrypt
    Remote-->>Net: response
    Net-->>WG: response
    WG-->>App: cleartext response
```

### 2.3 Overlay Networks

An **overlay network** is a virtual network built on top of an existing physical network. Tunneling protocols (VXLAN, GRE, WireGuard) encapsulate inner packets inside outer packets.

```
[ Inner: App → 100.64.0.5 ]
[ Outer: WG  → 203.0.113.5 ]
```

> **WHY before HOW** — Why overlays? Because *you cannot control the underlay*. The Internet has NAT, firewalls, and routing policies you do not own. An overlay lets you impose your own topology.

### 2.4 Mesh Networking

In a **mesh**, every node connects directly to every other node (full mesh) or to a subset (partial mesh). This eliminates single points of failure.

```mermaid
%%{init: {"theme": "neutral"}}%%
graph LR
    A --- B
    A --- C
    A --- D
    B --- C
    B --- D
    C --- D
```

> **Trade-off** — Full mesh gives O(n²) connections. For 10,000 nodes that is ~50 million tunnels — clearly impractical. NetBird uses *partial mesh* with smart relay fallback.

### 2.5 Peer-to-Peer Networking

**P2P** means two endpoints establish a direct connection without an intermediary application server (though they may still need a *signaling* server to coordinate). The data path is direct; the control path may go through a server.

### 2.6 NAT (Network Address Translation)

Most networks do not assign public IPv4 addresses to every device. Instead, a **NAT** translates private IPs (e.g., `192.168.x.x`) to a single public IP.

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    A[Host 192.168.1.10:5000] --> N[NAT Router<br/>203.0.113.5]
    N -->|203.0.113.5:40000| I[Internet]
    I --> N
    N --> A
```

> **WHY NAT matters** — External hosts cannot initiate connections *into* the NAT. The NAT only allows *outbound* traffic. This breaks inbound WireGuard handshakes.

### 2.7 Firewall Traversal

A **firewall** blocks unsolicited inbound packets. Enterprise firewalls typically block all UDP traffic by default. WireGuard *requires* UDP, which makes firewall traversal a first-class problem.

### 2.8 Why NAT Traversal Is Difficult

The combination of NAT + firewall creates four scenarios:

| Scenario | Inbound from outside? | UDP allowed? | P2P possible? |
|---|---|---|---|
| Public IP, no firewall | ✅ | ✅ | ✅ |
| Public IP, UDP blocked | ✅ | ❌ | ❌ |
| NAT, firewall allows outbound | ❌ | ⚠️ depends | ⚠️ |
| Symmetric NAT, strict firewall | ❌ | ❌ | ❌ (need relay) |

This is why NetBird — like Tailscale and ZeroTier — needs **STUN, TURN, and ICE**.

---

## 3. Why NetBird?

### 3.1 Problems with OpenVPN

| Problem | Impact |
|---|---|
| Userspace TCP tunnel | ~3× slower than WireGuard |
| Per-connection state on server | O(n) memory scaling |
| Manual certificate management | Operational burden |
| No native identity integration | Always pairs with RADIUS or LDAP |

### 3.2 Problems with WireGuard Alone

WireGuard is a *cryptographic protocol*, not a management system. Out of the box it has:

- ❌ No peer discovery
- ❌ No NAT traversal
- ❌ No key distribution
- ❌ No ACL enforcement
- ❌ No SSO integration

You can use plain WireGuard for two servers, but managing 100 peers is painful.

### 3.3 Problems with Manual VPN Configuration

Manually editing `/etc/wireguard/wg0.conf` on every machine leads to:

- Configuration drift
- Forgotten keys on departed employees
- No audit trail
- No per-resource access control

### 3.4 Comparison with Traditional VPN Solutions

| Dimension | OpenVPN | IPsec | WireGuard | NetBird |
|---|---|---|---|---|
| Speed | Slow | Medium | Fast | Fast (same as WG) |
| NAT traversal | Built-in | Difficult | None built-in | STUN + TURN |
| Identity integration | Plugin | RADIUS | None | Native SSO |
| ACL granularity | IP-based | IP-based | IP-based | Identity-based |
| Operational complexity | High | High | Medium | Low |
| Server required | Yes | Yes | Optional | Yes (Management) |

> **WHY before HOW** — NetBird is *not* trying to replace WireGuard. It is filling the operational gap: peer management, NAT traversal, identity, and ACLs.

---

## 4. High-Level Architecture

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart TB
    subgraph CONTROL["🛰️ Control Plane"]
        MGMT[Management Service<br/>REST + gRPC<br/>stores peers, keys, ACLs]
        SIG[Signal Service<br/>WebSocket<br/>peer-to-peer coordination]
        IDP[Identity Provider<br/>Google / Okta / GitHub / OIDC]
        DASH[Dashboard<br/>web UI]
    end

    subgraph DATA["📡 Data Plane"]
        STUN[STUN Server<br/>discovers public endpoints]
        TURN[TURN/Relay Server<br/>fallback for symmetric NAT]
    end

    subgraph EDGE["🖥️ Peers / Endpoints"]
        P1[Peer 1<br/>Linux / Mac / Win]
        P2[Peer 2<br/>Server]
        P3[Peer 3<br/>Mobile]
    end

    IDP -- OAuth/OIDC --> MGMT
    DASH --> MGMT
    MGMT <-->|gRPC over HTTPS| P1
    MGMT <-->|gRPC over HTTPS| P2
    MGMT <-->|gRPC over HTTPS| P3
    P1 <-->|WebSocket| SIG
    P2 <-->|WebSocket| SIG
    P3 <-->|WebSocket| SIG
    P1 <->|UDP hole punching<br/>or TURN| P2
    P2 <->|UDP hole punching| P3
    P1 -->|STUN query| STUN
    P2 -->|STUN query| STUN
    P3 -->|STUN query| STUN
    P1 -.->|relay fallback| TURN
    P2 -.->|relay fallback| TURN
```

### 4.1 Clients (Peer Agents)

The **NetBird client** runs on every endpoint as a daemon (`netbird daemon`). It performs:

- **Authentication** to the Management server
- **WireGuard interface management** (`wt0` virtual interface)
- **Peer state updates**
- **Connection establishment** (STUN, TURN, ICE)
- **Route propagation** and ACL enforcement

Clients exist for: Linux, macOS, Windows, iOS, Android, and as a Docker image.

### 4.2 Management Server

The **Management** server is the *control plane*. It:

- Authenticates peers via SSO
- Stores peer metadata (public keys, IP allocations, FQDNs)
- Distributes the network map (peers + routes + ACLs) to every client
- Coordinates key rotation
- Enforces access policies

It exposes **gRPC** for peers and **REST + Web UI** for admins.

### 4.3 Signal Server

The **Signal** server is a lightweight **WebSocket** broker. It does *not* see your data — only coordinates *who* wants to talk to *whom*. When peer A wants to connect to peer B:

1. A opens a WebSocket to Signal.
2. A announces its public endpoint (discovered via STUN).
3. Signal forwards the announcement to B.
4. B punches UDP holes and connects directly.

### 4.4 Relay (TURN) Server

The **Relay** server is used **only** when direct P2P fails (typically behind symmetric NATs). NetBird bundles its own TURN implementation; relay servers can be self-hosted or use NetBird's hosted relay.

> **TIP** — The data plane uses TURN only as a last resort. Most peers connect directly and never touch the relay.

### 4.5 STUN Server

**STUN** (Session Traversal Utilities for NAT) lets a peer ask: *"What is my public IP and port as seen from the Internet?"* The peer sends a STUN binding request; the server replies with the observed public endpoint.

### 4.6 WireGuard

**WireGuard** is the *data plane*. NetBird configures a WireGuard interface (`wt0`) on every peer and injects peer public keys, allowed IPs, and endpoint addresses as configured by the Management server.

### 4.7 Identity Provider

NetBird integrates with **OIDC-compliant identity providers**:

- Google Workspace
- Microsoft Entra ID (Azure AD)
- Okta
- GitHub
- Keycloak
- Any OIDC provider

Identity is used to **authenticate peers** and to **write ACL rules** keyed by user or group.

### 4.8 DNS Management

NetBird provides a built-in **DNS server** so peers can resolve each other by name (e.g., `dev-server.netbird.cloud`) instead of IP. The DNS server is distributed via the Management server's configuration push.

---

## 5. Connection Workflow

```mermaid
%%{init: {"theme": "neutral"}}%%
sequenceDiagram
    autonumber
    participant User as 🧑‍💻 User
    participant Client as 🖥️ NetBird Client
    participant IdP as 🔐 Identity Provider
    participant Mgmt as 🛰️ Management
    participant Sig as 📡 Signal
    participant STUN as 🌍 STUN
    participant Peer as 🖥️ Remote Peer

    User->>Client: netbird up
    Client->>IdP: OAuth / OIDC login
    IdP-->>Client: ID token + refresh token
    Client->>Mgmt: gRPC: RegisterPeer(public_key, token)
    Mgmt->>Mgmt: validate token, allocate IP
    Mgmt-->>Client: NetworkMap (peers, routes, ACLs)
    Client->>Client: configure wt0 WireGuard interface

    par NAT Traversal
        Client->>STUN: binding request
        STUN-->>Client: public endpoint (203.0.113.5:40000)
    and Signaling
        Client->>Sig: WebSocket hello (my endpoint, my pubkey)
        Sig->>Peer: forward hello
    end

    Peer->>Sig: WebSocket hello (my endpoint)
    Sig->>Client: forward Peer hello

    Client->>Peer: WireGuard handshake (UDP)
    alt Direct path works
        Peer-->>Client: handshake response
        Note over Client,Peer: Direct P2P tunnel established
    else Symmetric NAT detected
        Client->>Mgmt: request TURN credentials
        Client->>Sig: request relay
        Note over Client,Peer: Traffic via TURN relay
    end

    Client->>Peer: WireGuard data packets
```

### 5.1 Step-by-Step Walkthrough

1. **User login.** The user runs `netbird up` (or opens the GUI). The client redirects to the configured IdP for OIDC login.
2. **Peer registration.** Client sends its **WireGuard public key** and the **OIDC token** to the Management server. The server validates the token, allocates a virtual IP (e.g., `100.64.x.x`), and returns a **NetworkMap** — a list of peers, their endpoints, allowed IPs, routes, and ACLs.
3. **Key generation.** Each peer generates a Curve25519 key pair on first start. The private key never leaves the device. The public key is registered with Management.
4. **Peer discovery.** Clients learn about other peers via the NetworkMap. They do *not* gossip — Management is the single source of truth.
5. **STUN process.** Each peer asks the STUN server: *"What is my public IP:port?"* This gives the peer a candidate endpoint to advertise to others.
6. **NAT traversal.** Clients use **ICE-style candidate gathering** (host, server-reflexive, relay). They exchange candidates via Signal.
7. **Relay fallback.** If no direct path is viable (symmetric NAT, hostile firewall), peers route through a TURN relay.
8. **WireGuard tunnel establishment.** Once endpoints are known, clients perform the standard WireGuard handshake. From this point, all data flows inside the WireGuard tunnel.
9. **Secure communication.** Every packet is encrypted with **ChaCha20-Poly1305**. Rekeying happens every 2 minutes or 2⁶⁴ packets, whichever comes first.

---

## 6. WireGuard Integration

### 6.1 Why NetBird Uses WireGuard

| Reason | Detail |
|---|---|
| **Tiny codebase** | ~4,000 lines — small attack surface |
| **Modern cryptography** | Curve25519, ChaCha20-Poly1305, BLAKE2s |
| **Kernel-mode performance** | On Linux, runs inside the kernel — near-line-rate throughput |
| **Stateless design** | Easy to integrate into an orchestrator |
| **Audited** | Multiple academic and industry audits |

### 6.2 Key Exchange

NetBird inherits WireGuard's key exchange:

```
peer_A_sk → X25519 → peer_A_pk
peer_B_sk → X25519 → peer_B_pk
shared_secret = X25519(peer_A_sk, peer_B_pk)
                = X25519(peer_A_pk, peer_B_sk)
```

The shared secret derives a symmetric key used for ChaCha20-Poly1305.

### 6.3 Encryption

Each WireGuard packet is encrypted end-to-end:

```
Plaintext  → ChaCha20-Poly1305(shared_key, nonce=packet_counter)
           → UDP packet to peer's endpoint
```

A 16-byte MAC tag authenticates the packet; replay protection is built-in.

### 6.4 Tunnel Establishment

NetBird's Management server distributes a `network-map.proto` (protobuf) to every peer with:

```protobuf
message PeerConfig {
    bytes public_key = 1;
    bytes allowed_ips = 2;        // e.g., 100.64.0.1/32
    string endpoint = 3;          // e.g., 203.0.113.5:51820
    uint32 keepalive = 4;         // persistent keepalive in seconds
}
```

The NetBird client translates this into `wgctrl` or `netlink` calls to configure the WireGuard kernel interface.

### 6.5 Routing

Once the interface is up, NetBird adds routes so that traffic to peer IPs flows through `wt0`:

```bash
ip route add 100.64.0.0/16 dev wt0
```

ACLs are enforced at the NetBird client level (and can also be enforced by the WireGuard allowed-IPs list).

---

## 7. NAT Traversal

### 7.1 ICE — Interactive Connectivity Establishment

NetBird uses an **ICE-like** approach (similar to WebRTC):

1. **Gather candidates** — host, server-reflexive (STUN), relay (TURN).
2. **Exchange candidates** via Signal.
3. **Run connectivity checks** — send STUN binding requests to each peer's candidates.
4. **Select the best working pair.**

### 7.2 STUN

```mermaid
%%{init: {"theme": "neutral"}}%%
sequenceDiagram
    autonumber
    participant Peer as 🖥️ Peer
    participant NAT as 🔀 NAT Router
    participant STUN as 🌍 STUN Server

    Peer->>NAT: UDP out to 1.1.1.1:3478
    NAT->>STUN: UDP 203.0.113.5:40000 → 1.1.1.1:3478
    STUN-->>NAT: STUN binding response (your public = 203.0.113.5:40000)
    NAT-->>Peer: response
    Note over Peer: I am reachable at 203.0.113.5:40000
```

### 7.3 TURN (Relay)

When STUN-revealed endpoints cannot be reached (symmetric NAT), traffic is **relayed**:

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    A[Peer A] -->|encrypted WG| T[TURN Relay]
    T -->|encrypted WG| B[Peer B]
```

> **WARNING** — TURN is expensive: every byte traverses the relay, increasing latency and bandwidth costs. NetBird uses it only when direct paths fail.

### 7.4 Symmetric vs. Cone NAT

| NAT type | Behavior | Reachability from outside |
|---|---|---|
| **Full cone** | All external hosts can send to mapped port | ✅ |
| **Restricted cone** | Only hosts the peer has contacted | ✅ |
| **Port-restricted cone** | Only host:port the peer contacted | ⚠️ |
| **Symmetric** | Different external port per destination | ❌ (need TURN) |

> **TIP** — Most home routers use port-restricted cone NAT, which is friendly to STUN. Corporate firewalls and CGNAT are usually symmetric — they always need TURN.

### 7.5 ICE Candidate Exchange via Signal

```mermaid
%%{init: {"theme": "neutral"}}%%
sequenceDiagram
    autonumber
    participant A as Peer A
    participant Sig as Signal Server
    participant B as Peer B

    A->>Sig: ws.send({type: "candidate", ip: 203.0.113.5, port: 40000, proto: "udp"})
    Sig->>B: candidate from A
    B->>Sig: ws.send({type: "candidate", ip: 198.51.100.10, port: 51820, proto: "udp"})
    Sig->>A: candidate from B

    A->>B: STUN binding request (testing 198.51.100.10:51820)
    alt success
        B-->>A: STUN binding success
        Note over A,B: Direct connection chosen
    else failure
        A->>B: TURN-allocated relay address
        Note over A,B: Fall back to relay
    end
```

---

## 8. Security Model

### 8.1 Authentication

Peers authenticate using **OIDC tokens**. The Management server validates these tokens with the IdP's public keys. Without a valid token, no peer state is created.

### 8.2 Authorization

Once authenticated, peers receive a **NetworkMap**. The map includes only peers they are *allowed* to reach — ACLs are enforced at the server side. Even if a peer intercepts a NetworkMap for someone else, the WireGuard keys are unique per peer.

### 8.3 Peer Identity

A peer's identity is the tuple:
```
{ OIDC subject (user or service principal),
  WireGuard public key,
  Management-allocated IP }
```

Removing any one of these breaks the peer's access.

### 8.4 End-to-End Encryption

All peer-to-peer traffic is encrypted with **ChaCha20-Poly1305**. The Management server does *not* see packet contents — it only sees metadata (key exchanges, peer state).

### 8.5 Key Management

- Each peer generates a Curve25519 keypair locally.
- The private key is stored in `/var/lib/netbird/key.json` with `0600` permissions.
- Public keys are sent to Management on registration.
- Keys are rotated every **180 days** by default (configurable).

### 8.6 Zero Trust Networking

NetBird's posture is **never trust, always verify**:

- Every connection requires an authenticated peer.
- Every packet is encrypted end-to-end.
- ACLs are evaluated per-flow.
- Peer state can be revoked in real time via the dashboard.

### 8.7 Access Control Policies

Policies are JSON-defined:

```json
{
  "name": "developers-ssh-prod",
  "sources": ["group:developers"],
  "destinations": ["tag:prod-servers"],
  "ports": ["22"],
  "protocol": "tcp"
}
```

The Management server compiles these into per-peer NetworkMaps.

---

## 9. Internal Component Communication

```mermaid
%%{init: {"theme": "neutral"}}%%
flowchart LR
    subgraph SVC["NetBird Services"]
        MGMT[Management<br/>:80 gRPC+REST<br/>:33073 gRPC]
        SIG[Signal<br/>:10000 WS]
        TURN[TURN<br/>:3478 STUN<br/>:5349 TURN]
    end
    subgraph CLI["Local Processes"]
        CLI_BIN[netbird CLI]
        UI[netbird UI]
        DAEMON[netbird daemon<br/>:51820 WG]
        WGTUN[wg0/wt0<br/>kernel interface]
    end

    CLI_BIN -->|Unix socket| DAEMON
    UI -->|Unix socket| DAEMON
    DAEMON -->|configure| WGTUN
    DAEMON -->|gRPC| MGMT
    DAEMON -->|WebSocket| SIG
    DAEMON -->|STUN/TURN| TURN
    DAEMON -->|WireGuard| DAEMON
```

| Component | Protocol | Port (default) | Purpose |
|---|---|---|---|
| Management REST | HTTPS | 443 | Admin dashboard |
| Management gRPC | gRPC over TLS | 33073 | Peer → Mgmt |
| Signal | WebSocket over TLS | 443 | Peer coordination |
| STUN | UDP | 3478 | Public endpoint discovery |
| TURN | UDP | 5349 | Relay fallback |
| WireGuard | UDP | 51820 (auto) | Data plane |

---

## 10. Installation on Linux

### 10.1 Quick Install (Script)

```bash
curl -fsSL https://pkgs.netbird.io/install.sh | sh
```

| Line | What it does |
|---|---|
| `curl -fsSL` | Fetch with silent + show errors + follow redirects |
| `https://pkgs.netbird.io/install.sh` | Official bootstrap script from NetBird |
| `| sh` | Pipe to shell |

### 10.2 Manual Install (Debian/Ubuntu)

```bash
# Add NetBird GPG key
sudo apt-get install -y curl gnupg
curl -sSL https://pkgs.netbird.io/deb/public.key | \
  sudo gpg --dearmor --output /usr/share/keyrings/netbird-archive-keyring.gpg
```

| Line | What it does |
|---|---|
| `apt-get install -y curl gnupg` | Install prerequisites |
| `gpg --dearmor` | Convert ASCII-armored key to binary for APT |

```bash
# Add NetBird repo
echo 'deb [signed-by=/usr/share/keyrings/netbird-archive-keyring.gpg] \
  https://pkgs.netbird.io/deb stable main' | \
  sudo tee /etc/apt/sources.list.d/netbird.list
```

| Line | What it does |
|---|---|
| `signed-by=` | APT verifies package signatures using this key |
| `stable main` | Use the stable distribution, main component |

```bash
# Install and start
sudo apt-get update
sudo apt-get install -y netbird
sudo netbird up
```

### 10.3 Manual Install (RHEL/Fedora)

```bash
sudo dnf config-manager --add-repo \
  https://pkgs.netbird.io/rpm/netbird.repo
sudo dnf install -y netbird
sudo netbird up
```

> **TIP** — `netbird up` triggers the OIDC flow in your default browser. If running headless, use `netbird up --setup-key <KEY>` for non-interactive setup.

---

## 11. Configuration

### 11.1 Configuration File

Default location: `/etc/netbird/config.yaml`

```yaml
managementURL: https://api.netbird.io:443
signalURL: https://signal.netbird.io:443
stunURLs:
  - stun:stun.netbird.io:3478
turnURLs:
  - turn:turn.netbird.io:3478
wireguardPort: 51820
logLevel: info
```

### 11.2 Environment Variables

| Variable | Effect |
|---|---|
| `NB_MANAGEMENT_URL` | Override Management endpoint |
| `NB_SIGNAL_URL` | Override Signal endpoint |
| `NB_WIREGUARD_PORT` | Listen port for WG |
| `NB_LOG_LEVEL` | debug / info / warn / error |

### 11.3 CLI

```bash
netbird status         # Show connection state
netbird up             # Login + connect
netbird down           # Disconnect
netbird peers list     # Show reachable peers
netbird ssh <peer>     # SSH to peer (built-in)
netbird networks list  # Show joined networks
```

### 11.4 Dashboard

The web dashboard at `https://app.netbird.io` (or self-hosted) provides:

- Peer list with statuses
- ACL editor
- Network management
- Setup key generation
- Audit logs

---

## 12. Hands-On Example

### 12.1 Goal

Connect two Linux machines into a NetBird network and verify connectivity.

### 12.2 Step 1: Create a Network

In the dashboard:
1. Sign in.
2. Click **Create Network** → name it `homelab`.
3. The dashboard assigns you a **setup key** (e.g., `A1B2C3-D4E5F6-...`).

### 12.3 Step 2: Install on Both Hosts

```bash
# On host1 (e.g., laptop)
curl -fsSL https://pkgs.netbird.io/install.sh | sh
sudo netbird up --setup-key A1B2C3-D4E5F6-...

# On host2 (e.g., server)
curl -fsSL https://pkgs.netbird.io/install.sh | sh
sudo netbird up --setup-key A1B2C3-D4E5F6-...
```

### 12.4 Step 3: Verify

```bash
# On host1
netbird status
# Output:
#   Status: connected
#   Peer: host1 (100.64.0.1)
#   Peers: 1 (host2)

# On host1, ping host2 by NetBird IP
ping 100.64.0.2
```

### 12.4 Step 4: SSH Without Public IP

```bash
# From host1
netbird ssh host2
# Equivalent to:
#   ssh <user>@100.64.0.2
```

> **🎯 Success criterion** — You can `ping`, `ssh`, and `curl` between the two machines using their NetBird IPs (100.64.0.0/16 range by default) — even though both are behind NAT.

---

## 13. Networking Deep Dive: Packet Journey

```mermaid
%%{init: {"theme": "neutral"}}%%
sequenceDiagram
    autonumber
    participant App as Application<br/>(curl, ssh)
    participant Socket as Socket Layer
    participant WG as WireGuard<br/>kernel module
    participant NB as NetBird daemon
    participant UDP as UDP socket
    participant Net as Internet
    participant Nat as Remote NAT
    participant RemoteWG as Remote WG
    participant RemoteApp as Remote Application

    App->>Socket: sendto(100.64.0.2:22)
    Socket->>WG: skb (dst=100.64.0.2)
    Note over WG: Encrypt with ChaCha20-Poly1305
    WG->>NB: encrypted UDP packet (dst=peer endpoint)
    NB->>UDP: udp_sendmsg
    UDP->>Net: encrypted bytes
    Net->>Nat: forward
    Nat->>RemoteWG: UDP packet
    RemoteWG->>RemoteWG: decrypt
    RemoteWG->>RemoteApp: skb (dst=remote IP)
    RemoteApp-->>RemoteWG: response skb
    RemoteWG-->>Net: encrypted response
    Net-->>UDP: encrypted bytes
    UDP-->>NB: receive
    NB-->>WG: skb
    WG-->>Socket: cleartext
    Socket-->>App: read()
```

### 13.1 Encapsulation Layers

```
┌─────────────────────────────────────┐
│ Inner: TCP/UDP payload (cleartext)  │ ← Application data
├─────────────────────────────────────┤
│ Inner IP: src=100.64.0.1, dst=100.64.0.2 │ ← WireGuard overlay
├─────────────────────────────────────┤
│ WireGuard header + encrypted payload │ ← WireGuard
├─────────────────────────────────────┤
│ Outer UDP: src=51820, dst=51820       │ ← NAT traversal
├─────────────────────────────────────┤
│ Outer IP: src=203.0.113.5, dst=198.51.100.10 │ ← Internet
└─────────────────────────────────────┘
```

---

## 14. Comparison with Alternatives

### 14.1 NetBird vs. Tailscale

| Dimension | NetBird | Tailscale |
|---|---|---|
| Open-source server | ✅ BSD-3 | ❌ (Headscale compat) |
| WireGuard data plane | ✅ | ✅ |
| MagicDNS | ✅ | ✅ |
| SSO + ACLs | ✅ | ✅ |
| Taildrop (file sharing) | ❌ | ✅ |
| Self-hosted | ✅ | ⚠️ via Headscale |
| Native macOS/iOS UX | Good | Excellent |
| License | BSD-3 | Proprietary clients |

### 14.2 NetBird vs. ZeroTier

| Dimension | NetBird | ZeroTier |
|---|---|---|
| Open-source | ✅ | ✅ (GPL) |
| Data plane | WireGuard | Custom L3 |
| L2 / bridging | ❌ | ✅ (multicast, VLANs) |
| NAT traversal | STUN/TURN/ICE | Custom |
| Maturity | Newer | Older |
| Performance | Very fast (WG) | Good |

### 14.3 NetBird vs. OpenVPN

| Dimension | NetBird | OpenVPN |
|---|---|---|
| Speed | Near line-rate | ~3× slower (userspace TCP) |
| NAT traversal | Built-in (STUN/TURN) | Manual |
| Identity integration | Native SSO | Plugin-dependent |
| Code complexity | Low | High |

### 14.4 NetBird vs. Headscale

| Dimension | NetBird | Headscale |
|---|---|---|
| Compatibility | Own clients | Tailscale clients |
| Open-source server | ✅ | ✅ |
| Setup | Single binary | More components |
| ACL UI | Native dashboard | None (CLI only) |
| Federation | Limited | Experimental |

### 14.5 NetBird vs. Plain WireGuard

| Dimension | NetBird | Plain WireGuard |
|---|---|---|
| Peer management | Automatic | Manual |
| NAT traversal | Built-in | None |
| Identity / SSO | Yes | No |
| ACLs | Yes | Allowed-IPs only |
| Operational complexity | Low | High at scale |

---

## 15. Performance

### 15.1 Latency

| Path | Typical overhead |
|---|---|
| Direct P2P (same region) | < 1 ms |
| Direct P2P (cross-region) | Network RTT |
| TURN relay | +10–50 ms |
| Management (control plane only) | Not on data path |

### 15.2 Relay Overhead

TURN relay adds:
- **Bandwidth doubling** (server forwards every byte twice)
- **Latency of relay's RTT** to both peers
- **CPU on relay** for UDP forwarding

> **📌 Rule of thumb** — Less than 5% of connections need TURN in typical deployments.

### 15.3 Bandwidth

WireGuard's overhead is small: ~32 bytes per packet. Throughput is limited only by the slowest link. On modern hardware, expect ~1 Gbps per peer.

### 15.4 Scalability

| Metric | Approximate limit |
|---|---|
| Peers per Management server | ~10,000 |
| Peers per Signal server | ~50,000 |
| Concurrent connections per host | ~1,000 WireGuard peers |
| Geographic distribution | Unlimited (multi-region) |

---

## 16. Troubleshooting

### 16.1 Connection Failures

```bash
netbird status
# If "Status: disconnected":
sudo systemctl restart netbird
sudo journalctl -u netbird -n 50
```

Common causes:

- Wrong setup key
- Outbound HTTPS (443) blocked by firewall
- System clock skew (token expiration)

### 16.2 STUN Issues

```bash
# Test STUN manually
stun stun.netbird.io:3478
```

If STUN fails:

- Outbound UDP 3478 blocked → open the port
- Corporate proxy only allows TCP → use TURN over TCP

### 16.3 Relay Usage

If `netbird status` shows `relay: true` for many peers:

- Symmetric NAT or restrictive firewall
- Acceptable, but consider self-hosting TURN closer to peers

### 16.4 Firewall Issues

Required outbound ports:

| Port | Protocol | Purpose |
|---|---|---|
| 443 | TCP | Management, Signal |
| 3478 | UDP | STUN |
| 5349 | UDP | TURN |
| 51820 | UDP | WireGuard |

> **WARNING** — If your corporate firewall blocks outbound UDP entirely, you cannot use NetBird without a TURN-over-TCP relay.

### 16.5 DNS Issues

```bash
# Check NetBird DNS resolver
netbird dns state
# Test resolution
dig @100.64.0.1 peer-name
```

If DNS fails:

- Management may not have pushed a DNS server
- Local resolver cache may be stale — restart `systemd-resolved`

---

## 17. Best Practices

### 17.1 Security

- Use **SSO + MFA** for all peers.
- Rotate **setup keys** periodically.
- Apply **least-privilege ACLs**.
- Enable **key rotation** (default 180 days).
- Audit peer activity via the **dashboard**.

### 17.2 Deployment

- **Self-host** Management and Signal for sensitive workloads.
- Run **multiple Management replicas** behind a load balancer.
- Place **STUN/TURN close to peers** for low latency.
- Use **DNS** instead of IP-based ACLs where possible.

### 17.3 Monitoring

```promql
# Prometheus query: peers connected
netbird_peers_connected_total

# STUN success rate
rate(netbird_stun_success_total[5m]) / rate(netbird_stun_attempts_total[5m])
```

### 17.4 High Availability

- Management: 3+ replicas with shared PostgreSQL.
- Signal: stateless, scale horizontally.
- TURN: geographic distribution with health checks.
- DNS: secondary resolver in case of primary failure.

---

## 18. Limitations

- ❌ **L2 / bridging is limited.** NetBird is L3-only. For LAN bridging, use ZeroTier.
- ❌ **No Taildrop equivalent.** File transfer between peers is not native.
- ❌ **Mobile battery.** Constant WG handshake can drain mobile devices — use background-mode-friendly settings.
- ❌ **TURN bottleneck.** When many peers use relay, bandwidth scales linearly with relay server capacity.
- ❌ **OIDC dependency.** Without an IdP, NetBird cannot authenticate peers.

---

## 19. Lessons Learned

1. **The hardest problem in modern networking is not encryption — it is NAT traversal.** NetBird's investment in STUN/TURN/ICE is what makes it usable.
2. **Identity + network is the new perimeter.** Plain WireGuard solves encryption; NetBird solves who is allowed to use it.
3. **A control plane is mandatory at scale.** Manual `wg0.conf` editing does not survive more than ~10 peers.
4. **TURN should be an exception, not the rule.** Design for direct P2P; relay only as fallback.
5. **A great dashboard beats a great CLI.** Operators want visibility, not just configuration.

---

## 20. Key Takeaways

- NetBird = **WireGuard + SSO + Zero Trust + NAT traversal** in one stack.
- Architecture = **Management** (control plane) + **Signal** (coordination) + **TURN** (relay fallback) + **STUN** (endpoint discovery).
- Connection lifecycle: **OIDC login → key registration → NetworkMap push → ICE candidates → WireGuard handshake → data plane**.
- Direct P2P is the default; TURN is a fallback.
- ACLs are identity-based, not just IP-based.
- Performance: near line-rate through WireGuard; sub-1 ms overhead for direct P2P.

---

## 21. Frequently Asked Questions

### Q1. Is NetBird a VPN?

It is a **mesh overlay network** with VPN-like properties. Unlike traditional VPNs, it does not have a central hub for traffic; peers communicate directly when possible.

### Q2. Can I use NetBird without the Management server?

No. The Management server is required for peer registration, ACLs, and key distribution. The data plane still uses direct WireGuard tunnels.

### Q3. Does NetBird replace my firewall?

No. NetBird encrypts traffic between peers but does not inspect or filter packets. Use ACLs in the dashboard to enforce policy.

### Q4. What happens if the Management server is down?

Existing WireGuard tunnels continue to work — they do not depend on Management. New peer registrations and policy changes are unavailable until Management recovers.

### Q5. Can I run NetBird on Kubernetes?

Yes. NetBird ships a Docker image and a Helm chart. It can run as a DaemonSet for pod-to-pod encryption across nodes.

### Q6. Is the Management server open-source?

Yes. The server is BSD-3 licensed at [github.com/netbirdio/netbird](https://github.com/netbirdio/netbird).

### Q7. How does NetBird compare to Cloudflare Tunnel?

Cloudflare Tunnel routes traffic through Cloudflare's edge. NetBird creates a private overlay. They solve different problems but can be combined (e.g., NetBird for east-west, Cloudflare Tunnel for inbound).

---

## 22. Further Reading

- **"WireGuard: Next Generation Kernel Network Tunnel"** — Donenfeld, NDSS 2017.
- **RFC 5389** — STUN
- **RFC 5766** — TURN
- **RFC 5245 / 8445** — ICE
- **RFC 8446** — TLS 1.3
- **"Zero Trust Networks"** — Gilman & Barth, O'Reilly.

---

## 23. References

1. NetBird Official Documentation. [https://docs.netbird.io](https://docs.netbird.io)
2. NetBird GitHub Repository. [https://github.com/netbirdio/netbird](https://github.com/netbirdio/netbird)
3. NetBird Architecture. [https://docs.netbird.io/overview/architecture](https://docs.netbird.io/overview/architecture)
4. WireGuard Protocol. [https://www.wireguard.com/protocol/](https://www.wireguard.com/protocol/)
5. WireGuard Paper. [https://www.wireguard.com/papers/wireguard.pdf](https://www.wireguard.com/papers/wireguard.pdf)
6. RFC 5389 — STUN. [https://datatracker.ietf.org/doc/html/rfc5389](https://datatracker.ietf.org/doc/html/rfc5389)
7. RFC 5766 — TURN. [https://datatracker.ietf.org/doc/html/rfc5766](https://datatracker.ietf.org/doc/html/rfc5766)
8. RFC 8445 — ICE. [https://datatracker.ietf.org/doc/html/rfc8445](https://datatracker.ietf.org/doc/html/rfc8445)
9. Tailscale Documentation. [https://tailscale.com/kb/](https://tailscale.com/kb/)
10. Headscale. [https://github.com/juanfont/headscale](https://github.com/juanfont/headscale)
11. ZeroTier Documentation. [https://docs.zerotier.com/](https://docs.zerotier.com/)
12. libp2p. [https://libp2p.io/](https://libp2p.io/)

---

> **License of this document:** Educational use. NetBird® is a trademark of NetBird GmbH. All trademarks belong to their respective owners.