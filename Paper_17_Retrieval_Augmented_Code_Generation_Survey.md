# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Retrieval-Augmented Code Generation: A Survey with Focus on Repository-Level Approaches |
| **Year** | 2025 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2510.04905) |
| **Authors** | Yicheng Tao, Yao Qin, Yepang Liu |
| **DOI/URL** | https://arxiv.org/abs/2510.04905 |

---

## 1. Problem Statement

Real-world software development requires reasoning across entire repositories, capturing long-range dependencies, ensuring global semantic consistency, and generating coherent code spanning multiple files or modules. Existing LLM-based code generation approaches struggle with repository-level tasks due to limited context windows and inability to retrieve relevant cross-file dependencies on demand. A systematic understanding of Retrieval-Augmented Code Generation (RACG) approaches is needed.

## 2. Key Contributions

- Provides a comprehensive review of **Retrieval-Augmented Code Generation (RACG)** with emphasis on repository-level approaches across multiple dimensions.
- Categorizes existing RACG work by generation strategies, retrieval modalities, model architectures, training paradigms, and evaluation protocols.
- Summarizes datasets and benchmarks, analyzes limitations, and outlines key challenges for future RACG research.

## 3. Methodology

The survey classifies RACG methods along five dimensions: (1) **Generation strategies** — single-step vs. iterative multi-step code generation; (2) **Retrieval modalities** — sparse (BM25), dense (embedding-based), structural (AST/graph), and hybrid retrieval; (3) **Model architectures** — encoder-only, encoder-decoder, decoder-only; (4) **Training paradigms** — zero-shot, few-shot, fine-tuned retrievers, joint training; and (5) **Evaluation protocols** — functional correctness (pass@k), exact match, CodeBLEU. Particular attention is given to repository-level methods that must retrieve relevant code snippets from potentially thousands of files while managing cross-file dependency resolution.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| RepoEval | Repository-level code completion | https://github.com/microsoft/CodeBERT/tree/master/RepoCodeBERT |
| SWE-bench | Real GitHub issue resolution | https://www.swebench.com/ |
| CrossCodeEval | Cross-file code completion | https://github.com/amazon-science/cceval |
| DevEval | Developer-centric code generation | https://github.com/microsoft/DevEval |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| RACG vs. no-retrieval baseline | +15–30% pass@1 improvement on repository-level tasks |
| Hybrid retrieval strategies | Outperform single-modality retrieval by ~8% |
| Cross-file dependency resolution | Key unresolved bottleneck for real-world repos |
| Context window constraints | Major limiting factor for whole-repo reasoning |

## 6. Relevance to Capstone Project

RACG's core principle — augmenting generation with retrieved relevant past context — is the codebase analog of **experience replay** in continual learning. The retrieval modality hierarchy (sparse → dense → structural) parallels strategies for **exemplar selection** in replay buffers: random/distance-based (sparse analogy), feature-similarity-based (dense analogy), and class-structure-based (structural analogy). The identified challenge of cross-file dependency resolution maps to the **inter-task knowledge transfer** challenge in class-incremental continual learning, where previously learned class features must be accessible without replaying all original training data.

## 7. Limitations & Future Work

- Repository-level evaluation benchmarks remain limited; most evaluations test isolated function-level generation.
- Retrieval latency for large repositories (>100k files) is not adequately addressed.
- Future work: joint training of retriever and generator for repository-level continual code evolution.

---
*Record generated for Capstone Literature Review*
