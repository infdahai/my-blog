---
citekey: "zhaoEmbodiedStudioTaskDrivenSimulationGenerationPlatformEmbodiedLearning2026"
title: "EmbodiedStudio: A Task-Driven Simulation Generation Platform for Embodied Learning and Evaluation"
authors: ["Yang Zhao", "Xubo Yang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.32534"
doi: "10.48550/arXiv.2611.32534"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-26
---

# EmbodiedStudio: A Task-Driven Simulation Generation Platform for Embodied Learning and Evaluation

> Yang Zhao, Xubo Yang · 2026
> [arXiv](https://arxiv.org/abs/2611.32534) · [PDF](https://arxiv.org/pdf/2611.32534)

## Abstract

Training and evaluating robots across diverse tasks requires a supply of simulation environments suited to those tasks. While recent scene and task generators offer a promising way to expand this supply, delivering a usable task environment still faces two practical gaps: generated scenes that look plausible in appearance often fail to support the intended task interactions or remain physically stable in simulation, and generated scoring programs frequently attempt task conditions without implementing them faithfully. We present EmbodiedStudio, a task-driven simulation generation platform that bridges these gaps by jointly authoring scene, task, robot-behavior, and rubric programs under closed-loop simulation feedback and independent review. Crucially, as the coding agent iteratively debugs scenes, behaviors, and stateful rubrics in simulation, this closed-loop process natively yields both forward construction experience for learning to build environments and physical execution experience for policy learning, all bound to frozen environment revisions for repeatable evaluation. Across scene generation, rubric evaluation, ablations, and learning studies, EmbodiedStudio substantially improves task readiness and rubric faithfulness while improving physical stability and retaining actionable supervision signals for layout authoring and policy adaptation.

## TL;DR

Training and evaluating robots across diverse tasks requires a supply of simulation environments suited to those tasks. While recent scene and task generators offer a promising way to expand this supply, delivering a usable task environment still faces two practical gaps: generated scenes that look plausible in appearance often fail to support the intended task interactions or remain physically stable in simulation, and generated scoring programs frequently attempt task conditions without implementing them faithfully.

## Related
<!-- [[other-paper-citekey]] -->
