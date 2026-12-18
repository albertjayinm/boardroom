# Organization Dynamics with Team Topologies (MB80)

**Author / Source:** Matthew Skelton / TechBeacon Mini-Book  
**Domain Lens:** Practical Monolith Decomposition, Code Forensics, DevOps Enablers & Team Interaction Bottlenecks  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

When organizations rush to break up monoliths or adopt Kubernetes/DevOps tools without addressing **team dynamics and hidden coupling**, they end up destroying team velocity and building unmaintainable distributed monoliths.

**Invoke this book's lens when:**

- Auditing a legacy system to identify the *actual* kind of monolith you have.  
- Planning safe monolith-to-service extraction using code forensics.  
- Evaluating whether to hire "DevOps experts" vs. "DevOps enablers."  
- Debugging why a tool rollout (e.g., Kubernetes, CI/CD) stalled across teams.

---

## 2\. Key Frameworks & Mental Models

### The 6 Types of Monoliths (Identify Which One Hurts First)

1. **Application Monolith:** One huge codebase with many dependencies and responsibilities.  
2. **Joined at the Database:** Separate apps coupled to the same underlying database schema.  
3. **Monolithic Builds:** One giant CI build required just to ship a single component.  
4. **Monolithic Releases:** Smaller components bundled together into a single lockstep release.  
5. **Monolithic Model:** Forcing one universal data/domain model across all contexts ("everyone works on anything").  
6. **Monolithic Thinking:** One-size-fits-all mandate restricting teams from picking appropriate tools/approaches.

### Team-First Decomposition Approach

- Start with **teams and flow of change**, not technology.  
- Use **code forensics** (version-control history, commit co-change analysis) to uncover hidden coupling before drawing service boundaries.

### DevOps Enablers vs. DevOps Experts

- **Experts** hoard knowledge and become bottlenecks.  
- **Enablers** pair, coach, document, and leave teams more autonomous than they found them.

---

## 3\. Actionable Rules & Heuristics

- **Before splitting an application monolith, fix monolithic builds and releases:** Splitting code without decoupling the release pipeline just adds network overhead with zero agility gain.  
- **Prioritize cognitive load over "microservices vs. monolith" dogma:** A well-structured monolith owned by one team often beats 15 poorly scoped microservices.  
- **Do not adopt Kubernetes before teams are ready for the operational cognitive load:** Either wrap it behind a simple Platform abstraction or use managed PaaS/serverless first.

---

## 4\. Anti-Patterns & Warning Signs

- **Downstream Monoliths:** Spending months splitting code into services only to deploy them all together in a monthly release train.  
- **Tool-First Transformation:** Buying an enterprise DevOps/observability tool expecting it to fix poor team interaction patterns.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"Which of the 6 types of monoliths is actually blocking delivery right now?"*  
2. *"Have we checked commit history/code forensics for hidden coupling before splitting these services?"*  
3. *"Are we hiring enablers who lift team capability, or experts who will become a new bottleneck?"*