---
citekey: "huVAGAScalableSubtaskSupervisionFoundationModels2026"
title: "VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models"
authors: ["Zijing Hu", "Fengda Zhang", "Kesen Zhao", "Jiachun Pan", "Mingze Zhou", "Weijia Wu", "Kun Kuang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.13611"
doi: "10.48550/arXiv.2612.13611"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models

> Zijing Hu, Fengda Zhang, Kesen Zhao, Jiachun Pan, Mingze Zhou, Weijia Wu, Kun Kuang · 2026
> [arXiv](https://arxiv.org/abs/2612.13611) · [PDF](https://arxiv.org/pdf/2612.13611)

## Abstract

Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning and subtask-conditioned action generation. Existing approaches based on vision-language models (VLMs) can overlook key events in robot videos, limiting the accuracy of subtask annotations. To address this issue, we propose Visual Action-Grounded subtask Annotation (VAGA). Our key insight is that visual observations around changes in the motion patterns of individual robot body parts provide key evidence of task progress. VAGA detects visual signal changes to localize action event boundaries, then uses visual evidence from boundary frames to guide a VLM in aggregating action events into subtasks. Experiments on our human-annotated VAGA-Bench and downstream robot learning tasks demonstrate improved temporal annotation quality and effective supervision for high-level policies, VLA models, and world models. The project page of this work is available at https://hu-zijing.github.io/VAGA/

## TL;DR

Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning and subtask-conditioned action generation.

## Related
<!-- [[other-paper-citekey]] -->
