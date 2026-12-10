---
citekey: "chenAgentMimicCrossEmbodimentTransferHumanoidWholeBodyControl2026"
title: "AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing"
authors: ["Jason Chen", "Toan Nguyen", "Yue Wang", "Daniel Seita"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.12289"
doi: "10.48550/arXiv.2612.12289"
tags: [paper, embodied-ai, "cs.CV", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing

> Jason Chen, Toan Nguyen, Yue Wang, Daniel Seita · 2026
> [arXiv](https://arxiv.org/abs/2612.12289) · [PDF](https://arxiv.org/pdf/2612.12289)

## Abstract

Whole-body motion tracking enables humanoids to imitate diverse behaviors, yet extending existing trained policies to a new embodiment typically requires substantial retraining with large-scale motion data and compute. We present AgentMimic, which transfers a tracking policy pretrained on one humanoid to new humanoids by directly editing its weights, without gradient-based training. Editing the weights does not require GPU training, the original training data, or its training pipeline. Since each edit is derived by reasoning about how the network controls the robot, editing weights enables a greater understanding of the policy rather than treating it as a black box. AgentMimic leverages a closed loop of four frontier LLM agents. A network agent inspects the pretrained policy and identifies which weights or layers to modify and whether additional layers are needed. A study agent investigates different parts of the network in simulation to find how the model's internal features control the robot's motion. An edit agent leverages these findings into structured edits. A sim-to-real agent stress-tests the edited policy under control delays and randomized physics, using observed failures to guide subsequent iterations. We use AgentMimic to transfer SONIC and SuperMimic, pretrained on the Unitree G1, to the larger Unitree H2 that is substantially different in morphology, scale, and dynamics. We further demonstrate transfer to additional embodiments and validate the approach in real-world experiments on the H2. These results suggest that agentic weight editing is a practical alternative to retraining for cross-embodiment humanoid control. Our project website is available at https://agentmimic.github.io/.

## TL;DR

Whole-body motion tracking enables humanoids to imitate diverse behaviors, yet extending existing trained policies to a new embodiment typically requires substantial retraining with large-scale motion data and compute. We present AgentMimic, which transfers a tracking policy pretrained on one humanoid to new humanoids by directly editing its weights, without gradient-based training.

## Related
<!-- [[other-paper-citekey]] -->
