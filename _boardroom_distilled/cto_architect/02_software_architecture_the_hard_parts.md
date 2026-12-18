# Software Architecture: The Hard Parts

**Authors:** Neal Ford, Mark Richards, Pramod Sadalage & Zhamak Dehghani  
**Domain Lens:** Distributed Systems, Decomposition, Service Granularity, Data Ownership, Workflows & Transactions  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

There are **no best practices** in modern distributed architecture—only **hard parts** where every choice carries significant trade-offs across coupling, data consistency, performance, and operational complexity.

**Invoke this book's lens when:**

- Breaking apart a monolith into distributed services (decomposing code *and* data).  
- Deciding service granularity (to split or to merge services).  
- Managing distributed transactions, sagas, orchestration vs. choreography.  
- Designing cross-service data access and analytical data ownership (Data Mesh concepts).

---

## 2\. Key Frameworks & Mental Models

### Service Granularity Integrators & Disintegrators

Use these forces as a checklist—not gut feel—to decide whether services should be split or merged:

- **Disintegrators (reasons to split):** Service scope & function, code volatility, scalability & throughput, fault tolerance, security, extensibility.  
- **Integrators (reasons to keep together):** Database transactions (ACID), workflow & choreography overhead, shared code, data relationships (joins/foreign keys).

### Decomposition Patterns (Code & Data)

1. **Component-Based Decomposition:** Identify and flatten components, manage dependencies, create domain services, pull apart databases.  
2. **Tactical Forking:** Clone the monolith into separate repos and delete what each team doesn't need (works well for messy, tightly coupled legacy code).  
3. **Database Decomposition:** Break monolithic tables apart via foreign-key decoupling, shared-database views, or change-data-capture (CDC) replication.

### Distributed Transactions & Sagas

When you lose single-database ACID transactions, pick from 8 Saga patterns along 3 axes:

- **Communication:** Sync vs. Async  
- **Consistency:** Atomic vs. Eventual  
- **Coordination:** Orchestration (central mediator) vs. Choreography (event-driven, no center)

### Contracts & Coupling

- **Stamp Coupling:** Passing an entire large payload/object when the consumer only needs two fields.  
- **Strict vs. Loose Contracts:** JSON/REST or Protobuf/gRPC with schema validation vs. tolerant readers and consumer-driven contracts.

---

## 3\. Actionable Rules & Heuristics

- **Prefer Orchestration for complex workflows with heavy error handling:** Choreography becomes an unobservable "pinball machine" once a workflow has more than 3–4 steps or complex compensating transactions.  
- **Prefer Choreography for simple, decoupled, high-throughput notifications** where steps don't need central state tracking.  
- **Do not share databases across bounded contexts:** If Service A reads Service B's tables directly, they are coupled at the data layer. Use APIs, asynchronous events, or read-only analytical data products instead.  
- **Analyze Trade-Offs via Trade-Off Tables:** For every hard decision, write out 2–3 options and score them side-by-side against explicit dimensions (performance, consistency, coupling, cost, cognitive load).

---

## 4\. Anti-Patterns & Warning Signs

- **Entity Trap:** Creating one microservice per database table (CRUD services) rather than per business capability/workflow.  
- **Distributed Transaction Illusion:** Expecting 2-Phase Commit (2PC) or synchronous REST chains across 5 services to behave like a local ACID transaction.  
- **Shared Static Library Creep:** Extracting domain logic into shared libraries across services, forcing synchronized deployments.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"Which disintegrator forces actually justify splitting this service right now, and which integrator forces are you fighting against?"*  
2. *"Where does the data live, who owns its schema, and what happens if a downstream service is down during a write?"*  
3. *"If step 3 of this 5-step distributed workflow fails, how do you execute compensating actions—and who monitors that?"*  
4. *"Are you choosing orchestration or choreography deliberately, or by accident?"*