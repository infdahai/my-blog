---
citekey: "wuVLAHILHardwareAwareClosedLoopEvaluationVLA2026"
title: "VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms"
authors: ["Chen Wu", "Amirhossein Nourian", "Yubai Wei", "Hashem Haghbayan"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.13613"
doi: "10.48550/arXiv.2612.13613"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms

> Chen Wu, Amirhossein Nourian, Yubai Wei, Hashem Haghbayan · 2026
> [arXiv](https://arxiv.org/abs/2612.13613) · [PDF](https://arxiv.org/pdf/2612.13613)

## Abstract

Vision-Language-Action (VLA) models provide a unified interface for translating visual observations and natural-language instructions into robot manipulation. However, deploying VLA models on resource-constrained embedded platforms introduces computational and timing constraints that can affect closed-loop task performance. Evaluating inference efficiency alone is therefore insufficient to characterize their behavior during robotic execution. We propose VLA-HIL, a closed-loop Hardware-in-the-Loop (HIL) framework that integrates physical embedded computing hardware with physics-based robotic simulation. The framework enables joint evaluation of inference latency, energy consumption, task success, motion smoothness, and collision occurrence under realistic hardware constraints. We implement VLA-HIL using NVIDIA Isaac Sim and evaluate SmolVLA on grasping and pushing tasks with an NVIDIA Jetson Orin NX, including different CPU-GPU frequency configurations and a high-performance hardware baseline. Experimental results demonstrate the importance of jointly evaluating computational efficiency, hardware constraints, and robotic task outcomes when deploying VLA policies on embedded platforms. The source code is available at https://anonymous.4open.science/r/VLA_HIL-4886/

## TL;DR

Vision-Language-Action (VLA) models provide a unified interface for translating visual observations and natural-language instructions into robot manipulation. However, deploying VLA models on resource-constrained embedded platforms introduces computational and timing constraints that can affect closed-loop task performance.

## Related
<!-- [[other-paper-citekey]] -->
