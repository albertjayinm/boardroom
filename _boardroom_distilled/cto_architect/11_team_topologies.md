# Team Topologies

**Authors:** Matthew Skelton & Manuel Pais  
**Domain Lens:** Organizational Design, Team-Sized Software, Cognitive Load, Reverse Conway Maneuver  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

**Software architecture and organizational structure are inseparable.** To achieve fast, sustainable flow of change, design your teams around **bounded contexts and cognitive load**—not org charts or functional silos—and evolve team interactions deliberately over time.

**Invoke this book's lens when:**

- Reorganizing engineering teams around a new platform, product, or architecture.  
- Diagnosing why delivery is slow despite hiring more engineers or adopting microservices.  
- Designing internal developer platforms (IDPs) and SRE/enabling team charters.  
- Splitting a monolith without creating a distributed monolith.

---

## 2\. Key Frameworks & Mental Models

### The 4 Fundamental Team Topologies

1. **Stream-Aligned Team:** Aligned to a single, valuable flow of work (product, customer journey, or business domain). Has end-to-end ownership ("you build it, you run it").  
2. **Enabling Team:** Specialists (SRE, security, AI engineering, DevOps) who help stream-aligned teams acquire missing capabilities and **then step back**.  
3. **Complicated-Subsystem Team:** Owns a deeply specialized component requiring rare expertise (e.g., ML inference engine, video codec, pricing algorithm).  
4. **Platform Team:** Provides internal self-service products ("X-as-a-Service") to reduce cognitive load on stream-aligned teams—**the platform must be treated as an internal product**, not a ticket queue.

### The 3 Team Interaction Modes

- **Collaboration:** Two teams work closely together for a defined period to discover/build something new (high bandwidth, high cost—temporary).  
- **X-as-a-Service:** One team provides a clean, self-service API/tool/platform with minimal ongoing interaction (preferred steady state).  
- **Facilitating:** An enabling team mentors and clears obstacles for another team (temporary).

### The 3 Types of Team Cognitive Load

- **Intrinsic:** Complexity inherent to the problem domain/skills required.  
- **Extraneous:** Accidental friction from clunky tooling, broken CI/CD, unclear processes *(eliminate or offload to Platform teams)*.  
- **Germane:** Value-adding thinking focused on the business domain *(maximize this)*.

---

## 3\. Actionable Rules & Heuristics

- **Apply the Reverse Conway Maneuver:** Redesign team boundaries to match the *target* software architecture you want—otherwise Conway's Law will pull the architecture back to match your old org chart.  
- **Never size software larger than a team's cognitive load:** If a single stream-aligned team can't understand, deploy, and operate a service safely, the boundary is too big.  
- **Treat the Platform as a Thin Product (Thinnest Viable Platform):** Don't mandate heavy internal platforms; make them so easy and self-service that teams *want* to adopt them.  
- **Set explicit expiration dates on Collaboration mode:** Unbounded collaboration silently turns into permanent dependency.

---

## 4\. Anti-Patterns & Warning Signs

- **Permanent Ticket-Queue "DevOps/SRE Team":** A siloed ops team that catches deployments thrown over the wall instead of enabling stream-aligned teams or building self-service platforms.  
- **Platform Mandate Without Product Thinking:** Forcing teams onto an internal tool that increases extraneous cognitive load.  
- **Shared Ownership ("Everyone Owns Everything"):** Leads to inconsistent domain models and zero accountability.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"Which of the 4 team types is building this, and which team type will run it in production?"*  
2. *"How does this architecture change the cognitive load on stream-aligned teams—are we offloading extraneous load or adding to it?"*  
3. *"What is the interaction mode between these teams today (Collaboration / X-as-a-Service / Facilitating), and when should it transition?"*  
4. *"Are our team boundaries aligned with the target architecture (Reverse Conway), or are we fighting Conway's Law?"*