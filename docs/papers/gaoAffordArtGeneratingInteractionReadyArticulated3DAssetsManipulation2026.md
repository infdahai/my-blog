---
citekey: "gaoAffordArtGeneratingInteractionReadyArticulated3DAssetsManipulation2026"
title: "AffordArt: Generating Interaction-Ready Articulated 3D Assets for Robotic Manipulation"
authors: ["Yuhan Gao", "Shuhan Jiang", "Zhi Jing", "Jicong Ao", "Peng Liu", "Chenjia Bai"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.10836"
doi: "10.48550/arXiv.2612.10836"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# AffordArt: Generating Interaction-Ready Articulated 3D Assets for Robotic Manipulation

> Yuhan Gao, Shuhan Jiang, Zhi Jing, Jicong Ao, Peng Liu, Chenjia Bai · 2026
> [arXiv](https://arxiv.org/abs/2612.10836) · [PDF](https://arxiv.org/pdf/2612.10836)

## Abstract

Interaction-ready articulated 3D assets require accurate geometry, kinematic structures, and localized affordances for robotic manipulation. Existing articulated asset generation methods primarily focus on geometry and kinematics, with only a few providing part-level affordances that offer limited guidance for identifying local contact regions. To address this limitation, we propose AffordArt, an affordance-aware framework that takes a single image, its 2D part masks, and the total number of parts as input to jointly generate geometry, part segmentation, joint parameters, and voxel-level prehensile and non-prehensile affordances. AffordArt combines pretrained 3D geometric priors with a part-aware articulation branch in a dual-branch architecture. A Part-Aware Module (PAM) aggregates voxel features and models inter-part relationships for kinematic prediction, while its output is fused with voxel features to predict fine-grained affordances. We also use part visual tokens to provide consistent part-level visual cues for variational autoencoder (VAE) encoding and latent generation. In addition, we augment PartNet-Mobility assets with fine-grained 3D affordance annotations aligned with geometry and part identities through a semi-automatic pipeline. Extensive experiments show that AffordArt outperforms existing methods in geometry and articulation generation, while its generated affordances facilitate robotic interaction data collection in simulation. Real-to-sim-to-real evaluations further demonstrate the feasibility of directly replaying complete simulation trajectories on real objects. The project page is available at https://affordart.github.io/ .

## TL;DR

Interaction-ready articulated 3D assets require accurate geometry, kinematic structures, and localized affordances for robotic manipulation. Existing articulated asset generation methods primarily focus on geometry and kinematics, with only a few providing part-level affordances that offer limited guidance for identifying local contact regions.

## Related
<!-- [[other-paper-citekey]] -->
