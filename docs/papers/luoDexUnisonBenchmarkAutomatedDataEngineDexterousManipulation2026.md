---
citekey: "luoDexUnisonBenchmarkAutomatedDataEngineDexterousManipulation2026"
title: "DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation"
authors: ["Zhongjin Luo", "Haiyang Sun", "Naiyu Fang", "Zhenwei Wu", "Shuhan Fang", "Zhoujian Li", "Siyuan Huang", "Jianbo Liu", "Hongsheng Li"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.03165"
doi: "10.48550/arXiv.2612.03165"
tags: [paper, embodied-ai, "cs.AI", "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-04
---

# DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation

> Zhongjin Luo, Haiyang Sun, Naiyu Fang, Zhenwei Wu, Shuhan Fang, Zhoujian Li, Siyuan Huang, Jianbo Liu, Hongsheng Li · 2026
> [arXiv](https://arxiv.org/abs/2612.03165) · [PDF](https://arxiv.org/pdf/2612.03165)

## Abstract

Large-scale demonstration datasets and standardized benchmarks have advanced gripper-based manipulation, yet extending this progress to dexterous hands requires resources that capture fine-grained hand-object interactions within functional tasks. Script-based generators require task-specific engineering, while teleoperation incurs substantial operator effort, limiting the behaviors available for learning and evaluation. We introduce DexUnison, a simulation benchmark comprising 100 tabletop tasks across diverse application settings, covering sustained in-hand manipulation and independent finger actuation within functional activities. Each task pairs demonstrations for policy learning with executable environments, configurable initial states, and task-specific evaluators. We propose DexFactory, an automated Data Engine coordinating scene construction, manipulation synthesis, and evaluator generation. Code-as-Policy (CaP) generates task objects and control programs from language prompts, while reference-guided reinforcement learning transforms retargeted human interactions from videos and 3D data into robot policies. These learned policies provide demonstrations and callable skills, connecting dexterous contact control with CaP's geometric reasoning and task sequencing. CaP incorporates a recursive self-improvement (RSI) mechanism, coupling within-task debugging with cross-task reuse of validated code and procedural knowledge to support incremental benchmark expansion. Evaluation of representative policies shows that DexUnison remains highly challenging, establishing a testbed for advancing reliable dexterous manipulation. The project page is available at https://dexunison.github.io/

## TL;DR

Large-scale demonstration datasets and standardized benchmarks have advanced gripper-based manipulation, yet extending this progress to dexterous hands requires resources that capture fine-grained hand-object interactions within functional tasks. Script-based generators require task-specific engineering, while teleoperation incurs substantial operator effort, limiting the behaviors available for learning and evaluation.

## Related
<!-- [[other-paper-citekey]] -->
