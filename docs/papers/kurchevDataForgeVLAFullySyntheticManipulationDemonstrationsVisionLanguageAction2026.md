---
citekey: "kurchevDataForgeVLAFullySyntheticManipulationDemonstrationsVisionLanguageAction2026"
title: "DataForgeVLA: Fully Synthetic Manipulation Demonstrations for Vision-Language-Action Training"
authors: ["Sergei Kurchev", "Iaroslav Kolomiets", "Filipp Maksimov", "Elizaveta Semenyakina", "Miguel Altamirano Cabrera", "Artem Lykov", "Dzmitry Tsetserukou"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.34287"
doi: "10.48550/arXiv.2611.34287"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-27
---

# DataForgeVLA: Fully Synthetic Manipulation Demonstrations for Vision-Language-Action Training

> Sergei Kurchev, Iaroslav Kolomiets, Filipp Maksimov, Elizaveta Semenyakina, Miguel Altamirano Cabrera, Artem Lykov, Dzmitry Tsetserukou · 2026
> [arXiv](https://arxiv.org/abs/2611.34287) · [PDF](https://arxiv.org/pdf/2611.34287)

## Abstract

We present a dataset of 340 fully synthetic manipulation demonstrations generated from real seed data for Vision-Language-Action (VLA) training. The corpus contains 32,340 frames with synchronized RGB and actions across eight object categories, represented as LeRobot v2.1 episodes with H.264 video, per-frame robot states and pose-valued action labels, language task annotations, summary statistics and quality decisions. Each synthetic demonstration is produced without additional teleoperation: a LoRA-fine-tuned Cosmos-3 model generates a manipulation video, and RoboHaMeR recovers the corresponding robot trajectory from RGB. Quality screening accepted 300 of 340 episodes for policy fine-tuning. As preliminary evidence of feasibility, a pretrained GR00T N1.6 policy fine-tuned exclusively on the 300 accepted episodes reaches 16/20 (80%) real-world pick-and-place success on the Oreo-package task. A policy fine-tuned on 105 real teleoperated episodes achieved 18/20 (90%) under the same protocol. These results are based on one object and 20 trials per policy and are therefore reported as preliminary evidence rather than a general performance claim.

## TL;DR

We present a dataset of 340 fully synthetic manipulation demonstrations generated from real seed data for Vision-Language-Action (VLA) training. The corpus contains 32,340 frames with synchronized RGB and actions across eight object categories, represented as LeRobot v2.1 episodes with H.264 video, per-frame robot states and pose-valued action labels, language task annotations, summary statistics and quality decisions.

## Related
<!-- [[other-paper-citekey]] -->
