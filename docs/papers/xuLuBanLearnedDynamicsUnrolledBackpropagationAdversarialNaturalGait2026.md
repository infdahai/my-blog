---
citekey: "xuLuBanLearnedDynamicsUnrolledBackpropagationAdversarialNaturalGait2026"
title: "LuBan: Learned-Dynamics Unrolled Backpropagation with Adversarial Natural-Gait Priors for Quadruped Locomotion"
authors: ["Leihong Xu", "Kun Zhang", "Zhaoyang Cai", "Lei Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08572"
doi: "10.48550/arXiv.2612.08572"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# LuBan: Learned-Dynamics Unrolled Backpropagation with Adversarial Natural-Gait Priors for Quadruped Locomotion

> Leihong Xu, Kun Zhang, Zhaoyang Cai, Lei Zhang · 2026
> [arXiv](https://arxiv.org/abs/2612.08572) · [PDF](https://arxiv.org/pdf/2612.08572)

## Abstract

Quadruped robots adjust stride, frequency, and posture across speeds, heights, and terrains while preserving natural gaits, yet sparse demonstrations cover only fixed speeds and nominal heights on flat ground. Model-free reinforcement learning discovers initial multi-gait behaviors, but high-variance returns limit foot-impact, symmetry, and crouch refinement. Reference-tracking backpropagation through time (BPTT) follows time-aligned trajectories that penalize stride and height extrapolation. We present LuBan, a world-model BPTT framework that refines a multi-gait policy initialized from proximal policy optimization via short imagined rollouts in a learned residual world model. To resolve vanishing, conflicting, and discontinuous first-order gradients in contact-rich adversarial BPTT, we introduce continuous gradient conditioning (CGC), unifying an unclipped, height-modulated style prior and inverse-kinematics height resets with differentiable landing, smooth link-collision, and straight-through terrain gradients. Combined with soft survival weighting and commanded-adaptive latent alignment, LuBan transfers zero-shot to our low-cost quadruped Qua.

## TL;DR

Quadruped robots adjust stride, frequency, and posture across speeds, heights, and terrains while preserving natural gaits, yet sparse demonstrations cover only fixed speeds and nominal heights on flat ground. Model-free reinforcement learning discovers initial multi-gait behaviors, but high-variance returns limit foot-impact, symmetry, and crouch refinement.

## Related
<!-- [[other-paper-citekey]] -->
