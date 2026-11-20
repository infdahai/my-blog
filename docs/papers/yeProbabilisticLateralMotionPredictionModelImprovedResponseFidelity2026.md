---
citekey: "yeProbabilisticLateralMotionPredictionModelImprovedResponseFidelity2026"
title: "A Probabilistic Lateral Motion Prediction Model with Improved Response Fidelity for Vehicle-in-the-Loop Simulation"
authors: ["Xiangyang Ye", "Chaosheng Huang", "Jinwen Yang", "Zhengxian Chen", "Jun Li"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.21806"
doi: "10.48550/arXiv.2611.21806"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-20
---

# A Probabilistic Lateral Motion Prediction Model with Improved Response Fidelity for Vehicle-in-the-Loop Simulation

> Xiangyang Ye, Chaosheng Huang, Jinwen Yang, Zhengxian Chen, Jun Li · 2026
> [arXiv](https://arxiv.org/abs/2611.21806) · [PDF](https://arxiv.org/pdf/2611.21806)

## Abstract

Vehicle-in-the-loop (VIL) simulation requires a lateral dynamics model that accurately reproduces vehicle responses and reliably generates horizontal lateral-position and heading commands through recursive integration. This paper presents a probabilistic lateral motion prediction model with improved response fidelity. A two-degree-of-freedom vehicle model provides the physical prior, while a recurrent neural network learns correlated residual corrections to lateral acceleration and yaw rate. To maintain prediction fidelity during recursive motion generation, multistep rollout training feeds corrected responses into subsequent states and histories and directly penalizes accumulated lateral-velocity error. A conditional Gaussian characterizes response uncertainty, which is propagated to lateral-response, position, and heading predictions through augmented-state linearization. Evaluation results demonstrate improved lateral-response and integrated-motion prediction. Compared with the Deep Dynamics lateral adaptation, the proposed model reduces mean lateral-position root-mean-square error (RMSE) from 0.596 m to 0.483 m, an improvement of 19.0%, while reducing mean lateral-velocity RMSE from 0.0469 m/s to 0.0441 m/s. These results demonstrate the effectiveness of combining physical priors, probabilistic residual learning, and multistep rollout training for response-faithful lateral motion prediction.

## TL;DR

Vehicle-in-the-loop (VIL) simulation requires a lateral dynamics model that accurately reproduces vehicle responses and reliably generates horizontal lateral-position and heading commands through recursive integration. This paper presents a probabilistic lateral motion prediction model with improved response fidelity.

## Related
<!-- [[other-paper-citekey]] -->
