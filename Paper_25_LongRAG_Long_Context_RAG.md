# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | LongRAG: Enhancing Retrieval-Augmented Generation with Long-context LLMs |
| **Year** | 2024 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2406.15319) |
| **Authors** | Ziyan Jiang, Xueguang Ma, Wenhu Chen |
| **DOI/URL** | https://arxiv.org/abs/2406.15319 |

---

## 1. Problem Statement

Traditional RAG systems rely on short retrieval units (~100-word Wikipedia paragraphs), forcing retrievers to search massive corpora for "needle" units while readers process only short fragments. This imbalanced "heavy retriever / light reader" design wastes modern LLM capability and introduces hard negatives from context loss. A redesigned RAG framework that leverages long-context LLMs more effectively is needed.

## 2. Key Contributions

- Proposes **LongRAG**, a "long retriever + long reader" framework that processes the entire Wikipedia corpus into **4K-token units** by grouping related documents, drastically reducing the total number of retrieval units.
- Demonstrates that reducing unit sizes forces retrievers to search better, leading to improved retrieval without training — only fewer but richer retrieval units are needed.
- Achieves **EM of 62.7% on NQ and 64.3% on HotpotQA without any training**, on par with fully-trained SOTA models, using only a few (<8) top retrieved units.

## 3. Methodology

LongRAG groups related Wikipedia documents (by hyperlinks and topic proximity) into 4K-token units, reducing total unit count from ~22M (100-word chunks) to ~600K (4K-token groups). This radical reduction makes dense retrieval more tractable and improves recall significantly. The long reader (GPT-4 with 128K context) then processes all retrieved units simultaneously without chunking or re-ranking. For non-Wikipedia datasets (Qasper, MultiFieldQA), each document is treated as a single long unit. The framework requires no additional training: existing off-the-shelf retrievers and LLMs are used directly.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| NaturalQuestions (NQ) | Open-domain QA | https://ai.google.com/research/NaturalQuestions |
| HotpotQA | Multi-hop QA | https://hotpotqa.github.io/ |
| Qasper | Scientific QA | https://huggingface.co/datasets/allenai/qasper |
| MultiFieldQA-en | Multi-domain long-doc QA | https://huggingface.co/datasets/THUDM/LongBench |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| NQ (Exact Match, no training) | **62.7%** EM |
| HotpotQA (Exact Match, no training) | **64.3%** EM |
| Comparison to fully-trained SOTA | **On par** with fully supervised methods |
| Qasper (F1) | 25.9% (strong for zero-shot) |
| MultiFieldQA-en (F1) | 57.5% |

## 6. Relevance to Capstone Project

LongRAG's core innovation — reducing the number of stored retrieval units while increasing their information density — is directly analogous to **memory consolidation** strategies in replay-based continual learning. Storing fewer but richer (4K-token) exemplars rather than many small (100-word) fragments mirrors storing **class-level feature prototypes** rather than individual image pixels in continual learning memory systems. The "no training required" result demonstrates that intelligent data organization can compensate for reduced data quantity — a key motivation for data-efficient continual learning where large buffers are not feasible.

## 7. Limitations & Future Work

- The 4K-token unit size requires long-context LLMs (GPT-4, Claude); smaller models cannot leverage this approach.
- Grouping strategy is heuristic (hyperlink-based); learned grouping may improve unit quality.
- Future: apply document grouping principles to exemplar clustering in replay buffers, organizing past class examples into denser, more informative memory units.

---
*Record generated for Capstone Literature Review*
