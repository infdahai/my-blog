---
citekey: "tianDexFaithFaithfulDexterousReplayMonocularVideosMetricAnchoring2026"
title: "DexFaith: Faithful Dexterous Replay from Monocular Videos via Metric Anchoring and Replay Verification"
authors: ["Ruitong Tian", "Xianyao Li", "David Safin", "Fang Xu", "Jing Du"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.01407"
doi: "10.48550/arXiv.2612.01407"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# DexFaith: Faithful Dexterous Replay from Monocular Videos via Metric Anchoring and Replay Verification

> Ruitong Tian, Xianyao Li, David Safin, Fang Xu, Jing Du · 2026
> [arXiv](https://arxiv.org/abs/2612.01407) · [PDF](https://arxiv.org/pdf/2612.01407)

## Abstract

Human videos are an abundant source of dexterous manipulation data, but converting them into robot demonstrations requires faithfully reproducing the observed interaction. A replay of a reconstructed hand-object interaction can succeed in simulation without reproducing the original object motion. To address this gap, we present DexFaith, a real-to-sim framework that transforms monocular RGB videos into faithful dexterous robot replays. Our key insight is that image geometry should establish the metric scene, while simulated execution should resolve grasp uncertainty. This follows from our finding that errors in relative hand-object pose affect executable and faithful replay together, whereas errors in metric scale can preserve executability while causing faithfulness to collapse. DexFaith first anchors the scene in metric space using a corrected focal estimate and the silhouette of an object mesh. It then executes a small set of candidate grasps with a dexterous robot hand and selects among them using simulation feedback. The method requires only a few simulated replays per video and no policy training or ground-truth trajectories at inference. We further introduce an evaluation protocol that measures executable and faithful replay separately. Experiments on 224 DexYCB confirmation clips show that DexFaith doubles faithful success over a learned scene prior that receives the same grasp candidates, and matches an iterative simulation optimizer with a quarter of its replays.

## TL;DR

Human videos are an abundant source of dexterous manipulation data, but converting them into robot demonstrations requires faithfully reproducing the observed interaction. A replay of a reconstructed hand-object interaction can succeed in simulation without reproducing the original object motion.

## Related
<!-- [[other-paper-citekey]] -->
