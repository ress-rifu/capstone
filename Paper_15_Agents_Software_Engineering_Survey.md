# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Agents in Software Engineering: Survey, Landscape, and Vision |
| **Year** | 2024 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2409.09030) |
| **Authors** | Yanlin Wang, Wanjun Zhong, Yanxian Huang, Ensheng Shi, Min Yang, Jiachi Chen, Hui Li, Yuchi Ma, Qianxiang Wang, Zibin Zheng |
| **DOI/URL** | https://arxiv.org/abs/2409.09030 |

---

## 1. Problem Statement

Large Language Models are being increasingly combined with software engineering (SE) tasks through agent frameworks, but there is a lack of a systematic survey that organizes existing works by how they apply LLM-based agent technologies. In particular, the perception, memory, and action modules of LLM-based agents — and how they interact across the full SE lifecycle — have not been comprehensively categorized.

## 2. Key Contributions

- Conducts the **first comprehensive survey** combining LLM-based agents with SE, collecting and categorizing 124 papers from both the SE perspective (task types) and agent perspective (module functions).
- Presents a **three-module framework** for LLM-based agents in SE: **perception** (input understanding), **memory** (knowledge retention), and **action** (task execution).
- Identifies current challenges in the field and outlines future research opportunities, with an open repository for the community.

## 3. Methodology

The survey collects 124 papers through systematic search and snowball sampling, classifying them along two orthogonal axes: (1) **SE perspective** — covering requirements, design, implementation, testing, maintenance, and management phases; and (2) **agent perspective** — analyzing how perception (code/text/multi-modal inputs), memory (in-context, external retrieval, shared state), and action (tool use, code execution, API calls) modules are designed for each SE task. The memory module analysis is particularly relevant, examining how episodic, semantic, and procedural memory types are employed across different SE applications.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| SWE-bench | Issue resolution | https://www.swebench.com/ |
| HumanEval | Code generation | https://github.com/openai/human-eval |
| Awesome-Agent4SE | Paper repository | https://github.com/DeepSoftwareAnalytics/Awesome-Agent4SE |
| DefextsPlus | Bug detection/repair | https://github.com/dbgbench/dbgbench |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Papers Surveyed | 124 papers on LLM agents + SE |
| SE Phase Coverage | Requirements through Maintenance (full SDLC) |
| Memory Module Finding | External retrieval is dominant; in-context limited by window size |
| Key Challenge | Long-horizon memory management for multi-session SE tasks |

## 6. Relevance to Capstone Project

The perception-memory-action framework for SE agents directly parallels the **sense-store-replay** loop in continual learning systems. The memory module analysis — showing that in-context memory is insufficient for long-horizon SE tasks and external retrieval is preferred — mirrors the motivation for **external replay buffers** in continual learning for image classification. The identified challenge of multi-session SE agents forgetting prior context is structurally identical to **catastrophic forgetting** in sequential task learning, validating the use of replay-based strategies as the appropriate solution.

## 7. Limitations & Future Work

- The survey covers papers up to mid-2024; rapid advances in LLM capability may already obsolete some findings.
- Multi-agent coordination protocols and communication overhead are not deeply analyzed.
- Future work should focus on continual/lifelong learning strategies for SE agents operating on evolving codebases.

---
*Record generated for Capstone Literature Review*
