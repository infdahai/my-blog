---
citekey: "liechtyPhaseformerMinimumRequirementsMultimodalBehaviorCloning2026"
title: "Phaseformer: Minimum Requirements for Multimodal Behavior Cloning"
authors: ["Joseph C. Liechty", "Tucker Hermans"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08054"
doi: "10.48550/arXiv.2612.08054"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# Phaseformer: Minimum Requirements for Multimodal Behavior Cloning

> Joseph C. Liechty, Tucker Hermans · 2026
> [arXiv](https://arxiv.org/abs/2612.08054) · [PDF](https://arxiv.org/pdf/2612.08054)

## Abstract

Deterministic behavior cloning policies average the modes of multimodal demonstrations. The accepted remedies sample stochastic latent inputs during training, often combined with iterative computation. At inference however, many of these methods run deterministically. We ask what a deterministic policy minimally needs at training and inference. Reading flow matching as phase-conditioned behavior cloning on straight-line demonstrations, we show that a deterministic policy can send rollouts to different modes only through variation in its input before the split, that conditioning on task progress (phase) removes the temporal aliasing in its regression target, and that a score-based penalty pulls predictions toward the locally dominant mode where branches overlap. Phaseformer and a phase-conditioned MLP combine these with demonstrations whose start states vary, and use no latent variable, sampling or iterative computation. They are Pareto-optimal for ultra-low-latency CPU control, and in navigation, varied demonstration starts restore success where identical starts fail in every seed. https://joeliechty.github.io/phaseformer_site/

## TL;DR

Deterministic behavior cloning policies average the modes of multimodal demonstrations. The accepted remedies sample stochastic latent inputs during training, often combined with iterative computation.

## Related
<!-- [[other-paper-citekey]] -->
