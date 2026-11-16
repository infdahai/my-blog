---
citekey: "huangClothDojoLearnedDataGenerationBenchmarkingBimanualGarmentFlattening2026"
title: "ClothDojo: Learned Data Generation and Benchmarking for Bimanual Garment Flattening and Folding"
authors: ["Zilong Huang", "Zipeng Ye", "Caicheng Wang", "Yuchen Xie", "Jiaxiang Luo"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.01190"
doi: "10.48550/arXiv.2611.01190"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-04
---

# ClothDojo: Learned Data Generation and Benchmarking for Bimanual Garment Flattening and Folding

> Zilong Huang, Zipeng Ye, Caicheng Wang, Yuchen Xie, Jiaxiang Luo · 2026
> [arXiv](https://arxiv.org/abs/2611.01190) · [PDF](https://arxiv.org/pdf/2611.01190)

## Abstract

Garment flattening and folding require robots to identify garment structure during manipulation and adapt their actions as the cloth deforms. We present ClothDojo, a simulation platform that generates adaptive manipulation trajectories at scale across diverse garments and initial states and evaluates policies in closed loop. ClothDojo encodes each garment's canonical mesh coordinates as an NOCS texture, providing canonical surface-position cues through the visual interface of a pretrained vision-language-action model. We fine-tune the model on human demonstrations and corrections to obtain a data-generation policy. The policy autonomously generates simulated manipulation trajectories, and we retain rollouts that satisfy task-specific success criteria. Each retained trajectory is re-rendered under a randomly sampled appearance to provide RGB observations for downstream policies that do not receive NOCS. Across both tasks, the policy produces nearly 8,000 successful trajectories over hundreds of garments. RGB policies trained on these generated trajectories outperform those trained directly on the original human demonstrations and corrections across all evaluated garment splits and appearance settings. Evaluations across multiple policy models show that overall performance and appearance robustness vary across models and tasks, while generalization to unseen garments remains a common challenge.

## TL;DR

Garment flattening and folding require robots to identify garment structure during manipulation and adapt their actions as the cloth deforms. We present ClothDojo, a simulation platform that generates adaptive manipulation trajectories at scale across diverse garments and initial states and evaluates policies in closed loop.

## Related
<!-- [[other-paper-citekey]] -->
