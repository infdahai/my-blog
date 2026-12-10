---
citekey: "zhouLODGraspLanguageAlignedDiffusionPartOrientationConditioning2026"
title: "LOD-Grasp: Language-Aligned Diffusion with Part-Orientation Conditioning for Task-Oriented Grasping"
authors: ["Yupeng Zhou", "Deyun Qin", "Hanqian Luo", "Zezhi Liu", "Shuaijie Li", "Yongchun Fang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.13117"
doi: "10.48550/arXiv.2612.13117"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# LOD-Grasp: Language-Aligned Diffusion with Part-Orientation Conditioning for Task-Oriented Grasping

> Yupeng Zhou, Deyun Qin, Hanqian Luo, Zezhi Liu, Shuaijie Li, Yongchun Fang · 2026
> [arXiv](https://arxiv.org/abs/2612.13117) · [PDF](https://arxiv.org/pdf/2612.13117)

## Abstract

Task-oriented grasping requires more than physical stability: for many tools, contacting the wrong functional part or adopting an incompatible orientation can render a stable grasp unusable. However, existing language-guided methods mainly infer grasp regions, while task-relevant orientations are obtained from demonstrations, retrieval, or post-hoc filtering, limiting explicit language control. We formulate this problem as language-guided 6-DoF grasp generation jointly conditioned on the target functional part and task-relevant orientation. In this paper, we propose LOD-Grasp (Language-Aligned Part-Orientation-Conditioned Diffusion for Grasping), a two-stage framework that first learns a controllable grasp prior from structured part-orientation descriptions through conditional diffusion with explicit direction guidance. It then uses a LoRA-adapted LLM to map free-form task instructions into the learned condition space. We also introduce POAGraspNet, a dataset containing 205 object instances and 140K 6-DoF grasps generated in simulation, with annotations linking manipulation tasks to functional parts and compatible orientations. Across simulation and real-world robot experiments, LOD-Grasp achieves orientation success rates of 91.96% and 92.50%, respectively, outperforming all compared baselines and demonstrating strong sim-to-real generalization.

## TL;DR

Task-oriented grasping requires more than physical stability: for many tools, contacting the wrong functional part or adopting an incompatible orientation can render a stable grasp unusable. However, existing language-guided methods mainly infer grasp regions, while task-relevant orientations are obtained from demonstrations, retrieval, or post-hoc filtering, limiting explicit language control.

## Related
<!-- [[other-paper-citekey]] -->
