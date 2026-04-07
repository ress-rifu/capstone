# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Coding Agents are Effective Long-Context Processors |
| **Year** | 2026 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2603.20432) |
| **Authors** | Weili Cao, Xunjian Yin, Bhuwan Dhingra, Shuyan Zhou |
| **DOI/URL** | https://arxiv.org/abs/2603.20432 |

---

## 1. Problem Statement

LLMs fail to effectively process long contexts due to significant performance degradation as context length increases — information falls beyond the effective attention window or gets diluted in increasingly long sequences. Existing solutions (retrieval systems, larger context windows) work implicitly through latent attention; an alternative approach that externalizes long-context processing into explicit, executable interactions is needed.

## 2. Key Contributions

- Demonstrates that **off-the-shelf frontier coding agents** (without additional training) serve as highly effective general-purpose long-context processors by organizing text in file systems and manipulating it with native code tools.
- Identifies two key factors for efficacy: **native tool proficiency** (leveraging executable code and terminal commands) and **file system familiarity** (navigating massive text corpora as directory structures).
- Achieves **+17.3% average improvement** over published SOTA across long-context reasoning, RAG, and open-domain QA benchmarks with corpora containing up to 3 trillion tokens.

## 3. Methodology

The study re-frames long-context processing as a file system management problem: the agent indexes text corpora as directory structures, writes search scripts, and programmatically retrieves relevant text segments rather than relying on passive attention-based retrieval. Evaluated on three task types: (1) **long-context reasoning** (SCROLLS, LongBench); (2) **RAG** (NQ, TriviaQA with Wikipedia corpora); and (3) **open-domain QA** (large-scale corpora with up to 3 trillion tokens). Off-the-shelf agents (Codex, GPT-4-Turbo) are used without any additional fine-tuning, demonstrating the effectiveness of the file-system-as-memory paradigm.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| SCROLLS | Long-document reasoning | https://huggingface.co/datasets/tau/scrolls |
| LongBench | Long-context understanding | https://github.com/THUDM/LongBench |
| Natural Questions | Open-domain QA | https://ai.google.com/research/NaturalQuestions |
| TriviaQA | General-purpose QA | https://nlp.cs.washington.edu/triviaqa/ |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Average improvement over SOTA | +17.3% across multiple long-context benchmarks |
| SCROLLS (summarization tasks) | +19.1% ROUGE-L over RAG baselines |
| Large-scale corpus (3T tokens) | Successfully processes without context window limitations |
| Tool proficiency analysis | Code search tools responsible for +12.4% of improvement |

## 6. Relevance to Capstone Project

Coding agents' file system approach to long-context processing is a powerful analogy for **external memory** in continual learning: instead of fitting all knowledge into model parameters, externalize memory to an addressable store and use structured retrieval. The +17.3% improvement from explicit external memory over implicit context-window-based processing directly supports the hypothesis that **replay-based external memory** (explicit) outperforms purely parametric approaches (implicit) for data-efficient continual learning. The file system familiarity factor — structured organization of memory — validates **structured exemplar organization** (e.g., by class hierarchy or feature similarity) over flat random replay buffers.

## 7. Limitations & Future Work

- The approach assumes access to a capable code agent; simpler models cannot effectively use file system tools.
- File system manipulation introduces latency; real-time applications may require pre-indexed retrieval structures.
- Future work: train specialized memory-management agents optimized for long-context tasks rather than relying on general coding agents.

---
*Record generated for Capstone Literature Review*
