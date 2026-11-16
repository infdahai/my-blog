---
citekey: "grachevHowMuchYourVLAIskNN2026"
title: "How Much of Your VLA Is kNN"
authors: ["Denis Grachev", "Damien LaRocque", "Omar Moured"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.13160"
doi: "10.48550/arXiv.2611.13160"
tags: [paper, embodied-ai, "cs.AI", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-12
---

# How Much of Your VLA Is kNN

> Denis Grachev, Damien LaRocque, Omar Moured · 2026
> [arXiv](https://arxiv.org/abs/2611.13160) · [PDF](https://arxiv.org/pdf/2611.13160)

## Abstract

Vision-language-action (VLA) models now exceed 95% success on the LIBERO simulation benchmark, yet it remains unclear how much of this performance requires generalization beyond the training demonstrations. In this work, we show that retrieving nearby demonstrations and reusing their action chunks achieves a success rate of 91.7 % on LIBERO without policy training. Under LIBERO-Plus perturbations, retrieval shows the smallest drop of all evaluated policies. Across nine publicly available VLAs, fine-tuning mostly makes the vision-language backbone a better retrieval key, and the actions of the VLAs remain close to the demonstrations. In addition, we introduce Local Action Consistency (LAC), an offline metric that measures whether nearby observations in representation space are also associated with similar future actions. We show that LAC tracks the success rate of retrieval and can guide the training of a retrieval key. Our evaluation and source code are available at https://github.com/sereact/lerobot_knn.

## TL;DR

Vision-language-action (VLA) models now exceed 95% success on the LIBERO simulation benchmark, yet it remains unclear how much of this performance requires generalization beyond the training demonstrations. In this work, we show that retrieving nearby demonstrations and reusing their action chunks achieves a success rate of 91.7 % on LIBERO without policy training.

## Related
<!-- [[other-paper-citekey]] -->
