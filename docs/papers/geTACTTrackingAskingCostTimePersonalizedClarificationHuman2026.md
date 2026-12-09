---
citekey: "geTACTTrackingAskingCostTimePersonalizedClarificationHuman2026"
title: "TACT: Tracking Asking Cost over Time for Personalized Clarification in Human-Robot Interaction"
authors: ["Chenming Ge", "Fan Zhang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.08063"
doi: "10.48550/arXiv.2612.08063"
tags: [paper, embodied-ai, "cs.HC", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-12-09
---

# TACT: Tracking Asking Cost over Time for Personalized Clarification in Human-Robot Interaction

> Chenming Ge, Fan Zhang · 2026
> [arXiv](https://arxiv.org/abs/2612.08063) · [PDF](https://arxiv.org/pdf/2612.08063)

## Abstract

Asking a user to clarify an ambiguous instruction costs the user attention, and this cost changes with the moment. The same question may be welcome on a relaxed Sunday afternoon, intrusive on a busy Monday morning, and unnecessary when the user's routine already determines the answer. Existing approaches to deciding when a robot should ask, including value-of-information methods, treat the human cost of being asked as a constant chosen by the designer. In this paper, we model this cost as a function of the user's state and context and propose TACT (Tracking Asking Cost over Time), a framework that learns it from the user's feedback on ordinary interactions. TACT decomposes the utility of asking into two factors. The necessity of a question is low when context such as a habit already resolves the ambiguity, and the user's receptivity to interruption depends on their emotional state and the time. We use a lightweight reward model over a frozen sentence encoder to predict both utilities, and the robot asks when the predicted utility of asking is higher. The model is retrained between interactions in seconds on a CPU. We evaluate TACT on a synthetic benchmark whose ground-truth utilities are known for every scenario. TACT makes better ask-or-act decisions than tabular and learned fixed-cost baselines. It also learns user habits, keeps its decision quality on paraphrased commands and new context variables, and learns a distinct policy for different simulated users.

## TL;DR

Asking a user to clarify an ambiguous instruction costs the user attention, and this cost changes with the moment. The same question may be welcome on a relaxed Sunday afternoon, intrusive on a busy Monday morning, and unnecessary when the user's routine already determines the answer.

## Related
<!-- [[other-paper-citekey]] -->
