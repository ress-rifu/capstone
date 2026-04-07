# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | From Human Memory to AI Memory: A Survey on Memory Mechanisms in the Era of LLMs |
| **Year** | 2025 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2504.15965) |
| **Authors** | Yaxiong Wu, Sheng Liang, Chen Zhang, Yichao Wang, Yongyue Zhang, Huifeng Guo, Ruiming Tang, Yong Liu |
| **DOI/URL** | https://arxiv.org/abs/2504.15965 |

---

## 1. Problem Statement

While prior AI memory surveys describe mechanisms in technical terms, there is no systematic analysis of the relationship between **human cognitive memory** (episodic, semantic, procedural) and **AI system memory** in LLMs. Understanding this relationship — and using human memory principles to inspire better AI memory design — is a largely unexplored but highly valuable research direction.

## 2. Key Contributions

- Conducts a **detailed analysis of human memory categories** (sensory, short-term working, long-term episodic/semantic/procedural) and systematically maps them to AI memory system components.
- Proposes a **three-dimensional categorization** of AI memory along: **object** (what is stored), **form** (how it is stored), and **time** (when it is stored/retrieved) — yielding an 8-quadrant taxonomy.
- Identifies open problems in AI memory including consolidation, interference, and forgetting — and outlines future directions inspired by human cognitive neuroscience.

## 3. Methodology

The survey draws on cognitive psychology and neuroscience literature on human memory (Atkinson-Shiffrin model, Baddeley's working memory, Tulving's episodic/semantic distinction) to classify AI memory mechanisms. The three-dimensional taxonomy (object × form × time) generates 8 octants, each populated with representative AI memory methods. Human memory phenomena — primacy/recency effects, context-dependent recall, interference, forgetting curves — are then mapped to analogous AI failures and motivate design improvements. The survey covers 200+ papers from both cognitive science and AI communities, representing a unique interdisciplinary synthesis.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| LoCoMo | Long-term conversational memory | https://huggingface.co/datasets/snap-research/locomo |
| LongMemEval | Memory in extended conversations | https://github.com/xiaowu0162/LongMemEval |
| PersonalityQA | Personality-consistent memory | Various |
| Cognitive Science benchmarks | Human memory experimental paradigms | N/A (lab studies) |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Survey Coverage | 200+ papers bridging cognitive science + AI |
| Taxonomy Completeness | 8-quadrant (object × form × time) classification |
| Key Human Memory Insight | Episodic memory + semantic consolidation = optimal long-term retention |
| AI Analogy | Episodic buffer (raw exemplars) + knowledge distillation = optimal continual learning |

## 6. Relevance to Capstone Project

This survey's cognitive science grounding is **directly and profoundly relevant** to replay-based continual learning. The human memory literature provides the theoretical foundation for experience replay: (1) **Episodic memory** (specific past events) → **replay buffer** storing individual training examples; (2) **Semantic memory** (generalized knowledge) → **class prototypes** or **distilled knowledge**; (3) **Consolidation during sleep** → **offline replay** at the end of each task; (4) **Forgetting curves** → **catastrophic forgetting** in neural networks; (5) **Interference** → **cross-task gradient interference**. The 8-quadrant taxonomy provides a principled framework for classifying all replay buffer design choices in data-efficient continual learning.

## 7. Limitations & Future Work

- The mapping from human to AI memory is primarily conceptual; empirical validation of cognitive-inspired designs is limited.
- The survey focuses on LLM memories and may not fully address visual memory systems relevant to image classification.
- Future: design continual learning systems explicitly guided by neuroscience insights (hippocampal replay, cortical consolidation) for image classification.

---
*Record generated for Capstone Literature Review*
