# LLM Engineer's Handbook

**Authors:** Paul Iusztin & Maxime Labonne  
**Domain Lens:** End-to-End LLMOps, Production RAG Pipelines, Fine-Tuning (SFT/DPO), Feature/Training/Inference Architecture  
**Skill Binding:** `/cto` / `/architect` (within `/boardroom`)

---

## 1\. Core Thesis & When to Invoke This Lens

Shipping an LLM product from concept to production requires **engineering discipline, not just notebooks**. Cleanly separating **Feature, Training, and Inference pipelines (the FTI architecture)** turns fragile prototypes into reproducible, observable, scalable LLM systems.

**Invoke this book's lens when:**

- Architecting an end-to-end production LLM or RAG platform from scratch.  
- Designing data ingestion, cleaning, chunking, and embedding pipelines.  
- Deciding when and how to run Supervised Fine-Tuning (SFT) and Preference Alignment (DPO).  
- Setting up LLMOps tooling: experiment tracking, prompt registries, evaluation, and observability.

---

## 2\. Key Frameworks & Mental Models

### The FTI Architecture (Feature, Training, Inference)

1. **Feature Pipeline:** Ingests raw data → cleans/normalizes → chunks → embeds → writes to vector/feature store.  
2. **Training Pipeline:** Consumes versioned datasets → runs SFT/LoRA or DPO alignment → evaluates → pushes model to registry.  
3. **Inference Pipeline:** Accepts user query → runs query expansion/retrieval/reranking → assembles prompt → invokes model → logs traces for observability.

### Production Advanced RAG Pipeline

- **Pre-retrieval:** Query expansion, multi-query generation, metadata filtering, self-querying.  
- **Retrieval:** Hybrid search (dense vector \+ sparse BM25 keyword search).  
- **Post-retrieval:** **Cross-encoder Reranking** (often the single highest-ROI quality upgrade in RAG).

### Alignment Progression

- **SFT (Supervised Fine-Tuning):** Teaches format, tone, and instruction-following.  
- **DPO (Direct Preference Optimization):** Aligns outputs toward preferred vs. rejected responses without the complexity of full RLHF/PPO.

---

## 3\. Actionable Rules & Heuristics

- **Decouple ingestion from inference:** Never chunk or embed documents synchronously during a user request.  
- **Use Hybrid Search \+ Reranking as your production baseline:** Pure dense vector search misses exact acronyms, IDs, and part numbers.  
- **Version everything in LLMOps:** Track prompt templates, chunk sizes, embedding models, dataset versions, and model hyperparameters together.  
- **Use QLoRA/PEFT before full fine-tuning:** Delivers near-full fine-tuning quality at a fraction of GPU memory and cost.

---

## 4\. Anti-Patterns & Warning Signs

- **Monolithic Notebook Pipelines:** Coupling scraping, chunking, training, and inference inside one untestable script.  
- **Fixed-Size Naive Chunking:** Splitting documents arbitrarily by character count without respecting semantic boundaries (headers, paragraphs, code blocks).  
- **Skipping Reranking & Observability:** Adding more documents to a vector DB expecting better answers without inspecting retrieved chunks.

---

## 5\. Boardroom Challenge Questions

When evaluating a proposal, `/cto` should ask:

1. *"Are your Feature, Training, and Inference pipelines cleanly decoupled so they can scale and deploy independently?"*  
2. *"Are you using hybrid search \+ reranking, and have you actually inspected the top-k retrieved chunks for failure cases?"*  
3. *"How are you versioning prompts, chunking strategies, and embedding models so results are reproducible?"*  
4. *"If you fine-tune today, what is your dataset curation strategy and ongoing maintenance cost?"*