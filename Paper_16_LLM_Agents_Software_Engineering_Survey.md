# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Large Language Model-Based Agents for Software Engineering: A Survey |
| **Year** | 2024 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2409.02977) |
| **Authors** | Junwei Liu, Kaixin Wang, Yixuan Chen, Xin Peng, Zhenpeng Chen, Lingming Zhang, Yiling Lou |
| **DOI/URL** | https://arxiv.org/abs/2409.02977 |

---

## 1. Problem Statement

LLM-based agents are increasingly applied to Software Engineering (SE) tasks, but existing literature is fragmented across different SE subtasks and agent architectures. A comprehensive and systematic survey is needed to identify how LLM-based agents extend LLM versatility for SE through external resource and tool utilization, and how multi-agent systems address complex real-world SE challenges.

## 2. Key Contributions

- Presents a comprehensive survey of **124 papers** on LLM-based agents for SE, categorized from both SE and agent perspectives.
- Highlights how multi-agent systems with human interaction enable tackling complex SE problems that single agents cannot address.
- Discusses open challenges and future research directions for agentic SE, including long-horizon planning and memory management.

## 3. Methodology

Papers are collected from major venues (ICSE, FSE, ASE, NeurIPS, ICML, ACL) through systematic search and snowball sampling up to August 2024. The categorization approach covers two perspectives: **SE perspective** (code generation, testing, debugging, code review, project management) and **agent perspective** (tool use, planning, memory, multi-agent coordination). For each category, the survey analyzes the specific agent architecture employed, the memory mechanism used, and the evaluation methodology. The survey includes 124 papers with open-access repository maintenance.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| SWE-bench | Real software issue resolution | https://www.swebench.com/ |
| HumanEval | Code generation evaluation | https://github.com/openai/human-eval |
| BugsInPy | Python bug fixing | https://github.com/soarsmu/BugsInPy |
| Agent4SE Paper List | Community repository | https://github.com/FudanSELab/Agent4SE-Paper-List |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Survey Scope | 124 papers (SE + Agent perspectives) |
| Agent Type Distribution | ~60% single-agent; ~40% multi-agent systems |
| Dominant Memory Strategy | In-context + retrieval-augmented memory |
| Key Finding | Multi-agent + human interaction critical for complex SE |

## 6. Relevance to Capstone Project

This survey's analysis of agent memory mechanisms — particularly the shift from in-context to retrieval-augmented memory for long-horizon SE tasks — provides foundational motivation for **external memory buffers** in continual learning. The human-agent interaction loop (where human feedback improves agent behavior over time) is analogous to **online continual learning** where the model incrementally adapts to new task distributions with limited supervision. The identified challenge of agents forgetting prior SE task knowledge across sessions directly maps to the **catastrophic forgetting** problem addressed by replay-based continual learning.

## 7. Limitations & Future Work

- The survey does not provide empirical comparisons of different memory strategies; the analysis is qualitative.
- Coverage is limited to mid-2024; the rapid pace of agent development means many advances post-survey are uncharted.
- Future work should develop standardized benchmarks for evaluating long-horizon memory retention in SE agents.

---
*Record generated for Capstone Literature Review*
