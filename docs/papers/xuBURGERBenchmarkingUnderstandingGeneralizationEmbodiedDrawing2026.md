---
citekey: "xuBURGERBenchmarkingUnderstandingGeneralizationEmbodiedDrawing2026"
title: "BURGER: Benchmarking and Understanding Robotic Generalization via Embodied Drawing"
authors: ["Xiangyu Xu", "Bangshuai Peng", "Ziyi Liu", "Mengjie Zhao", "Chenhao Lu", "Zhengyang Fan", "Huazhe Xu", "Kaizhe Hu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2610.40532"
doi: "10.48550/arXiv.2610.40532"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-10-31
---

# BURGER: Benchmarking and Understanding Robotic Generalization via Embodied Drawing

> Xiangyu Xu, Bangshuai Peng, Ziyi Liu, Mengjie Zhao, Chenhao Lu, Zhengyang Fan, Huazhe Xu, Kaizhe Hu · 2026
> [arXiv](https://arxiv.org/abs/2610.40532) · [PDF](https://arxiv.org/pdf/2610.40532)

## Abstract

How effectively can vision-language-action (VLA) models learn diverse language-conditioned behaviors as training data scales? Investigating this question requires large and varied robot datasets, whose collection on physical robots remains costly. We introduce BURGER, a language-conditioned robotic drawing benchmark with a scalable, prompt-driven pipeline for generating continuous drawing trajectories, both in simulation and the real world. In BURGER, an agent starts from the same blank canvas and controls a robot arm to draw the object or spatial composition specified by language, while each instruction allows an open-ended variety of valid drawings and stroke orders. Using 28,200 simulated demonstrations spanning 282 drawing tasks, we evaluate five representative VLA models across data scales, language grounding, and multimodal behavior. BURGER supports fine-grained analysis of language grounding, spatial composition, and action generation, revealing distinct failure patterns across VLA models. Our experiments suggest that some VLA models can benefit from greater task diversity and demonstration scale, capture multimodal drawing behaviors, and generalize to unseen compositions of familiar objects. Finally, we deploy a trained policy on a Franka Panda arm, demonstrating the ability to draw reactively under human intervention. Project homepage and code can be found at https://siyingzhao.github.io/BURGER/.

## TL;DR

How effectively can vision-language-action (VLA) models learn diverse language-conditioned behaviors as training data scales? Investigating this question requires large and varied robot datasets, whose collection on physical robots remains costly.

## Related
<!-- [[other-paper-citekey]] -->
