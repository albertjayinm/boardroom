# Fundamentals of Software Architecture (2nd Edition)

**Authors:** Mark Richards & Neal Ford  
**Domain Lens:** Core Architecture, Architectural Characteristics ("-ilities"), Trade-off Analysis, Team & Structural Alignment  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

Software architecture is not about finding the "best" design—it is about finding the **least worst combination of trade-offs** for a given business context. Every architectural decision balances structure, architectural characteristics ("-ilities"), decisions, and design principles.

**Invoke this book's lens when:**

- Selecting or comparing architectural styles (Monolith, Modular Monolith, Microservices, Event-Driven, Space-Based, Microkernel).  
- Defining non-functional requirements (scalability, elasticity, fault tolerance, deployability, testability).  
- Structuring architecture governance, Architecture Decision Records (ADRs), and fitness functions.  
- Deciding whether a system is ready to be distributed.

---

## 2\. Key Frameworks & Mental Models

### The 2 Laws of Software Architecture

1. **First Law:** *Everything in software architecture is a trade-off.* (If you think you found something with no trade-offs, you haven't looked hard enough.)  
2. **Second Law:** *Why is more important than how.* (Anyone can look up how a system is built; only ADRs and trade-off rationales capture why.)

### Architectural Characteristics ("-ilities")

- Group into **Operational** (availability, continuity, performance, recoverability, reliability, robustness, scalability), **Structural** (configurability, extensibility, maintainability, portability, supportability, upgradeability), and **Cross-Cutting** (accessibility, archivability, authentication/authorization, privacy, security, usability).  
- **Rule of 7:** Never optimize for all characteristics at once. Pick the **top 3–7 driving characteristics** and explicitly accept compromises on the rest.

### Architecture Quanta & Connascence

- **Architecture Quantum:** An independently deployable artifact with high functional cohesion, high static coupling, and **synchronous dynamic coupling**.  
- **Connascence (Measuring Coupling):**  
  - *Static (cheaper to fix):* Name, Type, Meaning, Position, Algorithm.  
  - *Dynamic (more expensive to fix):* Execution, Timing, Value, Identity.

### Architectural Fitness Functions

- Objective, automated checks (unit tests, ArchUnit, chaos tests, latency budgets) that protect architectural characteristics from eroding over time.

---

## 3\. Actionable Rules & Heuristics

- **Do not choose Microservices by default:** Start with a **Modular Monolith** unless you have clear, verified needs for independent deployability, independent scaling, or team autonomy across separate bounded contexts.  
- **Avoid the "Distributed Monolith" trap:** If two services must be deployed together or share a database schema, they are still a single quantum—with added network latency and failure modes.  
- **Document with ADRs (Architecture Decision Records):** Keep each decision short (Context, Decision, Consequences/Trade-offs, Compliance).  
- **Maintain Technical Breadth over Pure Depth:** Architects should know *what* they don't know across a wide landscape (the "20-minute rule" of staying aware of trade-offs) rather than diving deeply into one framework at the expense of system sightlines.

---

## 4\. Anti-Patterns & Warning Signs

- **Accidental Complexity / Resume-Driven Development:** Choosing Kafka, Kubernetes, or microservices because they are popular rather than because a driving characteristic demands them.  
- **Frozen Caveman Anti-Pattern:** Reapplying the exact same architecture from a previous job to every new problem regardless of context.  
- **Covering Your Assets:** Documenting every possible edge case vaguely instead of making a clear, accountable decision with stated trade-offs.  
- **Ivory Tower Architecture:** Producing diagrams without coding, pairing with developers, or verifying compliance via fitness functions.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"What are the top 3–5 architectural characteristics driving this system, and which ones are you explicitly willing to sacrifice?"*  
2. *"Is this genuinely multiple architecture quanta, or are you building a distributed monolith?"*  
3. *"What is the single biggest trade-off you're accepting here, and why is it acceptable for the next 12–18 months?"*  
4. *"How will we automatically measure (fitness function) whether this architecture is degrading over time?"*