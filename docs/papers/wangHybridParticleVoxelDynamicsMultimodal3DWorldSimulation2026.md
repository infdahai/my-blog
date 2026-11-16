---
citekey: "wangHybridParticleVoxelDynamicsMultimodal3DWorldSimulation2026"
title: "Hybrid Particle-Voxel Dynamics for Multimodal 3D World Simulation"
authors: ["Jimmy Wang", "Yifan Chou", "Kaifeng Zhang", "Yixuan Wang", "Binghao Huang", "Tao Yu", "Saleh Nabi", "Yunzhu Li"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.04492"
doi: "10.48550/arXiv.2611.04492"
tags: [paper, embodied-ai, "cs.CV", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-05
---

# Hybrid Particle-Voxel Dynamics for Multimodal 3D World Simulation

> Jimmy Wang, Yifan Chou, Kaifeng Zhang, Yixuan Wang, Binghao Huang, Tao Yu, Saleh Nabi, Yunzhu Li · 2026
> [arXiv](https://arxiv.org/abs/2611.04492) · [PDF](https://arxiv.org/pdf/2611.04492)

## Abstract

Predicting how the world evolves in response to robot actions is central to policy learning, evaluation, and planning. However, many action-conditioned world models predict future observations in 2D image or video space without explicitly modeling the underlying 3D scene, making spatial consistency across viewpoints and over long-horizon interactions challenging. We introduce 3D World Simulator, an action-conditioned multimodal world modeling framework that jointly predicts appearance, geometry, and tactile observations from a unified 3D representation. Our approach combines a hybrid particle-voxel autoencoder that compresses point clouds into compact 3D voxel latents with an action-conditioned latent dynamics model that predicts their evolution. The shared 3D representation supports geometrically consistent rendering from arbitrary viewpoints and flexible integration of spatially aligned tactile signals. Our experiments demonstrate interactive, long-horizon, multimodal prediction at 50 Hz. We then show how our model enables scalable data generation for policy training and evaluation using tactile and multi-view visual observations, including wrist-mounted and novel camera views. Furthermore, we scale our method to large datasets containing diverse objects and demonstrate model-based planning with unseen objects and robot configurations. Together, these results highlight the potential of hybrid particle-voxel dynamics as a foundation for multimodal 3D world simulation.

## TL;DR

Predicting how the world evolves in response to robot actions is central to policy learning, evaluation, and planning. However, many action-conditioned world models predict future observations in 2D image or video space without explicitly modeling the underlying 3D scene, making spatial consistency across viewpoints and over long-horizon interactions challenging.

## Related
<!-- [[other-paper-citekey]] -->
