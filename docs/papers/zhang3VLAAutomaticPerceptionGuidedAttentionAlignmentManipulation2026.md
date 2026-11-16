---
citekey: "zhang3VLAAutomaticPerceptionGuidedAttentionAlignmentManipulation2026"
title: "$A^3$-VLA: Automatic Perception-Guided Attention Alignment for Robot Manipulation"
authors: ["Shengzhe Zhang", "Qi Zhang", "Dazhong Shen", "Chao Wang", "Shaopeng Zhai", "Hui Xiong"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.06447"
doi: "10.48550/arXiv.2611.06447"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-06
---

# $A^3$-VLA: Automatic Perception-Guided Attention Alignment for Robot Manipulation

> Shengzhe Zhang, Qi Zhang, Dazhong Shen, Chao Wang, Shaopeng Zhai, Hui Xiong · 2026
> [arXiv](https://arxiv.org/abs/2611.06447) · [PDF](https://arxiv.org/pdf/2611.06447)

## Abstract

Vision-Language-Action Models (VLAs) enable robots to perform manipulation tasks by leveraging Vision-Language Models (VLMs) to process visual observations and language instructions. However, the action prediction objective itself lacks fine-grained task-specific perceptual supervision, making it prone to relying on task-irrelevant visual shortcuts, leading attention away from target objects and key interaction areas, thereby limiting its operational performance and generalization ability. To address this, we propose Automatic Perception-Guided Attention Alignment for Robot Manipulation ($A^3$-VLA), a framework that derives task-specific visual guidance from the manipulation process itself. Specifically, $A^3$-VLA first generates heuristic candidate regions for target objects and the robot from interaction-induced visual changes, and refines them with a visual segmentation model offline. These regions serve as explicit perceptual guidance through two complementary objectives: an attention allocation loss that encourages sufficient focus on task-critical regions when language or robot state tokens query the visual input, and a contrastive learning loss that aligns the representations of candidate target regions with language instructions while separating them from task-irrelevant regions. Extensive experiments on simulated and real-world manipulation tasks demonstrate that $A^3$-VLA consistently improves multiple VLA backbones, with an average success rate gain of 6.5% - 25.2% across benchmarks.

## TL;DR

Vision-Language-Action Models (VLAs) enable robots to perform manipulation tasks by leveraging Vision-Language Models (VLMs) to process visual observations and language instructions. However, the action prediction objective itself lacks fine-grained task-specific perceptual supervision, making it prone to relying on task-irrelevant visual shortcuts, leading attention away from target objects and key interaction areas, thereby limiting its operational performance and generalization ability.

## Related
<!-- [[other-paper-citekey]] -->
