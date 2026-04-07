# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Inference Scaling for Long-Context Retrieval Augmented Generation |
| **Year** | 2024 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2410.04343) |
| **Authors** | Zhenrui Yue, Honglei Zhuang, Aijun Bai, Kai Hui, Rolf Jagerman, Hansi Zeng, Zhen Qin, Dong Wang, Xuanhui Wang, Michael Bendersky |
| **DOI/URL** | https://arxiv.org/abs/2410.04343 |

---

## 1. Problem Statement

Scaling inference computation for RAG systems — by increasing retrieved documents, generation steps, or in-context examples — can enhance LLM performance on knowledge-intensive tasks, but it is unclear how to optimally allocate limited computational budget across these dimensions. Predictive models for RAG performance under different inference configurations are needed to guide efficient resource allocation.

## 2. Key Contributions

- Investigates **inference scaling** for RAG by combining multiple strategies beyond simply increasing retrieved knowledge quantity: in-context learning, iterative prompting, and extended generation.
- Demonstrates that increasing inference computation leads to **nearly linear gains in RAG performance** when optimally allocated — establishing **inference scaling laws for RAG**.
- Develops a **computation allocation model** that predicts RAG performance across inference configurations, enabling optimal parameter selection under budget constraints.

## 3. Methodology

The study evaluates combinations of three scaling dimensions: (1) **retrieval scaling** — increasing the number of retrieved documents (k=1 to k=100); (2) **in-context learning scaling** — providing more few-shot examples; and (3) **generation scaling** — using iterative refinement prompting. For each combination, RAG performance is measured on 5 long-context QA benchmarks. A parametric model is fit to the observed performance-compute trade-off curves, establishing scaling law coefficients. The model then predicts optimal allocation split across the three dimensions for any given computational budget, validated by comparing predictions against experimental measurements.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| Natural Questions (NQ) | Open-domain QA | https://ai.google.com/research/NaturalQuestions |
| TriviaQA | Fact retrieval QA | https://nlp.cs.washington.edu/triviaqa/ |
| HotpotQA | Multi-hop QA | https://hotpotqa.github.io/ |
| PopQA | Open-domain entity QA | https://github.com/AlexTMallen/adaptive-retrieval |
| 2WikiMultiHopQA | Multi-hop Wikipedia QA | https://github.com/Alab-NII/2wikimultihop |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Inference scaling gain | **Nearly linear** RAG performance gains with compute |
| Optimal allocation vs. naive scaling | +58.9% improvement on benchmark datasets |
| Scaling law fit accuracy | High predictive accuracy (R² > 0.92) |
| Key finding | Retrieval scaling most effective at low budgets; generation scaling at high budgets |

## 6. Relevance to Capstone Project

The **inference scaling laws for RAG** directly parallel **data scaling laws for replay buffers** in continual learning: how does model performance scale as the replay buffer size grows? The near-linear scaling finding suggests that small initial investments in replay buffer size yield large performance gains, supporting the use of even minimal replay budgets in data-efficient continual learning. The computation allocation model provides a template for **adaptive buffer sizing** — allocating more memory to harder tasks or classes with higher forgetting rates, similar to the optimal compute allocation across retrieval and generation dimensions.

## 7. Limitations & Future Work

- Scaling laws may not transfer across different LLM architectures or task types.
- Budget allocation assumes a fixed total inference compute; dynamic budgets are not modeled.
- Future: develop analogous scaling laws for replay buffers in continual learning to guide optimal exemplar allocation per task/class.

---
*Record generated for Capstone Literature Review*
