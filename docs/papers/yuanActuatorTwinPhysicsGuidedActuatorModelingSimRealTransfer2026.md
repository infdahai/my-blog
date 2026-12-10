---
citekey: "yuanActuatorTwinPhysicsGuidedActuatorModelingSimRealTransfer2026"
title: "ActuatorTwin: Physics-Guided Actuator Modeling for Sim-to-Real Transfer and Diagnosis"
authors: ["Chun Yuan", "Zhiyong He", "Zixuan Lu", "Yanjia Huang", "Dewen Guo", "Yumeng He", "Fanlian Zeng", "Chenfanfu Jiang", "Yin Yang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.10060"
doi: "10.48550/arXiv.2612.10060"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# ActuatorTwin: Physics-Guided Actuator Modeling for Sim-to-Real Transfer and Diagnosis

> Chun Yuan, Zhiyong He, Zixuan Lu, Yanjia Huang, Dewen Guo, Yumeng He, Fanlian Zeng, Chenfanfu Jiang, Yin Yang · 2026
> [arXiv](https://arxiv.org/abs/2612.10060) · [PDF](https://arxiv.org/pdf/2612.10060)

## Abstract

Accurate actuator dynamics are essential for sim-to-real manipulation, yet standard simulators rarely capture joint nonlinearities, stiction, and directional asymmetry. Recovering these effects without external sensors is difficult because gravity, rotor inertia, and friction are tightly coupled in noisy motion. We present ActuatorTwin, a physics-guided, task-agnostic framework that identifies reusable joint dynamics from generic motions using commands and encoders. Mapping torque- and position-controlled arms into a unified torque domain, we isolate gravity via bidirectional quasi-static poses, identify rotor inertia via time integration, and train compact static and dynamic friction networks for a coupled stick-slip solver. Validation-matched Gaussian randomization covers remaining unmodeled jitter during policy training. Across Franka Research 3, SO101, and OpenManipulator-X, one frozen model per robot achieves millimeter-level rollout accuracy and sliding external force estimation without force labels, with preliminary results on cross-task sim-to-real transfer and real-failure reproduction.

## TL;DR

Accurate actuator dynamics are essential for sim-to-real manipulation, yet standard simulators rarely capture joint nonlinearities, stiction, and directional asymmetry. Recovering these effects without external sensors is difficult because gravity, rotor inertia, and friction are tightly coupled in noisy motion.

## Related
<!-- [[other-paper-citekey]] -->
