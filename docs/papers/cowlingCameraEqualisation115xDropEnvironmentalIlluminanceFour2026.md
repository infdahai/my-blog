---
citekey: "cowlingCameraEqualisation115xDropEnvironmentalIlluminanceFour2026"
title: "Camera equalisation of an 11.5x drop in environmental illuminance: four imitation-learning policies on an SO-101 arm"
authors: ["Simon Cowling"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.13810"
doi: "10.48550/arXiv.2611.13810"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-12
---

# Camera equalisation of an 11.5x drop in environmental illuminance: four imitation-learning policies on an SO-101 arm

> Simon Cowling · 2026
> [arXiv](https://arxiv.org/abs/2611.13810) · [PDF](https://arxiv.org/pdf/2611.13810)

## Abstract

Real-robot benchmarks of learned visuomotor policies often record room illuminance as the lighting condition. We show that, on a typical low-cost rig, room light and image light can be almost unrelated. Four imitation-learning policies (ACT, SmolVLA, Diffusion Policy and pi0.5) were trained on the same 50 demonstrations of a pick-and-place task on an SO-101 arm. Each was run for ten rollouts at about 520 lux and again at about 45 lux, an 11.5x reduction. Success was 20/40 in normal light and 19/40 in low light: a change of -2.5 percentage points (95% CI -23 to +19), with no evidence that the policies differed in sensitivity (interaction p = 0.86). The recorded video shows why: mean image brightness was only 3% lower in low light on the front camera and 19% lower on the wrist camera. Both cameras were set to automatic exposure and white balance, which most likely absorbed the difference; exposure was not locked in this experiment. An accidental repeat of one 10-rollout block reproduced its success count (7/10) but matched the first block at only 6 of 10 placements, consistent with chance. We conclude that lux alone does not describe what a policy sees. Camera settings, and image statistics compared with the training recordings, are the quantities to report and control. Data and code are public.

## TL;DR

Real-robot benchmarks of learned visuomotor policies often record room illuminance as the lighting condition. We show that, on a typical low-cost rig, room light and image light can be almost unrelated.

## Related
<!-- [[other-paper-citekey]] -->
