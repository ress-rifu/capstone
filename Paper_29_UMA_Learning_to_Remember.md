# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Learning to Remember: End-to-End Training of Memory Agents for Long-Context Reasoning (UMA) |
| **Year** | 2026 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2602.18493) |
| **Authors** | Kehao Zhang, Shangtong Gui, Sheng Yang, Wei Chen, Yang Feng |
| **DOI/URL** | https://arxiv.org/abs/2602.18493 |

---

## 1. Problem Statement

Long-context LLMs and RAG systems process information passively, deferring state tracking, contradiction resolution, and evidence aggregation to query time — making them brittle under ultra-long streams with frequent updates. A proactive memory system is needed that performs online memory operations (CRUD: Create, Read, Update, Delete) during streaming, rather than passively accumulating all content for deferred processing.

## 2. Key Contributions

- Proposes the **Unified Memory Agent (UMA)**, an end-to-end RL framework unifying memory operations and question answering within a single policy, eliminating the separation between memory management and reasoning.
- Introduces a **dual memory representation**: a compact core summary for global context and a structured Memory Bank supporting explicit CRUD operations over key-value entries.
- Introduces **Ledger-QA**, a new diagnostic benchmark for continuous state tracking where answers are latent values derived from accumulated updates rather than local span retrieval.

## 3. Methodology

UMA maintains two memory components: (1) **Core Summary** — a compact representation of global context updated incrementally by the RL policy; and (2) **Memory Bank** — a structured key-value store where entries can be explicitly created, updated, reorganized, and deleted based on incoming stream content. The RL training objective combines task success (correct question answers) with memory efficiency rewards (penalizing unnecessary storage). UMA is evaluated across 13 datasets spanning three benchmark categories: Ledger-QA (continuous state tracking), Test-Time Learning (adaptive knowledge acquisition), and Accurate Retrieval (precision recall). The end-to-end training enables the agent to learn when proactive memory consolidation is needed.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| Ledger-QA (introduced) | Continuous state tracking in streams | arXiv:2602.18493 |
| Test-Time Learning benchmarks | Adaptive knowledge acquisition | Multiple sources |
| Standard Retrieval benchmarks | Factoid QA with retrieval | NQ, TriviaQA, etc. |
| 13 total datasets evaluated | Long-context reasoning & retrieval | Various |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Ledger-QA vs. long-context LLM baselines | UMA substantially outperforms |
| Ledger-QA vs. RAG baselines | UMA substantially outperforms |
| Test-Time Learning | UMA best among all methods |
| Accurate Retrieval | UMA competitive with retrieval-tuned baselines |
| Total benchmarks covered | 13 datasets across 3 categories |

## 6. Relevance to Capstone Project

UMA's **proactive CRUD memory operations** during streaming directly parallel **online exemplar management** in data-efficient continual learning: instead of reactive replay at training time, proactively update the replay buffer as new samples arrive — selectively creating entries for new classes, updating prototypes when better exemplars arrive, and deleting redundant or outdated examples. The RL-trained memory policy provides inspiration for **learned exemplar selection and management policies** rather than hand-designed heuristics (herding, random sampling). The dual-tier memory (core summary + structured bank) maps to **class prototype + individual exemplar** storage in hierarchical replay buffers.

## 7. Limitations & Future Work

- UMA training requires RL, which is computationally expensive and potentially unstable.
- The CRUD operation vocabulary may not cover all memory management patterns needed for complex scenarios.
- Future: develop lightweight, differentiable memory management policies that avoid full RL training for continual learning applications.

---
*Record generated for Capstone Literature Review*
