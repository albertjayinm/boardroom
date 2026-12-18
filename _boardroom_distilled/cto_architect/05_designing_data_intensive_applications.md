# Designing Data-Intensive Applications

**Author:** Martin Kleppmann  
**Domain Lens:** Distributed Systems Fundamentals, Data Reliability, Scalability, Maintainability, Storage & Streaming  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

Modern applications are rarely compute-bound—they are **data-intensive** (limited by data volume, complexity, or rate of change). Reliable systems are built by understanding the fundamental physics of storage engines, replication, partitioning, transactions, and distributed consensus rather than trusting vendor marketing claims.

**Invoke this book's lens when:**

- Evaluating database choices (Relational vs. Document vs. Graph vs. Wide-Column vs. OLAP).  
- Designing for high availability, disaster recovery, replication lag, and consistency guarantees.  
- Troubleshooting distributed failure modes (partial failures, unreliable networks, clock skew).  
- Architecting batch vs. stream processing and event-driven dataflows.

---

## 2\. Key Frameworks & Mental Models

### The 3 Pillars of Data Systems

1. **Reliability:** Working correctly even when faults (hardware, software, human) occur. *(Fault \!= Failure.)*  
2. **Scalability:** Coping with increased load—measured via **tail latency percentiles (p95, p99, p99.9)**, not averages.  
3. **Maintainability:** Operability (easy to run), Simplicity (easy to understand), Evolvability (easy to change).

### Storage Engine Trade-offs (OLTP vs. OLAP)

- **LSM-Trees (Log-Structured Merge-Trees):** Append-only, optimized for high write throughput (e.g., Cassandra, RocksDB).  
- **B-Trees:** Update-in-place pages, predictable read latency, standard for relational OLTP (e.g., PostgreSQL).  
- **Columnar Storage (OLAP):** Optimized for analytical aggregations over massive rows (e.g., Parquet, DuckDB, Snowflake, Databricks Delta).

### Replication & Consistency Trade-offs

- **Single-Leader:** Simple, good consistency, write bottleneck at the leader.  
- **Multi-Leader:** Good for multi-region/offline writes, requires conflict resolution.  
- **Leaderless (Dynamo-style):** High availability via quorums (\$w \+ r \> n\$), subtle edge cases under concurrent failures.  
- **Read-After-Write / Monotonic Reads:** Know *which* anomaly your users can tolerate (dirty reads, lost updates, write skew).

### Derived Data & Event Logs

- Treat **immutable append-only logs** (Kafka/Event Log) as the system of record where feasible; materialize caches, search indices, and read views as **derived data**.

---

## 3\. Actionable Rules & Heuristics

- **Measure tail latency (p95/p99), never averages:** Fan-out requests amplify tail latency across services.  
- **Design for partial failures:** Assume networks drop packets, clocks drift (never trust wall-clock timestamps for ordering distributed events—use logical/Lamport clocks or sequence numbers), and nodes pause unexpectedly (GC pauses).  
- **Check schema evolution compatibility:** Ensure both **forward** (old code reads new data) and **backward** (new code reads old data) compatibility for zero-downtime rolling deployments.  
- **Don't hand-roll distributed consensus or locking:** Use battle-tested primitives (Raft/Paxos-backed stores like etcd, ZooKeeper, or Postgres advisory locks) and understand fencing tokens.

---

## 4\. Anti-Patterns & Warning Signs

- **Trusting Wall-Clock Time for Ordering:** Using `System.currentTimeMillis()` across servers to decide "last write wins."  
- **Blindly Assuming ACID / Serializability:** Many default database isolation levels (`Read Committed`) still allow subtle race conditions like lost updates and write skew.  
- **Dual Writes Without Coordination:** Writing to both a database and a search index/cache/message broker in application code without a transactional outbox or CDC (leads to silent data divergence).

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"What is the system of record, and which data stores are derived views that can be safely rebuilt?"*  
2. *"Are you writing to two different data systems in application code (dual writes), and what happens if the second write fails?"*  
3. *"What isolation level and consistency guarantee does this workflow actually require—and what anomalies (stale reads, write skew) can the business tolerate?"*  
4. *"How does this design behave under a partial network partition, a slow node, or a p99 tail-latency spike?"*