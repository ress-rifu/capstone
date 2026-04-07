# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Compressing Context to Enhance Inference Efficiency of Large Language Models (Selective Context) |
| **Year** | 2023 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | Proceedings of EMNLP 2023 (arXiv:2310.06201) |
| **Authors** | Yucheng Li, Bo Dong, Chenghua Lin, Frank Guerin |
| **DOI/URL** | https://arxiv.org/abs/2310.06201 |

---

## 1. Problem Statement

Large language models face challenges managing long documents and extended conversations due to significantly increased computational requirements — both in memory and inference time — and context truncation risks when inputs exceed the fixed context limit. An efficient method for pruning redundant information from input context is needed without sacrificing downstream task performance.

## 2. Key Contributions

- Proposes **Selective Context**, a method that enhances LLM inference efficiency by identifying and pruning redundant content from long inputs using self-information metrics derived from a small LM.
- Achieves **50% reduction in context cost**, resulting in **36% reduction in inference memory usage** and **32% reduction in inference time**, with only a minor drop of 0.023 in BERTscore faithfulness.
- Demonstrates generalizability across summarization, question answering, and response generation tasks with arXiv papers, news articles, and long conversations.

## 3. Methodology

Selective Context measures the **self-information** of each lexical unit (sentence or phrase) using a small auxiliary language model: low self-information tokens are redundant (predictable from context) and can be pruned. Units are ranked by self-information and the top-k most informative units are retained to form a condensed context. This pruning operates without any task-specific training signal — it is a general, plug-and-play approach applicable to any LLM. Evaluation covers four applications: arXiv paper summarization, news summarization, science QA, and conversational response generation, measuring BERTscore, faithfulness, and computational metrics.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| arXiv papers | Long document summarization | https://huggingface.co/datasets/scientific_papers |
| CNN/DailyMail | News summarization | https://huggingface.co/datasets/cnn_dailymail |
| SQuAD | Reading comprehension QA | https://rajpurkar.github.io/SQuAD-explorer/ |
| DailyDialog | Open-domain dialogue | https://huggingface.co/datasets/daily_dialog |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Context reduction achieved | **50%** reduction in input context length |
| Inference memory reduction | **36%** less memory versus full context |
| Inference time reduction | **32%** faster generation |
| BERTscore faithfulness drop | Only **0.023** — minor quality tradeoff |
| Task coverage | Summarization, QA, response generation |

## 6. Relevance to Capstone Project

Selective Context's self-information-based pruning provides a principled analogy for **exemplar selection** in data-efficient continual learning: just as high self-information tokens are most worth retaining in long contexts, high-information training examples (nearest to class decision boundaries, most uncertain, or most diverse from stored exemplars) are most worth retaining in replay buffers. The framework demonstrates that **50% reduction** in retained data incurs only minor performance loss — directly supporting the feasibility of extreme data efficiency (small replay buffers) for continual learning. The self-information metric is analogous to **sample uncertainty** or **gradient sensitivity** measures used in coreset selection algorithms.

## 7. Limitations & Future Work

- Self-information measurement using a small auxiliary LM introduces additional computational overhead (though minor).
- The approach is purely lexical; semantic-level redundancy detection may enable more aggressive pruning.
- Future work: apply self-information-based importance scoring to exemplar selection in replay buffers for continual learning.

---
*Record generated for Capstone Literature Review*
