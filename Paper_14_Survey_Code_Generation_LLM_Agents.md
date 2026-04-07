# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | A Survey on Code Generation with LLM-based Agents |
| **Year** | 2025 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2508.00083) |
| **Authors** | Yihong Dong, Xue Jiang, Jiaru Qian, Tian Wang, Kechi Zhang, Zhi Jin, Ge Li |
| **DOI/URL** | https://arxiv.org/abs/2508.00083 |

---

## 1. Problem Statement

Code generation powered by LLM-based agents represents a paradigm shift from snippet-level code completion to full Software Development Lifecycle (SDLC) automation. Existing surveys focus on standalone LLM code generation capabilities, lacking systematic coverage of the unique agentic properties — autonomy, expanded scope, and engineering practicality — that distinguish agent-based approaches from earlier techniques.

## 2. Key Contributions

- Provides the first systematic survey of **LLM-based code generation agents**, tracing the field from inception with a well-structured taxonomy covering single-agent and multi-agent architectures.
- Comprehensively covers applications across the full SDLC: requirements engineering, code generation, static analysis, testing, and debugging.
- Summarizes mainstream evaluation benchmarks, metrics, representative tools, and identifies key long-term research directions.

## 3. Methodology

The survey employs a three-property taxonomy — **autonomy** (self-managed workflow from decomposition to generation and debugging), **expanded task scope** (beyond snippet generation to full SDLC), and **engineering practicality** (system reliability, process management, tool integration). The review covers single-agent architectures (ReAct, AutoGPT-style planners) and multi-agent systems (collaborative coding, review-fix loops). Evaluation frameworks including SWE-bench, HumanEval, and MBPP are analyzed for coverage and limitations. The survey identifies core technical challenges like hallucination in complex codebases, long-horizon context management, and retrieval strategy design.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| SWE-bench | Real GitHub issue resolution | https://www.swebench.com/ |
| HumanEval | Function-level code synthesis | https://github.com/openai/human-eval |
| MBPP | Entry-level Python problems | https://github.com/google-research/google-research/tree/master/mbpp |
| CodeContests | Competitive programming | https://github.com/google-deepmind/code_contests |
| RepoEval | Repository-level code completion | https://github.com/microsoft/CodeBERT/tree/master/RepoCodeBERT |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Survey Coverage | 100+ papers on LLM-based code generation agents |
| SWE-bench SOTA (at survey time) | ~40–50% resolved rate for top agentic systems |
| Key bottleneck identified | Long-horizon context management and retrieval |
| Future direction | Continual/lifelong learning agents for evolving codebases |

## 6. Relevance to Capstone Project

The survey's identification of **long-horizon context management** as the core bottleneck in code agents directly parallels the challenge of **catastrophic forgetting** in continual learning — both require systems to retain and effectively leverage information from an ever-growing history. The multi-agent collaborative frameworks (where specialized agents handle different SDLC stages) mirror **task-incremental continual learning** architectures with dedicated modules per task. The emphasis on retrieval-based context augmentation as a solution to context limits provides justification for **replay-based approaches** as the preferred data-efficient strategy.

## 7. Limitations & Future Work

- Evaluation benchmarks (SWE-bench, HumanEval) remain largely static; real-world evolving codebases are under-represented.
- Integration with version control systems for continual codebase evolution is an open challenge.
- Future directions include lifelong/continual learning agents that accumulate coding knowledge across evolving project histories.

---
*Record generated for Capstone Literature Review*
