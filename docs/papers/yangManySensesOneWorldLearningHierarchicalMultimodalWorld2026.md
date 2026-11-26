---
citekey: "yangManySensesOneWorldLearningHierarchicalMultimodalWorld2026"
title: "Many Senses, One World: Learning Hierarchical Multimodal World Representations for Bimanual Dexterous Manipulation"
authors: ["Jin Yang", "Youlin Wang", "Ping Wei"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.31782"
doi: "10.48550/arXiv.2611.31782"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-26
---

# Many Senses, One World: Learning Hierarchical Multimodal World Representations for Bimanual Dexterous Manipulation

> Jin Yang, Youlin Wang, Ping Wei · 2026
> [arXiv](https://arxiv.org/abs/2611.31782) · [PDF](https://arxiv.org/pdf/2611.31782)

## Abstract

Bimanual dexterous manipulation relies on multimodal inputs that capture visual context and non-visual physical interaction cues for precise and coordinated control. To address the challenge of effectively integrating these modalities for policy learning, we propose HiMoDex, a two-stage framework centered on hierarchical multimodal world-state representations. In Stage 1, we pretrain a hierarchical representation network on the collected dataset of 1.19 million synchronized multimodal time steps. The network integrates visual context with tactile, force-torque, and audio cues into unified world-state embeddings. In Stage 2, we freeze the pretrained network and use its embeddings to condition a shared world-action transformer. The transformer jointly learns action generation and action-conditioned future-state prediction. Experiments across five real-world tasks show that HiMoDex achieves an average success rate of 78.7\%, representing an absolute improvement of 32.0\% over the strongest evaluated baseline. Extensive ablations validate the benefits of hierarchical representation learning and two-stage training. Failure analysis helps explain performance differences across variants. Code, data, and demos will be released at https://anonymous.4open.science/w/research-website-BAB4/.

## TL;DR

Bimanual dexterous manipulation relies on multimodal inputs that capture visual context and non-visual physical interaction cues for precise and coordinated control. To address the challenge of effectively integrating these modalities for policy learning, we propose HiMoDex, a two-stage framework centered on hierarchical multimodal world-state representations.

## Related
<!-- [[other-paper-citekey]] -->
