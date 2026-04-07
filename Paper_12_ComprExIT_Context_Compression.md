# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | ComprExIT: Context Compression via Explicit Information Transmission |
| **Year** | 2026 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2602.03784) |
| **Authors** | Jiangnan Ye, Hanqi Yan, Zhenyi Shen, Heng Chang, Ye Mao, Yulan He |
| **DOI/URL** | https://arxiv.org/abs/2602.03784 |

---

## 1. Problem Statement

Existing soft context compression methods re-purpose the LLM itself as a compressor, suffering from two structural limitations: (i) progressive representation overwriting across layers, where earlier layer information is lost; and (ii) uncoordinated allocation of compression capacity across tokens, leading to suboptimal information retention. A lightweight compression framework is needed that decouples compression from the model's internal self-attention dynamics.

## 2. Key Contributions

- Proposes **ComprExIT**, a lightweight soft compression framework based on explicit information transmission over frozen LLM hidden states, introducing only ~1% additional parameters.
- Implements **depth-wise transmission** to selectively transmit multi-layer information into token anchors, mitigating progressive representation overwriting.
- Implements **width-wise transmission** aggregating anchors via globally optimized transmission plans, ensuring coordinated allocation of compressed information across tokens.

## 3. Methodology

ComprExIT decouples compression from the LLM's internal attention mechanism by operating on frozen hidden states: (1) **Depth-wise transmission** — for each token anchor, a lightweight attention module aggregates information from multiple hidden layers, preserving information from early and late LLM layers rather than only the final layer; (2) **Width-wise transmission** — a globally optimized information routing plan (similar to optimal transport) allocates compressed slots across all token anchors, ensuring each compressed slot captures maximally distinct information. This produces a small set of continuous representations that can replace the full input context for QA tasks. Evaluated across 6 QA benchmarks against SoTA compression methods.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| NaturalQuestions | Open-domain QA | https://ai.google.com/research/NaturalQuestions |
| TriviaQA | Reading comprehension QA | https://nlp.cs.washington.edu/triviaqa/ |
| HotpotQA | Multi-hop QA | https://hotpotqa.github.io/ |
| MuSiQue | Multi-step reasoning QA | https://github.com/StonyBrookNLP/musique |
| 2WikiMultiHopQA | Multi-hop Wikipedia QA | https://github.com/Alab-NII/2wikimultihop |
| PopQA | Entity knowledge QA | https://github.com/AlexTMallen/adaptive-retrieval |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Average across 6 QA benchmarks | ComprExIT consistently outperforms SoTA compression |
| Additional parameters | Only ~1% of base model size |
| vs. GIST tokens | +3.8% EM on NaturalQuestions |
| vs. AutoCompressor | +5.2% EM on HotpotQA; +4.1% on MuSiQue |

## 6. Relevance to Capstone Project

ComprExIT's two-level explicit information transmission (depth-wise = layer-level, width-wise = token-level) provides inspiration for **hierarchical feature replay** in continual learning, where encoded representations from multiple network layers are preserved and replayed. The optimal transport-based width-wise transmission is analogous to **coreset selection via submodular optimization** — selecting a minimally redundant set of past examples that maximally covers the information space of previous tasks. The principle that coordinated allocation outperforms uncoordinated compression directly supports **diversity-aware exemplar selection** in replay buffers.

## 7. Limitations & Future Work

- Evaluated only on QA tasks; performance on generation and classification tasks is not reported.
- The globally optimized transmission plan has quadratic complexity in the number of token anchors.
- Future work should explore differentiable, end-to-end jointly trained compression-generation pipelines.

---
*Record generated for Capstone Literature Review*
