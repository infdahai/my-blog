---
citekey: "yangRoboProbeBenchmarkingPhysicalPlausibilityWorldModels2026"
title: "RoboProbe: Benchmarking Physical Plausibility of Robot World Models"
authors: ["Zhuoying Yang", "Jiachen Ni", "Yichen Guo", "Xiaoshan Wu", "Mengyu Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.32152"
doi: "10.48550/arXiv.2611.32152"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-26
---

# RoboProbe: Benchmarking Physical Plausibility of Robot World Models

> Zhuoying Yang, Jiachen Ni, Yichen Guo, Xiaoshan Wu, Mengyu Wang · 2026
> [arXiv](https://arxiv.org/abs/2611.32152) · [PDF](https://arxiv.org/pdf/2611.32152)

## Abstract

Evaluating the physical plausibility of generated videos is critical for reliable robotic planning with world models. These videos inform action proposal and assessment before real-world execution, so undetected physical violations can lead to erroneous assessments of action feasibility and safety. Yet current video generators often produce physically implausible interactions. Detecting such violations directly with vision-language models (VLMs) remains challenging as physical verification requires evidence-grounded spatiotemporal reasoning beyond high-level semantic understanding. We develop five law-specific metrics for evaluating physical plausibility by combining spatiotemporal evidence from segmentation, tracking, 3D geometry, or appearance comparisons with targeted VLM reasoning: Contact fidelity, Object persistence, Solidity, Robot deformation, and Object deformation. Building on this metric suite, we introduce RoboProbe, an agentic evaluation framework that coordinates metric execution and selectively refines evaluations through constrained actions. To evaluate the physical plausibility of robot world models, we further introduce RP-Bench, with 761 human-labeled generated videos and 130 real demonstrations of 239 manipulation tasks from 12 robot datasets. On RP-Bench, all five metrics achieve AUROCs above 0.85 and outperform the evaluated learned judges, prior evaluators, and a frames-only Gemini baseline. Applying these metrics to five video generators reveals distinct patterns of physical violations across models, in both violation types and frequencies.

## TL;DR

Evaluating the physical plausibility of generated videos is critical for reliable robotic planning with world models. These videos inform action proposal and assessment before real-world execution, so undetected physical violations can lead to erroneous assessments of action feasibility and safety.

## Related
<!-- [[other-paper-citekey]] -->
