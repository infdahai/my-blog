---
citekey: "zhangFlexRSIBenchmarkingRecursiveSelfImprovementFrontierAgents2026"
title: "Flex-RSI: Benchmarking Recursive Self-Improvement of Frontier Agents"
authors: ["Jingdong Zhang", "Jionghao Wang", "Zhengming Yu", "Yancheng Cai", "Wei Chow", "Chris Choy", "Zhiyang Dou", "Hang Hua", "Jiachen Li", "Zhixuan Liu", "Chen Wang", "Songlin Wei", "Siyuan Yang", "Yu Yuan", "Xiaohang Zhan", "Yucheng Zhang", "Shuhong Zheng", "Xin Li", "Lingjie Liu", "Wojciech Matusik", "Zhengzhong Tu", "Wenping Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.08946"
doi: "10.48550/arXiv.2611.08946"
tags: [paper, embodied-ai, "cs.AI", "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-10
---

# Flex-RSI: Benchmarking Recursive Self-Improvement of Frontier Agents

> Jingdong Zhang, Jionghao Wang, Zhengming Yu, Yancheng Cai, Wei Chow, Chris Choy, Zhiyang Dou, Hang Hua, Jiachen Li, Zhixuan Liu, Chen Wang, Songlin Wei, Siyuan Yang, Yu Yuan, Xiaohang Zhan, Yucheng Zhang, Shuhong Zheng, Xin Li, Lingjie Liu, Wojciech Matusik, Zhengzhong Tu, Wenping Wang · 2026
> [arXiv](https://arxiv.org/abs/2611.08946) · [PDF](https://arxiv.org/pdf/2611.08946)

## Abstract

Frontier language models are increasingly deployed as agents, and how well an agent performs depends not only on its model but also on its harness: the prompts, tools, memory, and control loop through which the model acts. When an agent is applied to a new problem, a natural question is whether it can use the feedback of the task to improve the way it works, and not merely its answer. Most existing benchmarks keep the agent's harness fixed and score the solution it produces, or target large-scale model training. We introduce Flex-RSI, a benchmark for the recursive self-improvement of agents on vision and robotics tasks under a fixed budget. In each round, an executor improves the task solution, which is kept only if it scores higher on held-out validation data, and an improver then revises the harness, including the executor and itself. Every run starts from the same general-purpose harness, and the final solution is scored on hidden test data. Evaluating closed-source and open-weight models on tasks spanning perception, reasoning, robot action, 3D reconstruction, visual creation, and infrastructure, we find that self-improvement helps most when the agent builds its own solution, that feedback recording only success or failure holds back open-weight models, and that open-weight models fall furthest behind where outputs must pass strict checks of physical stability or exact correctness. Paired runs further show that editing the harness itself contributes to the gains.

## TL;DR

Frontier language models are increasingly deployed as agents, and how well an agent performs depends not only on its model but also on its harness: the prompts, tools, memory, and control loop through which the model acts. When an agent is applied to a new problem, a natural question is whether it can use the feedback of the task to improve the way it works, and not merely its answer.

## Related
<!-- [[other-paper-citekey]] -->
