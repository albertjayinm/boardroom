# Building Secure and Reliable Systems

**Author:** Google (Heather Adkins, Betsy Beyer, Paul Blankinship, Piotr Lewandowski, Ana Oprea & Adam Stubblefield)  
**Domain Lens:** Security-by-Design, Reliability Engineering (SRE), Least Privilege, Defense in Depth, Incident Response & Recovery  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

**Security and reliability are deeply intertwined—you cannot have a reliable system if it isn't secure, nor a secure system if it isn't reliable.** Treating security as an afterthought or a bolted-on audit guarantees fragile, exploitable systems.

**Invoke this book's lens when:**

- Designing production architectures involving sensitive data, identities, or external integrations.  
- Evaluating blast radius, privilege boundaries, and zero-trust controls.  
- Reviewing incident response plans, disaster recovery, and blameless postmortems.  
- Balancing developer velocity against safety guardrails.

---

## 2\. Key Frameworks & Mental Models

### Core Design Principles

1. **Least Privilege:** Every user, service, and agent gets *only* the minimum permissions needed for the minimum duration.  
2. **Defense in Depth:** Layer independent security controls (identity, network, application validation, encryption, audit logging) so no single failure compromises the whole system.  
3. **Zero Trust:** Never trust the internal network perimeter implicitly; authenticate and authorize every request/action.  
4. **Fail Safe & Fail Closed:** On unexpected error or auth failure, deny access safely rather than defaulting open.  
5. **Simplicity & Understandability:** Complexity is the enemy of both security and reliability.

### Blast Radius Reduction

- Partition infrastructure, credentials, and data stores so a single bug, compromised key, or misconfiguration only impacts a small, contained slice of users/systems.

### Resolving Security vs. Reliability Conflicts

- Example: Fast rollback vs. immutable audit trails; emergency "break-glass" access during an outage (time-bound, heavily logged, automatically revoked).

---

## 3\. Actionable Rules & Heuristics

- **Make the secure path the default path:** Use paved-road frameworks, safe libraries, and templates so engineers don't have to remember security rules manually.  
- **Eliminate standing admin privileges:** Use temporary, audited, just-in-time (JIT) elevation for production changes and break-glass recovery.  
- **Design for graceful recovery, not just prevention:** Assume compromise or failure *will* happen—test backups, rollbacks, key rotation, and incident playbooks regularly.  
- **Run blameless postmortems that fix systems, not people:** Focus on systemic safeguards and automated detection rather than human error.

---

## 4\. Anti-Patterns & Warning Signs

- **Security Theater / Checkbox Audits:** Reviewing a PDF once a year instead of embedding automated checks into CI/CD and runtime guardrails.  
- **God-Mode Service Accounts:** Giving an app or AI agent broad read/write/admin access across databases because scoping permissions felt tedious.  
- **Untested Backups / Disaster Recovery:** Having backups that have never been restored in a drill.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"What is the blast radius if this service, API key, or agent is compromised tomorrow?"*  
2. *"Where are we violating least privilege or relying on standing admin access?"*  
3. *"How does this system fail—closed/safely or silently open?"*  
4. *"When was the last time we tested rollback, key rotation, and recovery from backup?"*