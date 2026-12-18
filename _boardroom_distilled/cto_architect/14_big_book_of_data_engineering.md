# The Big Book of Data Engineering

**Author / Source:** Databricks  
**Domain Lens:** Lakehouse Architecture, Medallion Architecture (Bronze/Silver/Gold), Streaming & Batch Unification, Open Table Formats  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

Enterprise data complexity explodes when organizations split workloads across disconnected data lakes (cheap, unstructured, unreliable) and data warehouses (structured, expensive, siloed). The **Data Lakehouse** unifies BI, SQL analytics, data engineering, and ML/AI on a single **open, reliable, transactional storage foundation** (e.g., Delta Lake / Apache Iceberg).

**Invoke this book's lens when:**

- Architecting an enterprise data platform or migrating off legacy siloed warehouses/lakes.  
- Structuring data quality layers (Bronze, Silver, Gold).  
- Designing unified batch \+ real-time streaming pipelines.  
- Making data usable for downstream analytics and AI/ML workloads.

---

## 2\. Key Frameworks & Mental Models

### The Medallion Architecture (Progressive Data Quality)

1. **Bronze (Raw):** Immutable, append-only raw ingestion preserving exact source history (enables full replay and auditing).  
2. **Silver (Cleaned & Conformed):** Filtered, deduplicated, schema-enforced, joined enterprise entities—ready for data scientists and downstream apps.  
3. **Gold (Business-Level Aggregates):** Curated, high-performance data products modeled for BI dashboards, reporting, and ML features.

### Lakehouse Platform Principles

- **Simple:** Eliminate redundant ETL hops between lake and warehouse.  
- **Open:** Use open table/file formats (Parquet \+ Delta/Iceberg) to avoid proprietary vendor lock-in.  
- **Collaborative:** Serve SQL analysts, data engineers, and ML engineers from the same governed source of truth.

### Operational Reliability for Pipelines

- Automate ingestion, schema evolution, data quality expectations/constraints, and SLA monitoring instead of hand-coding brittle glue scripts.

---

## 3\. Actionable Rules & Heuristics

- **Always retain raw immutable Bronze data:** Storage is cheap; re-ingesting lost source history is expensive or impossible.  
- **Enforce data quality checks declaratively at layer boundaries:** Quarantine bad records rather than silently corrupting Gold dashboards or ML models.  
- **Use one engine/API for batch and streaming where possible:** Avoid maintaining two separate codebases (Lambda Architecture tax) unless latency strictly requires specialized hardware.

---

## 4\. Anti-Patterns & Warning Signs

- **Data Swamp:** Dumping raw files into object storage with no schema enforcement, metadata catalog, or ownership.  
- **Proprietary Lock-In Trap:** Storing core enterprise historical data inside closed formats that block external tools or AI frameworks.  
- **Duplicate ETL Logic:** Rebuilding the exact same business metrics in three different dashboards and two ML pipelines.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"Are we moving data through clean Bronze → Silver → Gold layers, or letting consumers query raw/unvalidated tables directly?"*  
2. *"Are our data assets stored in open formats so future AI/BI tools can read them without vendor lock-in?"*  
3. *"What happens when an upstream schema changes or bad data arrives—does it quarantine loudly or corrupt downstream metrics silently?"*