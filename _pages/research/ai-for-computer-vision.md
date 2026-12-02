---
layout: page
title: AI for Computer Vision
permalink: /research/ai-for-computer-vision/
description: Image and video understanding, generation, and optical imaging.
nav: false
---

# AI for Computer Vision

The group advances visual understanding and generation. We maintain a strong line on group-activity recognition and human-object-interaction detection — from dynamic spatio-temporal interaction graphs and object-guided semantics to the relational language-image pre-training of RLIP and RLIPv2. Complementing these are optical imaging and signal acquisition (LUM-ViT and in-acquisition hyperspectral anomaly detection), video generation aligned with human feedback (InstructVideo), and medical-image segmentation (DeY-Net and SAMora). Together these works span perception, generation, and efficient sensing, consistently achieving state-of-the-art results on widely used benchmarks.

---

## SAMora: Enhancing SAM through Hierarchical Self-Supervised Pre-Training for Medical Images

**Shuhang Chen, Hangjie Yuan, Pengwei Liu, Hanxue Gu, Tao Feng, Dong Ni** — *ICCV 2025*

The Segment Anything Model underperforms on medical images when labeled data are scarce. SAMora captures **hierarchical medical knowledge** by applying complementary self-supervised objectives at the image, patch, and pixel levels, and introduces **HL-Attn**, a hierarchical fusion module that integrates multi-scale features from the LoRA adapters while preserving their distinct characteristics. Compatible with SAM2, SAMed, and H-SAM, SAMora achieves state-of-the-art few-shot and fully supervised segmentation on Synapse, LA, and PROMISE12 while cutting fine-tuning epochs by 90%.

![Key concept graph]({{ '/assets/img/research/2025-chen-samora.png' | relative_url }})

[View full text]({{ '/assets/pdf/2025-chen-samora.pdf' | relative_url }})

---

## From Denoising Training to Test-Time Adaptation: Enhancing Domain Generalization for Medical Image Segmentation (DeY-Net)

**Ruxue Wen, Hangjie Yuan, Dong Ni, Wenbo Xiao, Yaoyao Wu** — *WACV 2024*

Medical image segmentation suffers from domain shifts, especially under single-source-domain training due to privacy. Drawing on self-supervised learning, DeY-Net augments U-Net with an **auxiliary denoising decoder** that strengthens domain-invariant representations, and building on it, **Denoising Test-Time Adaptation (DeTTA)** adapts the model to each target sample and to noise-corrupted inputs. On liver-segmentation benchmarks, the method delivers significant domain-generalization gains over the baseline and state-of-the-art results.

![Key concept graph]({{ '/assets/img/research/2024-wen-dey-net-medical-segmentation.png' | relative_url }})

[View full text]({{ '/assets/pdf/2024-wen-dey-net-medical-segmentation.pdf' | relative_url }})

---

## InstructVideo: Instructing Video Diffusion Models with Human Feedback

**Hangjie Yuan, Shiwei Zhang, Xiang Wang, Yujie Wei, Tao Feng, Yining Pan, Yingya Zhang, Ziwei Liu, Samuel Albanie, Dong Ni** — *CVPR 2024*

Diffusion models dominate video generation but often produce visually unappealing results misaligned with prompts. InstructVideo performs **reward fine-tuning of text-to-video diffusion models by recasting fine-tuning as editing**, requiring only partial DDIM inference to reduce cost. To reuse established image reward models, it proposes **Segmental Video Reward** (segmental sparse sampling) and **Temporally Attenuated Reward** to avoid temporal-modeling degradation. Extensive experiments show substantially enhanced video visual quality without compromising generalization.

![Key concept graph]({{ '/assets/img/research/2024-yuan-instructvideo.png' | relative_url }})

[View full text]({{ '/assets/pdf/2024-yuan-instructvideo.pdf' | relative_url }})

---

## LUM-ViT: Learnable Under-sampling Mask Vision Transformer for Bandwidth Limited Optical Signal Acquisition

**Lingfeng Liu, Dong Ni, Hangjie Yuan** — *ICLR 2024*

Bandwidth constraints impede real-time detection for data-heavy signals such as hyperspectral images. LUM-ViT uses **pre-acquisition modulation** driven by a deep model, centered on a Vision Transformer variant with a **learnable under-sampling mask**, plus kernel-level weight binarization and a three-stage fine-tuning strategy to optimize for optical computation. Sampling only 10% of the original pixels, LUM-ViT keeps ImageNet classification accuracy loss within 1.8%, sustaining near-original accuracy on real-world optical hardware.

![Key concept graph]({{ '/assets/img/research/2024-liu-lum-vit.png' | relative_url }})

[View full text]({{ '/assets/pdf/2024-liu-lum-vit.pdf' | relative_url }})

---

## Spatial Anomaly Detection in Hyperspectral Imaging Using Optical Neural Networks

**Lingfeng Liu, Dong Ni, Liankui Dai** — *IEEE Intelligent Systems, 2023*

Hyperspectral imaging is hard to apply to real-time anomaly detection because of its enormous data flow. This work proposes an **autoencoder-structured hybrid optical–electrical neural network** that performs feature extraction and anomaly detection during data acquisition, with a digital micromirror device as the core optical processor extracting low-level features. Weight binarization, a conditional subnetwork, and artificial-data pre-training suit optical computation and ease the data burden; on defect and foreign-object detection the method cuts sampling time by orders of magnitude without losing accuracy.

