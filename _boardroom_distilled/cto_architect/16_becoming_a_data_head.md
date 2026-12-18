# Becoming a Data Head

**Authors:** Alex J. Gutman & Jordan Goldmeier  
**Domain Lens:** Data Literacy, Executive Skepticism, Statistical Thinking, Challenging AI/ML Hype & Decisions  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

You don't need to be a PhD statistician to lead data-driven organizations—you need to **think, speak, and challenge data claims critically**. As a "Data Head," your job in the boardroom is to interrogate assumptions, data quality, metrics, and models before committing budget or strategy.

**Invoke this book's lens when:**

- Challenging a vendor pitch, AI demo, or internal analytics dashboard.  
- Reviewing business cases built on averages, percentages, or correlations.  
- Translating between executives, business stakeholders, and data science/AI teams.

---

## 2\. Key Frameworks & Mental Models

### The 3 Questions to Interrogate Any Data Claim

1. **What is the problem we are actually trying to solve?** (Ensure the metric matches the business decision—don't chase vanity metrics.)  
2. **Where did the data come from, and what's missing?** (Check sample bias, survivorship bias, collection errors, and missing denominators.)  
3. **Is this variation real signal or just random noise?** (Demand uncertainty ranges, baselines, and sample sizes—never accept a bare point estimate.)

### Common Statistical & Executive Traps

- **Correlation ≠ Causation:** Confounding variables and spurious correlations drive bad strategic bets.  
- **Simpson's Paradox:** A trend that appears in aggregated data reverses when broken into subgroups.  
- **The Flaw of Averages:** Relying on the mean hides skew, outliers, and bimodal distributions.

### How to Communicate & Challenge Data Teams

- Ask teams to explain **how the model fails** (false positives vs. false negatives and their *business cost*), not just "92% accuracy."  
- Insist on comparing every model against a **naive baseline**.

---

## 3\. Actionable Rules & Heuristics

- **Always ask "Compared to what?":** A percentage improvement without the baseline or denominator is meaningless.  
- **Separate Prediction from Explanation:** A complex black-box model may predict accurately without explaining *why*—know which one the business decision actually requires.  
- **Keep a healthy skepticism toward polished demos:** Real-world data is messy, biased, and incomplete; always ask how the demo was curated.

---

## 4\. Anti-Patterns & Warning Signs

- **HiPPO (Highest Paid Person's Opinion) Masked by Cherry-Picked Data:** Working backward from a predetermined decision to find supportive charts.  
- **Accuracy Theater:** Celebrating high accuracy on an imbalanced dataset (e.g., 99% accuracy predicting a rare 1% failure by always saying "no failure").

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"What is the baseline, what is the denominator, and is this difference real signal or noise?"*  
2. *"What data is missing or biased here (survivorship bias, selection bias)?"*  
3. *"What is the actual business cost of a false positive vs. a false negative?"*  
4. *"If this chart disagrees with your intuition—or confirms it too cleanly—how did we verify it isn't Simpson's Paradox or a spurious correlation?"*