---
citekey: "daiMixedInitiativeHierarchicalControlProceduralMemory2026"
title: "Mixed-Initiative Hierarchical Robot Control with Procedural Memory"
authors: ["Yinpei Dai", "Jean Mercat", "Isabella Huang", "Shanmuga Harikumar", "Paarth Shah", "Joyce Chai", "Kushal Arora"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08595"
doi: "10.48550/arXiv.2612.08595"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# Mixed-Initiative Hierarchical Robot Control with Procedural Memory

> Yinpei Dai, Jean Mercat, Isabella Huang, Shanmuga Harikumar, Paarth Shah, Joyce Chai, Kushal Arora · 2026
> [arXiv](https://arxiv.org/abs/2612.08595) · [PDF](https://arxiv.org/pdf/2612.08595)

## Abstract

Hierarchical robot policies typically combine a vision-language model (VLM) for high-level reasoning with a vision-language-action model (VLA) for low-level control. However, these systems remain largely VLM-driven, with limited feedback from execution progress and little reuse of accumulated experience. We introduce MIRA (Mixed-Initiative Reasoning and Action), a hierarchical framework that coordinates reasoning, action, and procedural memory. System 1 jointly predicts robot actions and subgoal execution progress, enabling the VLA to help determine when further deliberation is needed. System 2 operates in three modes (planning, execution, and summary) to maintain milestone-level plans, generate fine-grained subgoals, monitor execution, and distill demonstrations into reusable task recipes. On RoboCasa365, MIRA achieves 45.5% success compared with 16.9% for the released $\pi_{0.5}$ baseline, and language steering further improves success to 53.7%. On unseen task compositions specified by short goals, a task recipe extracted from a single demonstration video improves success from 3.5% to 9.6%, reaching 16.7% with language steering, without parameter updates. Furthermore, integrating the frozen System 1 into an agentic coding harness achieves 87.9\% success while delegating 71.4% of control steps to the learned policy. These results highlight the benefits of coordinating reasoning, action, and procedural memory for long-horizon robot manipulation.

## TL;DR

Hierarchical robot policies typically combine a vision-language model (VLM) for high-level reasoning with a vision-language-action model (VLA) for low-level control. However, these systems remain largely VLM-driven, with limited feedback from execution progress and little reuse of accumulated experience.

## Related
<!-- [[other-paper-citekey]] -->
