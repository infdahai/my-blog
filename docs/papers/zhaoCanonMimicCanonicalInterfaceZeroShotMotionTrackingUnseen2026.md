---
citekey: "zhaoCanonMimicCanonicalInterfaceZeroShotMotionTrackingUnseen2026"
title: "CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids"
authors: ["Gaoxiang Zhao", "Geng Chen", "Lingjie Liu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.17317"
doi: "10.48550/arXiv.2612.17317"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-12
---

# CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids

> Gaoxiang Zhao, Geng Chen, Lingjie Liu · 2026
> [arXiv](https://arxiv.org/abs/2612.17317) · [PDF](https://arxiv.org/pdf/2612.17317)

## Abstract

Whole-body motion tracking serves as a core foundation for humanoid motor skills and control. Yet as humanoid hardware diversifies rapidly, existing trackers still require per-robot training, motivating a single policy that generalizes across morphologies and transfers zero-shot to unseen humanoids. Prior cross-embodiment methods train one conditioned policy on real or generated bodies to absorb all variation across robots. However, humanoids differ not only in the physical properties that govern motion, but also in arbitrary interface conventions such as action scaling, reference frames, and default poses. When left unaligned, these conventions become entangled with real dynamics, impeding zero-shot transfer to unseen humanoids. We present CanonMimic, which maps observations, actions, and body descriptions into a canonical interface where every quantity carries a consistent physical meaning across humanoids, isolating genuine physical differences. Built on this canonical interface, we combine procedural body generation across physical properties and joint layouts with a morphology-conditioned policy trained through a differentiable world model. On 16 unseen humanoids, CanonMimic reaches 94.4% zero-shot tracking success, compared with 69.9% for a morphology-conditioned baseline trained on the same bodies.

## TL;DR

Whole-body motion tracking serves as a core foundation for humanoid motor skills and control. Yet as humanoid hardware diversifies rapidly, existing trackers still require per-robot training, motivating a single policy that generalizes across morphologies and transfers zero-shot to unseen humanoids.

## Related
<!-- [[other-paper-citekey]] -->
