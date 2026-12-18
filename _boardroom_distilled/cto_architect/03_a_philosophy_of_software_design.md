# A Philosophy of Software Design

**Author:** John Ousterhout  
**Domain Lens:** Complexity Management, Modularity, Interfaces, Abstractions, Strategic Engineering  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

The single greatest limitation in building software is our ability to **manage complexity**. Complexity is incremental—it accumulates through hundreds of small tactical shortcuts rather than one catastrophic mistake.

**Invoke this book's lens when:**

- Reviewing code/system designs for over-abstraction or unnecessary fragmentation ("classitis").  
- Deciding API/module boundaries and how much internal detail to hide.  
- Challenging "move fast and hack it" tactical culture vs. long-term engineering velocity.  
- Designing error handling and configuration interfaces.

---

## 2\. Key Frameworks & Mental Models

### The 3 Symptoms of Complexity

1. **Change Amplification:** A seemingly simple change requires modifications in many different places.  
2. **Cognitive Load:** A developer must hold too much context in their head to make a safe change.  
3. **Unknown Unknowns:** It is not obvious which pieces of code must be modified, or what invariants matter.

### Deep vs. Shallow Modules

- **Deep Module:** Small, simple interface hiding significant, powerful functionality (e.g., Unix file I/O: `open`, `read`, `write`, `close`).  
- **Shallow Module:** Complex or verbose interface relative to the small amount of work it actually does (creates cognitive overhead without reducing complexity).  
- **Red Flag — "Classitis":** Breaking software into dozens of tiny, shallow classes/functions/services under the banner of "clean code."

### Tactical vs. Strategic Programming

- **Tactical Programming:** Focuses purely on getting the next feature working as quickly as possible. (Produces "tactical tornadoes" who leave complexity debt behind.)  
- **Strategic Programming:** Invests **10–20% extra time** up front in clean designs, good abstractions, and documentation so future development stays fast.

### Pull Complexity Downwards

- It is more important for a module to have a **simple interface** than a **simple implementation**. Push inevitable complexity down into the module where a small number of maintainers handle it once, rather than pushing it up to every caller.

---

## 3\. Actionable Rules & Heuristics

- **Design It Twice:** For any major module, API, or architecture decision, deliberately design at least **two genuinely different approaches** and compare them before writing code.  
- **Define Errors Out of Existence:** Whenever possible, redefine semantics so edge cases are valid rather than throwing exceptions (e.g., deleting a file that doesn't exist simply succeeds/no-ops; substring clamps out-of-bounds indices).  
- **Different Layer, Different Abstraction:** Avoid pass-through methods and pass-through variables that add indirection without changing the level of abstraction.  
- **Write Comments First:** Use interface comments as a design tool before coding; if a module's interface is hard to describe simply, the abstraction is probably wrong.  
- **Avoid Information Leakage:** Do not let the same design decision (like a file format, schema quirk, or retry rule) leak into multiple modules.

---

## 4\. Anti-Patterns & Warning Signs

- **Temporal Decomposition:** Splitting modules by *when* they run (`ReadPhase`, `ProcessPhase`, `WritePhase`) instead of *what knowledge they encapsulate*.  
- **Configuration Parameter Overload:** Exposing internal tuning knobs to callers because the module author didn't want to compute a sensible default.  
- **Overexposure:** Forcing callers to learn rarely used features just to perform the common case.  
- **Special-Purpose Creep:** Mixing general-purpose infrastructure logic with one-off business edge cases.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"Is this module/service actually deep, or are we creating shallow pass-through wrappers that increase cognitive load?"*  
2. *"Have you designed it twice—what is a radically simpler alternative interface?"*  
3. *"What errors or special cases can we define out of existence at the API boundary?"*  
4. *"Are we acting tactically here and leaving a 'tactical tornado' behind for the team in 6 months?"*