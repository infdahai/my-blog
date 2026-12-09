---
citekey: "liuReEmbodyCrossEmbodimentLearningZeroShotDataTransfer2026"
title: "ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer"
authors: ["Yichen Liu", "Guodong Lv", "Yintianrun Zhang", "Quanwei Zhang", "Shilong Li", "Hongyu Zhang", "Kewei Zhang", "Zhengzhe Chen", "Jiaming Liu", "Leixing Wang", "Feixiang Ruan", "Daquan Zhou"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.11007"
doi: "10.48550/arXiv.2612.11007"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# ReEmbody: Cross-Embodiment Robot Learning via Zero-Shot Data Transfer

> Yichen Liu, Guodong Lv, Yintianrun Zhang, Quanwei Zhang, Shilong Li, Hongyu Zhang, Kewei Zhang, Zhengzhe Chen, Jiaming Liu, Leixing Wang, Feixiang Ruan, Daquan Zhou · 2026
> [arXiv](https://arxiv.org/abs/2612.11007) · [PDF](https://arxiv.org/pdf/2612.11007)

## Abstract

Robot datasets continue to grow, yet a new embodiment can still lack training data for tasks already demonstrated on other robots. Differences in mechanics, action interfaces, and camera observations limit the transfer of these recordings, creating a gap between the availability of robot data and its usability across embodiments. We present ReEmbody, a framework for zero-shot cross-embodiment data transfer that converts source demonstrations into real-ready training data without collecting task-specific target demonstrations. To preserve task relations and interaction order across embodiments, ReEmbody binds predefined task-family relation contracts to reconstructed source objects and extracts contact and timing evidence through source replay. These cues guide an LLM agent to develop controllers with target-specific grasps and motions and refine them through measured task and physical feedback. Accepted executions are rendered in a target workspace model, producing synchronized target-camera observations paired with target actions for policy fine-tuning. Across three tasks on two differently configured real robots, policies fine-tuned on the transferred data achieve 78.3-85.0% mean success without further real-world training. Across 16 RoboTwin 2.0 task-body pairs, ReEmbody achieves 67.7% controller success and 51.8% learned-policy success, compared with 50.9% and 33.3% for our RoboTwin code-generation baseline.

## TL;DR

Robot datasets continue to grow, yet a new embodiment can still lack training data for tasks already demonstrated on other robots. Differences in mechanics, action interfaces, and camera observations limit the transfer of these recordings, creating a gap between the availability of robot data and its usability across embodiments.

## Related
<!-- [[other-paper-citekey]] -->
