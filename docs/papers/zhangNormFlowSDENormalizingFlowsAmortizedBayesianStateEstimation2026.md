---
citekey: "zhangNormFlowSDENormalizingFlowsAmortizedBayesianStateEstimation2026"
title: "NormFlowSDE: Normalizing Flows for Amortized Bayesian State Estimation"
authors: ["Yi Zhang", "Lars Mikelsons"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.27362"
doi: "10.48550/arXiv.2611.27362"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-24
---

# NormFlowSDE: Normalizing Flows for Amortized Bayesian State Estimation

> Yi Zhang, Lars Mikelsons · 2026
> [arXiv](https://arxiv.org/abs/2611.27362) · [PDF](https://arxiv.org/pdf/2611.27362)

## Abstract

Bayesian state estimators, such as Kalman filters, estimate states from noisy observations based on dynamical models. However, obtaining accurate models can be challenging when the system involves effects that are difficult to model faithfully, such as friction, impacts, and deformation in contact-rich manipulation. Uncertainty in system parameters, inputs, and disturbances, together with simplified noise models, can further introduce simulation-to-reality mismatch and degrade estimation accuracy. These limitations motivate learning a distribution over state trajectories conditioned on observations and controls without explicitly specifying the underlying physical models. We introduce NormFlowSDE, an amortized Bayesian state estimator that learns a distribution over state trajectories by combining neural stochastic differential equations with conditional normalizing flows. Its key design choice is to utilize the capability of normalizing flows to learn stochastic behavior of variables, while leveraging the continuous-time dynamics of SDEs to model the evolution of states over time. Once trained, the model draws state paths for new measurement sequences without per-sequence optimization. In addition, we connect NormFlowSDE to stochastic continuous-time dynamics by proving weak convergence of a mean-centered, drift-corrected inference scheme to an It\^o diffusion under stated assumptions. Finally, we benchmark NormFlowSDE against direct estimators and learned particle filters based on normalizing flows on partially observed dynamical systems, including simulated systems and real-world robot datasets. The results show that NormFlowSDE attains the lowest estimation error with calibrated uncertainty intervals on both robot datasets and filters four times faster than the fastest particle filter on every dataset.

## TL;DR

Bayesian state estimators, such as Kalman filters, estimate states from noisy observations based on dynamical models. However, obtaining accurate models can be challenging when the system involves effects that are difficult to model faithfully, such as friction, impacts, and deformation in contact-rich manipulation.

## Related
<!-- [[other-paper-citekey]] -->
