# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Memex(RL): Scaling Long-Horizon LLM Agents via Indexed Experience Memory |
| **Year** | 2026 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2603.04257) |
| **Authors** | Zhenting Wang, Huancheng Chen, Jiayun Wang, Wei Wei |
| **DOI/URL** | https://arxiv.org/abs/2603.04257 |

---

## 1. Problem Statement

LLM agents on long-horizon tasks are fundamentally limited by finite context windows: as trajectories grow, tool outputs and intermediate reasoning quickly become infeasible to retain in-context. Existing solutions (truncation, running summaries) are lossy because they compress or discard past evidence itself. A non-lossy solution that compresses context without discarding evidence is needed.

## 2. Key Contributions

- Introduces **Memex**, an indexed experience memory mechanism that maintains a compact working context of structured summaries with stable indices, while storing full-fidelity interactions in an external experience database.
- Proposes **MemexRL**, a reinforcement learning framework with reward shaping tailored to indexed memory usage, teaching the agent when to summarize, archive, index, and dereference past evidence.
- Provides theoretical analysis showing Memex preserves decision quality with bounded dereferencing while keeping effective in-context computation bounded as history grows.

## 3. Methodology

Memex separates agent memory into two tiers: (1) **Working context** — compact structured summaries (index + summary) that fit within the context window; and (2) **Experience database** — full-fidelity raw interaction records indexed for exact retrieval on demand. MemexRL trains the agent with reward shaping: write rewards guide which interactions to summarize vs. archive, index rewards encourage informative indexing for future retrieval, and read rewards (task success) train when to dereference indices for exact evidence. The theoretical analysis proves bounded dereferencing suffices to maintain near-optimal decision quality, with computational cost bounded O(log n) rather than O(n) for naive in-context storage.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| ALFWorld | Long-horizon interactive fiction | https://alfworld.github.io/ |
| WebArena | Long-horizon web agent tasks | https://webarena.dev/ |
| OSWorld | Long-horizon OS computer tasks | https://os-world.github.io/ |
| Custom long-horizon tasks | Extended multi-step reasoning | arXiv:2603.04257 |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Task success vs. summary-only baseline | Memex agent significantly higher on long-horizon tasks |
| Working context size | Substantially smaller with Memex vs. naive approach |
| Theoretical guarantee | O(log n) bounded dereferencing for decision quality |
| MemexRL training | Learns efficient write/read/index behavioral patterns |

## 6. Relevance to Capstone Project

Memex's two-tier memory architecture — compact summaries plus a full-fidelity external database — is a perfect conceptual analog for **hierarchical replay buffers** in continual learning: (1) **compressed class prototypes** (analogous to summaries in working context) for fast similarity computation during inference; and (2) **full exemplar database** (analogous to experience database) with exact image samples for gradient-level replay during training. The MemexRL reward shaping framework provides inspiration for **learned exemplar selection policies** in data-efficient continual learning, where the selection policy is trained (rather than hand-designed) to maximize retention of relevant past knowledge under memory constraints.

## 7. Limitations & Future Work

- The experience database grows unboundedly; a pruning strategy for outdated or low-value experiences is needed.
- MemexRL training requires long-horizon trajectories, which may be scarce in low-data settings.
- Future: apply indexed experience memory architecture to image classification continual learning with feature-level indexing for efficient retrieval.

---
*Record generated for Capstone Literature Review*
