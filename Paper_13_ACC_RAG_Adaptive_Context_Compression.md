# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Enhancing RAG Efficiency with Adaptive Context Compression (ACC-RAG) |
| **Year** | 2025 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2507.22931) |
| **Authors** | Shuyu Guo, Shuo Zhang, Zhaochun Ren |
| **DOI/URL** | https://arxiv.org/abs/2507.22931 |

---

## 1. Problem Statement

Retrieval-Augmented Generation (RAG) enhances LLMs with external knowledge but incurs significant inference costs due to lengthy retrieved contexts. Existing context compression methods apply fixed compression rates, causing over-compression for simple queries (losing important information) or under-compression for complex ones (retaining noise). An adaptive framework is needed that dynamically adjusts compression rate to input complexity.

## 2. Key Contributions

- Proposes **ACC-RAG** (Adaptive Context Compression for RAG), a framework that dynamically adjusts compression rates based on query-context complexity without sacrificing accuracy.
- Combines a **hierarchical compressor** generating multi-granular embeddings with a **context selector** retaining minimal sufficient information for each query.
- Achieves over 4× faster inference versus standard RAG while maintaining or improving accuracy on 5 QA datasets.

## 3. Methodology

ACC-RAG estimates query-context complexity from two signals: (1) query entropy (syntactic and semantic complexity of the question) and (2) retrieval confidence (whether top-k retrieved passages align strongly with the query). Based on these signals, the hierarchical compressor selects an appropriate compression ratio from a multi-granular embedding hierarchy, retaining only the most query-relevant semantic units. The context selector then applies lightweight attention to identify minimal sufficient evidence tokens. The framework is evaluated on Wikipedia-based corpora across 5 standard QA benchmarks, measuring both accuracy and inference latency. This "human-skimming" analogy guides the adaptive design.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| NaturalQuestions (NQ) | Open-domain QA | https://ai.google.com/research/NaturalQuestions |
| TriviaQA | Reading comprehension QA | https://nlp.cs.washington.edu/triviaqa/ |
| HotpotQA | Multi-hop reasoning QA | https://hotpotqa.github.io/ |
| WebQuestions | Factoid QA | https://huggingface.co/datasets/web_questions |
| 2WikiMultiHopQA | Multi-hop QA | https://github.com/Alab-NII/2wikimultihop |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Inference speed vs. standard RAG | >4× faster on average |
| EM accuracy vs. fixed-rate compression | ACC-RAG matches or exceeds across all 5 benchmarks |
| Compression ratio variance | Adapts from 10% to 80% based on query complexity |
| vs. Selective Context baseline | +2.1% EM on NQ; +3.4% EM on HotpotQA |

## 6. Relevance to Capstone Project

ACC-RAG's adaptive compression ratio — dynamically adjusted per input — directly parallels **adaptive memory budgeting** in data-efficient continual learning, where the number of stored exemplars per class is adjusted based on class complexity or uncertainty rather than being fixed uniformly. The hierarchical multi-granular compressor is analogous to **class-balanced exemplar sampling** with multi-scale feature preservation. The core principle — that optimal data retention rate depends on sample difficulty — justifies difficulty-weighted exemplar selection strategies (e.g., herding, iCaRL) over uniform random sampling in continual learning replay buffers.

## 7. Limitations & Future Work

- Complexity estimation relies on heuristics; a learned complexity predictor trained jointly with the compressor would be more principled.
- The framework is evaluated only on extractive QA; performance on generative tasks is unknown.
- Future work should explore online adaptation of compression rates in streaming data scenarios.

---
*Record generated for Capstone Literature Review*
