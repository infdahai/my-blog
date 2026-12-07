---
citekey: "guProxy2PolicySingleImagePoliciesProxyScene2026"
title: "Proxy2Policy: From a Single Image to Robot Policies via a Proxy Scene"
authors: ["Aoxiang Gu", "Wenlong Dong", "Chao Tang", "Dehao Huang", "Guangcheng Chen", "Zhitian Chen", "Yanci Wen", "Bolin Zou", "Hong Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.00289"
doi: "10.48550/arXiv.2612.00289"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# Proxy2Policy: From a Single Image to Robot Policies via a Proxy Scene

> Aoxiang Gu, Wenlong Dong, Chao Tang, Dehao Huang, Guangcheng Chen, Zhitian Chen, Yanci Wen, Bolin Zou, Hong Zhang · 2026
> [arXiv](https://arxiv.org/abs/2612.00289) · [PDF](https://arxiv.org/pdf/2612.00289)

## Abstract

Synthesizing demonstrations in reconstructed scenes reduces costly manual data collection for robot policy learning. For scalable deployment, we study demonstration synthesis from a single RGB-D image. However, effective demonstration synthesis requires both reliable physical interaction for trajectory generation and high-fidelity visual rendering for policy learning. Existing methods use one reconstructed scene for both, which a single view cannot faithfully recover. We propose Proxy2Policy to decouple them: trajectories from a simplified 3D proxy, visual observations from video generation. It (1) constructs a proxy scene, where VLM agents model task-relevant geometry until simulated trials succeed; (2) augments manipulation trajectories, where object-centric skills from successful trials are transferred to new layouts and connected via motion planning; and (3) generates observations, where the video generation model turns coarse proxy renderings along these trajectories into high-fidelity observations. For trajectories, our proxy scenes reach 99.0% replay success in simulation (vs. at most 64.5% for single-view baselines). For observations, our video generation halves perceptual error (LPIPS 0.23 vs. 0.46), and with trajectories fixed, policies trained on these observations outperform the best baseline by 37.0 ($π_{0.5}$) and 46.5 (GR00T N1.7) points in simulation. For real-robot deployment, policies trained on our full demonstrations reach 73.8% mean success on four tasks, 1.7x the best baseline (42.5%).

## TL;DR

Synthesizing demonstrations in reconstructed scenes reduces costly manual data collection for robot policy learning. For scalable deployment, we study demonstration synthesis from a single RGB-D image.

## Related
<!-- [[other-paper-citekey]] -->
