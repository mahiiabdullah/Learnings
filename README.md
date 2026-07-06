# 📚 Learnings

> **A curated collection of deep, educational technical write-ups — written in the style of senior engineering deep dives.**

This repository is a portfolio of long-form engineering documentation, each written from first principles and progressing to advanced concepts. Every README is structured as a chapter from a senior engineer's notebook: motivation, architecture, hands-on examples, comparisons, troubleshooting, and lessons learned.

---

## 📖 Index of Topics

| Topic | What's inside |
|---|---|
| 🔥 [**Firecracker MicroVM**](./firecracker-microvm/) | The AWS-built VMM powering Lambda and Fargate. Architecture, Jailer, snapshots, networking, security, and comparisons vs. QEMU, Docker, and Cloud Hypervisor. |
| 🦀 [**Firecracker Go SDK**](./firecracker-go-sdk/) | The official Go library for controlling Firecracker. Client/Machine lifecycle, handler chains, networking, drives, snapshots, and best practices. |
| 🐘 [**Neon Architecture**](./neon-architecture/) | Serverless PostgreSQL with separated storage and compute. Pageservers, Safekeepers, object storage, timelines, branching, recovery, and scaling. |
| 🌐 [**NetBird**](./netbird/) | Open-source WireGuard-based mesh VPN with SSO and Zero Trust. STUN/TURN/ICE NAT traversal, identity-aware ACLs, and peer-to-peer connectivity. |

---

## 🎯 Audience

Each document is written for:

- **Senior Backend Engineers** seeking deep systems knowledge
- **Cloud & Platform Engineers** building modern infrastructure
- **Computer Science Students** learning distributed systems, OS, and networking
- **Technical Interviewers** looking for reference material

---

## ✍️ Style

Every README follows the same pattern:

1. **Introduction** — what it is and why it exists
2. **First Principles** — concepts explained from zero
3. **Architecture** — components, diagrams, and flows
4. **Hands-on** — installation, configuration, examples
5. **Comparisons** — vs. alternatives with detailed tables
6. **Troubleshooting & FAQs** — practical guidance
7. **Lessons Learned & Key Takeaways** — closing synthesis

Mermaid diagrams, callout blocks (NOTE / TIP / WARNING / IMPORTANT), and line-by-line code explanations are used throughout.

---

## 📊 Repository Statistics

| Document | Sections | Mermaid Diagrams | Approx. Words |
|---|---|---|---|
| Firecracker MicroVM | 17 | 19 | 6,400 |
| Firecracker Go SDK | 26 | 12 | 4,100 |
| Neon Architecture | 27 | 16 | 3,700 |
| NetBird | 23 | 12 | 5,300 |
| **Total** | **93** | **59** | **~19,500** |

---

## 📜 License

All READMEs in this repository are provided for educational use. Trademarks (AWS, Firecracker, Neon, NetBird, etc.) belong to their respective owners.

---

*Authored as a long-form deep-dive series — for engineers who ship systems that matter.*