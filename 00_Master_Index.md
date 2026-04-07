# Literature Review Master Index
**Capstone Project:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Dept. of Data Science and Engineering

---

## Summary Statistics

| Category | Count |
|---|---|
| Total Papers Reviewed | 27 |
| Memory Mechanisms (LLM Agents) | 8 |
| Context Compression | 4 |
| Software Engineering Agents | 7 |
| RAG & Long-Context LLM | 5 |
| Survey / Taxonomy Papers | 3 |

---

## All Papers by Number

| # | File | Title | Year | arXiv ID | Key Theme |
|---|---|---|---|---|---|
| 01 | [Paper_01](Paper_01_LLM_Agent_Memory_Survey.md) | A Survey on the Memory Mechanism of LLM-based Agents | 2024 | 2404.13501 | Memory taxonomy: sensory, short-term, long-term |
| 03 | [Paper_03](Paper_03_ReMemR1_Revisitable_Memory.md) | ReMemR1: Revisitable Memory for Long-Context LLM Agents | 2025 | 2509.23040 | Non-linear revisitable memory + RL multi-level rewards |
| 05 | [Paper_05](Paper_05_A_MEM_Agentic_Memory.md) | A-MEM: Agentic Memory for LLM Agents | 2025 | 2502.12110 | Zettelkasten-inspired evolving memory graphs |
| 06 | [Paper_06](Paper_06_Memory_Management_LLM_Agents.md) | How Memory Management Impacts LLM Agents | 2025 | 2505.16067 | Experience-following, error propagation, quality control |
| 07 | [Paper_07](Paper_07_MemCoder_Code_Agent_Memory.md) | MemCoder: Continual Human-AI Co-Evolution for Code | 2026 | 2603.13258 | Intent distillation, self-refinement, experience internalization |
| 08 | [Paper_08](Paper_08_Memory_Autonomous_LLM_Agents_Survey.md) | Memory for Autonomous LLM Agents: Mechanisms & Evaluation | 2026 | 2603.07670 | Write-manage-read loop; 5 memory mechanism families |
| 10 | [Paper_10](Paper_10_ContextEvolve_Multi_Agent_Compression.md) | ContextEvolve: Multi-Agent Context Compression | 2026 | 2602.02597 | Prioritized exemplar retrieval; +33.3% ADRS performance |
| 11 | [Paper_11](Paper_11_CCF_Context_Compression_Framework.md) | CCF: Context Compression for Long-Sequence LM | 2025 | 2509.09199 | Hierarchical latent compression; reservoir sampling |
| 12 | [Paper_12](Paper_12_ComprExIT_Context_Compression.md) | ComprExIT: Context Compression via Explicit Info Transmission | 2026 | 2602.03784 | Depth-wise + width-wise transmission; ~1% overhead |
| 13 | [Paper_13](Paper_13_ACC_RAG_Adaptive_Context_Compression.md) | ACC-RAG: Adaptive Context Compression for RAG Efficiency | 2025 | 2507.22931 | Adaptive compression ratio; >4× faster inference |
| 14 | [Paper_14](Paper_14_Survey_Code_Generation_LLM_Agents.md) | Survey on Code Generation with LLM-based Agents | 2025 | 2508.00083 | Full SDLC automation; autonomy, scope, practicality taxonomy |
| 15 | [Paper_15](Paper_15_Agents_Software_Engineering_Survey.md) | Agents in Software Engineering: Survey, Landscape, Vision | 2024 | 2409.09030 | Perception-memory-action for SE; 124 papers |
| 16 | [Paper_16](Paper_16_LLM_Agents_Software_Engineering_Survey.md) | LLM-Based Agents for SE: A Survey | 2024 | 2409.02977 | 124 papers; multi-agent + human interaction for complex SE |
| 17 | [Paper_17](Paper_17_Retrieval_Augmented_Code_Generation_Survey.md) | Retrieval-Augmented Code Generation: Survey | 2025 | 2510.04905 | RACG taxonomy; repository-level retrieval challenges |
| 18 | [Paper_18](Paper_18_LLM_Agentic_Systems_Software_Engineering.md) | LLM-Based Agentic Systems for SE: Challenges & Opportunities | 2026 | 2601.09822 | Multi-agent orchestration; computational cost analysis |
| 19 | [Paper_19](Paper_19_RepoReason_Agentic_Code_Reasoning.md) | RepoReason: Benchmarking Agentic Code Reasoning | 2026 | 2601.03731 | DFI (integration width) bottleneck; mutation-based evaluation |
| 20 | [Paper_20](Paper_20_FeatureBench_Agentic_Coding.md) | FeatureBench: Benchmarking Agentic Feature Development | 2026 | 2602.10975 | Claude 4.5: 74.4% SWE-bench → 11.0% FeatureBench |
| 21 | [Paper_21](Paper_21_Coding_Agents_Long_Context_Processors.md) | Coding Agents are Effective Long-Context Processors | 2026 | 2603.20432 | File-system memory; +17.3% over SOTA |
| 22 | [Paper_22](Paper_22_LLM_Agent_Methodology_Survey.md) | LLM Agent: Survey on Methodology, Applications, Challenges | 2025 | 2503.21460 | Agent construction-collaboration-evolution; 300+ papers |
| 23 | [Paper_23](Paper_23_Agentic_LLMs_Survey_JAIR.md) | Agentic LLMs: A Survey (JAIR) | 2025 | 2503.23037 | Reason-act-interact taxonomy; JAIR publication |
| 24 | [Paper_24](Paper_24_Selective_Context_Compression.md) | Selective Context: Compressing Context via Self-Information | 2023 | 2310.06201 | 50% context reduction; 36% less memory; EMNLP 2023 |
| 25 | [Paper_25](Paper_25_LongRAG_Long_Context_RAG.md) | LongRAG: Enhancing RAG with Long-context LLMs | 2024 | 2406.15319 | 4K-token units; 62.7% EM NQ without training |
| 26 | [Paper_26](Paper_26_Inference_Scaling_Long_Context_RAG.md) | Inference Scaling for Long-Context RAG | 2024 | 2410.04343 | Near-linear RAG scaling laws; +58.9% optimal allocation |
| 27 | [Paper_27](Paper_27_LongRoPE_Context_Window_Extension.md) | LongRoPE: Extending Context Beyond 2M Tokens | 2024 | 2402.13753 | 2048K context; progressive extension; NeurIPS 2024 |
| 28 | [Paper_28](Paper_28_MemexRL_Indexed_Experience_Memory.md) | Memex(RL): Scaling Long-Horizon Agents via Indexed Memory | 2026 | 2603.04257 | Two-tier memory; RL reward shaping; O(log n) dereferencing |
| 29 | [Paper_29](Paper_29_UMA_Learning_to_Remember.md) | UMA: End-to-End Training of Memory Agents | 2026 | 2602.18493 | CRUD memory operations; dual memory; Ledger-QA benchmark |
| 30 | [Paper_30](Paper_30_Human_Memory_to_AI_Memory_Survey.md) | From Human Memory to AI Memory: Survey | 2025 | 2504.15965 | 8-quadrant taxonomy (object × form × time) |

