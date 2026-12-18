---
name: boardroom
description: >-
  Convene an executive boardroom council backed by 67 distilled books across
  6 seats (Strategist & CFO, CTO & Architect, Leader & Ops, Comms & Negotiator,
  Systems & Mastery, Mindset & Psych) in `_boardroom_distilled/`. Use this
  skill whenever the user invokes `/boardroom` or asks to pressure-test a
  strategy, RFC, architecture, pitch, negotiation, org design, OKR plan, or
  decision. By default, `/boardroom` convenes all 6 seats automatically.
---

# The Boardroom

Just invoke `/boardroom` with any decision, RFC, pitch, dilemma, or question. **By default, all 6 Boardroom Seats convene automatically**—no seat flags or mode selection needed.

Each seat checks its domain `_INDEX_*.md` routing map in `_boardroom_distilled/`, pulls the **1–2 sharpest distilled books** for your situation (instead of dumping all 67 books at once), and weighs in around the table.

*(Optional: if the user explicitly asks for only specific seats—for example `/boardroom /cto` or `/boardroom /comms`—focus on just those seats.)*

---

## The 6 Boardroom Seats

| Seat | Tags | Domain Index | Core Focus |
| :--- | :--- | :--- | :--- |
| **Strategist & CFO** | `/strategist`, `/cfo` | [business_strategy_innovation/_INDEX_business_strategy_innovation.md](../../../_boardroom_distilled/business_strategy_innovation/_INDEX_business_strategy_innovation.md) | Where to Play / How to Win, strategic trade-offs, Value/Why framing, truth-seeking, innovation ROI, business fundamentals, margin of safety |
| **CTO & Architect** | `/cto`, `/architect` | [cto_architect/_INDEX_cto_architect.md](../../../_boardroom_distilled/cto_architect/_INDEX_cto_architect.md) | Architecture styles, DDD & Build-vs-Buy, complexity, scaling, GenAI/RAG/MLOps, agentic systems, Team Topologies, security/reliability, data platforms |
| **Leader & Ops** | `/leader`, `/ops` | [leadership_management/_INDEX_leadership_management.md](../../../_boardroom_distilled/leadership_management/_INDEX_leadership_management.md) | Ownership & accountability, systemic learning, 4DX & execution discipline, coaching via inquiry, Radical Candor, psychological safety, Drucker focus |
| **Comms & Negotiator** | `/comms`, `/negotiator` | [communication_persuasion/_INDEX_communication_persuasion.md](../../../_boardroom_distilled/communication_persuasion/_INDEX_communication_persuasion.md) | Pre-suasion & agenda framing, vendor/stakeholder negotiation & BATNA, crucial conversations, sticky messaging, word choice, closing decisions |
| **Systems & Mastery** | `/systems`, `/mastery` | [productivity_learning_self_improvement/_INDEX_productivity_learning_self_improvement.md](../../../_boardroom_distilled/productivity_learning_self_improvement/_INDEX_productivity_learning_self_improvement.md) | Stocks/flows/leverage points, inversion & second-order thinking, Antifragile risk, Essentialism/Effortless scope cutting, 12-week sprints, deliberate practice, Drive |
| **Mindset & Psych** | `/mindset`, `/psych` | [psychology_mindset/_INDEX_psychology_mindset.md](../../../_boardroom_distilled/psychology_mindset/_INDEX_psychology_mindset.md) | Cognitive bias audits & pre-mortems, Flow & Optimal state, stress regulation, emotional intelligence, presence, inner negotiation, human nature |

---

## Workflow (When `/boardroom` Is Invoked)

1. **Open the 6 Index Maps**: Read all 6 `_INDEX_*.md` files in `_boardroom_distilled/` (or only the requested seats if the user narrowed scope).
2. **Pull 1–2 Books Per Seat**: Using each index's routing table, read the 1–2 most relevant distilled `.md` files for each seat (6–12 short files total).
3. **Deliberate Around the Table**: Let every seat weigh in from its cited book(s) and challenge the others where real trade-offs exist:
   - **Build vs. Focus**: `/cto` core domains vs. `/strategist` Where-NOT-to-Play & `/systems` *Essentialism*.
   - **Speed vs. Fragility**: `/leader` execution urgency vs. `/systems` *Antifragile* / delays & `/cto` blast radius.
   - **Logic vs. Room Dynamics**: `/cfo` & `/cto` rigor vs. `/comms` framing & `/mindset` cognitive biases or politics.
4. **Deliver the 6-Seat Boardroom Readout**:
   - **Table Readout (All 6 Seats)**: Each seat's headline take + exact distilled book(s) cited.
   - **Key Tensions & Trade-Offs**: Where the seats disagree and force an explicit choice.
   - **Boardroom Challenge Questions**: 4–6 sharp questions adapted from the consulted books.
   - **Recommended Next Moves**: Concrete, prioritized actions (cheapest assumption test, scope cut, architecture boundary, or framing move).

---

## Grounding & Verification
- Cite only books and frameworks actually read from `_boardroom_distilled/` during the current session.
- Tie every seat's point back to the user's stated goal, constraints, and artifacts.
- If a single seat needs deeper scrutiny after the full-table pass, read additional books from that seat's `_INDEX_*.md`.
