<p align="center">
  <img src="assets/boardroom-banner.svg" alt="The Boardroom — 6 Seats, 67 Distilled Books" width="100%" />
</p>

# The Boardroom

> **Most AI assistants are polite yes-men.** Ask them to review your architecture, strategy, or negotiation script, and they nod along with generic advice.  
> **The Boardroom gives your AI a spine—and 67 battle-tested books to argue with.**

[![Seats](https://img.shields.io/badge/Boardroom%20Seats-6-1d3557)](#the-6-boardroom-seats)
[![Distilled Books](https://img.shields.io/badge/Distilled%20Books-67-9a6b1f)](#whats-inside)
[![Architecture](https://img.shields.io/badge/Pattern-Progressive%20Disclosure-2a9d8f)](#how-it-works)

---

## Why This Exists

When you make a high-stakes decision—*build vs. buy, monolith vs. microservices, cutting roadmap scope, or walking into a tense negotiation*—you don't want a lukewarm summary. You want **productive friction**: a CTO, a Strategist, an Ops Leader, a Negotiator, and a Red-Team Skeptic sitting around one table, forcing you to defend your assumptions.

**The Boardroom** turns a library of **67 distilled books** into an executable agent skill ([`.agents/skills/boardroom/SKILL.md`](.agents/skills/boardroom/SKILL.md)) that loads *only* the sharpest 2–5 frameworks for the decision in front of you.

### What It Is — And What It Isn't
- **It IS** a structured decision council that routes your prompt to domain index maps, surfaces real cross-discipline trade-offs, and hits you with the exact *Boardroom Challenge Questions* you've been avoiding.
- **It is NOT** a 500,000-token RAG dump or a generic book-summary blog. Every distilled file is stripped down to core theses, mental models, anti-patterns, and sharp interrogation prompts.

---

## What Happens When You Convene It

Suppose you ask: *"Should we break our monolith into microservices and build a custom multi-agent framework in-house?"*

Instead of one bland paragraph of "it depends," **The Boardroom** convenes 4 seats and forces them to clash:

| Seat | Book Pulled | What They Challenge You With |
| :--- | :--- | :--- |
| **`/cto`** | *Learning Domain-Driven Design* | *"Is this a Core Subdomain differentiator, or a Supporting/Generic problem we should buy instead of over-engineering?"* |
| **`/strategist`** | *Playing to Win* | *"What are you explicitly choosing **NOT** to do so you actually win where you play?"* |
| **`/systems`** | *Essentialism* + *Antifragile* | *"If this isn't a 9/10 opportunity, why isn't it a clear no? Where does complexity make us fragile?"* |
| **`/redteam`** | *The Art of Thinking Clearly* | *"Assume this failed 12 months from now. Did Sunk Cost or Resume-Driven Architecture kill it?"* |

---

## Quick Start (30 Seconds)

1. **Clone the repository**
   ```bash
   git clone https://github.com/albertjayinm/boardroom.git
   cd boardroom
   ```
2. **Open in your AI agent** (built for [Antigravity](https://antigravity.google) auto-discovery via `.agents/skills/boardroom/SKILL.md`, and works with any agent that reads `SKILL.md` / Markdown instructions).
3. **Convene the council** with a real decision:
   ```text
   Use /boardroom (/strategist, /cto, /systems, /redteam) to pressure-test this RFC before tomorrow's review.
   ```
4. **Browse the visual cheat sheet** by opening [`boardroom-guide.html`](boardroom-guide.html) in your browser for an interactive 1-pager of all 6 seats, 67 books, and copy-paste prompts.

---

## The 6 Boardroom Seats

| Seat | Lenses | Books | Domain Index |
| :--- | :--- | :---: | :--- |
| **Strategist & CFO** | `/strategist`, `/cfo` | 7 | [`_INDEX_business_strategy_innovation.md`](_boardroom_distilled/business_strategy_innovation/_INDEX_business_strategy_innovation.md) |
| **CTO & Architect** | `/cto`, `/architect` | 16 | [`_INDEX_cto_architect.md`](_boardroom_distilled/cto_architect/_INDEX_cto_architect.md) |
| **Leader & Ops** | `/leader`, `/ops` | 9 | [`_INDEX_leadership_management.md`](_boardroom_distilled/leadership_management/_INDEX_leadership_management.md) |
| **Comms & Negotiator** | `/comms`, `/negotiator` | 7 | [`_INDEX_communication_persuasion.md`](_boardroom_distilled/communication_persuasion/_INDEX_communication_persuasion.md) |
| **Systems & Execution** | `/systems`, `/craft` | 16 | [`_INDEX_productivity_learning_self_improvement.md`](_boardroom_distilled/productivity_learning_self_improvement/_INDEX_productivity_learning_self_improvement.md) |
| **Mindset & Red Team** | `/mindset`, `/redteam` | 12 | [`_INDEX_psychology_mindset.md`](_boardroom_distilled/psychology_mindset/_INDEX_psychology_mindset.md) |

---

## How It Works

```text
Your Prompt
   │
   ▼
1. Classify Mode ──► Full Council (2–4 seats) | Specialist Lens (1 seat) | Pre-Mortem Audit
   │
   ▼
2. Route via Index ─► Reads only the matching _INDEX_*.md routing table(s)
   │
   ▼
3. Selective Load ──► Opens 2–5 highest-leverage distilled books (keeps context lean)
   │
   ▼
4. Deliberate ──────► Surfaces seat-vs-seat tensions, anti-patterns & challenge questions
   │
   ▼
5. Boardroom Readout► Sources Cited · Core Diagnosis · Tensions · Questions · Next Moves
```

### Three Ways to Use It
- **Full Boardroom Council** — Major bets, architecture shifts, org design, build-vs-buy.
  > *"Convene the boardroom (`/strategist`, `/cto`, `/cfo`, `/redteam`) to evaluate our 2027 AI platform roadmap."*
- **Specialist Lens** — Focused tactical prep inside one domain.
  > *"Use the boardroom `/comms` and `/negotiator` lens to sharpen this vendor renewal counter-offer."*
- **Pre-Mortem & Red-Team Audit** — Stress-test an existing doc, pitch, or OKR plan before shipping.
  > *"Run a boardroom pre-mortem on `proposal.md`—flag anti-patterns, biases, and blind spots."*

---

## What's Inside

```text
boardroom/
├── .agents/skills/boardroom/
│   └── SKILL.md                  # Skill orchestration, seat routing & readout spec
├── _boardroom_distilled/         # 67 distilled books + 6 domain _INDEX_*.md maps
│   ├── business_strategy_innovation/
│   ├── communication_persuasion/
│   ├── cto_architect/
│   ├── leadership_management/
│   ├── productivity_learning_self_improvement/
│   └── psychology_mindset/
├── boardroom-guide.html          # Standalone interactive 1-pager (offline + print-ready)
└── README.md
```

---

## Grounding Rules Built Into the Skill

1. **Zero Hallucinated Citations** — The council may only cite books and frameworks it actually opened from `_boardroom_distilled/` during that session.
2. **Productive Conflict Over Consensus** — Multiple seats must actively challenge each other (*Build vs. Focus*, *Speed vs. Fragility*, *Logic vs. Room Dynamics*).
3. **Action Over Abstract Theory** — Every session ends with concrete next moves, scope cuts, or cheap assumption tests.
