---
citekey: "empleoSafeRecoveryUncertaintyLearnedPoliciesJacobianDescent2026"
title: "Safe Recovery from Uncertainty for Learned Robot Policies using Jacobian Descent"
authors: ["Wilbert Peter Empleo", "Angel Manuel Montejo Quesada", "Chengyandan Shen", "Iñigo Iturrate"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.03427"
doi: "10.48550/arXiv.2612.03427"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-04
---

# Safe Recovery from Uncertainty for Learned Robot Policies using Jacobian Descent

> Wilbert Peter Empleo, Angel Manuel Montejo Quesada, Chengyandan Shen, Iñigo Iturrate · 2026
> [arXiv](https://arxiv.org/abs/2612.03427) · [PDF](https://arxiv.org/pdf/2612.03427)

## Abstract

Generalization to states outside of the training data distribution (OOD) is a major challenge in robot learning, as policy performance tends to degrade in these states and can violate safety. Existing work in uncertainty-aware robot learning proposes to recover by performing gradient descent towards lower uncertainty in-distribution (ID) states. Yet this approach fails under ambiguity in the observation dimensions, which is common in many real-world tasks. We model recovery as Jacobian multi-objective optimization, allowing us to resolve dimensional ambiguity using a learnable aggregator function. We show how Hamilton-Jacobi reachability can provide formal guarantees that the recovery will converge to ID states in finite time, given that the initial OOD state is within a reachable set. We also investigate the influence of uncertainty representation on recovery -- a point which has been neglected in prior work. Our evaluation shows that recovery is highly dependent on a smooth uncertainty landscape: ensemble models and Gaussian processes (GP) successfully recover, while evidential deep learning (EDL), which shows discontinuous gradient fields, fails. Empirical results across multiple experiments in simulation and on a real robot platform show that our proposed Jacobian-descent strategy successfully disambiguates entangled observation dimensions where gradient-descent fails, improving policy performance by 58 -- 77\% in OOD scenarios without additional data collection, corrective sampling, or retraining.

## TL;DR

Generalization to states outside of the training data distribution (OOD) is a major challenge in robot learning, as policy performance tends to degrade in these states and can violate safety. Existing work in uncertainty-aware robot learning proposes to recover by performing gradient descent towards lower uncertainty in-distribution (ID) states.

## Related
<!-- [[other-paper-citekey]] -->
