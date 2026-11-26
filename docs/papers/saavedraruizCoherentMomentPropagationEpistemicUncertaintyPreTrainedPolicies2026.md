---
citekey: "saavedraruizCoherentMomentPropagationEpistemicUncertaintyPreTrainedPolicies2026"
title: "Coherent Moment Propagation: Epistemic Uncertainty for Pre-trained Robot Policies"
authors: ["Miguel Saavedra-Ruiz", "Anqi Li", "Claudia D'Arpino", "Alperen Degirmenci", "Tucker Hermans", "Fabio Ramos"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.26855"
doi: "10.48550/arXiv.2611.26855"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-11-24
---

# Coherent Moment Propagation: Epistemic Uncertainty for Pre-trained Robot Policies

> Miguel Saavedra-Ruiz, Anqi Li, Claudia D'Arpino, Alperen Degirmenci, Tucker Hermans, Fabio Ramos · 2026
> [arXiv](https://arxiv.org/abs/2611.26855) · [PDF](https://arxiv.org/pdf/2611.26855)

## Abstract

Flow matching policies underpin the state-of-the-art in robot learning, with impressive results ranging from long-horizon planning to dexterous manipulation. However, they provide no measure of whether their predicted commands can be trusted, particularly in novel situations outside their training set. Epistemic uncertainty reflects uncertainty about the model's weights and quantifies this ignorance, but calculating it at inference time from a flow matching policy is not trivial. Actions are produced by an ODE solver, requiring uncertainty to be propagated through the entire integration process. BayesDiff addresses this problem for diffusion models by propagating the mean and variance of the state through the denoising chain under a last-layer Laplace posterior approximation, but it severely underestimates the epistemic uncertainty. In this paper we: i) prove that, for flow matching and diffusion ODEs, BayesDiff's total variance decays at rate $O(1/T)$ as the number of Euler steps $T$ used by the solver increases; ii) introduce Coherent Moment Propagation (CoMP), two recursions inspired by the extended and unscented Kalman filters that fix this problem by carrying the cross-covariance between state and weights; and iii) widen the last-layer posterior with observation embeddings the policy already computes, improving uncertainty estimates without retraining for CoMP and several test-time estimators alike. We demonstrate these benefits on three manipulation benchmarks with applications in failure detection and demonstration selection for fine-tuning, where CoMP corrects BayesDiff's variance collapse while matching or outperforming several uncertainty estimators.

## TL;DR

Flow matching policies underpin the state-of-the-art in robot learning, with impressive results ranging from long-horizon planning to dexterous manipulation. However, they provide no measure of whether their predicted commands can be trusted, particularly in novel situations outside their training set.

## Related
<!-- [[other-paper-citekey]] -->
