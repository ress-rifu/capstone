# Literature Review Record

**Capstone Project Title:** Data-Efficient Continual Learning for Image Classification using Replay-Based Strategies
**Supervisor Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering
**Course Teacher's Name & Designation:** Dr. Md. Rajibul Islam, Associate Professor and Chairman, Department of Data Science and Engineering

---

## Paper Information

| Field | Details |
|---|---|
| **Title** | Upper and lower bounds on TVD and KLD between centered elliptical distributions in high-dimensional setting |
| **Year** | 2025 |
| **Publisher** | arXiv (Cornell University) |
| **Conference/Journal** | arXiv Preprint (arXiv:2501.02553) |
| **Authors** | Ievlev Pavel, Timofei Shashkov |
| **DOI/URL** | https://arxiv.org/abs/2501.02553 |

---

## 1. Problem Statement

Estimating the statistical distance between complex, high-dimensional probability distributions is often mathematically intractable but crucial for machine learning. Analytical expressions for the Total Variation Distance (TVD) and Kullback-Leibler Divergence (KLD) between classes of high-dimensional elliptical distributions (e.g., comparing multivariate Student's t to multivariate normal distributions) are needed to bound error and distribution approximation loss.

## 2. Key Contributions

- Derives strict theoretical upper and lower bounds for the Total Variation Distance (TVD) and Kullback-Leibler Divergence (KLD) between centered elliptical distributions in high dimensions.
- Applies the derived bounds to estimate the divergence specifically between the multivariate Student's t-distribution and the multivariate normal distribution as dimensionality scales.
- Provides a simplified estimation approach for multivariate Gamma distributions with independent components.

## 3. Methodology

The paper is a foundational mathematical/statistical theory work rather than applied machine learning. The authors use analytical probability theory to derive bounds on $D_{TV}(\mu, \nu)$ and $D_{KL}(\mu || \nu)$. The approach extends recent work by Barabesi and Pratelli to centered elliptical distributions that admit density functions. The authors bound the divergence integral analytically, producing inequalities that hold even as the dimensionality $n$ grows large, which is the primary challenge in high-dimensional density estimation.

## 4. Datasets / Benchmarks

| Dataset/Benchmark | Task Type | Download Link |
|---|---|---|
| N/A (Theoretical) | Mathematical proofs for TVD and KLD bounds | N/A |

## 5. Experimental Results

| Metric / Setting | Result |
|---|---|
| Domain | High-dimensional probability theory |
| Evaluation Method | Mathematical proofs of bounds and inequalities |
| Key Finding | Established tractable analytical bounds for TVD and KLD between complex elliptical distributions as $n$ scales |

## 6. Relevance to Capstone Project

While this is a purely theoretical paper, the mathematical bounds on Kullback-Leibler Divergence (KLD) between high-dimensional distributions have conceptual ties to **knowledge distillation** in continual learning. In distillation-based continual learning (like LwF or iCaRL), a KLD loss is heavily used to penalize the divergence between the old model's output distribution (analogous to the reference distribution $\nu$) and the new model's output distribution ($\mu$). Understanding how KLD behaves as the dimensionality of the feature space grows provides theoretical grounding for why knowledge distillation might suffer from dimensional scaling issues during continual learning.

## 7. Limitations & Future Work

- The paper is highly theoretical and does not provide an empirical evaluation on real-world datasets or neural network feature distributions.
- The bounds are specific to centered elliptical and Gamma distributions; feature distributions in deep learning (e.g., CNN activations) often exhibit more complex, non-elliptical multi-modal structures.
- Future application: applying these divergence bounds to analyze the theoretical limits of knowledge distillation in high-dimensional representation spaces.

---
*Record generated for Capstone Literature Review*
