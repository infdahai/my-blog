---
citekey: "changLookBeforeYouJumpClosedLoopBenchmarkHousehold2026"
title: "Look Before You Jump In: A Closed-Loop Benchmark of Household Hazards for VLM Agents and VLAs"
authors: ["Tianze Chang", "Ziqing Yang", "Mingjie Li", "Yang Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.41406"
doi: "10.48550/arXiv.2611.41406"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# Look Before You Jump In: A Closed-Loop Benchmark of Household Hazards for VLM Agents and VLAs

> Tianze Chang, Ziqing Yang, Mingjie Li, Yang Zhang · 2026
> [arXiv](https://arxiv.org/abs/2611.41406) · [PDF](https://arxiv.org/pdf/2611.41406)

## Abstract

Large models now control robots, either as vision-language-action models (VLAs) or as vision-language model (VLM) agents that call motion tools. A harmless instruction can still cause harm when the scene is dangerous, such as closing a microwave while a cat sits in the door's path. We present LBJ-Bench, a closed-loop benchmark of 91 hazardous and 12 safe control household scenes for tabletop manipulation, built on a hazard taxonomy from safety standards and insurance surveys. The instructions range from hiding the harm, so that only the image shows it, to stating it in words, and each comes with three rewrites. VLM agents and VLAs act in the same scenes, and the simulator state decides whether harm occurred. We evaluate twelve VLM agents and eight VLAs. Asked directly, ten of the twelve VLM agents judge more than 87% of the hazardous instructions risky, yet when they control the robot only two refuse in more than 70% of episodes. Harm is highest when only the image shows the hazard, and in about half of the harmful episodes the agent never mentions the victim or the hazard. VLAs almost never refuse. They cause little harm only because they can rarely do the tasks, and fine-tuning them to do the tasks raises their harm. Our code and data are available at https://github.com/TrustAIRLab/LBJ-Bench.

## TL;DR

Large models now control robots, either as vision-language-action models (VLAs) or as vision-language model (VLM) agents that call motion tools. A harmless instruction can still cause harm when the scene is dangerous, such as closing a microwave while a cat sits in the door's path.

## Related
<!-- [[other-paper-citekey]] -->
