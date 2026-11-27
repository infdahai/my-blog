---
citekey: "guXWorldTransferringVideoPriorsCrossEmbodimentControl2026"
title: "X-World: Transferring Video Priors to Cross-Embodiment Robot Control"
authors: ["Chun Gu", "Xiaofei Wei", "Yiming Chen", "Juntong Zhang", "Li Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.33914"
doi: "10.48550/arXiv.2611.33914"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-27
---

# X-World: Transferring Video Priors to Cross-Embodiment Robot Control

> Chun Gu, Xiaofei Wei, Yiming Chen, Juntong Zhang, Li Zhang · 2026
> [arXiv](https://arxiv.org/abs/2611.33914) · [PDF](https://arxiv.org/pdf/2611.33914)

## Abstract

Language-instructed manipulation requires robust closedloop policies, yet action-labeled robot trajectories are costly and limited in coverage. Human and robot videos provide complementary spatiotemporal priors for crossembodiment control. We propose X-World, which adapts pretrained video diffusion to variable views. A Q-Former compresses hidden states into tokens for a shared flowmatching expert that predicts action chunks. Datasetspecific projections map native states and actions. We adapt the backbone on large-scale robot and human videos, freeze it for action-only pretraining of the Q-Former and action expert, then post-train on the target platform. At inference, X-World responds at 20 Hz and overlaps updates with execution via asynchronous real-time chunking. X-World performs strongly on LIBERO and under zero-shot shifts on LIBERO-Plus. On hardware, it averages 81.7% success across six bimanual tasks on the side-mounted dual-arm UR5e, one of three real-robot configurations presented.

## TL;DR

Language-instructed manipulation requires robust closedloop policies, yet action-labeled robot trajectories are costly and limited in coverage. Human and robot videos provide complementary spatiotemporal priors for crossembodiment control.

## Related
<!-- [[other-paper-citekey]] -->
