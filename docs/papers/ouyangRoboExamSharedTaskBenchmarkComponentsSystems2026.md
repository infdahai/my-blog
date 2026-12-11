---
citekey: "ouyangRoboExamSharedTaskBenchmarkComponentsSystems2026"
title: "RoboExam: A Shared-Task Benchmark for Robotic Components and Systems"
authors: ["Weimin Ouyang", "Jixian Wu", "Ziyi Wang", "Yi Zhang", "Xiaobao Wei", "Hao Jiang", "Bohua Zhang", "Yichen Guo", "Sixiang Chen", "Zhimo Song", "Shilong Zou", "Haoran Li", "Yang Ding", "Meihao Fan", "Tinghao Wang", "Zhiyuan Qin", "Xiaozhu Ju", "Jian Tang", "Shanghang Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.15228"
doi: "10.48550/arXiv.2612.15228"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-11
---

# RoboExam: A Shared-Task Benchmark for Robotic Components and Systems

> Weimin Ouyang, Jixian Wu, Ziyi Wang, Yi Zhang, Xiaobao Wei, Hao Jiang, Bohua Zhang, Yichen Guo, Sixiang Chen, Zhimo Song, Shilong Zou, Haoran Li, Yang Ding, Meihao Fan, Tinghao Wang, Zhiyuan Qin, Xiaozhu Ju, Jian Tang, Shanghang Zhang · 2026
> [arXiv](https://arxiv.org/abs/2612.15228) · [PDF](https://arxiv.org/pdf/2612.15228)

## Abstract

Robotic agents increasingly integrate vision-language reasoning, action-outcome prediction, and robot control into interactive control loops. However, vision-language models (VLMs), action-conditioned world models (ACWMs), and robot policies are typically evaluated on separate benchmarks with different tasks and conditions. This makes it difficult to compare their task-specific strengths and trace how component outputs inform execution. We therefore introduce RoboExam, a benchmark and evaluation toolkit with three simulation tracks for VLM agents, ACWMs, and robot policies. The tracks share manipulation tasks and evaluation conditions while retaining track-specific inputs and metrics. RoboExam comprises 24 manipulation tasks on a dual-arm platform, 2,400 training demonstrations, and 600 shared simulation evaluation cases under five conditions: in-distribution, visual, semantic, and behavioral variation, and failure recovery. A fourth track evaluates real-robot deployment. To study how forecasts are used within a system, we build a hybrid agent combining VLM reasoning, robotic skill execution, and an optional ACWM forecasting tool. Across tracks, VLM agents and robot policies excel on different tasks, and visual variation is the condition that most affects policies, ACWMs, and the hybrid agent. Decision replay shows that even with ground-truth futures, the agent rarely attains the local goal after a failed plan, even at states where an executable repair is known to exist.

## TL;DR

Robotic agents increasingly integrate vision-language reasoning, action-outcome prediction, and robot control into interactive control loops. However, vision-language models (VLMs), action-conditioned world models (ACWMs), and robot policies are typically evaluated on separate benchmarks with different tasks and conditions.

## Related
<!-- [[other-paper-citekey]] -->
