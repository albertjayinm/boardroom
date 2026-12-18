# Learning Domain-Driven Design

**Author:** Vlad Khononov  
**Domain Lens:** Business-to-Architecture Alignment, Bounded Contexts, Subdomain Classification, Strategic Investment  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

Software architecture fails when engineers treat all business problems as equally important or model systems around database schemas rather than business domains. **DDD aligns software architecture directly with business strategy.**

**Invoke this book's lens when:**

- Deciding where to build custom software vs. buy SaaS vs. outsource.  
- Drawing boundaries between teams, microservices, or agents.  
- Resolving communication breakdowns between business stakeholders and engineers.  
- Tackling legacy modernization (strangler fig, anti-corruption layers).

---

## 2\. Key Frameworks & Mental Models

### The 3 Types of Subdomains (Build vs. Buy Matrix)

| Subdomain Type | Strategic Value | Volatility / Complexity | Engineering Strategy |
| :---- | :---- | :---- | :---- |
| **Core Subdomain** | Differentiator / Competitive Advantage | High | **Build in-house** with top talent & best architecture |
| **Supporting Subdomain** | Necessary, not differentiating | Low–Medium | Keep simple (CRUD / Transaction Script), **buy or outsource** if possible |
| **Generic Subdomain** | Solved industry problem (Auth, Billing, CRM) | Standardized | **Buy SaaS or use open-source**—never waste core talent here |

### Ubiquitous Language & Bounded Contexts

- **Ubiquitous Language:** A single, rigorous vocabulary shared by domain experts and engineers (in meetings, docs, *and* code).  
- **Bounded Context:** The explicit boundary within which a particular domain model and Ubiquitous Language are strictly consistent. (A "Customer" in Sales is not the same model as a "Customer" in Billing or Shipping.)

### Context Mapping Patterns (How Contexts Integrate)

- **Partnership:** Two teams coordinate changes closely.  
- **Customer-Supplier / Conformist:** Upstream team dictates or negotiates the contract.  
- **Anti-Corruption Layer (ACL):** A translation layer protecting your clean Core domain from a messy legacy or third-party model.  
- **Open-Host Service (OHS) \+ Published Language:** Standardized public API/event contract for multiple downstream consumers.

### Tactical Design Spectrum (Match Complexity to the Domain)

- **Transaction Script:** Best for simple, procedural supporting domains.  
- **Active Record:** Best for CRUD-heavy workflows with simple validation.  
- **Domain Model / Event-Sourced Domain Model:** Reserve exclusively for complex **Core Subdomains** with rich business invariants.

---

## 3\. Actionable Rules & Heuristics

- **Never apply heavy Event Sourcing or rich Domain Models to a Supporting/Generic subdomain:** It wastes engineering budget on accidental complexity.  
- **One Team \= One or More Bounded Contexts (never two teams sharing one Bounded Context):** Shared ownership creates conflicting models and slow coordination.  
- **Always wrap legacy systems and external vendor APIs in an Anti-Corruption Layer (ACL):** Do not let vendor schemas dictate your internal domain design.  
- **Start with Strategic Design (subdomains \+ context map) before Tactical Design (aggregates, entities, code).**

---

## 4\. Anti-Patterns & Warning Signs

- **Enterprise Canonical Data Model:** Attempting to force one universal definition of "Product", "Order", or "User" across the entire company.  
- **Big Ball of Mud Integration:** Letting third-party/legacy data structures leak directly into your core business logic.  
- **Resume-Driven DDD:** Building aggregates, repositories, and domain events for a simple admin form.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"Is this a Core, Supporting, or Generic subdomain—and why are we building it in-house instead of buying or simplifying?"*  
2. *"Where are the bounded context boundaries, and which terms mean different things to different teams?"*  
3. *"Do we have an Anti-Corruption Layer isolating our core logic from that legacy/vendor API?"*  
4. *"Does the complexity of the proposed technical pattern match the actual complexity of the business invariants?"*