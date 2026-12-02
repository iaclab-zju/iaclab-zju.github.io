---
layout: page
title: AI for Dynamic Systems
permalink: /research/ai-for-dynamic-systems/
description: Physics-aware and neural-operator methods for learning physical dynamics.
nav: false
---

# AI for Dynamic Systems

The group develops physics-aware and neural-operator methods that learn dynamic and physical systems directly from data. Our work spans physics-aware proxy modeling (PAPM), uncertainty-informed semi-supervised surrogate learning (UMPL), graph-transformer operators for aerodynamics and physical dynamics (AeroGTO, PhysGTO), and generative operators for stochastic partial differential equations (NAGO). These approaches learn solution operators and surrogate models that generalize across geometries, boundary conditions, and datasets, replacing costly numerical simulation with fast, accurate neural inference.

---

## Noise-Aware Generative Operator via Flow Matching (NAGO)

**Guanyu Chen, Shengze Xu, Pengwei Liu, Xingyu Ren, Pengkai Wang, Antonios Armaou, Tieyong Zeng, Dong Ni** — *NeurIPS 2026*

Sampling the invariant measures of stochastic partial differential equations (SPDEs) is essential in statistical physics and geophysics but remains hard in infinite dimensions. NAGO treats the flow-matching **source measure as a design variable** rather than a fixed Gaussian, establishing admissibility conditions for well-defined infinite-dimensional flows and a finite-band covariance ratio that controls spectral stiffness. An admissibility-constrained spectral-matching rule then chooses a sufficiently rough source and minimizes covariance mismatch over the resolved Fourier modes. On stochastic-field benchmarks the designed source cuts the accurate RK4 budget from ~30 steps to 3–5 steps, a 6–10× reduction in neural ODE evaluations.

![Key concept graph]({{ '/assets/img/research/2026-chen-nago.png' | relative_url }})

[View full text]({{ '/assets/pdf/2026-chen-nago.pdf' | relative_url }})

---

## An Efficient Graph-Transformer Operator for Learning Physical Dynamics with Manifolds Embedding (PhysGTO)

**Pengwei Liu, Xingyu Ren, Pengkai Wang, Hangjie Yuan, Zhongkai Hao, Guanyu Chen, Chao Xu, Dong Ni, Shengze Cai** — *Communications AI & Computing, 2026*

High-fidelity numerical solvers are expensive on complex geometries and irregular meshes. PhysGTO learns physical dynamics through **explicit manifold embeddings in both physical and latent spaces**, aligning heterogeneous node-level conditions and constructing sparse structure-preserving connections. Lightweight local message passing is integrated with global attention to capture multiscale dependencies while scaling linearly with the number of mesh points. Across 11 datasets spanning irregular meshes, time-dependent flows, and large 3D geometries, PhysGTO attains state-of-the-art accuracy with substantially lower computational cost.

![Key concept graph]({{ '/assets/img/research/2026-liu-physgto.png' | relative_url }})

[View full text]({{ '/assets/pdf/2026-liu-physgto.pdf' | relative_url }})

---

## AeroGTO: An Efficient Graph-Transformer Operator for Learning Large-Scale Aerodynamics of 3D Vehicle Geometries

**Pengwei Liu, Pengkai Wang, Xingyu Ren, Hangjie Yuan, Zhongkai Hao, Chao Xu, Shengze Cai, Dong Ni** — *AAAI 2025*

High-precision automotive aerodynamics normally relies on costly CFD simulations. AeroGTO is a graph-transformer operator that combines **local feature extraction via message passing** with **global correlation capture via projection-inspired attention**, using a frequency-enhanced graph neural network augmented with k-nearest neighbors to handle 3D irregular geometries. The transformer captures multi-level dependencies with only linear complexity in the number of mesh points. Given a car's 3D mesh, AeroGTO predicts surface pressure and estimates drag, improving surface-pressure prediction by 7.36% and drag-coefficient estimation by 10.71% over the prior leading method with 1% of the parameters.

![Key concept graph]({{ '/assets/img/research/2025-liu-aerogto.png' | relative_url }})

[View full text]({{ '/assets/pdf/2025-liu-aerogto.pdf' | relative_url }})

---

## Uncertainty-Informed Meta Pseudo Labeling for Surrogate Modeling with Limited Labeled Data (UMPL)

**Xingyu Ren, Pengwei Liu, Pengkai Wang, Guanyu Chen, Qinxin Wu, Dong Ni** — *NeurIPS 2025*

Neural operators provide fast surrogates for costly PDE simulations, but their performance is limited by scarce labeled data and noisy pseudo-labels. UMPL refines pseudo-label quality through **uncertainty-informed feedback**: the teacher generates pseudo-labels via epistemic uncertainty while the student learns from them and returns aleatoric-uncertainty feedback, forming a meta-learning loop in which generalization and pseudo-label quality reinforce each other. The framework is model-agnostic, and across four models on seven steady-state and transient tasks it consistently outperforms the best semi-supervised regressors, improving by 14.18% when using only 10% of the supervised data.

![Key concept graph]({{ '/assets/img/research/2025-ren-umpl-surrogate.png' | relative_url }})

[View full text]({{ '/assets/pdf/2025-ren-umpl-surrogate.pdf' | relative_url }})

---

## PAPM: A Physics-aware Proxy Model for Process Systems

**Pengwei Liu, Zhongkai Hao, Xingyu Ren, Hangjie Yuan, Jiayang Ren, Dong Ni** — *ICML 2024*

Data-driven proxy models of process systems often require large training datasets and generalize poorly. PAPM fully incorporates **partial prior physics** of process systems — multiple input conditions and the general form of conservation relations — together with a holistic temporal-spatial stepping module for flexible adaptation across systems. Systematic comparisons with state-of-the-art pure data-driven and physics-aware models over five two-dimensional benchmarks and nine generalization tasks show an average 6.7% performance improvement while using only 1% of the parameters of the prior leading method.

![Key concept graph]({{ '/assets/img/research/2024-liu-papm.png' | relative_url }})

[View full text]({{ '/assets/pdf/2024-liu-papm.pdf' | relative_url }})

---

[← Back to Research]({{ '/research/' | relative_url }})
