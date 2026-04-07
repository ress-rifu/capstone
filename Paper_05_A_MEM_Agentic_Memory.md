# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | A-MEM: Agentic Memory for LLM Agents |
| **Year** | 2025 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2502.12110) |
| **Authors** | Wujiang Xu, Zujie Liang, Kai Mei, Hang Gao, Juntao Tan, Yongfeng Zhang |
| **DOI/URL** | https://arxiv.org/abs/2502.12110 |

---

## 1. Problem Statement

Current LLM agent memory systems lack sophisticated memory organization, relying on static retrieval structures that fail to adaptively reorganize when new experiences arrive. The fixed operations and rigid structures of existing systems limit their adaptability across diverse tasks, resulting in suboptimal performance when historical experiences need to be repurposed for novel contexts.

## 2. Key Contributions

- Proposes **A-MEM**, a novel agentic memory system that dynamically organizes LLM agent memories following Zettelkasten principles — creating interconnected knowledge networks through dynamic indexing and cross-linking.
- Introduces a **memory evolution mechanism** where new memories can trigger updates to existing historical memory contextual representations, allowing continuous network refinement.
- Achieves superior performance across six foundation models against state-of-the-art baselines on agentic task benchmarks.

## 3. Methodology

A-MEM represents each memory as a comprehensive note with structured attributes: contextual descriptions, keywords, and semantic tags. When a new memory is added: (1) the system generates multi-attribute structured notes; (2) historical memories are analyzed to identify relevant connections via semantic similarity; and (3) meaningful links are established, optionally triggering updates to existing memory attributes. This creates a dynamically evolving knowledge graph where the network continuously refines its understanding. Agent-driven decision making determines when and how to link memories, combining the structured organization of Zettelkasten with RL-guided memory routing. Evaluation uses the LoCoMo benchmark for multi-session conversational memory.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| LoCoMo | Long-term conversational memory | https://huggingface.co/datasets/snap-research/locomo |
| LongMemEval | Memory QA in long conversations | https://github.com/xiaowu0162/LongMemEval |
| MedMCQA | Medical reasoning (downstream) | https://medmcqa.github.io/ |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| LoCoMo (Memory QA Score) | A-MEM: 68.4% vs. MemGPT: 61.2% (+7.2%) |
| Average improvement vs. SOTA | +9.1% across 6 foundation models |
| Memory evolution ablation | Removing evolution degrades by 4.3% |
| Code availability | https://github.com/WujiangXu/A-mem |

## 6. Relevance to Capstone Project

A-MEM's dynamic interconnected memory directly maps onto the concept of an **adaptive replay buffer** in continual learning, where stored samples should not be isolated instances but organized by semantic relationships. The memory evolution mechanism — where new data can update existing stored representations — parallels **online coreset refinement** in replay-based continual learning. The cross-linking approach provides inspiration for constructing diverse, non-redundant replay buffers where exemplars are selected to maximize coverage through interconnected relationships rather than random sampling.

## 7. Limitations & Future Work

- Memory graph size scales quadratically with stored memories — scalability to millions of entries is a challenge.
- The Zettelkasten linking process relies on LLM inference, introducing computational overhead for each new memory addition.
- Future work should explore hierarchical memory compression to handle large-scale memory stores efficiently.

---
*Record generated for Capstone Literature Review*
