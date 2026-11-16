---
citekey: "chiaExplicitlyCapturingDemonstratorMultiModalityDistillationDiffusionPolicies2026"
title: "Explicitly capturing demonstrator multi-modality for distillation into diffusion policies"
authors: ["Shao Yuan Chew Chia", "Rebecca H. Jiang", "Abhinav Agarwal", "Andreas Hofmann", "Leslie Pack Kaelbling", "Russ Tedrake"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.10949"
doi: "10.48550/arXiv.2611.10949"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-11
---

# Explicitly capturing demonstrator multi-modality for distillation into diffusion policies

> Shao Yuan Chew Chia, Rebecca H. Jiang, Abhinav Agarwal, Andreas Hofmann, Leslie Pack Kaelbling, Russ Tedrake · 2026
> [arXiv](https://arxiv.org/abs/2611.10949) · [PDF](https://arxiv.org/pdf/2611.10949)

## Abstract

The diversity of a distilled diffusion policy's outputs matters beyond how it impacts the policy's success rate. In particular, downstream applications like test-time search and policy improvement require exploration. Thus, we want to distill multi-modal demonstrators into diffusion policies which reproduce their conditional action distributions. Standard data collection for behavior cloning applies a sliding window to demonstration episodes, which pairs unique observation histories with actions. These datasets can be fit by a policy that is either multi-modal, or unimodal with high Lipschitz constant to capture a diversity of actions seen at nearby observation samples. Prior work finds that diffusion policies trained on sparse data learn the latter, memorizing one action per observation. We adapt vine sampling to behavior cloning data collection to resolve this ambiguity: at some states the demonstrator visits, query it $k$ times from exactly the same observation. On a synthetic task, we study how the number of actions per observation, $k$, affects the learned policy, and find that larger $k$ yields a policy that better matches the demonstrator's conditional distribution, including its multi-modality and diversity. On a 2D truck unloading task, vine sampling likewise leads to a policy closer to the demonstrator and substantially improves both best-of-$N$ and expert iteration performance.

## TL;DR

The diversity of a distilled diffusion policy's outputs matters beyond how it impacts the policy's success rate. In particular, downstream applications like test-time search and policy improvement require exploration.

## Related
<!-- [[other-paper-citekey]] -->
