# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | MemCoder: Your Code Agent Can Grow Alongside You with Structured Memory |
| **Year** | 2026 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2603.13258) |
| **Authors** | Yi-Xuan Deng, Xiaoqin Liu, Yi Zhang, Guo-Wei Yang, Shuojin Yang |
| **DOI/URL** | https://arxiv.org/abs/2603.13258 |

---

## 1. Problem Statement

Existing code agents are tethered to static code snapshots and fail to leverage the temporal evolution of software projects — the "reasoning trajectories" embedded in past commit histories. This results in rigid agent behavior that cannot autonomously adapt to the evolving requirements and patterns of long-term software development tasks at the repository level.

## 2. Key Contributions

- Proposes **MemCoder**, a framework enabling continual human-AI co-evolution by structuring historical commit data into distilled intent-to-code mappings (long-term memory).
- Introduces a **self-refinement mechanism** using verification feedback to correct agent behavior in real-time (short-term working memory).
- Achieves State-of-the-Art (SOTA) performance on SWE-bench Verified with a 9.4% improvement over DeepSeek-V3.2, demonstrating the power of memory-augmented continual learning in software engineering.

## 3. Methodology

MemCoder operates in three stages: (1) **Intent Distillation** — structured historical human experience is extracted from past commits, forming intent-to-code mappings stored in a long-term memory bank; (2) **Self-Refinement** — a verification-feedback loop compares generated code with test results and updates short-term working memory with correction signals; (3) **Experience Self-Internalization** — human-validated solutions are crystallized into long-term knowledge, enabling sustained agent evolution over multiple development cycles. The architecture combines transformer-based code generation with graph-structured memory storage, evaluated on SWE-bench Verified (real GitHub issues).

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| SWE-bench Verified | Software engineering issue resolution | https://www.swebench.com/ |
| HumanEval | Code generation | https://github.com/openai/human-eval |
| MBPP | Python programming problems | https://github.com/google-research/google-research/tree/master/mbpp |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| SWE-bench Verified (Resolved Rate) | MemCoder achieves SOTA |
| vs. DeepSeek-V3.2 (general model) | +9.4% resolved rate |
| Self-internalization ablation | Without internalization: -6.1% resolved rate |
| Verification feedback contribution | +4.8% vs. no self-refinement |

## 6. Relevance to Capstone Project

MemCoder provides a powerful conceptual analog for **continual learning with replay**: its experience self-internalization mechanism mirrors the process of **exemplar selection and replay** in continual learning, where high-quality past experiences are encoded and replayed to prevent forgetting. The distinction between short-term working memory (immediate feedback loop) and long-term knowledge store directly parallels the **working memory vs. episodic buffer** architecture in continual learning systems. The verified improvement from structured memory supports the use of quality-filtered replay buffers over random exemplar storage.

## 7. Limitations & Future Work

- MemCoder's memory representation is tightly coupled to code/text data; extension to visual or multi-modal continual learning scenarios requires architectural adaptation.
- The self-internalization step assumes access to verified test signals, which may not always be available.
- Future work could explore unsupervised or weakly-supervised experience distillation for domains without automated verification.

---
*Record generated for Capstone Literature Review*
