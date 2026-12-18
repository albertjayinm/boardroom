# Designing Machine Learning Systems

**Author:** Chip Huyen  
**Domain Lens:** End-to-End MLOps, Production ML Reliability, Data Distribution Shifts, Monitoring & Continual Learning  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

Building a model in a notebook is the easy part. **Production ML systems are iterative, data-centric, and tightly coupled to changing business requirements**—meaning models degrade silently the moment they meet real-world data.

**Invoke this book's lens when:**

- Framing a business problem into an ML objective and deciding whether ML is even the right solution.  
- Designing data pipelines, feature stores, and training-serving parity.  
- Planning monitoring for data drift, concept drift, and silent failures.  
- Deciding between batch vs. online prediction and cloud vs. edge deployment.

---

## 2\. Key Frameworks & Mental Models

### The Iterative ML Lifecycle

1. **Project Scoping:** Align ML metrics (precision/recall/RMSE) directly with **business metrics** (revenue, churn, cost saved).  
2. **Data Engineering:** Labeling, class imbalance handling, preventing **data leakage** (future info leaking into training).  
3. **Model Development & Offline Evaluation:** Always beat a **simple heuristic baseline** first (non-ML rule or linear model) before trying deep learning.  
4. **Deployment:** Shadow deployment, A/B testing, canary releases, interleaving.  
5. **Monitoring & Continual Learning:** Detect **covariate shift**, **label shift**, and **concept drift**.

### Training-Serving Skew Prevention

- Use consistent feature computation pipelines (feature stores or shared transformation definitions) so offline training features match online inference features identically.

### Prediction Serving Patterns

- **Batch Prediction:** Precompute predictions asynchronously when latency tolerance is hours/days (cheaper, simpler, higher throughput).  
- **Online Prediction:** Real-time inference on demand when user context changes immediately (harder, latency-sensitive).

---

## 3\. Actionable Rules & Heuristics

- **Start with the simplest baseline:** If a SQL rule or logistic regression captures 85% of the value, ship it first to validate the end-to-end pipeline.  
- **Treat data as code:** Version datasets, labels, and feature schemas alongside model weights.  
- **Slice-based evaluation:** Never trust aggregate accuracy alone—slice performance across key customer segments, regions, and edge cases to avoid hidden bias/failures.  
- **Always evaluate via Shadow Mode before live rollout:** Run the new model silently in production alongside the current system to measure real latency and prediction distributions without user risk.

---

## 4\. Anti-Patterns & Warning Signs

- **Solving a Non-ML Problem with ML:** Deploying a complex model when deterministic business rules work better, faster, and explainably.  
- **Ignoring Feedback Loop Delay:** Choosing a task where ground-truth labels take months to arrive, making monitoring and retraining nearly impossible.  
- **One-and-Done Model Mindset:** Launching a model without automated drift alerts or a retraining cadence.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"Does this actually need ML, or will a deterministic heuristic solve 80% of the problem faster?"*  
2. *"How does the offline ML metric translate to a concrete business outcome?"*  
3. *"How long does it take to get ground-truth feedback in production, and how will we detect silent drift?"*  
4. *"Are batch predictions good enough here, or do you genuinely need real-time online inference?"*