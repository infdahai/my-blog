---
citekey: "pandyaPicoWAMEvaluatingCounterfactualPredictionPlanningErrorCompact2026"
title: "pico-WAM: Evaluating Counterfactual Prediction and Planning Error in a Compact World Action Model"
authors: ["Keivalya Pandya"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.01039"
doi: "10.48550/arXiv.2611.01039"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-04
---

# pico-WAM: Evaluating Counterfactual Prediction and Planning Error in a Compact World Action Model

> Keivalya Pandya · 2026
> [arXiv](https://arxiv.org/abs/2611.01039) · [PDF](https://arxiv.org/pdf/2611.01039)

## Abstract

When a World Action Model fails at control, is the bottleneck proposal generation or trajectory scoring? We introduce pico-WAM, a compact model with supplied physical state for tracing policy-dynamics interactions. Using 206 Push-T demonstrations and 15 training seeds, we compare data regimes and search configurations. Counterfactual branch training improves short-horizon cost ranking and enlarges the coverage advantage of policy-restarted over warm-started search by 4.8 percentage points; restart wins under both data regimes. Replacing learned trajectory scores with simulator costs improves coverage by 12.2 points while retaining learned proposals. Substituting simulator states in proposal generation alone shows no detected gain. Component diagnostics and a separate door-opening study show why better ranking need not yield better control or outperform imitation. These controlled interventions identify scoring as an effective improvement target in the tested setting and provide a reproducible protocol for diagnosing compact world models.

## TL;DR

When a World Action Model fails at control, is the bottleneck proposal generation or trajectory scoring? We introduce pico-WAM, a compact model with supplied physical state for tracing policy-dynamics interactions.

## Related
<!-- [[other-paper-citekey]] -->
