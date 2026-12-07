---
citekey: "huWhatMattersSimRealLocomotionYourNewlyBuilt2026"
title: "What Matters for Sim-to-Real Locomotion on Your Newly Built Humanoid"
authors: ["Ariel Bowen Hu", "Ishneet Sukhvinder Singh", "Jasshan Kumeresh", "Zhi Yoong Lim", "Alejandro Elias Garcia", "Jia Qi Yip", "Selim Arguel"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.03747"
doi: "10.48550/arXiv.2612.03747"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-04
---

# What Matters for Sim-to-Real Locomotion on Your Newly Built Humanoid

> Ariel Bowen Hu, Ishneet Sukhvinder Singh, Jasshan Kumeresh, Zhi Yoong Lim, Alejandro Elias Garcia, Jia Qi Yip, Selim Arguel · 2026
> [arXiv](https://arxiv.org/abs/2612.03747) · [PDF](https://arxiv.org/pdf/2612.03747)

## Abstract

Humanoid locomotion policies trained with reinforcement learning in simulation are increasingly deployed on real robots, supported by sim-to-real techniques such as domain randomization and actuator modeling. Most such deployments use commercial humanoids that ship with firmware and reference training code, so the interface and training choices that decide transfer are already made. On new humanoids, these choices must be made from scratch, yet how to make them is rarely documented. We address this on Asimov 1, an open-source humanoid for which we build the firmware and training pipeline ourselves. We describe how each choice is made and matched to simulation, and identify which mismatches must be modeled explicitly rather than randomized. With these layers matched, a single policy transfers to three independently assembled units without per-robot tuning, achieving omnidirectional walking that withstands kicks and remains stable on four floor surfaces. We release our training code at https://github.com/menloresearch/cyclotron.

## TL;DR

Humanoid locomotion policies trained with reinforcement learning in simulation are increasingly deployed on real robots, supported by sim-to-real techniques such as domain randomization and actuator modeling. Most such deployments use commercial humanoids that ship with firmware and reference training code, so the interface and training choices that decide transfer are already made.

## Related
<!-- [[other-paper-citekey]] -->
