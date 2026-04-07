# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | From Laboratory to Real-World Applications: Benchmarking Agentic Code Reasoning at the Repository Level (RepoReason) |
| **Year** | 2026 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2601.03731) |
| **Authors** | Jia Li, Yuxin Su, Michael R. Lyu |
| **DOI/URL** | https://arxiv.org/abs/2601.03731 |

---

## 1. Problem Statement

Existing benchmarks for code agents fluctuate between isolated code snippets and black-box evaluation, failing to capture repository-level logical reasoning — maintaining consistency across massive, real-world, interdependent file systems. A white-box diagnostic benchmark is needed that eliminates memorization effects while preserving authentic logical complexity for rigorous agent evaluation.

## 2. Key Contributions

- Presents **RepoReason**, a white-box diagnostic benchmark for abductive assertion verification at the repository level, designed to avoid model memorization via an execution-driven mutation framework.
- Introduces a fine-grained diagnostic system using **dynamic program slicing** with three orthogonal metrics: ESV (reading load), MCL (simulation depth), and DFI (integration width).
- Evaluates frontier models (Claude-4.5-Sonnet, DeepSeek-v3.1-Terminus) revealing that **integration width (DFI)** — the aggregation of information from multiple files — is the primary cognitive bottleneck for current agents.

## 3. Methodology

RepoReason's mutation framework uses the execution environment as a semantic oracle: it mutates code assertions and regenerates ground-truth states by running the mutated code, ensuring that correct answers require understanding the actual logical flow rather than pattern matching. Dynamic program slicing then traces which variables and functions each assertion depends on, computing: **ESV** (how many lines must be read), **MCL** (how deeply nested the reasoning must go), and **DFI** (how many disparate file regions must be integrated). Frontier models are evaluated in a controlled single-context window setting on these mutated benchmarks.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| RepoReason (introduced) | Repository-level abductive assertion verification | arXiv:2601.03731 |
| SWE-bench | Real issue resolution (comparison baseline) | https://www.swebench.com/ |
| Python GitHub Repos | Source of benchmark tasks | https://github.com/ |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Claude-4.5-Sonnet DFI bottleneck | Primary cognitive limitation identified |
| DeepSeek-v3.1-Terminus | Competitive on ESV/MCL but fails at high DFI |
| Integration width (DFI) vs. ESV ranking | DFI most predictive of task failure |
| Mutation-based memorization elimination | Prevents data contamination from training |

## 6. Relevance to Capstone Project

RepoReason's three-dimensional diagnostic framework (reading load, simulation depth, integration width) provides inspiration for evaluating **continual learning** systems beyond simple accuracy: a model might retain "reading load" knowledge (simple class features) but fail at "integration width" tasks (cross-task feature disambiguation). The finding that **integration width is the primary bottleneck** directly maps to the challenge of **inter-task interference** in class-incremental learning — the classifier must integrate features from all seen tasks simultaneously. This justifies replay strategies that specifically target cross-task discrimination rather than just within-task retention.

## 7. Limitations & Future Work

- RepoReason is limited to Python repositories; multi-language settings are not covered.
- The abductive reasoning format may not fully capture generative code quality.
- Future work: extend to dynamic reasoning where agents must interactively query the execution environment rather than static assertion verification.

---
*Record generated for Capstone Literature Review*
