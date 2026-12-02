---
citekey: "thiruvenkadamRightKindWrongCounterfactualDataRewardLearningManipulation2026"
title: "The Right Kind of Wrong: Counterfactual Data for Reward Learning in Manipulation"
authors: ["Gokul Kannan Thiruvenkadam", "Vishal M. Patel", "Homanga Bharadhwaj"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.36563"
doi: "10.48550/arXiv.2611.36563"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# The Right Kind of Wrong: Counterfactual Data for Reward Learning in Manipulation

> Gokul Kannan Thiruvenkadam, Vishal M. Patel, Homanga Bharadhwaj · 2026
> [arXiv](https://arxiv.org/abs/2611.36563) · [PDF](https://arxiv.org/pdf/2611.36563)

## Abstract

Reinforcement learning (RL) can improve robot policies beyond imitation learning, but it requires rewards that capture task progress and failure. Learning such rewards requires not only successful demonstrations, but also informative counterfactual failures that can guide the model on behaviors to penalize. However, large-scale robot datasets are dominated by successful behavior, and collecting failures on real hardware is expensive. This raises a practical question: given a limited data-collection budget, which sources of counterfactual experience are worth investing in? We compare four sources of failure data: kinesthetic-teaching failures, policy rollouts, human video, and real2sim rollouts, across five real-world manipulation tasks. By keeping the task suite, successful demonstrations, and the evaluation setup fixed, we study the effect of these sources through LoRA adaptation of a reward model and few-shot prompting of a frozen model in two different data scale scenarios. We evaluate the resulting reward models on a custom held-out benchmark of 250 human-annotated policy rollouts, measuring trajectory ranking and success detection. Finally, we use selected reward models to guide RL post-training of $π_0$ and test whether improvements in offline reward quality translate into better robot behavior. In sum, our study examines whether inexpensive counterfactual sources can match or surpass smaller amounts of faithful real-robot failure data when scaled, for improving rewards models in robot manipulation.

## TL;DR

Reinforcement learning (RL) can improve robot policies beyond imitation learning, but it requires rewards that capture task progress and failure. Learning such rewards requires not only successful demonstrations, but also informative counterfactual failures that can guide the model on behaviors to penalize.

## Related
<!-- [[other-paper-citekey]] -->
