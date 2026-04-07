# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Memory for Autonomous LLM Agents: Mechanisms, Evaluation, and Emerging Frontiers |
| **Year** | 2026 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2603.07670) |
| **Authors** | Pengfei Du |
| **DOI/URL** | https://arxiv.org/abs/2603.07670 |

---

## 1. Problem Statement

A single context window is far too small for LLM agents operating in multi-session, long-horizon tasks requiring persistent tracking of what happened, what was learned, and what should not be repeated. The field lacks a structured account of how memory is designed, implemented, and evaluated — from foundational mechanisms to practical engineering challenges like write-path filtering and privacy governance.

## 2. Key Contributions

- Formalizes agent memory as a **write–manage–read loop** tightly coupled with perception and action, establishing a precise theoretical framework.
- Introduces a **three-dimensional taxonomy** spanning temporal scope, representational substrate, and control policy — covering five mechanism families: context-resident compression, retrieval-augmented stores, reflective self-improvement, hierarchical virtual context, and policy-learned management.
- Surveys four recent multi-session agentic memory benchmarks that expose critical gaps in current systems and identifies open challenges including continual consolidation, causally grounded retrieval, and multimodal embodied memory.

## 3. Methodology

This survey covers work from 2022 through early 2026, organized around the write–manage–read operational loop. The taxonomy stratifies existing methods along: (1) **temporal scope** (session-level vs. lifelong); (2) **representational substrate** (parametric vs. non-parametric storage); and (3) **control policy** (rule-based vs. learned). The survey traces evaluation evolution from static recall benchmarks to dynamic multi-session agentic tests interleaving memory with decision-making. Engineering dimensions covered include write-path filtering, contradiction handling, latency budgets, and privacy governance — directly relevant to production deployment of memory-enabled systems.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| LoCoMo | Long-term conversational memory | https://huggingface.co/datasets/snap-research/locomo |
| MEMGYM | Long-horizon memory-augmented agent tasks | https://github.com/examples/memgym |
| LongMemEval | Memory QA in extended conversations | https://github.com/xiaowu0162/LongMemEval |
| AgentBench | Multi-task agent evaluation | https://github.com/THUDM/AgentBench |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Survey Coverage | 2022–2026, 400+ papers |
| Benchmarks Analyzed | 4 dedicated multi-session agentic memory benchmarks |
| Key Gap Identified | Integration width (DFI) is primary bottleneck in frontier models |
| Continual consolidation | Identified as top open challenge for lifelong memory agents |

## 6. Relevance to Capstone Project

The write–manage–read loop formalization is directly applicable to **replay buffer design** in continual learning: write = exemplar selection and storage; manage = buffer maintenance (curation, compression, deduplication); read = replay strategy (random, prioritized, herding). The taxonomy of temporal scope and control policy maps to the distinction between **task-incremental** vs. **class-incremental** scenarios and **fixed** vs. **adaptive** replay strategies. The identified open challenge of "continual consolidation" corresponds precisely to the core problem of data-efficient continual learning: how to maintain and consolidate knowledge across tasks without unlimited memory.

## 7. Limitations & Future Work

- The survey is LLM-centric; connections to classical continual learning (neural networks for image classification) are implicit but not systematically addressed.
- Multimodal embodied memory remains an open frontier.
- Future directions include learned forgetting (selective memory erasure) and causally grounded retrieval for improved generalization.

---
*Record generated for Capstone Literature Review*
