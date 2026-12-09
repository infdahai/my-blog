---
citekey: "songItselfCorrectionInterfaceUncertaintyAwareMotionRedirectionBrief2026"
title: "The Robot Itself as the Correction Interface: Uncertainty-Aware Motion Redirection from Brief Physical Contact"
authors: ["Jiurun Song", "Minghui Zheng", "Xiao Liang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08235"
doi: "10.48550/arXiv.2612.08235"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# The Robot Itself as the Correction Interface: Uncertainty-Aware Motion Redirection from Brief Physical Contact

> Jiurun Song, Minghui Zheng, Xiao Liang · 2026
> [arXiv](https://arxiv.org/abs/2612.08235) · [PDF](https://arxiv.org/pdf/2612.08235)

## Abstract

During human-robot collaboration, a robot may pursue the correct task objective while its upcoming local motion becomes inappropriate as local task conditions or the collaborator's immediate needs change beyond the robot's perception. Physical interaction can directly convey the direction and strength of the intended change. Existing physical correction approaches often rely on sustained guidance or a prescribed interaction point, constraining when and where a collaborator can intervene. We present UMBRA, a framework that treats the robot body itself as the correction interface and enables robot motion redirection through brief physical contact. Using joint-level proprioception, UMBRA infers the applied correction across candidate robot-body contact sites, allowing a collaborator to intervene at a reachable body location. UMBRA maintains site-conditioned force beliefs and marginalizes them into a probabilistic correction belief, accounting for uncertainty in both contact location and correction force. A convex motion-editing formulation uses this belief to modify the unexecuted path, with the covariance modulating the response according to directional uncertainty and geometric constraints ensuring smooth, bounded deformation and forward progress. The pending edit is updated during contact and retained after release. We evaluate UMBRA through controlled simulation and real-robot experiments. UMBRA achieves higher success rates than all four baselines at every simulated contact budget and in each real-robot scenario. Its pooled real-robot success rate exceeds that of the strongest baseline by 17.7 percentage points. On successful real-robot paths, UMBRA requires fewer and shorter contacts on average, with 0.67-0.88 s per contact across scenarios. Ablation studies support the role of key design choices, and collaborative disassembly demonstrations show UMBRA's real-world applicability.

## TL;DR

During human-robot collaboration, a robot may pursue the correct task objective while its upcoming local motion becomes inappropriate as local task conditions or the collaborator's immediate needs change beyond the robot's perception. Physical interaction can directly convey the direction and strength of the intended change.

## Related
<!-- [[other-paper-citekey]] -->
