---
citekey: "loRobotArenaInfty360OpenWorldEvaluationSimulationNative2026"
title: "RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring"
authors: ["Pang-Chi Lo", "Kashu Yamazaki", "Yash Jangir", "Brian Yang", "Yidi Zhang", "Katerina Fragkiadaki"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.15479"
doi: "10.48550/arXiv.2612.15479"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-11
---

# RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring

> Pang-Chi Lo, Kashu Yamazaki, Yash Jangir, Brian Yang, Yidi Zhang, Katerina Fragkiadaki · 2026
> [arXiv](https://arxiv.org/abs/2612.15479) · [PDF](https://arxiv.org/pdf/2612.15479)

## Abstract

Evaluating robot policies at scale remains a fundamental bottleneck: real-world testing is costly and difficult to reproduce, while simulation benchmarks require substantial environment engineering and manually designed task evaluators. We introduce RobotArena$\infty$ 360, a framework for scalable, simulation-native evaluation of robot policies. Given a single image of a real manipulation environment, RobotArena$\infty$ 360 constructs a fully 3D interactive digital twin by combining generative Gaussian reconstruction with metric alignment and collision-aware geometry, supporting arbitrary camera viewpoints including wrist cameras and exposing privileged physical state for evaluation. RobotArena$\infty$ 360 further introduces agentic scoring: rather than using foundation models to evaluate rollout videos directly, we harness a coding agent to translate natural-language tasks into deterministic programs over simulator state. These programs decompose tasks into interpretable physical milestones and measure both binary success and continuous progress without model inference at evaluation time. We instantiate 20 environments from DROID and benchmark six state-of-the-art policies spanning diverse architectures. Our experiments uncover substantial performance differences obscured by binary success alone and show that agent-generated evaluators align more closely with human judgment than VLM-based scoring does. We also pinpoint key sources of simulation-evaluation mismatch, including shadows, controller dynamics, and inference latency. Together, RobotArena$\infty$ 360 turns existing robot datasets into programmable evaluation platforms even under limited camera views or lack of complete environment or object scans, while substantially reducing human effort and cost.

## TL;DR

Evaluating robot policies at scale remains a fundamental bottleneck: real-world testing is costly and difficult to reproduce, while simulation benchmarks require substantial environment engineering and manually designed task evaluators. We introduce RobotArena$\infty$ 360, a framework for scalable, simulation-native evaluation of robot policies.

## Related
<!-- [[other-paper-citekey]] -->
