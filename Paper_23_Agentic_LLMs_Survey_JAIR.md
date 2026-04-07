# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Agentic Large Language Models: A Survey |
| **Year** | 2025 |
| **Publisher** | arXiv / Journal of Artificial Intelligence Research (JAIR) |
| **Conference/Journal** | JAIR (DOI: 10.1613/jair.1.18675); arXiv:2503.23037 |
| **Authors** | Aske Plaat, Max van Duijn, Niki van Stein, Mike Preuss, Peter van der Putten, Kees Joost Batenburg |
| **DOI/URL** | https://doi.org/10.1613/jair.1.18675 |

---

## 1. Problem Statement

Agentic LLMs — models that reason, act, and interact — are becoming the cornerstone of AI system design, yet the literature is fragmented across disparate subfields. A structured survey is needed that organizes agentic LLM research along the three core capabilities (reason, act, interact), identifies cross-category synergies, and outlines an agenda for practical applications and societal implications.

## 2. Key Contributions

- Organizes agentic LLM literature by three fundamental capabilities: **(1) reasoning** (reflection, retrieval), **(2) acting** (action models, robots, tooluse), and **(3) interacting** (multi-agent systems, social simulation).
- Identifies cross-cutting synergies: retrieval enables tool use, reflection improves multi-agent collaboration, and reasoning benefits all categories.
- Provides a research agenda addressing medical diagnosis, logistics, financial analysis, and scientific research augmentation — with key safety, liability, and security concerns.

## 3. Methodology

This is a structured literature survey organized around the three-capability taxonomy. For reasoning, the authors review Chain-of-Thought prompting, ReAct, self-reflection, and retrieval-augmented reasoning. For acting, they analyze tool-use frameworks, robotic integration, and API calling. For interacting, they examine multi-agent coordination frameworks and emergent social behaviors in agent populations. A key insight is that agentic LLMs generate new training states through inference-time behavior — effectively a form of **online self-supervised continual learning** that allows models to keep improving without ever-larger datasets. The paper is published in JAIR, the premier AI research journal.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| Survey website | Living paper repository | https://askeplaat.github.io/agentic-llm-survey-site/ |
| AgentBench | Multi-task agent evaluation | https://github.com/THUDM/AgentBench |
| GAIA | General AI agent benchmark | https://huggingface.co/gaia-benchmark |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Survey Coverage | Comprehensive (2022–2025), 400+ papers |
| Self-generated training data | Solves "data wall" problem for continual LLM improvement |
| Cross-category synergy | Retrieval + reflection together > 2× benefit of each alone |
| Application domains | Medical, logistics, finance, scientific research |

## 6. Relevance to Capstone Project

The paper's observation that agentic LLMs overcome training data scarcity by **generating new training states through inference-time behavior** is a powerful insight for data-efficient continual learning: synthesized or augmented replay data (generated from learned distributions) can supplement real exemplar storage. The three-capability framework (reason-act-interact) maps to the **learn-consolidate-adapt** cycle in continual learning. The identified safety challenges of agentic systems taking real-world action mirror the risk of catastrophic forgetting — both represent uncontrolled updates that can undermine previously established system behavior.

## 7. Limitations & Future Work

- The survey's breadth means limited technical depth in any single sub-area.
- Safety, liability, and security challenges are identified but not resolved.
- Future: development of agentic systems with certified continual learning guarantees to prevent capability regression.

---
*Record generated for Capstone Literature Review*
