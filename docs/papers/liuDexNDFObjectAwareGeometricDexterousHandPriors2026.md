---
citekey: "liuDexNDFObjectAwareGeometricDexterousHandPriors2026"
title: "DexNDF: Object-Aware Geometric Dexterous Hand Priors"
authors: ["Zuhao Liu", "Tolga Birdal"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.06306"
doi: "10.48550/arXiv.2612.06306"
tags: [paper, embodied-ai, "cs.CV", "cs.RO", "stat.ML"]
status: unread
rating:
created: 2026-12-05
---

# DexNDF: Object-Aware Geometric Dexterous Hand Priors

> Zuhao Liu, Tolga Birdal · 2026
> [arXiv](https://arxiv.org/abs/2612.06306) · [PDF](https://arxiv.org/pdf/2612.06306)

## Abstract

Learning dexterous manipulation priors requires modeling object-dependent robot-hand configuration spaces from sparse demonstrations. We introduce DexNDF, a cross-embodiment, object-aware geometric neural distance field. We represent revolute joints on a product of circles via our TorusHand. Through embodiment-specific embeddings, object-aware grasp pooling, and negative sampling, we learn a shared conditional field, which is formulated as an energy-based model, that connects distance-field gradients to the Riemannian score, yielding a score direction supervision alongside distance regression. Our novel stochastic tempered geodesic projection unifies denoising and sampling. To zero-shot generalize to unseen hands, we train only a lightweight adapter using kinematic correspondences, requiring no target-hand interaction data. Over six training embodiments and one unseen hand, we demonstrate improved denoising and manipulation performance across pose denoising, pose generation, dexterous grasping, RL-based imitation learning, and model predictive control.

## TL;DR

Learning dexterous manipulation priors requires modeling object-dependent robot-hand configuration spaces from sparse demonstrations. We introduce DexNDF, a cross-embodiment, object-aware geometric neural distance field.

## Related
<!-- [[other-paper-citekey]] -->
