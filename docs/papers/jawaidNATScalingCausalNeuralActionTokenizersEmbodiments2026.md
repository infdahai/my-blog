---
citekey: "jawaidNATScalingCausalNeuralActionTokenizersEmbodiments2026"
title: "NAT: Scaling Causal Neural Action Tokenizers Across Embodiments"
authors: ["Ahad Jawaid", "Alexander Swerdlow", "Yu Xiang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.28873"
doi: "10.48550/arXiv.2611.28873"
tags: [paper, embodied-ai, "cs.AI", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-11-25
---

# NAT: Scaling Causal Neural Action Tokenizers Across Embodiments

> Ahad Jawaid, Alexander Swerdlow, Yu Xiang · 2026
> [arXiv](https://arxiv.org/abs/2611.28873) · [PDF](https://arxiv.org/pdf/2611.28873)

## Abstract

Action tokenizers let robot policies treat control as autoregressive next-token prediction. As these policies are trained on larger and more diverse datasets, they will need a universal tokenizer that can encode actions from many embodiments and data sources, including ones it has not seen. We study action tokenization at scale, training on 49k hours of action data from real-world robots, handheld grippers, simulation, and humans. We introduce Neural Action Tokenizer (NAT), a causal tokenizer whose decoder lets actions be executed as their tokens are generated. Across four simulation benchmarks, NAT outperforms FAST and prior neural action tokenizers when tokenizing unseen robot embodiments, and in vision-language-action models it outperforms FAST+ across four benchmarks and on a real robot when acting through its tokens. NAT tokens also close the performance gap to a flow-matching action head on some benchmarks while lowering the inference latency for first actions. Our experiments also find that robot data may not be necessary to learn an effective action space: a NAT trained only on human hand motion performs close to tokenizers trained on robot data.

## TL;DR

Action tokenizers let robot policies treat control as autoregressive next-token prediction. As these policies are trained on larger and more diverse datasets, they will need a universal tokenizer that can encode actions from many embodiments and data sources, including ones it has not seen.

## Related
<!-- [[other-paper-citekey]] -->
