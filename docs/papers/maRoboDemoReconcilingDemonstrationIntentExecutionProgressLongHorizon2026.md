---
citekey: "maRoboDemoReconcilingDemonstrationIntentExecutionProgressLongHorizon2026"
title: "RoboDemo: Reconciling Demonstration Intent and Execution Progress for Long-Horizon Manipulation"
authors: ["Xiangkai Ma", "Zhihao Yuan", "Linbo Zhai", "Xinyi Wang", "Junjie Wang", "Sheng Xu", "Guiliang Liu", "Han Zhang", "Chuyi Chen", "Jifeng Gao", "Wenzhong Li"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.32256"
doi: "10.48550/arXiv.2611.32256"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-26
---

# RoboDemo: Reconciling Demonstration Intent and Execution Progress for Long-Horizon Manipulation

> Xiangkai Ma, Zhihao Yuan, Linbo Zhai, Xinyi Wang, Junjie Wang, Sheng Xu, Guiliang Liu, Han Zhang, Chuyi Chen, Jifeng Gao, Wenzhong Li · 2026
> [arXiv](https://arxiv.org/abs/2611.32256) · [PDF](https://arxiv.org/pdf/2611.32256)

## Abstract

Long-horizon robot manipulation requires more than predicting the next action from the current observation. The policy must maintain a global procedural prior that specifies the expected progress of each subtask stage, while also tracking the realized progress produced by its interactions. To this end, we propose RoboDemo, a demonstration-augmented manipulation framework built on Dual-Cascaded Test-Time-Training. RoboDemo accepts either a task-relevant human demonstration video or a semantically compatible robot video retrieved from simulation corpus as reference, allowing us to evaluate its applicability with and without paired human demonstrations. Task semantics and physical motion information from the reference video are then transferred into persistent demonstration-intent memory. During deployment, we causally compress online observations, robot states, and executed actions into interaction-progress memory. To keep reference intent stable while interaction progress continually evolves, reference and execution video tokens independently update their respective fast-weight states. The action expert performs cascaded memory reads, first obtaining reference guidance and then refining it using realized progress, allowing the policy to adapt to execution deviations without overwriting the stored intent. RoboDemo achieves 90.7% success on Imitator Game and 73.3% success across three real-world household tasks. Real-world videos, code and hf-weights are available in our project website.

## TL;DR

Long-horizon robot manipulation requires more than predicting the next action from the current observation. The policy must maintain a global procedural prior that specifies the expected progress of each subtask stage, while also tracking the realized progress produced by its interactions.

## Related
<!-- [[other-paper-citekey]] -->
