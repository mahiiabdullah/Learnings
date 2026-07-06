# Neon Database Architecture: A Complete Learning Guide

> **From monolithic PostgreSQL to serverless, storage-disaggregated Postgres — a textbook-style deep dive into Neon, the open-source cloud-native database-as-a-service from Neon Inc.**

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Traditional PostgreSQL Architecture](#2-traditional-postgresql-architecture)
3. [Problems with Vanilla PostgreSQL at Cloud Scale](#3-problems-with-vanilla-postgresql-at-cloud-scale)
4. [Why Neon Exists](#4-why-neon-exists)
5. [High-Level Architecture](#5-high-level-architecture)
6. [Compute Nodes](#6-compute-nodes)
7. [Pageserver](#7-pageserver)
8. [Safekeepers](#8-safekeepers)
9. [Object Storage](#9-object-storage)
10. [WAL Flow](#10-wal-flow)
11. [Read Requests](#11-read-requests)
12. [Write Requests](#12-write-requests)
13. [Checkpointing in Neon](#13-checkpointing-in-neon)
14. [Timeline](#14-timeline)
15. [Branching](#15-branching)
16. [Recovery](#16-recovery)
17. [Scaling](#17-scaling)
18. [Storage Architecture](#18-storage-architecture)
19. [Multi-Tenancy](#19-multi-tenancy)
20. [Performance Characteristics](#20-performance-characteristics)
21. [Advantages](#21-advantages)
22. [Limitations](#22-limitations)
23. [Comparison with Traditional PostgreSQL](#23-comparison-with-traditional-postgresql)
24. [Lessons Learned](#24-lessons-learned)
25. [Key Takeaways](#25-key-takeaways)
26. [Further Reading](#26-further-reading)
27. [References](#27-references)

---

## 1. Introduction

**Neon** is a serverless PostgreSQL service whose defining innovation is the **separation of storage and compute**. Storage is moved off the local filesystem of the PostgreSQL process and into a custom distributed system built from **Pageservers**, **Safekeepers**, and **S3-compatible object storage**.

The result is a managed Postgres that can:

- **Scale compute from zero to thousands of vCPUs** in seconds
- **Branch instantly** like Git, via copy-on-write *timelines*
- **Restore to any past point in time** by reattaching a compute node to an older WAL position
- **Persist data durably** across restarts and zone failures

```mermaid
flowchart LR
    subgraph COMPUTE["Compute (Stateless Postgres)"]
        PG1[Postgres Process]
    end
    subgraph STORAGE["Storage (Distributed)"]
        SK1[Safekeeper 1]
        SK2[Safekeeper 2]
        SK3[Safekeeper 3]
        PS[Pageserver]
        S3[(Object Storage / S3)]
    end
    PG1 -- WAL stream --> SK1
    PG1 -- WAL stream --> SK2
    PG1 -- WAL stream --> SK3
    SK1 --> PS
    SK2 --> PS
    SK3 --> PS
    PS <--> S3
    PG1 -- Page reads --> PS
```

> **WHY before HOW** — Most innovations in Neon come from a single bet: *Postgres does not need local disk to work.* Once you remove that constraint, the entire architecture becomes elastic.

---

## 2. Traditional PostgreSQL Architecture

A vanilla PostgreSQL instance bundles everything into one process and one machine:

```mermaid
flowchart TB
    PG[PostgreSQL Process]
    BS[(shared_buffers - RAM)]
    WAL[(WAL on local disk)]
    DATA[(Data files on local disk)]
    PG --> BS
    PG --> WAL
    PG --> DATA
```

- **Write-Ahead Log (WAL)** lives on local disk — `pg_wal/`
- **Data files** (8 KB pages, organized as heap, indexes, TOAST) live on local disk
- **Checkpointing** flushes dirty pages from `shared_buffers` to disk in fixed intervals
- **Background writer** and **WAL writer** are dedicated background workers

This monolithic structure works brilliantly on a single machine. It is also a *bottleneck*.

> **NOTE** — PostgreSQL's *durability model* assumes a single replica and a local disk that survives a crash. Cloud multi-AZ deployments stretch this model to its limits.

---

## 3. Problems with Vanilla PostgreSQL at Cloud Scale

| Concern | Why it is hard in vanilla Postgres |
|---|---|
| **Elasticity** | Storage and compute are on the same node — scaling one means moving the other. |
| **Cost** | You pay for a 24×7 node even when no traffic arrives. |
| **Branching** | `pg_dump` + restore takes minutes to hours for a large DB. |
| **Point-in-time recovery** | Restoring to an arbitrary LSN requires restoring a base backup and replaying WAL. |
| **Large datasets** | Disk I/O on the DB node saturates before compute does. |
| **Multi-tenancy** | One tenant per VM is wasteful. |

Neon attacks each of these.

---

## 4. Why Neon Exists

Neon's founders (originally at Mesosphere, then SAP HANA) recognized that:

1. *Serverless* requires *elastic compute* — and elastic compute requires *disaggregated storage*.
2. Object storage (S3) is now **orders of magnitude cheaper** than local SSD per GB-month.
3. Existing cloud databases (RDS, Aurora, AlloyDB) all preserve parts of the monolith.
4. Postgres is already *good* — it deserves a *modern* storage engine without losing its SQL semantics.

> **TIP** — When you design a system, ask: *“What is the smallest change that unlocks the biggest new capability?”* Neon’s answer was: *move WAL off the local disk.*

---

## 5. High-Level Architecture

Neon has four logical tiers:

```mermaid
flowchart TB
    subgraph CLIENT["Clients (psql, drivers, apps)"]
        C1[SQL over TCP]
    end
    subgraph COMPUTE["Compute Tier — Stateless"]
        CN1[Postgres Compute Node]
    end
    subgraph STORAGE["Storage Tier — Stateful"]
        SKWAL[Safekeepers - WAL quorum]
        PAGES[Pageserver - page materialization]
    end
    subgraph OBJ["Object Storage"]
        S3[(S3-compatible bucket)]
    end
    C1 <--> CN1
    CN1 -- WAL append --> SKWAL
    CN1 -- page fetch --> PAGES
    SKWAL --> PAGES
    PAGES --> S3
```

Properties of each tier:

| Tier | Stateful? | Owned by user? | Durable? |
|---|---|---|---|
| Compute | No (ephemeral) | Yes — you choose size | No — no on-disk state |
| Safekeepers | Yes | No — managed | Yes — WAL quorum |
| Pageserver | Yes | No — managed | Yes — reconstructible |
| Object storage | Yes | No — managed | Yes — last line of defense |

---

## 6. Compute Nodes

The **compute node** runs your familiar Postgres server process. It is **stateless** in the sense that it holds no durable data — but it is stateful in the sense that it holds `shared_buffers`, prepared transactions, session state, and locks.

### What runs on a compute node

- The PostgreSQL backend (modified to use a network WAL receiver instead of writing WAL to local disk)
- `shared_buffers` (RAM)
- A local NVMe **cache** for frequently accessed pages
- A network connection to the **Pageserver** for page reads and to **Safekeepers** for WAL writes

### What does *not* run on a compute node

- `pg_wal/` files (WAL lives in Safekeepers and Pageserver)
- Data files (live in Pageserver + object storage)

> **IMPORTANT** — Because compute is stateless, Neon can **scale a Postgres instance to zero**, swap it for a larger one, or move it to a different AZ in **seconds**.

---

## 7. Pageserver

The **Pageserver** is the *workhorse* of the storage tier. Its responsibilities:

1. **Receive WAL** from Safekeepers.
2. **Materialize page versions** for any (timeline, LSN, page-ID) triple on demand.
3. **Serve page reads** to compute nodes.
4. **Upload layer files** to object storage periodically.
5. **Reconstruct pages on restart** by combining layers + WAL.

```mermaid
flowchart LR
    PS[Pageserver Process]
    RAM[(Page cache in RAM)]
    NVMe[(Local NVMe layer cache)]
    S3[(Object storage)]
    PS --> RAM
    PS --> NVMe
    PS --> S3
```

### Page materialization

When a compute requests a page at a specific LSN:

1. Pageserver checks **RAM** (fastest)
2. Falls back to **NVMe**
3. Falls back to **replaying layer files + WAL** up to the requested LSN

This is the *on-demand reconstruction model*. Cold pages are expensive to first fetch; warm pages are nearly free.

```mermaid
sequenceDiagram
    participant C as Compute
    participant P as Pageserver
    participant S3 as Object storage
    C->>P: GET page@LSN=0/1ABCDEF
    P->>P: Cache hit?
    alt hit
        P-->>C: page
    else miss
        P->>S3: Read base layer
        S3-->>P: base pages
        P->>P: Replay WAL up to LSN
        P-->>C: reconstructed page
    end
```

> **WHY before HOW** — Why is materialization on demand? Because committing a transaction does **not** need to wait for the page to be written. Pages can be reconstructed lazily, decoupling write latency from storage latency.

---

## 8. Safekeepers

**Safekeepers** receive the WAL stream from compute nodes and form a **Paxos-style quorum** to ensure durability.

### Properties

| Property | Value |
|---|---|
| Per-timeline count | 3 (typical) |
| Consensus | Paxos (variant of Raft) |
| Failure tolerance | 1-of-3 (quorum of 2) |
| Commit latency | Network RTT to quorum, not disk fsync |

### Why a quorum?

In a single-region setup, a single disk provides durability. In a multi-AZ setup, network partitions and machine failures are routine. A quorum guarantees that as long as a majority of Safekeepers survive a failure, no committed transaction is lost.

```mermaid
sequenceDiagram
    participant C as Postgres Compute
    participant S1 as Safekeeper 1
    participant S2 as Safekeeper 2
    participant S3 as Safekeeper 3
    C->>S1: append WAL LSN=0/100
    C->>S2: append WAL LSN=0/100
    C->>S3: append WAL LSN=0/100
    S1-->>C: ack
    S2-->>C: ack
    Note over C: Quorum reached = commit
    S3-->>C: ack (late)
```

> **IMPORTANT** — A transaction is committed as soon as a **majority** of Safekeepers acknowledge. This means a single dead Safekeeper does **not** stop writes.

---

## 9. Object Storage

**Object storage** (S3 or compatible) is the *cold tier*. It holds:

- **Layer files** containing immutable batches of pages keyed by timeline and LSN
- **Index files** describing where each layer's pages live
- **Metadata** describing timelines, branches, and tenants

```mermaid
flowchart LR
    PS[Pageserver]
    S3[(Object storage)]
    PS -- upload layer files --> S3
    PS -- prefetch on restart --> S3
```

### Why object storage is off the hot path

Object storage latency can be **hundreds of milliseconds per request**. Putting it on the request path would make Postgres feel slow. Instead, Pageserver insulates compute from object storage: pages are served from RAM/NVMe caches; object storage is touched asynchronously and only when necessary.

> **NOTE** — Object storage is **never** accessed directly by compute nodes. They talk only to the Pageserver.

---

## 10. WAL Flow

WAL is the backbone of Neon. Its lifecycle:

```mermaid
sequenceDiagram
    participant App as Application
    participant PG as Postgres Compute
    participant SK as Safekeepers (quorum)
    participant PS as Pageserver
    participant S3 as Object Storage

    App->>PG: COMMIT
    PG->>PG: Generate WAL records
    PG->>SK: Stream WAL
    SK-->>PG: Ack (quorum)
    PG-->>App: COMMIT success
    SK->>PS: Forward WAL
    PS->>PS: Update in-memory records
    PS->>S3: Flush layer periodically
```

### Where the WAL lives

| Stage | Lives in |
|---|---|
| Hot, just received | Safekeepers' local disk + memory |
| Recently received | Pageserver memory |
| Long-term | Pageserver layer files in object storage |

> **WHY before HOW** — Why three storage media? **Hot durability, hot serving, cold archival.** Each tier solves a different problem.

---

## 11. Read Requests

A SELECT in Neon flows through several layers:

```mermaid
sequenceDiagram
    participant App as Application
    participant PG as Postgres Compute
    participant LB as Shared buffers (RAM)
    participant NV as NVMe cache
    participant PS as Pageserver
    participant S3 as Object storage

    App->>PG: SELECT * FROM users WHERE id=42
    PG->>LB: page@LSN=x in cache?
    alt hit
        LB-->>PG: page
    else miss
        PG->>NV: page in NVMe cache?
        alt hit
            NV-->>PG: page
        else miss
            PG->>PS: GET page@LSN=x
            PS->>PS: reconstruct page
            PS-->>PG: page
        end
    end
    PG-->>App: row
```

Neon's preference order:

1. **RAM** — microsecond latency
2. **Local NVMe** — single-digit-millisecond latency
3. **Pageserver over network** — tens of milliseconds (reconstruct or fetch)
4. **Object storage** — *never* on the hot path; only inside Pageserver

> **TIP** — Cold reads after a long idle period are slow. Warm reads after pages settle into cache are very fast. Design your workload with this in mind.

---

## 12. Write Requests

A write in Neon is decoupled from page materialization:

```mermaid
sequenceDiagram
    participant App as Application
    participant PG as Postgres Compute
    participant SK as Safekeepers
    participant PS as Pageserver
    App->>PG: UPDATE users SET name to x WHERE id=42
    PG->>PG: Apply change in shared buffers - WAL record produced
    PG->>SK: Stream WAL and await quorum ack
    SK-->>PG: ack (committed)
    PG-->>App: COMMIT success
    Note over PS: Later...
    SK->>PS: Append WAL
    PS->>PS: Materialize new page version in memory
    PS->>PS: Schedule layer flush to S3
```

Three things to notice:

1. **Commit latency** is bounded by network RTT to the Safekeeper quorum, not disk fsync.
2. **Page materialization** happens *after* commit, asynchronously.
3. **Object storage flushes** are entirely decoupled from the transaction.

> **WARNING** — A write that commits may not be reflected in object storage for minutes. This is fine for durability (Safekeepers hold it) but means `pg_basebackup` against object storage is **not** crash-consistent.

---

## 13. Checkpointing in Neon

PostgreSQL's traditional checkpointing writes all dirty buffers from `shared_buffers` to disk in one operation, producing a single, monolithic data file per tablespace.

Neon has **no traditional checkpoints**. Instead:

- Pageserver continuously accumulates WAL records.
- Periodically (e.g., every few seconds), Pageserver flushes a **layer file** to object storage. A layer is an immutable batch of pages keyed by LSN range.
- Layer files are the *functional equivalent* of checkpoints.

```mermaid
flowchart LR
    WAL[WAL stream] --> L1[Layer 1: pages @ LSN 0-1M]
    WAL --> L2[Layer 2: pages @ LSN 1M-2M]
    WAL --> L3[Layer 3: pages @ LSN 2M-3M]
    L1 --> S3[(Object storage)]
    L2 --> S3
    L3 --> S3
```

### Why this is better

- **No big freezes.** Traditional checkpoints cause I/O spikes. Layer flushes are constant-time.
- **Trivial compaction.** Old layers are immutable; garbage collection simply drops dead pages.
- **Natural history.** Every layer represents the DB at a moment in time.

> **NOTE** — Because layers are immutable, Neon can implement PITR and branching for free.

---

## 14. Timeline

A **Timeline** is the unit of durability and isolation in Neon. It is a *sequence of WAL records* indexed by LSN, with an identifier (a UUID).

Each Timeline:

- Has a **parent timeline** (none for the root)
- Has an immutable starting LSN
- May **branch** from any ancestor at any LSN
- Has its own WAL stream and Pageserver state

```mermaid
flowchart TB
    Root[Timeline: main]
    A[Branch: feat-x at LSN 0/100]
    B[Branch: staging at LSN 0/200]
    C[Branch: feat-x → fix-y]
    Root --> A
    Root --> B
    A --> C
```

> **TIP** — A Postgres connection string in Neon identifies *both* a compute endpoint and a branch (= timeline). You can have many timelines, each with its own compute.

---

## 15. Branching

Branching in Neon is **instant** because it is a metadata operation, not a data operation. Creating a branch from `main` at LSN `0/1234567`:

1. Allocates a new Timeline ID.
2. Records the parent Timeline and starting LSN.
3. Future pages are read from the parent's layers until the new timeline writes its own.
4. This is **copy-on-write** at the page level.

```mermaid
flowchart LR
    subgraph BEFORE["Before branch"]
        L1[Layer at LSN 0-1M]
    end
    subgraph AFTER["After branch (instant)"]
        PL1[Parent layers are referenced]
        BL1[New writes form new branch layers]
        L1 --> PL1
        PL1 --> BL1
    end
```

### Use cases

- **Preview environments** — give every PR its own DB.
- **Database CI/CD** — test migrations safely.
- **Schema experiments** — branch, ALTER, query, destroy.

> **IMPORTANT** — Branches are zero-copy until you *write* to them. The first write to a branch only costs you the storage of changed pages.

---

## 16. Recovery

Recovery in Neon is the ability to **bring a Postgres compute back up after failure**. Neon treats every component's failure mode separately.

```mermaid
flowchart TB
    F1[Compute dies] --> R1[Restart compute in seconds]
    F2[Pageserver dies] --> R2[Spin up replacement; reload layers from S3 + replay WAL from Safekeepers]
    F3[Safekeeper dies] --> R3[Spin up replacement; remaining quorum continues serving]
    F4[Object storage partial outage] --> R4[Slow reads; no data loss]
    F5[Region outage] --> R5[Restore from object storage in another region]
```

### Failure tolerance table

| Component fails | Effect | Recovery time |
|---|---|---|
| Compute | Query interruption, no data loss | Seconds |
| Safekeeper (1-of-3) | Slight latency bump | Hours (auto-heal) |
| Pageserver | Slow path through S3 | Minutes |
| Object storage | Read-only or failed region | Multi-region failover |

> **WHY before HOW** — Recovery is *layered* because durability is *layered*. No single component is the only copy of the truth.

---

## 17. Scaling

### Vertical scaling

Compute nodes can be sized from `0.25 vCPU / 1 GiB` to `16 vCPU / 64 GiB` and beyond. Because compute is stateless, scale-up just means reconnecting the client.

### Horizontal scaling

- **Read replicas** are *separate* compute nodes sharing the same Pageserver.
- **Branches** are *separate* timelines sharing part of the storage.
- **Tenants** share Pageserver and Safekeepers but have isolated timelines and compute.

```mermaid
flowchart LR
    PS[Pageserver]
    PS --> CN1[Compute A - main branch]
    PS --> CN2[Compute B - read replica]
    PS --> CN3[Compute C - branch feat-x]
```

### Autoscaling and scale-to-zero

- A Neon endpoint can autoscale within a configured range based on CPU/connection load.
- An endpoint can also **scale to zero** when idle — actual cost is then only object storage + Pageserver state.

> **TIP** — For sporadic workloads, scale-to-zero can reduce compute bills by an order of magnitude.

---

## 18. Storage Architecture

The on-disk (i.e. object-storage) layout looks like this:

```mermaid
flowchart TB
    TENANT[Tenant]
    TIMELINE[Timeline]
    LAYER[Layer file - immutable]
    PAGE[(8 KB page inside layer)]
    TENANT --> TIMELINE
    TIMELINE --> LAYER
    LAYER --> PAGE
```

### Components per timeline

- **Index files** — map `(rel, blk)` to `(layer, offset)`.
- **Layer files** — immutable page batches.
- **WAL segment files** — recent WAL awaiting materialization.
- **Metadata** — pointer to the parent timeline and branch LSN.

### Storage accounting

A tenant pays only for:

- Pages actually stored (after dedup and GC).
- Pages in the WAL segment window before the next layer flush.

---

## 19. Multi-Tenancy

Neon is multi-tenant at the Pageserver and Safekeeper levels. The logical hierarchy is:

```mermaid
flowchart LR
    O[Organization]
    P[Project]
    B[Branch / Timeline]
    CE[Compute Endpoint]
    DB[Database]
    R[Role]
    O --> P
    P --> B
    B --> CE
    CE --> DB
    DB --> R
```

- **Organization / Project / Branch / Compute Endpoint / Database / Role** correspond to a tree of resources.
- Pageserver multiplexes many timelines onto shared Rust async tasks; one tenant's load does not crash another.
- Compute endpoints are isolated Linux processes; one tenant cannot read another's buffers.

> **IMPORTANT** — Tenant data isolation is enforced both at the Pageserver (logical) and compute (process) levels.

---

## 20. Performance Characteristics

| Metric | Value (typical) |
|---|---|
| Compute cold start | Sub-second |
| Branch creation | Instant (<100 ms) |
| Page read latency (warm) | microseconds (RAM) |
| Page read latency (cold) | tens of ms (network to Pageserver) |
| Commit latency | Network RTT to Safekeeper quorum |
| Storage granularity | 8 KB page |
| Effective storage | Pages stored, with dedup |

> **WARNING** — Cold reads are *much* slower than warm reads. Plan to either size compute caches generously or pre-warm working sets.

---

## 21. Advantages

- ✅ **Serverless economics** — scale to zero.
- ✅ **Instant branching** — git-like workflows for data.
- ✅ **Decoupled durability** — one source of truth, no data loss across compute restarts.
- ✅ **Multi-AZ by default** — Safekeeper quorum spans AZs.
- ✅ **Open source** — see `neondatabase/neon` on GitHub.
- ✅ **Time travel** — restore to any past LSN.
- ✅ **Postgres compatibility** — same wire protocol, same SQL.

---

## 22. Limitations

- ❌ **Cold reads are slow** — first access to a cold page can take seconds.
- ❌ **Network-bound commits** — single-region write RTT limits TPS in some workloads.
- ❌ **Heavier operations** — extensions that rely on local filesystems (e.g., some `pg_stat_statements` configs) require care.
- ❌ **Object storage cost** — egress fees may apply when reading large amounts of cold data.
- ❌ **Limited Postgres extensions** — anything needing local FS write access may not work.

> **IMPORTANT** — Always verify that your required extensions are supported on Neon's storage engine.

---

## 23. Comparison with Traditional PostgreSQL

| Dimension | Vanilla Postgres | RDS / Aurora | Neon |
|---|---|---|---|
| Storage | Local disk | Managed local-ish | Object storage |
| Compute ↔ Storage | Coupled | Loosely coupled | Fully decoupled |
| Branching | `pg_dump` / restore | Snapshot copy | Instant |
| Scale-to-zero | No | No | Yes |
| PITR granularity | Time, fixed | Time | LSN-precise |
| Read replicas | Streaming replication | Aurora storage replicas | Same Pageserver, separate compute |
| Open source | Yes | No (RDS) / part (Aurora MySQL) | Yes |
| Wire compatibility | PostgreSQL | PostgreSQL | PostgreSQL |

> **TIP** — For analytics on historical data, both Neon and Aurora offer interesting features; neither is automatically better than a real OLAP engine.

---

## 24. Lessons Learned

1. **Storage is the hardest part of database scaling.** Neon invested most of its engineering in Pageserver.
2. **Decoupling compute unlocks elasticity.** Without disaggregated storage, scale-to-zero is impossible.
3. **Immutability is a feature.** Layer files are immutable, which simplifies garbage collection, branching, and PITR.
4. **Durability and serving are different workloads.** Safekeepers handle durability; Pageserver serves reads.
5. **Object storage is a tier, not a primary.** Use it for cold data, not on the hot path.
6. **Branching is the killer feature.** Once you have it, your entire dev workflow changes.
7. **Wire compatibility wins.** Users get Postgres *plus* serverless.

---

## 25. Key Takeaways

- Neon splits Postgres into a **stateless compute tier** and a **distributed storage tier**.
- The storage tier is **Pageserver + Safekeepers + S3-compatible object storage**.
- **Safekeepers** replicate WAL with a quorum; **Pageserver** materializes pages from WAL and layers; **object storage** is the last line of defense.
- **Timelines** and **copy-on-write branching** give Neon its dev-workflow superpowers.
- Writes commit at network RTT to Safekeeper quorum; reads cascade through RAM → NVMe → Pageserver → S3.
- Multi-tenancy is layered across Processes, Pageserver multiplexing, and quotas.

---

## 26. Further Reading

- **Neon architecture blog posts** — `neon.tech/blog` (now `neon.com/blog`)
- **Neon source code** — `github.com/neondatabase/neon` (Rust)
- **PostgreSQL internals** — *The Internals of PostgreSQL* by Hironobu Suzuki
- **Consensus protocols** — Paxos and Raft family
- **LSM-tree-style databases** — for similarity to layer-based storage
- **Aurora architecture paper** — for comparison with another disaggregated storage design

---

## 27. References

1. Neon — *Architecture Overview*. [https://neon.com/docs/introduction/architecture-overview](https://neon.com/docs/introduction/architecture-overview)
2. Neon — *Architecture Documentation*. [https://neon.com/architecture](https://neon.com/architecture)
3. Neon GitHub Repository. [https://github.com/neondatabase/neon](https://github.com/neondatabase/neon)
4. PostgreSQL Documentation — *Write-Ahead Logging*. [https://www.postgresql.org/docs/current/wal.html](https://www.postgresql.org/docs/current/wal.html)
5. PostgreSQL Documentation — *Recovery and PITR*. [https://www.postgresql.org/docs/current/continuous-archiving.html](https://www.postgresql.org/docs/current/continuous-archiving.html)
6. Amazon Aurora — *AWS Architecture Blog*.
7. Lamport, L. — *Paxos Made Simple*. 2001.
8. Ongaro, D., Ousterhout, J. — *In Search of an Understandable Consensus Algorithm (Raft)*. USENIX ATC 2014.
9. Suzuki, H. — *The Internals of PostgreSQL*. [http://www.interdb.jp/pg/](http://www.interdb.jp/pg/)
10. *Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases*. SIGMOD 2017.

---

> **License of this document:** Educational use. Neon is a trademark of Neon Inc. This README is not affiliated with Neon Inc.