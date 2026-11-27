---
citekey: "liCoWorldModelHumanVideoTransferCoConstructed2026"
title: "Co-World Model for Human-Video-to-Robot Transfer via Co-Constructed Shared Latent Dynamics"
authors: ["Xuetao Li", "Xuan Jiang", "Chen Liu", "Zhongrui Rao", "Yu Ling", "Hui Wang", "Sheng Liu", "Miao Li"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.34302"
doi: "10.48550/arXiv.2611.34302"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-27
---

# Co-World Model for Human-Video-to-Robot Transfer via Co-Constructed Shared Latent Dynamics

> Xuetao Li, Xuan Jiang, Chen Liu, Zhongrui Rao, Yu Ling, Hui Wang, Sheng Liu, Miao Li · 2026
> [arXiv](https://arxiv.org/abs/2611.34302) · [PDF](https://arxiv.org/pdf/2611.34302)

## Abstract

Human videos are abundant and cheap to obtain, whereas robot trajectories remain scarce and costly, making zero-shot skill transfer from a single human demonstration an appealing route to scalable robot learning. Existing methods, however, either retarget human-specific geometry or match only static visual goals, and thus stumble over the cross-embodiment dynamics mismatch and the ungrounded action execution. We present the Co-World Model (CoWM), a predictive framework jointly optimized from paired yet unsynchronized human and robot streams. To bridge the cross-embodiment dynamics gap, CoWM disentangles each observation into a shared object-relation state and embodiment-specific context. It aligns latent actions across embodiments using effect-swap and action-sensitivity objectives,such that actions are matched by their predicted effects on the manipulated objects rather than by embodimentdependent kinematics. For grounded execution, a phase-aware receding-horizon controller estimates demonstration progress, projects the inferred human action prior onto the robot action-support density, and translates the resulting latent dynamics into executable robot commands. Extensive experiments in simulation and on two physical robot platforms demonstrate the effectiveness of CoWM, its cross-platform generalizability, and the contribution of each component. See the demo video in the supporting information for details.

## TL;DR

Human videos are abundant and cheap to obtain, whereas robot trajectories remain scarce and costly, making zero-shot skill transfer from a single human demonstration an appealing route to scalable robot learning. Existing methods, however, either retarget human-specific geometry or match only static visual goals, and thus stumble over the cross-embodiment dynamics mismatch and the ungrounded action execution.

## Related
<!-- [[other-paper-citekey]] -->
