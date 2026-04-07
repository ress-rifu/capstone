# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | ContextEvolve: Multi-Agent Context Compression for Systems Code Optimization |
| **Year** | 2026 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2602.02597) |
| **Authors** | Hongyuan Su, Yu Zheng, Yong Li |
| **DOI/URL** | https://arxiv.org/abs/2602.02597 |

---

## 1. Problem Statement

Automated systems code optimization using LLMs requires iterative search across a large solution space, but existing approaches either require parameter updates (infeasible with API-only access) or suffer from inefficient context use and undirected search. A training-free but search-efficient framework is needed that can leverage past optimization trajectories without incurring full RL training costs.

## 2. Key Contributions

- Proposes **ContextEvolve**, a multi-agent framework achieving reinforcement-learning-level search efficiency under strict parameter-blind (no gradient update) constraints.
- Decomposes optimization context into three orthogonal dimensions: a **Summarizer Agent** (semantic state via code-to-language abstraction), a **Navigator Agent** (optimization direction via trajectory analysis), and a **Sampler Agent** (experience distribution via prioritized exemplar retrieval).
- Outperforms SOTA baselines by 33.3% on the ADRS benchmark while reducing token consumption by 29.0%.

## 3. Methodology

ContextEvolve establishes a functional isomorphism with RL: the Summarizer maps to state representation, the Navigator to policy gradient estimation, and the Sampler to experience replay. Optimization operates entirely in a textual latent space using three coordinated agents communicating structured summaries. The Sampler implements **prioritized exemplar retrieval** analogous to Prioritized Experience Replay (PER) in RL, selecting past optimization trajectories by their estimated improvement utility. This enables principled, directed exploration without requiring gradient-based training. Evaluated on the ADRS systems performance benchmark with LLM-only API access.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| ADRS Benchmark | Systems code performance optimization | https://anonymous.4open.science/r/ContextEvolve-ACC |
| SWE-bench | Software issue resolution | https://www.swebench.com/ |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| ADRS (vs. SOTA baselines) | +33.3% performance improvement |
| Token consumption reduction | -29.0% vs. standard evolutionary methods |
| Prioritized Sampler contribution | +12.1% vs. random experience retrieval |
| Navigator trajectory analysis ablation | -9.8% without direction-guided navigation |

## 6. Relevance to Capstone Project

ContextEvolve's **prioritized exemplar retrieval** in the Sampler Agent is a direct implementation of **Prioritized Experience Replay** (PER) — one of the foundational replay strategies in data-efficient continual learning. The three-agent decomposition illustrates how experience replay can be modularized: state summarization (what was learned), policy extraction (which direction improves performance), and prioritized exemplar sampling (which past experiences to replay). The 33.3% improvement from optimal exemplar selection validates the hypothesis that intelligent experience selection is superior to random replay in data-efficiency-constrained settings.

## 7. Limitations & Future Work

- ContextEvolve is limited to systems code optimization; broader evaluation across diverse task types is needed.
- The multi-agent coordination overhead may limit real-time deployment.
- Future work could train a parametric meta-learner to replace the Navigator, removing the dependency on trajectory analysis quality.

---
*Record generated for Capstone Literature Review*
