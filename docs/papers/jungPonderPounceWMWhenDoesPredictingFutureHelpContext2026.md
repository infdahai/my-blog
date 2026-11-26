---
citekey: "jungPonderPounceWMWhenDoesPredictingFutureHelpContext2026"
title: "PonderPounce-WM: When Does Predicting the Future Help Context-Dependent Robot Control?"
authors: ["Jaeyoon Jung", "Suhwan Choi", "Yunsung Lee", "Youngjae Yu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.26996"
doi: "10.48550/arXiv.2611.26996"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-24
---

# PonderPounce-WM: When Does Predicting the Future Help Context-Dependent Robot Control?

> Jaeyoon Jung, Suhwan Choi, Yunsung Lee, Youngjae Yu · 2026
> [arXiv](https://arxiv.org/abs/2611.26996) · [PDF](https://arxiv.org/pdf/2611.26996)

## Abstract

How does future prediction affect context-dependent robot control? We introduce PonderPounce-WM, extending PonderPounce with three future tokens supervised to predict visual-feature changes. Its pretrained MLLM, Ponder, integrates history and demonstrations into continuous cognition for the action model, Pounce. We investigate token ordering and delivery to distinguish predictive supervision from direct future conditioning. On RoboMME, cognition-first ordering with cognition-only delivery improves success from 60.83% to 67.42%. With the same ordering, direct future-token delivery yields 64.00% success. Probes show increased future information in cognition while the tested past-event attributes remain largely decodable. Across four real-robot tasks, PonderPounce-WM achieves 67.44% mean success under asynchronous execution, compared with 60.98% for PonderPounce. These results suggest that future prediction can improve context-dependent control through auxiliary supervision without delivering future tokens to the action model.

## TL;DR

How does future prediction affect context-dependent robot control? We introduce PonderPounce-WM, extending PonderPounce with three future tokens supervised to predict visual-feature changes.

## Related
<!-- [[other-paper-citekey]] -->
