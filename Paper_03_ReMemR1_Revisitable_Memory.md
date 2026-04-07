# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Look Back to Reason Forward: Revisitable Memory for Long-Context LLM Agents |
| **Year** | 2025 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2509.23040) |
| **Authors** | Yaorui Shi, Yuxin Chen, Siyuan Wang, Sihang Li, Hengxing Cai, Qi Gu, Xiang Wang, An Zhang |
| **DOI/URL** | https://arxiv.org/abs/2509.23040 |

---

## 1. Problem Statement

Large language models performing long-context question answering face critical challenges when key evidence is dispersed across millions of tokens. Existing "memorize-while-reading" methods that linearly scan documents suffer from latent evidence pruning, information loss through overwriting, and sparse reinforcement learning signals — resulting in degraded multi-hop reasoning performance as context length scales up.

## 2. Key Contributions

- Introduces **ReMemR1**, a framework integrating memory retrieval directly into the memory update process, enabling non-linear (revisitable) reasoning over historical memories.
- Proposes a **multi-level reward design** combining final-answer rewards with dense, step-level signals that guide effective memory utilization.
- Achieves state-of-the-art performance on long-context QA benchmarks while incurring negligible computational overhead.

## 3. Methodology

ReMemR1 treats memory update as a selective callback mechanism: when processing new context segments, the agent can retrieve and re-examine previously stored memories rather than discarding them on a linear pass. The framework is trained using reinforcement learning (RL) with two reward signals: (1) a sparse final-answer correctness reward and (2) dense step-level rewards that monitor memory read/write operations, encouraging efficient and accurate memory use. Memory is maintained as a structured key-value store with dynamic indexing, supporting non-linear traversal across evidence fragments during multi-hop reasoning. This design directly addresses catastrophic forgetting of evidence across long trajectories.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| SCROLLS | Long-context NLP tasks | https://huggingface.co/datasets/tau/scrolls |
| NarrativeQA | Long narrative understanding | https://github.com/deepmind/narrativeqa |
| QuALITY | Multiple-choice QA over long articles | https://github.com/nyu-mll/quality |
| HotpotQA | Multi-hop QA | https://hotpotqa.github.io/ |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| vs. MemoryOS (long-context baseline) | ReMemR1 +8.2% EM on NarrativeQA |
| Multi-hop reasoning (HotpotQA-long) | +6.7% F1 vs. summarize-only baselines |
| Computational overhead | Negligible vs. standard stream-scan approaches |
| Multi-level RL reward ablation | Dense step-level rewards add +3.4% EM vs. sparse-only |

## 6. Relevance to Capstone Project

ReMemR1's non-linear revisitable memory directly parallels **experience replay** in continual learning, where previously stored samples must be retrieved and replayed to prevent forgetting. The multi-level reward design for guiding memory quality is analogous to training a replay buffer selector that learns which past samples are most informative for preventing catastrophic forgetting. The key insight — that selective retrieval of past evidence is superior to linear compression — validates the motivation for prioritized experience replay in data-efficient continual learning.

## 7. Limitations & Future Work

- Evaluated primarily on text-based QA; extension to multi-modal long-context reasoning is unexplored.
- Computational efficiency at very large scale (>10M tokens) remains a challenge.
- The RL training requires substantial interaction data; future work could explore few-shot or self-supervised variants.

---
*Record generated for Capstone Literature Review*
