---
citekey: "atwiControllingHumanoidH12SimulatedBiologicallyPlausibleNetwork2026"
title: "Controlling the Humanoid Robot H1-2 With a Simulated Biologically Plausible Network"
authors: ["Fatima Atwi", "Constant Roux", "Christian Bergaud", "Olivier Stasse"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.26074"
doi: "10.48550/arXiv.2611.26074"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-11-21
---

# Controlling the Humanoid Robot H1-2 With a Simulated Biologically Plausible Network

> Fatima Atwi, Constant Roux, Christian Bergaud, Olivier Stasse · 2026
> [arXiv](https://arxiv.org/abs/2611.26074) · [PDF](https://arxiv.org/pdf/2611.26074)

## Abstract

Artificial Spiking Neural Networks have gained remarkable attention in the last few years due to their proven ability in simulating biological neural cultures and producing similar activity and trends. Nevertheless, whether they can be trained for humanoid locomotion while retaining biological plausibility and robust performance at once remains an open question. We study this problem by proposing a biologically inspired spiking network, trained by different learning schemes and tested on the H1-2 Unitree Humanoid. These schemes differ in how recurrent weights are trained. Ordered from most to least biologically faithful, they are: a fixed reservoir mimicking an in-vitro neural culture, where recurrent weights are kept frozen and only a linear readout is trained, the same network but with its synapses trained by reward-modulated spike timing dependent plasticity and eligibility propagation, and finally backpropagation through time as a non biological baseline for comparison. All schemes relied on distillation of a reinforcement learning expert policy with dataset aggregation. We show that e-prop reached 100% survival rate matching backpropagation through time, whereas both the fixed reservoir and the reward-modulated STDP, though the closest to biological cultures, plateaued at a much lower performance (~43.7% and ~11% survival). We explore in further detail which trends a real culture could and could not produce until now. Finally we demonstrate brief bipedal stepping on a full size humanoid H1-2.

## TL;DR

Artificial Spiking Neural Networks have gained remarkable attention in the last few years due to their proven ability in simulating biological neural cultures and producing similar activity and trends. Nevertheless, whether they can be trained for humanoid locomotion while retaining biological plausibility and robust performance at once remains an open question.

## Related
<!-- [[other-paper-citekey]] -->
