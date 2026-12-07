---
citekey: "songHowShouldActEvaluatingPreferenceAlignedMobileManipulation2026"
title: "How Should Robots Act? Evaluating Preference-Aligned Mobile Manipulation"
authors: ["Xinshuai Song", "Erqi Fang", "Qianran Sun", "Han Huang", "Jianheng Ye", "Tao Pu", "Yang Liu", "Liang Lin"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.02116"
doi: "10.48550/arXiv.2612.02116"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# How Should Robots Act? Evaluating Preference-Aligned Mobile Manipulation

> Xinshuai Song, Erqi Fang, Qianran Sun, Han Huang, Jianheng Ye, Tao Pu, Yang Liu, Liang Lin · 2026
> [arXiv](https://arxiv.org/abs/2612.02116) · [PDF](https://arxiv.org/pdf/2612.02116)

## Abstract

Existing mobile manipulation benchmarks primarily evaluate terminal-state success, largely overlooking how robots execute tasks to meet user preferences. In household settings, user preferences govern intermediate decisions such as object selection, action ordering, efficiency, and safety. We introduce Preference-Aligned Mobile Manipulation (PAMM), a task formulation that integrates explicit human preferences into complex tasks with causally connected navigation and manipulation. Under a shared terminal objective, PAMM formalizes process-level preferences across four behavioral semantics: functional, categorical, greedy, and safety, providing structured intermediate state definitions and supervision for long-horizon execution. These preferences are instantiated in tasks requiring agents to coordinate navigation and manipulation across spatially separated workspaces, resolve subtask dependencies, and optimize a global objective under configurable priorities. To build PAMM, we develop an end-to-end pipeline for preference-aware task generation, trajectory collection, and behavior evaluation, yielding over 2,600 complex trajectories via agent-driven collection and human teleoperation. We systematically evaluate representative embodied models and agents by jointly measuring preference compliance, final task accuracy, and action efficiency. Furthermore, we analyze discrepancies between semantic preference-driven agents and end-to-end policies to verify the interpretability of these preferences. PAMM extends mobile manipulation evaluation beyond terminal-state success by explicitly accounting for human preferences over both task outcomes and execution behaviors.

## TL;DR

Existing mobile manipulation benchmarks primarily evaluate terminal-state success, largely overlooking how robots execute tasks to meet user preferences. In household settings, user preferences govern intermediate decisions such as object selection, action ordering, efficiency, and safety.

## Related
<!-- [[other-paper-citekey]] -->
