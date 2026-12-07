---
citekey: "yangBeyondCorrespondenceCrossViewStateGeometricSimilarityVGGT2026"
title: "Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-$Ω$"
authors: ["Tsun-Yi Yang", "Ishan Khatri", "Michael Arthur Leopold Pearce", "Jarrod Lewis Williams", "Thomas J. Cashman"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.03699"
doi: "10.48550/arXiv.2612.03699"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-12-04
---

# Beyond Correspondence: Cross-View Robot State Geometric Similarity from VGGT-$Ω$

> Tsun-Yi Yang, Ishan Khatri, Michael Arthur Leopold Pearce, Jarrod Lewis Williams, Thomas J. Cashman · 2026
> [arXiv](https://arxiv.org/abs/2612.03699) · [PDF](https://arxiv.org/pdf/2612.03699)

## Abstract

In robotic manipulation, task success often hinges on fine-grained geometric detail, which motivates a consistency measure that is invariant to viewpoint and imaging conditions yet sensitive to changes in scene configuration, object pose, and contact state. A straightforward strategy is to compute consistency from learned depth or dense correspondence maps. However, because these are aggregated over the whole image without isolating an object of interest, fine foreground detail is diluted and static backgrounds inflate the score. We observe that pretrained VGGT-$Ω$ features contain strong evidence of geometric consistency or the lack thereof, particularly for dynamic objects such as robots, allowing us to learn geometric-state similarity with only lightweight supervision. Thus we propose learned perceptual geometric-state similarity (LPEGS), a compact comparator that extracts salient information from frozen VGGT-$Ω$ features. Controlled experiments on synthetic data characterize the sensitivity of LPEGS to physical changes with controlled viewpoint and lighting variation. LPEGS transfers zero-shot across robot recordings, camera viewpoints, and scene appearances, and generalizes beyond rigid object manipulation. These results show that pretrained geometric transformers encode features suited to geometric consistency, and that our lightweight, learned feature selector can successfully isolate them.

## TL;DR

In robotic manipulation, task success often hinges on fine-grained geometric detail, which motivates a consistency measure that is invariant to viewpoint and imaging conditions yet sensitive to changes in scene configuration, object pose, and contact state. A straightforward strategy is to compute consistency from learned depth or dense correspondence maps.

## Related
<!-- [[other-paper-citekey]] -->
