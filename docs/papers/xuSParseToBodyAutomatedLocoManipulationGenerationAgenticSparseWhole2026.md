---
citekey: "xuSParseToBodyAutomatedLocoManipulationGenerationAgenticSparseWhole2026"
title: "SParseToBody: Automated Loco-Manipulation Generation via Agentic Sparse Whole-Body Control"
authors: ["Chongyang Xu", "Zipeng Ye", "Yuchen Xie", "Ziliang Feng"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.09664"
doi: "10.48550/arXiv.2612.09664"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# SParseToBody: Automated Loco-Manipulation Generation via Agentic Sparse Whole-Body Control

> Chongyang Xu, Zipeng Ye, Yuchen Xie, Ziliang Feng · 2026
> [arXiv](https://arxiv.org/abs/2612.09664) · [PDF](https://arxiv.org/pdf/2612.09664)

## Abstract

Generating humanoid loco-manipulation traditionally requires high-dimensional control, demonstrations, video priors, or contact-breaking shortcuts like arm inverse kinematics (IK) and sticky grasps. Yet most tasks depend little on internal joint posture and succeed whenever six semantic keypoints (two hands, pelvis, torso orientation, and two feet) follow feasible 3D curves with articulated five-finger contact. Exploiting this structure, we present SparseToBody, an agentic sparse whole-body control (WBC) harness in MuJoCo 4.0 that delegates bipedal balance to frozen 50 Hz sparse WBCs post-trained for stable end-effector editing, eliminating arm and leg IK. Given a 3D scene, a frontier multimodal agent plans embodiment-agnostic keypoint curves ($\mathbf{p}(t)\in\mathbb{R}^3$, $\mathbf{R}(t)\in\mathrm{SO}(3)$) and five-finger synergies in a concise domain-specific language (DSL), which a deterministic compiler adapts across four heterogeneous humanoids into $C^2$ Lie-group trajectories via forward-kinematics (FK) and posture resolution. Under fixed Coulomb friction without sticky welds, agent-synthesized physics rules verify contact and balance and trigger two-level iterative repair upon violations. Across 22 showcase tasks spanning six capability tiers, SparseToBody scales modularly from single-robot mobile and dexterous manipulation (52/52 across four humanoids) to dual-humanoid exchange and concurrent multi-robot teams validated up to 12 humanoids without falls. By decoupling high-level spatial reasoning from embodiment-specific balance, this paradigm scales naturally across new morphologies, arbitrary fleet sizes, and stronger future foundation models.

## TL;DR

Generating humanoid loco-manipulation traditionally requires high-dimensional control, demonstrations, video priors, or contact-breaking shortcuts like arm inverse kinematics (IK) and sticky grasps. Yet most tasks depend little on internal joint posture and succeed whenever six semantic keypoints (two hands, pelvis, torso orientation, and two feet) follow feasible 3D curves with articulated five-finger contact.

## Related
<!-- [[other-paper-citekey]] -->
