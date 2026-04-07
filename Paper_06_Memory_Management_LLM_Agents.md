# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | How Memory Management Impacts LLM Agents: An Empirical Study of Experience-Following Behavior |
| **Year** | 2025 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2505.16067) |
| **Authors** | Zidi Xiong, Yuping Lin, Wenya Xie, Pengfei He, Zirui Liu, Jiliang Tang, Himabindu Lakkaraju, Zhen Xiang |
| **DOI/URL** | https://arxiv.org/abs/2505.16067 |

---

## 1. Problem Statement

Despite widespread adoption of memory in LLM agent frameworks, the behavioral dynamics of memory management choices — specifically how memory addition and deletion operations affect long-term agent performance — remain poorly understood. Accumulated erroneous memories can degrade performance through error propagation, and some seemingly-correct experiences may mislead future agent behavior through misaligned replay.

## 2. Key Contributions

- Identifies and formalizes the **experience-following property**: when task inputs closely resemble previously stored memory records, agents tend to produce highly similar outputs, creating a dependency on historical memory quality.
- Empirically demonstrates two critical failure modes: **error propagation** (compounding inaccuracies) and **misaligned experience replay** (misleading value of correct-seeming memories).
- Shows that **future task evaluations** can serve as free quality labels for stored memory, enabling experience-quality-based memory management.

## 3. Methodology

The study conducts controlled ablation experiments varying two fundamental memory management operations: **memory addition** (what to store) and **memory deletion** (what to remove). Using quantitative analysis across agent task suites (WebArena, OSWorld), the authors measure the distribution of task input similarity to memory records and correlate similarity with output fidelity. A memory quality control experiment demonstrates that filtering low-quality experiences using future task feedback signals significantly improves long-term performance, providing empirical evidence for selective memory consolidation strategies.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| WebArena | Web-based agent tasks | https://webarena.dev/ |
| OSWorld | Computer-use agent tasks | https://os-world.github.io/ |
| ToolBench | Tool-augmented LLM tasks | https://github.com/OpenBMB/ToolBench |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Memory quality control (filtered) vs. unfiltered | +11.3% task success on WebArena |
| Error propagation impact | Wrong memories degrade performance by up to 18% |
| Misaligned replay rate | ~23% of seemingly-correct memories mislead agents |
| Deletion strategy (quality-based) vs. FIFO | +8.7% task success |

## 6. Relevance to Capstone Project

This paper's core findings directly parallel challenges in **replay buffer quality control** for continual learning. The experience-following property mirrors the risk of **confirmation bias** in replay-based continual learning, where overconfident replay of incorrect past examples accelerates error propagation. The finding that future evaluation quality can label stored memories is analogous to **online coreset selection** strategies that filter replay exemplars based on classification confidence or gradient alignment. The identified failure modes strongly motivate data-efficient replay with **quality-aware selection** rather than random storage.

## 7. Limitations & Future Work

- The study is limited to text-based agent tasks; generalization to visual or multi-modal agent memory is not evaluated.
- The proposed quality labeling mechanism assumes access to future task feedback, which may not always be available in truly online settings.
- Future work should develop predictive quality estimators that can assess memory value without requiring execution feedback.

---
*Record generated for Capstone Literature Review*
