# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | LongRoPE: Extending LLM Context Window Beyond 2 Million Tokens |
| **Year** | 2024 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2402.13753); accepted at NeurIPS 2024 |
| **Authors** | Yiran Ding, Li Lyna Zhang, Chengruidong Zhang, Yuanyuan Xu, Ning Shang, Jiahang Xu, Fan Yang, Mao Yang |
| **DOI/URL** | https://arxiv.org/abs/2402.13753 |

---

## 1. Problem Statement

Current LLM context windows are limited to around 128K tokens despite the need for much longer contexts, due to high fine-tuning costs, scarcity of long training texts, and catastrophic positional embedding failures at new token positions. Extending LLM context windows to millions of tokens while maintaining original short-context performance and minimizing fine-tuning requirements is the core challenge.

## 2. Key Contributions

- Introduces **LongRoPE**, extending pre-trained LLM context windows to **2 million tokens** (2048K) — the first such extension — using only 1K fine-tuning steps at 256K training lengths.
- Identifies and exploits **two forms of non-uniformities** in Rotary Position Embedding (RoPE) interpolation, enabling 8× extension without any fine-tuning.
- Proposes a **progressive extension strategy** (256K → 2048K) and readjusts LongRoPE at 8K length to recover short-context performance.

## 3. Methodology

LongRoPE modifies the positional embedding of transformer-based LLMs (LLaMA2, Mistral) by: (1) **Non-uniform RoPE interpolation** — identifying token-position-specific scaling factors through efficient search, enabling better initialization for fine-tuning; (2) **Progressive extension** — first fine-tuning to 256K context using the identified non-uniform scaling, then applying a second positional interpolation layer to reach 2048K; and (3) **Short-context recovery** — re-adjusting the embedding at 8K length to preserve performance on typical shorter sequences. The net result is near-full capability across both short (8K) and ultra-long (2048K) contexts with minimal training.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| SCROLLS | Long-text understanding | https://huggingface.co/datasets/tau/scrolls |
| LongBench | Long-context evaluation | https://github.com/THUDM/LongBench |
| RULER | Extended context retrieval | https://github.com/hsiehjackson/RULER |
| Passkey Retrieval | Needle-in-haystack test | Custom synthetic benchmark |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Max context window | **2,048K tokens** — first-ever 2M token context LLM |
| Fine-tuning steps required | Only **1,000 steps** at 256K training length |
| 8× extension without fine-tuning | Enabled by non-uniform RoPE search |
| Short-context (8K) recovery | Full performance recovery after re-adjustment |
| Model support | LLaMA2 and Mistral architectures |

## 6. Relevance to Capstone Project

LongRoPE's **progressive extension strategy** (256K → 2048K) is a direct analog for **curriculum-based continual learning**: first fine-tune with moderate data (256K tokens / first N tasks), then progressively extend to larger task sequences while maintaining performance on the original distribution (8K / initial tasks). The "short-context recovery" mechanism — re-adjusting embeddings to preserve small-context performance — mirrors **rehearsal consolidation** in continual learning, where replayed past examples maintain performance on original tasks. The minimal fine-tuning requirement (1K steps) supports the argument for efficient, data-light adaptation in continual settings.

## 7. Limitations & Future Work

- The progressive extension still requires access to long-text documents for fine-tuning; synthetic long-context data may introduce biases.
- The non-uniform scaling search procedure is computationally expensive for initial setup.
- Future: apply progressive curriculum strategies analogous to LongRoPE's 256K→2048K pipeline for data-efficient class-incremental learning.

---
*Record generated for Capstone Literature Review*
