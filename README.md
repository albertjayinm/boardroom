<p align="center">
  <img src="assets/boardroom-banner.svg" alt="The Boardroom — 6 Seats, 67 Distilled Books" width="100%" />
</p>

# The Boardroom

> **Most AI assistants are polite yes-men.** Ask them to review your architecture, strategy, or negotiation script, and they nod along with generic advice.  
> **The Boardroom gives your AI a spine—and 67 battle-tested books to argue with.**

[![Seats](https://img.shields.io/badge/Boardroom%20Seats-6-1d3557)](#the-6-boardroom-seats)
[![Distilled Books](https://img.shields.io/badge/Distilled%20Books-67-9a6b1f)](#whats-inside)
[![Usage](https://img.shields.io/badge/Default-All%206%20Seats%20via%20%2Fboardroom-2a9d8f)](#how-it-works)

---

## Why This Exists

When you make a high-stakes decision—*build vs. buy, monolith vs. microservices, cutting roadmap scope, or walking into a tense negotiation*—you don't want a lukewarm summary. You want **productive friction**: a Strategist, CTO, Ops Leader, Negotiator, Systems Thinker, and Psychologist sitting around one table, forcing you to defend your assumptions.

**The Boardroom** turns a library of **67 distilled books** into an executable agent skill ([`.agents/skills/boardroom/SKILL.md`](.agents/skills/boardroom/SKILL.md)). Just type `/boardroom` and **all 6 seats convene automatically**—no seat flags or configuration required.

### What It Is — And What It Isn't
- **It IS** an all-hands 6-seat decision council where every seat checks its domain index, pulls its 1–2 sharpest books for your dilemma, and hits you with the exact *Boardroom Challenge Questions* you've been avoiding.
- **It is NOT** a 500,000-token dump of every book or a generic summary blog. Every distilled file is stripped down to core theses, mental models, anti-patterns, and sharp interrogation prompts.

---

## What Happens When You Type `/boardroom`

Suppose you ask: *"/boardroom Should we break our monolith into microservices and build a custom multi-agent framework in-house?"*

Instead of one bland paragraph of "it depends," **all 6 seats** chime in from their sharpest books:

| Seat | Book Pulled | What They Challenge You With |
| :--- | :--- | :--- |
| **Strategist & CFO** | *Playing to Win* | *"What are you explicitly choosing **NOT** to do so you actually win where you play?"* |
| **CTO & Architect** | *Learning Domain-Driven Design* | *"Is this a Core Subdomain differentiator, or a Supporting/Generic problem we should buy instead of over-engineering?"* |
| **Leader & Ops** | *Extreme Ownership* | *"Are team ownership boundaries clear enough that this won't turn into cross-team finger-pointing?"* |
| **Comms & Negotiator** | *Pre-Suasion* | *"Before pitching this rewrite, have you aligned stakeholders on the cost of inaction first?"* |
| **Systems & Mastery** | *Essentialism* + *Antifragile* | *"If this isn't a 9/10 opportunity, why isn't it a clear no? Where does added complexity make us fragile?"* |
| **Mindset & Psych** | *The Art of Thinking Clearly* | *"Assume this failed 12 months from now. Did Sunk Cost or Resume-Driven Architecture kill it?"* |

---

## Quick Start (30 Seconds)

1. **Clone the repository**
   ```bash
   git clone https://github.com/albertjayinm/boardroom.git
   cd boardroom
   ```
2. **Open in your AI agent** (built for [Antigravity](https://antigravity.google) auto-discovery via `.agents/skills/boardroom/SKILL.md`, and works with any agent that reads `SKILL.md` / Markdown instructions).
3. **Just run `/boardroom`** on any real decision—all 6 seats join automatically:
   ```text
   /boardroom Pressure-test this RFC before tomorrow's review.
   ```
   *(Optional: if you ever want just one angle, you can narrow it—e.g. `/boardroom /comms`.)*
4. **Browse the visual cheat sheet** by opening [`boardroom-guide.html`](boardroom-guide.html) in your browser for an interactive 1-pager of all 6 seats, 67 books, and copy-paste prompts.

---

## The 6 Boardroom Seats

| Seat | Optional Tags | Books | Domain Index |
| :--- | :--- | :---: | :--- |
| **Strategist & CFO** | `/strategist`, `/cfo` | 7 | [`_INDEX_business_strategy_innovation.md`](_boardroom_distilled/business_strategy_innovation/_INDEX_business_strategy_innovation.md) |
| **CTO & Architect** | `/cto`, `/architect` | 16 | [`_INDEX_cto_architect.md`](_boardroom_distilled/cto_architect/_INDEX_cto_architect.md) |
| **Leader & Ops** | `/leader`, `/ops` | 9 | [`_INDEX_leadership_management.md`](_boardroom_distilled/leadership_management/_INDEX_leadership_management.md) |
| **Comms & Negotiator** | `/comms`, `/negotiator` | 7 | [`_INDEX_communication_persuasion.md`](_boardroom_distilled/communication_persuasion/_INDEX_communication_persuasion.md) |
| **Systems & Mastery** | `/systems`, `/mastery` | 16 | [`_INDEX_productivity_learning_self_improvement.md`](_boardroom_distilled/productivity_learning_self_improvement/_INDEX_productivity_learning_self_improvement.md) |
| **Mindset & Psych** | `/mindset`, `/psych` | 12 | [`_INDEX_psychology_mindset.md`](_boardroom_distilled/psychology_mindset/_INDEX_psychology_mindset.md) |

---

## How It Works

```text
/boardroom <your question, RFC, pitch, or dilemma>
   │
   ▼
1. Scan 6 Index Maps ─► Each seat checks its _INDEX_*.md routing table
   │
   ▼
2. Pull 1–2 Books/Seat► Loads only the sharpest 6–12 distilled files (keeps context crisp)
   │
   ▼
3. 6-Seat Deliberation► Surfaces seat-vs-seat tensions, anti-patterns & challenge questions
   │
   ▼
4. Boardroom Readout  ► All 6 Seats · Key Tensions · Challenge Questions · Next Moves
```

---

## What's Inside

```text
boardroom/
├── .agents/skills/boardroom/
│   └── SKILL.md                  # Skill orchestration, 6-seat routing & readout spec
├── _boardroom_distilled/         # 67 distilled books + 6 domain _INDEX_*.md maps
│   ├── business_strategy_innovation/
│   ├── communication_persuasion/
│   ├── cto_architect/
│   ├── leadership_management/
│   ├── productivity_learning_self_improvement/
│   └── psychology_mindset/
├── assets/
│   └── boardroom-banner.svg      # Custom SVG hero banner
├── boardroom-guide.html          # Standalone interactive 1-pager (offline + print-ready)
└── README.md
```

---

## Grounding Rules Built Into the Skill

1. **Zero Hallucinated Citations** — Each seat may only cite books and frameworks it actually opened from `_boardroom_distilled/` during that session.
2. **Productive Conflict Over Consensus** — Seats actively challenge each other (*Build vs. Focus*, *Speed vs. Fragility*, *Logic vs. Room Dynamics*).
3. **Action Over Abstract Theory** — Every session ends with concrete next moves, scope cuts, or cheap assumption tests.
