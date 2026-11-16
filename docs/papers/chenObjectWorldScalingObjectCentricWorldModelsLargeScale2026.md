---
citekey: "chenObjectWorldScalingObjectCentricWorldModelsLargeScale2026"
title: "ObjectWorld: Scaling Object-Centric World Models with A Large-Scale 3D Full-Object Flow Dataset"
authors: ["Haonan Chen", "Sicheng Isabella Lu", "Haitian Li", "Jiajin Wu", "Hexiang Wei", "Jiawei Zhang", "Xin Fei", "Yiwen Hou", "Chenrui Tie", "Chongkai Gao", "Sheng Wang", "Lin Shao"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.11085"
doi: "10.48550/arXiv.2611.11085"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-11
---

# ObjectWorld: Scaling Object-Centric World Models with A Large-Scale 3D Full-Object Flow Dataset

> Haonan Chen, Sicheng Isabella Lu, Haitian Li, Jiajin Wu, Hexiang Wei, Jiawei Zhang, Xin Fei, Yiwen Hou, Chenrui Tie, Chongkai Gao, Sheng Wang, Lin Shao · 2026
> [arXiv](https://arxiv.org/abs/2611.11085) · [PDF](https://arxiv.org/pdf/2611.11085)

## Abstract

Generative world modeling from large-scale visual data offers a promising path toward scalable robot manipulation. This calls for an intermediate representation that can be supervised at scale and remains actionable for downstream control. We propose 3D full-object flow, an object-centric motion representation that assigns dense 3D trajectories to points across the complete surface of a target object, including its occluded regions. By extending visible-surface object flow to the full object geometry, this representation makes complete object motion explicit and applies uniformly to both rigid and deformable objects. To realize the potential of this representation at scale, we introduce a 1210-hour full-object flow dataset that addresses the scarcity of large-scale supervision for complete 3D object motion. The dataset integrates diverse real-world videos and physical simulations, with a scalable annotation pipeline for recovering full-object motion from real-world observations and quality metrics for systematically assessing annotation quality. We then train a world model that takes an image and a task description as input and predicts dense full-object flow over the reconstructed object geometry. Experiments show reliable annotation quality, data-scalable flow prediction, and effective downstream manipulation across novel scenes and robot embodiments. Project website with additional results and videos: https://nus-lins-lab.github.io/ObjectWorld/.

## TL;DR

Generative world modeling from large-scale visual data offers a promising path toward scalable robot manipulation. This calls for an intermediate representation that can be supervised at scale and remains actionable for downstream control.

## Related
<!-- [[other-paper-citekey]] -->