---

## Thematic Groupings for Literature Review Sections

### Section A: Memory Mechanisms & Architecture
Papers: 01, 03, 05, 06, 08, 28, 29, 30

### Section B: Context Compression & Data Efficiency
Papers: 11, 12, 13, 24, 26

### Section C: Retrieval-Augmented Memory Systems
Papers: 17, 25, 26

### Section D: Continual Learning Analogs (Agent Evolution & Memory Management)
Papers: 06, 07, 10, 28, 29

### Section E: Benchmarks & Evaluation
Papers: 19, 20, 22, 23

### Section F: LLM Agent Surveys & Taxonomies
Papers: 01, 08, 15, 16, 22, 23, 30

---

## Key Concepts Mapped to Capstone Project

| Capstone Concept | Corresponding Papers |
|---|---|
| Replay buffer design | 01, 05, 06, 08, 28, 29 |
| Exemplar selection strategies | 06, 10, 13, 24 |
| Memory consolidation | 07, 08, 29, 30 |
| Catastrophic forgetting | 01, 03, 20, 22 |
| Data efficiency / compression | 11, 12, 13, 24, 26 |
| Prioritized experience replay | 10, 26, 28 |
| Scaling laws for memory | 21, 26, 27 |
| Hierarchical memory organization | 08, 12, 25, 28 |

---
*Generated automatically — e:\CAPSTONE\00_Master_Index.md*
