# AI Engineering: Building Applications with Foundation Models

**Author:** Chip Huyen  
**Domain Lens:** Foundation Model Applications, Evaluation, RAG, Fine-Tuning vs. Prompting, Inference Optimization & AI Architecture  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

AI Engineering is distinct from traditional ML Engineering: instead of training models from scratch, engineers **adapt and compose pretrained foundation models** into reliable, scalable, cost-effective applications. The hardest problems are **evaluation, context engineering, latency/cost optimization, and product reliability**.

**Invoke this book's lens when:**

- Deciding between Prompt Engineering, RAG, and Fine-Tuning.  
- Designing an evaluation pipeline (automated metrics, AI-as-a-Judge, human evals).  
- Optimizing inference latency (TTFT, TPOT), throughput, and token costs.  
- Planning enterprise rollout, guardrails, and user feedback loops for GenAI apps.

---

## 2\. Key Frameworks & Mental Models

### The AI Application Stack (Adaptation Progression)

Always climb this ladder from cheapest/fastest to most expensive—never jump straight to fine-tuning:

1. **Prompt Engineering:** Lowest cost, fastest iteration; start here for every use case.  
2. **Context Engineering / RAG (Retrieval-Augmented Generation):** Adds proprietary, fresh, verifiable knowledge without retraining.  
3. **Fine-Tuning (LoRA/QLoRA/Full):** Best for changing **form/style/behavior**, structured output compliance, or compressing prompts to reduce latency—*not* primarily for injecting new factual knowledge.

### Evaluation-Driven Development

- **Exact & Functional Metrics:** Unit tests, schema validation, execution accuracy (code/SQL).  
- **AI-as-a-Judge:** Using a stronger LLM with clear rubrics to score relevance, faithfulness, and tone (watch out for self-bias, position bias, and verbosity bias).  
- **Comparative vs. Pointwise Eval:** Pairwise comparisons ("Is A better than B?") are often more reliable than arbitrary 1–5 scales.

### Inference Performance Metrics

- **TTFT (Time to First Token):** Governs perceived responsiveness (critical for chat/interactive UX).  
- **TPOT (Time Per Output Token):** Governs streaming reading speed.  
- **Total Latency \= TTFT \+ (TPOT × Output Tokens)**  
- **Optimization Levers:** Quantization, speculative decoding, KV-cache reuse, prompt caching, model routing (small model for easy queries, frontier model for hard ones).

---

## 3\. Actionable Rules & Heuristics

- **Do not fine-tune to solve a retrieval problem:** If the model lacks up-to-date company facts, fix your RAG pipeline first.  
- **Build an evaluation dataset before optimizing:** Without a golden eval set of 100–500 real failure modes, prompt tweaks are just vibes.  
- **Design for graceful degradation & guardrails:** Validate inputs (prompt injection, PII) and outputs (hallucination checks, JSON schema repair) at the application boundary.  
- **Use Model Routing:** Route 70–80% of simple/classification tasks to smaller, cheaper, faster models; reserve frontier models for complex reasoning.

---

## 4\. Anti-Patterns & Warning Signs

- **Vibe-Based Prompting:** Editing prompts based on 3 cherry-picked examples without running regression evals.  
- **Over-Indexing on Model Choice Over System Design:** Switching models every two weeks instead of improving chunking, retrieval, tool definitions, and UX feedback loops.  
- **Ignoring Token Economics at Scale:** Shipping a multi-step agent loop with huge system prompts without estimating cost per task.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"Why do you need fine-tuning here instead of better prompting, structured outputs, or RAG?"*  
2. *"What is your golden evaluation set, and how will you catch silent regressions when the model provider updates weights?"*  
3. *"What are your TTFT, p95 latency, and cost-per-request budgets—and where can you route to a smaller model?"*  
4. *"How does user feedback flow back into the evaluation and improvement loop?"*