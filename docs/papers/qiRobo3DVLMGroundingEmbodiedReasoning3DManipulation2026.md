---
citekey: "qiRobo3DVLMGroundingEmbodiedReasoning3DManipulation2026"
title: "Robo3D-VLM: Grounding Embodied Reasoning in 3D for Robotic Manipulation"
authors: ["Mingchao Qi", "Zihao Liu", "Yuanjin Li", "Jie Li", "Yuebo Meng", "Xing Liu", "Zhengxiong Liu", "Panfeng Huang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.38702"
doi: "10.48550/arXiv.2611.38702"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# Robo3D-VLM: Grounding Embodied Reasoning in 3D for Robotic Manipulation

> Mingchao Qi, Zihao Liu, Yuanjin Li, Jie Li, Yuebo Meng, Xing Liu, Zhengxiong Liu, Panfeng Huang · 2026
> [arXiv](https://arxiv.org/abs/2611.38702) · [PDF](https://arxiv.org/pdf/2611.38702)

## Abstract

Generalizable robotic manipulation requires embodied reasoning: understanding the scene, identifying what to manipulate, where to make contact, where to place it, and how it should move. However, existing vision-language models (VLMs) either reason in the image plane or address only isolated 3D capabilities, leaving a pixel-to-space gap between reasoning and physical execution. We propose Robo3D-VLM, a 7B VLM that grounds the full chain of embodied reasoning in 3D. It perceives metric geometry by fusing pixel-aligned point maps into its visual tokens and expresses every step as 3D points. Robo3D-VLM first acquires 3D spatial understanding via supervised fine-tuning (SFT), then extends it to the full chain via reinforcement fine-tuning (RFT) with rewards computed in 3D. To support training and evaluation, we construct Robo3D-3M, a large-scale dataset for 3D embodied reasoning, and Robo3D-Bench, a benchmark verifying it directly in 3D. Robo3D-VLM achieves the best overall performance across six spatial reasoning benchmarks and on Robo3D-Bench, and reaches 88.4% and 78.2% success rates on SimplerEnv WidowX and Google Robot and 88.0% across five real-world Franka tasks without any robot-specific action training, a 38.0-point improvement over the strongest baseline. It further handles long-horizon and contact-rich tasks with high-level planners and low-level controllers.

## TL;DR

Generalizable robotic manipulation requires embodied reasoning: understanding the scene, identifying what to manipulate, where to make contact, where to place it, and how it should move. However, existing vision-language models (VLMs) either reason in the image plane or address only isolated 3D capabilities, leaving a pixel-to-space gap between reasoning and physical execution.

## Related
<!-- [[other-paper-citekey]] -->
