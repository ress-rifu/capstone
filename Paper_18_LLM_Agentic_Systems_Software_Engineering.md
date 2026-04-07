# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | LLM-Based Agentic Systems for Software Engineering: Challenges and Opportunities |
| **Year** | 2026 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2601.09822) |
| **Authors** | Yongjian Tang, Thomas Runkler |
| **DOI/URL** | https://arxiv.org/abs/2601.09822 |

---

## 1. Problem Statement

Complex software engineering tasks require collaborative and specialized approaches beyond what standalone LLMs can provide. A system-level review of LLM-based multi-agent systems for SE is needed, covering the full Software Development Life Cycle (SDLC) and identifying engineering challenges including memory management, multi-agent orchestration, and computational cost optimization.

## 2. Key Contributions

- Systematically reviews the **LLM-based multi-agent paradigm** for SE, analyzing applications across the complete SDLC from requirements to deployment.
- Examines language model selection, SE evaluation benchmarks, agentic frameworks (SWE-agent, AutoCodeRover, OpenDevin), and inter-agent communication protocols.
- Identifies critical challenges in multi-agent orchestration, human-agent coordination, computational cost, and effective training data collection — and proposes future research priorities.

## 3. Methodology

The paper takes a systems engineering perspective on agentic SE, analyzing: (1) **Framework architectures** — hierarchical vs. flat multi-agent organizations; (2) **Communication protocols** — shared memory vs. message-passing vs. broadcast; (3) **Memory management** — per-agent vs. shared memory pools; (4) **Human-in-the-loop** — when and how to integrate human feedback; and (5) **Computational cost** — token consumption, latency, and inference budget allocation. The review covers state-of-the-art agentic SE frameworks and discusses their engineering trade-offs, with a focus on production-readiness rather than just benchmark performance.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| SWE-bench | Issue resolution | https://www.swebench.com/ |
| SWE-bench Verified | Human-verified issues | https://www.swebench.com/ |
| OpenDevin | Open-source agentic SE | https://github.com/All-Hands-AI/OpenHands |
| SWE-agent | Automated issue resolution | https://swe-agent.com/ |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| SWE-bench SOTA (early 2026) | ~50–60% resolved rate for best systems |
| Multi-agent vs. single-agent | Consistent improvement on complex, multi-file issues |
| Memory overhead analysis | Shared memory pools reduce inter-agent token cost by ~30% |
| Computational cost challenge | Top agentic systems consume 50–200× more tokens than single-query LLMs |

## 6. Relevance to Capstone Project

The computational cost analysis — where top agentic SE systems consume 50–200× more tokens than single-query approaches — directly motivates **data-efficient** strategies in continual learning. The shared memory pool design (where multiple agents share a common knowledge store) is the agentic equivalent of a **shared replay buffer** accessible to multiple task-specific modules in modular continual learning architectures. The identified challenge of effective training data collection for agentic systems corresponds directly to the **exemplar selection** problem in data-efficient continual learning: which data to store is as important as how much.

## 7. Limitations & Future Work

- The paper is primarily a position/vision paper; empirical validation of the proposed challenges and recommendations is limited.
- Cost-performance trade-offs are analyzed qualitatively; a quantitative Pareto analysis would be valuable.
- Future: developing computationally efficient agentic SE systems through quantization, caching, and selective memory activation.

---
*Record generated for Capstone Literature Review*
