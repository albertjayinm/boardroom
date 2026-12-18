# The Data Engineering Cookbook

**Author:** Andreas Kretz  
**Domain Lens:** Data Platform Plumbing, Ingestion-to-Visualization Lifecycle, Tool Selection, Pragmatic Engineering  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

Data scientists and AI engineers fail when organizations neglect **"the plumbing"**—reliable ingestion, buffering, processing, storage, and orchestration. Great data engineering is about **pragmatically connecting the right open-source/cloud tools** end to end to keep data flowing reliably.

**Invoke this book's lens when:**

- Scoping a new data platform's end-to-end architecture (Connect → Buffer → Process → Store → Visualize).  
- Evaluating whether a team needs streaming vs. batch ingestion.  
- Reviewing data engineering fundamentals, onboarding plans, or capability gaps.

---

## 2\. Key Frameworks & Mental Models

### The 5-Stage Data Engineering Blueprint

1. **Connect (Ingestion):** APIs, CDC, IoT, databases, log collectors.  
2. **Buffer (Decoupling):** Message queues/logs (e.g., Kafka, Event Hubs) to absorb spikes and decouple producers from consumers.  
3. **Process (Compute):** Batch or stream transformation engines (e.g., Spark, Flink, dbt).  
4. **Store (Persistence):** Object storage, data warehouses, relational/NoSQL stores, search indices.  
5. **Visualize / Serve:** BI dashboards, APIs, ML/AI endpoints.

### Core Plumbing Principles

- **Decouple with buffers:** Never wire producers directly to fragile analytical consumers.  
- **Right-size tools to scale:** Start with managed/simple components before operating complex distributed clusters yourself.

---

## 3\. Actionable Rules & Heuristics

- **Nail ingestion and reliability before hiring a large data science team:** Without clean, automated plumbing, data scientists spend 80% of their time wrangling CSVs.  
- **Separate operational (OLTP) workloads from analytical (OLAP) processing:** Never run heavy reporting queries directly against production transactional databases.  
- **Automate orchestration, monitoring, and alerting** for every pipeline from day one.

---

## 4\. Anti-Patterns & Warning Signs

- **Tool Collector Syndrome:** Picking Kafka \+ Spark \+ Airflow \+ Kubernetes for a 50GB dataset that a single Postgres \+ dbt pipeline handles effortlessly.  
- **Direct DB-to-Dashboard Coupling:** Pointing executive BI tools straight at production app databases.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"Where is the buffer decoupling data producers from downstream processors if a traffic spike hits?"*  
2. *"Are we right-sizing the stack to our actual data volume and team capacity, or over-engineering the plumbing?"*  
3. *"Do we have automated visibility when a pipeline silently stops receiving data?"*