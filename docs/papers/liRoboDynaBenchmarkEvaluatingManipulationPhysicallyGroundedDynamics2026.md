---
citekey: "liRoboDynaBenchmarkEvaluatingManipulationPhysicallyGroundedDynamics2026"
title: "RoboDyna: A Benchmark for Evaluating Robotic Manipulation under Physically Grounded Dynamics"
authors: ["Zhiyuan Li", "Rui Heng Yang", "Xuan Zhao", "Amir Rasouli"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.26969"
doi: "10.48550/arXiv.2611.26969"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-24
---

# RoboDyna: A Benchmark for Evaluating Robotic Manipulation under Physically Grounded Dynamics

> Zhiyuan Li, Rui Heng Yang, Xuan Zhao, Amir Rasouli · 2026
> [arXiv](https://arxiv.org/abs/2611.26969) · [PDF](https://arxiv.org/pdf/2611.26969)

## Abstract

Object manipulation in the dynamic real world requires understanding how the environment functions and evolves, and acting accordingly. Existing benchmarks, however, do not adequately address these needs. Physics-oriented benchmarks evaluate predictive fidelity but not closed-loop action. Dynamic robotic manipulation benchmarks often use simplified, physically implausible object motions, limiting evaluation of reasoning and action under realistic dynamics. Evaluation is also typically synchronized, freezing the environment during inference and making computation time irrelevant to task outcomes. To this end, we propose RoboDyna, a benchmark for evaluating the physical understanding and action capabilities of manipulation policies in dynamic scenes. RoboDyna comprises 20 conceptual dynamic tasks spanning five capability categories, with simple objects and minimal scene clutter, under a two-factor difficulty design, and 10 household tasks that instantiate the same capabilities in visually and semantically richer simulated real-world environments. RoboDyna provides 3,500 expert demonstrations, paired synchronous and asynchronous evaluation protocols, metrics for task success and partial completion, and interactive tools for human baseline evaluation. Evaluating vision-language-action models and a world-action model across 5.4K episodes, we find that all policies achieve success rates below 20%, revealing substantial limitations in dynamic manipulation. The world-action model captures simple physical dynamics but struggles with complex interactions, and its prediction fidelity does not consistently align with task success. Sync-async comparisons show that inference latency flips 5-12% of episode outcomes while changing average success rates by at most 3%. Human baselines substantially outperform all policies under matched conditions. Project page: https://robodyna.github.io/robodyna/

## TL;DR

Object manipulation in the dynamic real world requires understanding how the environment functions and evolves, and acting accordingly. Existing benchmarks, however, do not adequately address these needs.

## Related
<!-- [[other-paper-citekey]] -->
