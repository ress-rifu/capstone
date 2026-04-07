# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | A Survey on the Memory Mechanism of Large Language Model based Agents |
| **Year** | 2024 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2404.13501) |
| **Authors** | Zeyu Zhang, Xiaohe Bo, Chen Ma, Rui Li, Xu Chen, Quanyu Dai, Jieming Zhu, Zhenhua Dong, Ji-Rong Wen |
| **DOI/URL** | https://arxiv.org/abs/2404.13501 |

---

## 1. Problem Statement

Large Language Model (LLM)-based agents require robust memory mechanisms to support self-evolving capabilities in long-term, complex agent-environment interactions. However, existing memory proposals are scattered across the literature without a holistic and systematic review, making it difficult to extract common effective design patterns. This paper addresses the lack of a unified taxonomy and synthesis of memory mechanisms for LLM agents.

## 2. Key Contributions

- Proposes a comprehensive taxonomy of memory types (sensory, short-term, long-term) and operations (write, management, read) for LLM-based agents.
- Surveys and categorizes existing memory designs focusing on how they are stored, organized, and retrieved.
- Reviews agent applications where memory plays a critical role and highlights future research directions with an open-access repository.

## 3. Methodology

The authors conduct a systematic survey of memory mechanisms in LLM-based agents by: (1) defining a formal framework for agent memory inspired by cognitive science, distinguishing sensory, short-term (in-context), and long-term (external) memory; (2) categorizing existing memory designs into unified read/write/management operations; (3) reviewing memory evaluation approaches including recall accuracy and downstream task performance; and (4) presenting an open repository to keep the survey current. No specialized deep learning architecture is proposed; the contribution is a structured synthesis of the field.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| Various QA benchmarks (NQ, HotpotQA, etc.) | Knowledge retrieval & QA | Multiple sources (benchmark-specific) |
| Agent-specific interactive environments (SWE-bench, WebArena) | Agent task completion | https://github.com/princeton-nlp/SWE-bench |
| Survey repository | — | https://github.com/nuster1128/LLM_Agent_Memory_Survey |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Survey Scope | Reviews 300+ papers on LLM agent memory (2022–2024) |
| Memory Types Covered | Sensory, Short-term (working), Long-term (episodic, semantic, procedural) |
| Key Finding | Retrieval-augmented memory significantly outperforms pure context extension for long-horizon tasks |

## 6. Relevance to Capstone Project

This survey directly informs the conceptual framework for **replay-based continual learning**, where memory mechanisms determine what experiences are stored, how they are organized, and when they are retrieved. The design principles for LLM agent memory (storage, management, retrieval) map directly onto the **experience replay buffer** design in continual learning: what samples to memorize, how to manage growing buffers, and how to select replay samples effectively to mitigate catastrophic forgetting.

## 7. Limitations & Future Work

- Survey scope focuses primarily on text-based LLM agents; memory for multi-modal or embodied agents is underexplored.
- Evaluation of memory systems lacks standardized benchmarks, making direct comparison difficult.
- Future directions include continual memory consolidation, causally grounded retrieval, and privacy-preserving memory management.

---
*Record generated for Capstone Literature Review*
