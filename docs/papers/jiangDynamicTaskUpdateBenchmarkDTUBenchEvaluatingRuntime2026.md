---
citekey: "jiangDynamicTaskUpdateBenchmarkDTUBenchEvaluatingRuntime2026"
title: "Dynamic Task Update Benchmark (DTU-Bench): Evaluating Runtime Task Adaptation in Robotic Manipulation"
authors: ["Yanran Jiang", "Cécile Paris", "Dana Kulić", "Leimin Tian"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.34538"
doi: "10.48550/arXiv.2611.34538"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-27
---

# Dynamic Task Update Benchmark (DTU-Bench): Evaluating Runtime Task Adaptation in Robotic Manipulation

> Yanran Jiang, Cécile Paris, Dana Kulić, Leimin Tian · 2026
> [arXiv](https://arxiv.org/abs/2611.34538) · [PDF](https://arxiv.org/pdf/2611.34538)

## Abstract

Vision-language-action (VLA) policies perform well on fixed-instruction robotic manipulation benchmarks, but their ability to adapt to instruction changes during execution remains understudied. We introduce the Dynamic Task Update Benchmark (DTU-Bench), evaluating 40 task revisions across seven update types and three execution stages using LIBERO, a simulated robotic manipulation benchmark. We compare performance when a new instruction is given before execution starts versus during execution, and examine whether the new task instructions are followed. Across 13 representative VLA configurations, average task success is 95.8% on the original object-manipulation tasks, compared with only 1.6% when the instruction changes which object to manipulate during execution. Controlled diagnostics show that policies often complete the original task before the updated one, and that their responses depend on the robot's physical state. We further test whether a simple scripted controller that releases the grasped object and moves the arm back helps robots respond to instruction changes. This improves success from 2% to 38% for π0.5 and from 8% to 48% for DM0.5, but can cause unwanted object motion. These findings reveal limitations that fixed-instruction benchmarks and task-success metrics alone can overlook in evaluating robotic manipulation. Project page: https://dtu-bench.github.io/

## TL;DR

Vision-language-action (VLA) policies perform well on fixed-instruction robotic manipulation benchmarks, but their ability to adapt to instruction changes during execution remains understudied. We introduce the Dynamic Task Update Benchmark (DTU-Bench), evaluating 40 task revisions across seven update types and three execution stages using LIBERO, a simulated robotic manipulation benchmark.

## Related
<!-- [[other-paper-citekey]] -->
