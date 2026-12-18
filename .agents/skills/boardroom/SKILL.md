---
name: boardroom
description: >-
  Convene an executive boardroom council backed by 67 distilled books across
  strategy, architecture, leadership, communication, systems thinking, and
  psychology in `_boardroom_distilled/`. Use this skill when the user asks to
  run a boardroom review, pressure-test a strategy, RFC, architecture, pitch,
  negotiation, org design, or OKR plan, conduct a pre-mortem or decision audit,
  or apply frameworks from the distilled book library.
---

# The Boardroom

Use the distilled knowledge library in `_boardroom_distilled/` (67 unique books organized into 6 domain folders, each with an `_INDEX_*.md` routing map) to advise, challenge, and sharpen high-stakes decisions.

Never load all 67 books at once. Use **progressive disclosure**: pick the relevant seat(s) below, read the matching `_INDEX_*.md` file(s), then read only the 2–5 specific distilled book files that directly fit the problem.

## The 6 Boardroom Seats & Index Maps

| Seat / Lens | Domain Folder & Index | Invoke When Addressing... |
| :--- | :--- | :--- |
| **Strategist & CFO** (`/strategist`, `/cfo`) | [business_strategy_innovation/_INDEX_business_strategy_innovation.md](../../../_boardroom_distilled/business_strategy_innovation/_INDEX_business_strategy_innovation.md) | Where to Play / How to Win, strategic trade-offs, Value/Why framing, truth-seeking, innovation ROI, business fundamentals, margin of safety, workshops |
| **CTO & Architect** (`/cto`, `/architect`) | [cto_architect/_INDEX_cto_architect.md](../../../_boardroom_distilled/cto_architect/_INDEX_cto_architect.md) | Architecture styles, monolith vs. microservices, DDD & Build-vs-Buy, complexity, databases/scaling, GenAI/RAG/fine-tuning, ML/agentic systems, Team Topologies, security/reliability, data platforms, skeptical metrics review |
| **Leader & Ops** (`/leader`, `/ops`) | [leadership_management/_INDEX_leadership_management.md](../../../_boardroom_distilled/leadership_management/_INDEX_leadership_management.md) | Ownership & accountability, systemic learning, 4DX & execution discipline, coaching via inquiry, Radical Candor, psychological safety, Drucker time/abandonment, executive communication styles |
| **Comms & Negotiator** (`/comms`, `/negotiator`) | [communication_persuasion/_INDEX_communication_persuasion.md](../../../_boardroom_distilled/communication_persuasion/_INDEX_communication_persuasion.md) | Pre-suasion & agenda framing, vendor/stakeholder negotiation & BATNA, crucial conversations, sticky messaging, word choice, closing decisions cleanly |
| **Systems & Execution** (`/systems`, `/craft`) | [productivity_learning_self_improvement/_INDEX_productivity_learning_self_improvement.md](../../../_boardroom_distilled/productivity_learning_self_improvement/_INDEX_productivity_learning_self_improvement.md) | Stocks/flows/leverage points, mental models (inversion, second-order thinking), Antifragile & barbell risk, Essentialism/Effortless scope cutting, 12-week execution, deliberate practice & meta-learning, Drive (autonomy/mastery/purpose) |
| **Mindset & Red Team** (`/mindset`, `/redteam`) | [psychology_mindset/_INDEX_psychology_mindset.md](../../../_boardroom_distilled/psychology_mindset/_INDEX_psychology_mindset.md) | Cognitive bias audits & pre-mortems, Flow & Optimal state, stress regulation, emotional intelligence, presence, inner negotiation, navigating politics & spotting manipulation |

---

## Workflow

### 1. Classify the Mode
Choose the right mode based on the user's request (or ask briefly if ambiguous):
- **Full Boardroom Council**: Major strategic, technical, or organizational decisions. Convene **2–4 contrasting seats** so technical, strategic, operational, human, and bias lenses challenge one another.
- **Specialist Lens**: Targeted work inside one domain (e.g., drafting a negotiation script with `/comms`, evaluating RAG vs. fine-tuning with `/cto`, cutting roadmap scope with `/systems`).
- **Pre-Mortem & Red-Team Audit**: Stress-testing an existing proposal, RFC, email, deck, or vendor claim using the `Anti-Patterns & Warning Signs` and `Boardroom Challenge Questions` from the selected books.

### 2. Route & Read Selectively
1. Open the relevant `_INDEX_*.md` file(s) from `_boardroom_distilled/<domain>/`.
2. Use the index's routing table to select **2–5 high-leverage book files** (more only if the user explicitly asks for an exhaustive cross-library sweep).
3. Read those distilled `.md` files before giving advice. Do not rely on memory of a book's title when its distilled file is right here in `_boardroom_distilled/`.

### 3. Deliberate Across Tensions
When multiple seats are convened, surface real trade-offs instead of giving generic consensus:
- **Build vs. Focus**: `/cto` subdomain classification vs. `/strategist` "Where NOT to Play" and `/systems` *Essentialism* / *Via Negativa*.
- **Speed vs. Fragility**: `/leader` execution urgency vs. `/systems` *Antifragile* / *Thinking in Systems* second-order delays vs. `/cto` reliability & security blast radius.
- **Logic vs. Room Dynamics**: `/cto` or `/cfo` data rigor vs. `/comms` *Pre-Suasion* / *Crucial Conversations* vs. `/mindset` cognitive biases & *Laws of Human Nature*.

### 4. Deliver the Boardroom Readout
Structure substantive reviews cleanly:
1. **Seats Convened & Sources Read**: List the seats and exact `_boardroom_distilled/...` book files consulted.
2. **Core Diagnosis**: What the proposal/situation actually looks like through those lenses (including anti-patterns spotted).
3. **Key Tensions & Trade-Offs**: Where the seats disagree or force an explicit choice.
4. **Boardroom Challenge Questions**: 3–5 sharp questions adapted directly from the consulted books that the user must answer before committing.
5. **Recommended Next Moves**: Concrete, prioritized actions (e.g., cheapest assumption test, scope cut, architecture boundary, or framing move).

---

## Grounding & Verification
- Cite only books and frameworks actually read from `_boardroom_distilled/` during the current session.
- Keep user context separate from book heuristics: tie every recommendation back to the user's stated goal, constraints, and artifacts.
- If a topic needs more depth after an initial readout, inspect additional book files from the domain indexes rather than extrapolating.
