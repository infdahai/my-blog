---
citekey: "liuESMVLAEventLinkedSpatialMemoryHierarchicalManipulation2026"
title: "ESM-VLA: Event-Linked Spatial Memory for Hierarchical Robot Manipulation in Simulation"
authors: ["Huan Liu", "Yuxiao Li", "Xueer Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08651"
doi: "10.48550/arXiv.2612.08651"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# ESM-VLA: Event-Linked Spatial Memory for Hierarchical Robot Manipulation in Simulation

> Huan Liu, Yuxiao Li, Xueer Wang · 2026
> [arXiv](https://arxiv.org/abs/2612.08651) · [PDF](https://arxiv.org/pdf/2612.08651)

## Abstract

Instructions such as "return the object to where it was before its second move" require a robot to identify a particular past state and make it an executable target. We present ESM-VLA, a hierarchical vision-language-action framework that connects event-linked spatial memory to manipulation. Its memory associates persistent object tracks with spatial versions before and after observed interactions. A constrained query resolver selects the designated version, a subtask binding preserves its interpretation as new events arrive, and a geometric compiler converts the reference into absolute or translation-relative action conditions. We evaluate this mechanism in object-identity-assisted single-arm simulation, separating scripted execution from an exploratory learned-policy study. On event-specific restoration, the event-linked variant achieves planar endpoint compliance in 40/40 trials, compared with 16/40 for an unindexed-snapshot variant. After a perturbation creates a new matching event, retained binding achieves 10/12 compliant endpoints, compared with 0/12 for re-resolution of the same parsed query. These results support explicit historical target grounding within the tested simulation setting; reliable learned execution remains an open component.

## TL;DR

Instructions such as "return the object to where it was before its second move" require a robot to identify a particular past state and make it an executable target. We present ESM-VLA, a hierarchical vision-language-action framework that connects event-linked spatial memory to manipulation.

## Related
<!-- [[other-paper-citekey]] -->