![Key concept graph]({{ '/assets/img/research/2023-liu-hyperspectral-anomaly.png' | relative_url }})

[View full text]({{ '/assets/pdf/2023-liu-hyperspectral-anomaly.pdf' | relative_url }})

---

## RLIPv2: Fast Scaling of Relational Language-Image Pre-training

**Hangjie Yuan, Shiwei Zhang, Xiang Wang, Samuel Albanie, Yining Pan, Tao Feng, Jianwen Jiang, Dong Ni, Yingya Zhang, Deli Zhao** — *ICCV 2023*

Scaling relational language-image pre-training is hindered by slow convergence and limited scene-graph data. RLIPv2 introduces **Asymmetric Language-Image Fusion (ALIF)** for earlier, deeper gated cross-modal fusion with sparsified language encoding, and scales scene-graph data by extending object-detection datasets with free-form relation labels from a captioner plus a designed **Relation Tagger**. On human-object-interaction detection and scene-graph generation, RLIPv2 reaches state-of-the-art results under full, few-shot, and zero-shot settings, achieving 23.29 mAP on HICO-DET without fine-tuning.

![Key concept graph]({{ '/assets/img/research/2023-yuan-rlipv2.png' | relative_url }})

[View full text]({{ '/assets/pdf/2023-yuan-rlipv2.pdf' | relative_url }})

---

## RLIP: Relational Language-Image Pre-training for Human-Object Interaction Detection

**Hangjie Yuan, Jianwen Jiang, Samuel Albanie, Tao Feng, Ziyuan Huang, Dong Ni, Mingqian Tang** — *NeurIPS 2022*

Human-object-interaction detection requires parsing fine-grained human–relation–object triplets, but object-detection pre-training is suboptimal for learning relations. RLIP is a **contrastive pre-training** strategy that aligns both entity and relation text descriptions with visual representations, realized through the **ParSe** architecture (parallel entity detection and sequential relation inference) plus Label Sequence Extension for negative synthesis and Relation Quality/Pseudo Labels for noisy supervision. The resulting RLIP-ParSe improves zero-shot, few-shot, and fine-tuning HOI detection and robustness to noisy annotations.

![Key concept graph]({{ '/assets/img/research/2022-yuan-rlip.png' | relative_url }})

[View full text]({{ '/assets/pdf/2022-yuan-rlip.pdf' | relative_url }})

---

## Detecting Human-Object Interactions with Object-Guided Cross-Modal Calibrated Semantics

**Hangjie Yuan, Mang Wang, Dong Ni, Liangpeng Xu** — *AAAI 2022*

End-to-end human-object-interaction detectors lose the object-guided hierarchy that tells them which verb an object implies. This work injects **object-guided statistical priors** through a Verb Semantic Model optimized with a Similarity KL loss, and generates cross-modality-aware visual and semantic features through **Cross-Modal Calibration** (inter-modal and intra-modal). Combined into the Object-guided Cross-modal Calibration Network on a DETR-based model, it achieves state-of-the-art HOI detection on two benchmarks with a stronger verb predictor.

![Key concept graph]({{ '/assets/img/research/2022-yuan-object-guided-hoi.png' | relative_url }})

[View full text]({{ '/assets/pdf/2022-yuan-object-guided-hoi.pdf' | relative_url }})

---

## Spatio-Temporal Dynamic Inference Network for Group Activity Recognition

**Hangjie Yuan, Dong Ni, Mang Wang** — *ICCV 2021*

Group activity recognition hinges on modeling person-specific spatio-temporal interactions, but prior graph methods reason on predefined graphs and suffer over-smoothing and heavy computation. The **Dynamic Inference Network (DIN)** combines a **Dynamic Relation** module and a **Dynamic Walk** module to predict a person-specific interaction graph from a locally initialized spatio-temporal interaction field, letting each person build a global-level field from a local initialization. DIN attains state-of-the-art accuracy on two popular benchmarks at much lower reasoning-module cost.

![Key concept graph]({{ '/assets/img/research/2021-yuan-dynamic-inference-network.png' | relative_url }})

[View full text]({{ '/assets/pdf/2021-yuan-dynamic-inference-network.pdf' | relative_url }})

---

## Learning Visual Context for Group Activity Recognition

**Hangjie Yuan, Dong Ni** — *AAAI 2021*

Prior group-activity methods reason mostly on individual features and under-explore global contextual information. This paper proposes a reasoning paradigm that encodes global visual context through a **Transformer-based Context Encoding (TCE)** module, then mines pairwise interactions with a **Spatial-Temporal Bilinear Pooling (STBiP)** module performing gated message passing on a spatial-temporal graph. Integrated into a two-branch model using only RGB images and 2D backbones, the method achieves state-of-the-art results on two widely used benchmarks.

![Key concept graph]({{ '/assets/img/research/2021-yuan-learning-visual-context.png' | relative_url }})

[View full text]({{ '/assets/pdf/2021-yuan-learning-visual-context.pdf' | relative_url }})

---

[← Back to Research]({{ '/research/' | relative_url }})
