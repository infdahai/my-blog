---
citekey: "tanakaDiffSAMDifferentiableSimulationSlackEnabledArtificialMusclesCo2026"
title: "DiffSAM: Differentiable Simulation with Slack-Enabled Artificial Muscles for Co-Designing Musculoskeletal Robots"
authors: ["Hiroaki Tanaka", "Tomohiko Jimbo", "Yoshihiro Mizuno"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.00988"
doi: "10.48550/arXiv.2612.00988"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# DiffSAM: Differentiable Simulation with Slack-Enabled Artificial Muscles for Co-Designing Musculoskeletal Robots

> Hiroaki Tanaka, Tomohiko Jimbo, Yoshihiro Mizuno · 2026
> [arXiv](https://arxiv.org/abs/2612.00988) · [PDF](https://arxiv.org/pdf/2612.00988)

## Abstract

Musculoskeletal robots can be designed to be slender and lightweight while producing large instantaneous power by exploiting elastic energy. This requires the co-design of motor control and body structure that governs the elastic energy. However, existing gradient-based co-design methods for elastic actuators assume differentiable elastic forces and cannot directly handle the non-smooth tension caused by muscle slack. Consequently, muscle slack has typically been treated as a condition to avoid rather than a design freedom to exploit. In this study, we treat muscle slack as a design freedom in the co-design of musculoskeletal robots.To enable gradient-based optimization while permitting slack transitions, we develop ``DiffSAM'', a differentiable simulator for slack-enabled artificial muscles.To the best of our knowledge, this is the first co-design framework for musculoskeletal robots that explicitly permits muscle slack. We evaluate our framework on a throwing task using a 1-DoF link driven by two antagonistic muscles. The numerical results show that allowing muscle slack improves the throwing distance through modulation of the joint stiffness.Moreover,when the design space of the body structure is expanded, an anterior-posterior asymmetric structure emerges and further enhances this stiffness modulation.

## TL;DR

Musculoskeletal robots can be designed to be slender and lightweight while producing large instantaneous power by exploiting elastic energy. This requires the co-design of motor control and body structure that governs the elastic energy.

## Related
<!-- [[other-paper-citekey]] -->
