---
citekey: "fanEgoMirrorGeneratingMultiViewDemonstrationsEgocentricData2026"
title: "EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data"
authors: ["Hongwei Fan", "Xinyu Wang", "Chenbo Xin", "Yuxuan Yao", "Chengwei Zhang", "Yuxing Long", "Jiafeng Xu", "Xiaoqi Li", "Hao Dong"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.35934"
doi: "10.48550/arXiv.2611.35934"
tags: [paper, embodied-ai, "cs.CV", "cs.GR", "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data

> Hongwei Fan, Xinyu Wang, Chenbo Xin, Yuxuan Yao, Chengwei Zhang, Yuxing Long, Jiafeng Xu, Xiaoqi Li, Hao Dong · 2026
> [arXiv](https://arxiv.org/abs/2611.35934) · [PDF](https://arxiv.org/pdf/2611.35934)

## Abstract

General-purpose robot learning requires diverse demonstration data, yet collecting such data on physical robots is costly. Egocentric human videos offer a scalable alternative, but converting them into robot demonstrations remains challenging due to the observation gap between human egocentric views and multi-view robotic observations. To bridge this gap, we propose EgoMirror, a framework that converts egocentric human demonstrations into multi-view robot demonstrations. Our multi-view video generation model jointly generates head and wrist videos conditioned on shared 4D scene geometry, robot renderings, and human hand poses. To train this model without collecting human-robot paired data, we construct paired supervision through reverse synthesis, retargeting robot gripper motions into diverse human hand poses and reconstructing 4D scenes. We further develop an end-to-end system that converts VR-collected human videos into multi-view robot demonstrations with robot actions. Experiments on five real-world manipulation tasks show that policies trained on 50 converted human demonstrations per task achieve a 57% average success rate, comparable to 52% with the same number of real-robot demonstrations. Further experiments on spatial and texture editing highlight the potential of EgoMirror for generating diverse robot demonstrations.

## TL;DR

General-purpose robot learning requires diverse demonstration data, yet collecting such data on physical robots is costly. Egocentric human videos offer a scalable alternative, but converting them into robot demonstrations remains challenging due to the observation gap between human egocentric views and multi-view robotic observations.

## Related
<!-- [[other-paper-citekey]] -->
