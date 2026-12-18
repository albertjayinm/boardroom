# Systems Thinking for Agentic AI

**Author:** Ediz Najim  
**Domain Lens:** Agentic System Architecture, Controlled Execution Loops, MCP (Model Context Protocol), Evaluation & Guardrails  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

An LLM is **only one component** inside a larger software system. Moving from prompt experiments to reliable agentic AI requires extending classic software architecture discipline—contracts, latency budgets, failure handling, security, observability, and deterministic guardrails—to probabilistic execution loops.

**Invoke this book's lens when:**

- Deciding whether a workflow truly needs an **autonomous agent** vs. a deterministic workflow/chain.  
- Designing tool interfaces, **MCP (Model Context Protocol)** servers, and tool registries.  
- Architecting state management, context engineering, token budgeting, and error recovery loops.  
- Setting up system-level enforcement and security against prompt injection or unintended tool execution.

---

## 2\. Key Frameworks & Mental Models

### The Agent as a Controlled Execution Loop

- **Loop:** Perceive (state/context) → Reason/Plan → Act (tool call request) → Observe (tool output/error) → Update State → Repeat or Terminate.  
- **Core Principle:** **Actions are *requests* for controlled execution**, never blind direct execution. The runtime/harness enforces permissions, validation, timeouts, and retries.

### Deterministic vs. Probabilistic Boundaries

- Put **deterministic code** around validation, authorization, retries, math, schema enforcement, and state transitions.  
- Reserve **probabilistic LLMs** strictly for ambiguity resolution, synthesis, planning, and unstructured reasoning.

### Tool Orchestration & MCP Architecture

- **MCP (Model Context Protocol):** Standardizes tool discovery and execution contracts across agents and clients vs. brittle one-off direct integrations.  
- **Good Tool Design:** Small, single-purpose, unambiguous names/descriptions, strict input schemas, structured error messages that help the LLM self-correct.

### Context Engineering & Token Budgeting

- Manage the context window like RAM: prioritize relevant instructions, retrieved facts, and compressed memory; evict stale tool outputs.

---

## 3\. Actionable Rules & Heuristics

- **Don't build an agent when a fixed workflow will do:** Agent loops add latency, cost, non-determinism, and new failure modes. Use the simplest control flow that solves the task.  
- **Always enforce system-level guardrails outside the prompt:** Never rely solely on "Please don't delete production tables" in a system prompt—enforce RBAC, confirmation gates, and allowlists in code.  
- **Bound every loop:** Always set hard limits on max iterations, max tool calls, timeouts, and token budgets to prevent runaway loops/bills.  
- **Evaluate trajectories, not just final answers:** Log intermediate tool calls, arguments, and observations so you can debug *where* an agent went off track.

---

## 4\. Anti-Patterns & Warning Signs

- **Tool Overload:** Giving an agent 40+ overlapping tools in one context window (selection accuracy collapses).  
- **Prompt-Only Security:** Relying on system instructions to prevent prompt injection or unauthorized side effects.  
- **Silent Tool Failures:** Returning raw stack traces or generic `500 Error` strings instead of actionable, sanitized error messages the agent can reason about.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"Does this genuinely require an autonomous agent loop, or is a deterministic workflow with 2 LLM calls safer, cheaper, and faster?"*  
2. *"Which rules are enforced deterministically in code vs. merely suggested in the system prompt?"*  
3. *"What are your hard stop conditions (max turns, cost cap, timeout) if the agent gets stuck in a retry loop?"*  
4. *"Are tool contracts clean, minimal, and standardized (e.g., via MCP) with human-in-the-loop gates for destructive actions?"*