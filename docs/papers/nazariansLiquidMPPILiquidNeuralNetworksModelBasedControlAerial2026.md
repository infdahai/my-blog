---
citekey: "nazariansLiquidMPPILiquidNeuralNetworksModelBasedControlAerial2026"
title: "LiquidMPPI: Liquid Neural Networks for Model-Based Control of Aerial Robots"
authors: ["Amaras Nazarians", "Aren Karapetyan", "Astghik Hakobyan"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.40124"
doi: "10.48550/arXiv.2611.40124"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# LiquidMPPI: Liquid Neural Networks for Model-Based Control of Aerial Robots

> Amaras Nazarians, Aren Karapetyan, Astghik Hakobyan · 2026
> [arXiv](https://arxiv.org/abs/2611.40124) · [PDF](https://arxiv.org/pdf/2611.40124)

## Abstract

Sampling-based quadrotor control requires repeated dynamics predictions, motivating compact models that balance predictive accuracy, computational efficiency, and tracking performance. We present LiquidMPPI, which embeds liquid neural dynamics within model predictive path integral (MPPI) control. Training combines structured excitation, MPPI-generated trajectories, and controller-in-the-loop data aggregation. We compare liquid time-constant (LTC) and closed-form continuous-time (CfC) networks with long short-term memory (LSTM) networks, neural ordinary differential equation models, and an analytical baseline, without deployment-specific retraining. CfC achieves the lowest mean aggressive-sine prediction errors across three hidden dimensions, while compact CfC and LTC support effective software-in-the-loop tracking under a shared controller. In hardware demonstrations, an eight-unit CfC predictor tracks all five nominal trajectories and achieves approximately 19% lower sine-tracking position root-mean-square error than LSTM. These results highlight liquid networks as effective compact rollout models and the importance of jointly evaluating prediction accuracy and closed-loop performance.

## TL;DR

Sampling-based quadrotor control requires repeated dynamics predictions, motivating compact models that balance predictive accuracy, computational efficiency, and tracking performance. We present LiquidMPPI, which embeds liquid neural dynamics within model predictive path integral (MPPI) control.

## Related
<!-- [[other-paper-citekey]] -->
