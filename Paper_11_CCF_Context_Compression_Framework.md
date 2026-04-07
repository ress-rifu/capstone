# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | CCF: A Context Compression Framework for Efficient Long-Sequence Language Modeling |
| **Year** | 2025 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2509.09199) — Withdrawn |
| **Authors** | Wenhao Li, Bangcheng Sun, Weihao Ye, Tianyi Zhang, Daohai Yu, Fei Chao, Rongrong Ji |
| **DOI/URL** | https://arxiv.org/abs/2509.09199 |

---

## 1. Problem Statement

Scaling language models to process longer contexts imposes significant memory and computational burdens during both training and inference. Existing approaches to context extension are computationally expensive, while naive chunking loses global semantic coherence. An efficient principled compression mechanism is needed that preserves global semantics while aggressively reducing input redundancy.

## 2. Key Contributions

- Proposes **CCF**, a hierarchical latent representation learning framework for long-context modeling that learns to compress segments into compact key-value memory encodings.
- Introduces **segment-wise semantic aggregation** with **key-value memory encoding** for compact, reconstructable representations.
- Proposes a **training-efficient optimization strategy** coupling incremental segment decoding with sparse reservoir sampling to reduce memory overhead without performance degradation.

## 3. Methodology

CCF processes long sequences by hierarchically dividing them into segments, encoding each segment into a compact latent representation via learned aggregation functions. The key-value memory encoding schema allows accurate reconstruction of original content while maintaining compressed representations for long-range context understanding. The sparse reservoir sampling strategy selects representative tokens from each segment for gradient computation, significantly reducing memory requirements during training. The framework is evaluated on language modeling perplexity under varying compression ratios on multiple long-context benchmarks.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| PG-19 | Long-form book text language modeling | https://huggingface.co/datasets/emozilla/pg19 |
| SCROLLS | Long document understanding | https://huggingface.co/datasets/tau/scrolls |
| Long Range Arena | Long-sequence benchmark suite | https://github.com/google-research/long-range-arena |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Perplexity (4× compression) | Competitive vs. full-context baseline |
| Memory efficiency | Significant reduction vs. standard transformer attention |
| Throughput improvement | Higher at long context lengths |
| Note | Paper was subsequently withdrawn from arXiv |

## 6. Relevance to Capstone Project

CCF's hierarchical compression with segment-wise aggregation provides a conceptual model for **coreset construction** in continual learning replay buffers: instead of storing all past data, hierarchically compress class-representative features into compact, reconstructable summaries. The sparse reservoir sampling strategy mirrors **reservoir sampling** — a classic baseline for data-efficient continual learning where random samples are maintained in a fixed-capacity buffer. The key-value memory encoding paradigm is analogous to **feature-level replay** where compressed latent representations are stored and replayed rather than raw pixel-level data.

## 7. Limitations & Future Work

- The paper was withdrawn, suggesting potential reproducibility or methodological concerns.
- Evaluated only on language modeling perplexity; downstream task performance under compression is unclear.
- Future approaches should validate compression frameworks on diverse task types beyond perplexity measurement.

---
*Record generated for Capstone Literature Review*
