---
citekey: "sunTerrainIndexedMotionPriorsGeometricSupportExtremeHumanoid2026"
title: "Terrain-Indexed Motion Priors and Geometric Support for Extreme Humanoid Parkour"
authors: ["Chenghao Sun", "Youhao Lyu", "Zizheng Li", "Shuting Zhang", "Ziyang Dong", "Wenhao Cui"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.08056"
doi: "10.48550/arXiv.2611.08056"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-07
---

# Terrain-Indexed Motion Priors and Geometric Support for Extreme Humanoid Parkour

> Chenghao Sun, Youhao Lyu, Zizheng Li, Shuting Zhang, Ziyang Dong, Wenhao Cui · 2026
> [arXiv](https://arxiv.org/abs/2611.08056) · [PDF](https://arxiv.org/pdf/2611.08056)

## Abstract

We present a progressive imitation framework that learns terrain-appropriate humanoid parkour skills and subsequently adapts their hand--knee support. Human demonstrations provide traversal behaviors, but their contact patterns need not suit a robot's proportions or the available support surfaces. Our framework changes the role of demonstrations across three stages: privileged imitation produces physically executable robot references; terrain-indexed adversarial motion priors guide skill acquisition; and geometric support guidance with a reduced motion-prior weight enables contact adaptation. Candidate-based precontact attraction and actual-contact evaluation guide support without prescribing a contact sequence. The deployed policy selects behaviors from onboard depth, proprioception, and velocity commands without an external skill label. On the Noetix E1, the policy achieves 96.34\% hybrid success in simulation and transfers without real-world policy fine-tuning, completing 29 of 30 individual obstacle trials and four of five hybrid courses. Support-adaptation ablations show higher traversal success for the complete adaptation stage on the tested terrains, while qualitative observations show changes in contact placement. These results support acquiring skills from demonstrations before relaxing their influence to accommodate robot-specific support configurations.

## TL;DR

We present a progressive imitation framework that learns terrain-appropriate humanoid parkour skills and subsequently adapts their hand--knee support. Human demonstrations provide traversal behaviors, but their contact patterns need not suit a robot's proportions or the available support surfaces.

## Related
<!-- [[other-paper-citekey]] -->
