# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | FeatureBench: Benchmarking Agentic Coding for Complex Feature Development |
| **Year** | 2026 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2602.10975) |
| **Authors** | Qixing Zhou, Jiacheng Zhang, Haiyang Wang, Rui Hao, Jiahe Wang, Minghao Han, Yuxue Yang, Shuzhe Wu, Feiyang Pan, Lue Fan, Dandan Tu, Zhaoxiang Zhang |
| **DOI/URL** | https://arxiv.org/abs/2602.10975 |

---

## 1. Problem Statement

Existing agentic coding benchmarks cover a limited task scope (e.g., bug fixing within a single PR) and rely on non-executable evaluations or lack automated update mechanisms to prevent data leakage. A benchmark is needed that evaluates end-to-end, feature-oriented software development across multiple commits and PRs — the realistic unit of industrial software development.

## 2. Key Contributions

- Proposes **FeatureBench**, a benchmark evaluating agentic coding performance in end-to-end, feature-oriented software development spanning multiple commits and PRs.
- Introduces an **execution-based evaluation protocol** with scalable test-driven task derivation that automatically identifies feature-level tasks from code repositories with minimal human effort.
- Curates 200 challenging evaluation tasks and 3825 executable environments from 24 open-source repositories; reveals that even SOTA agents (Claude 4.5 Opus, 74.4% on SWE-bench) succeed on only **11.0%** of FeatureBench tasks.

## 3. Methodology

FeatureBench traces unit tests along a dependency graph to identify feature-level coding tasks spanning multiple commits and PRs, ensuring: (1) tasks require understanding cross-commit feature intent; (2) separation preserves functioning of other features; and (3) evaluation is fully automated via test execution. The automated collection toolkit enables continual benchmark updating to prevent data leakage. The benchmark measures **resolved rate** — the percentage of tasks where all related unit tests pass after agent-generated code submission. This design makes it naturally extensible and usable for agent training.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| FeatureBench (introduced) | Feature-level agentic coding | arXiv:2602.10975 |
| 200 tasks, 3825 environments | Multi-commit feature development | 24 open-source GitHub repos |
| SWE-bench Verified (comparison) | Single-PR bug fixing | https://www.swebench.com/ |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Claude 4.5 Opus on FeatureBench | 11.0% resolved rate |
| Claude 4.5 Opus on SWE-bench | 74.4% resolved rate |
| Performance gap | 63.4 percentage points — FeatureBench is significantly harder |
| Scalability | Automated pipeline continuously adds new tasks |

## 6. Relevance to Capstone Project

FeatureBench's dramatic performance gap (74.4% → 11.0%) when moving from single-PR to multi-PR feature tasks is a powerful empirical demonstration of **task-level forgetting** — the agent that masters individual subtasks catastrophically fails when required to integrate knowledge across multiple sequential development stages. This directly motivates **data-efficient continual learning** approaches that maintain the ability to solve prior tasks while learning new ones. The automated benchmark construction pipeline also provides inspiration for **dynamic evaluation** of continual learning systems where tasks are continuously added from real data streams.

## 7. Limitations & Future Work

- Coverage limited to Python open-source repositories; industrial proprietary codebases are not represented.
- Automated test derivation may miss some valid feature implementations that satisfy intent but differ in code structure.
- Future work: use FeatureBench environments for training continual learning agents that accumulate feature-development expertise.

---
*Record generated for Capstone Literature Review*
