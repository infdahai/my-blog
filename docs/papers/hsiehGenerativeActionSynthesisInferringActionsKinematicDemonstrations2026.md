---
citekey: "hsiehGenerativeActionSynthesisInferringActionsKinematicDemonstrations2026"
title: "Generative Action Synthesis: Inferring Robot Actions from Kinematic Demonstrations"
authors: ["Elvis Hsieh", "Wen-Han Hsieh", "Zu Wang", "Jiahe Pan", "André Gonçalves Gomes", "Xiaowen Qiu", "Preston Culbertson", "Zhenjia Xu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.17334"
doi: "10.48550/arXiv.2612.17334"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-12
---

# Generative Action Synthesis: Inferring Robot Actions from Kinematic Demonstrations

> Elvis Hsieh, Wen-Han Hsieh, Zu Wang, Jiahe Pan, André Gonçalves Gomes, Xiaowen Qiu, Preston Culbertson, Zhenjia Xu · 2026
> [arXiv](https://arxiv.org/abs/2612.17334) · [PDF](https://arxiv.org/pdf/2612.17334)

## Abstract

For dexterous hands, kinematic demonstrations from motion-capture gloves and DexUMI-style exoskeletons are easier and faster to collect than demonstrations collected via robot teleoperation, but they record only observed hand motion, not the corresponding joint commands. This missing information is crucial during contact, when applying forces to objects or the environment requires joint commands to differ from the hand's observed configuration. Robot teleoperation data directly capture this missing information through the residual between commanded joint targets and observed hand states. In this work, we propose Generative Action Synthesis (GAS), which trains a conditional generative model of these residuals from robot teleoperation data and uses it to synthesize action labels for kinematic-only demonstrations. For each frame, the model uses past and future visual observations together with observed joint states to sample plausible command residuals for relabeling kinematic-only demonstrations. GAS synthesizes useful actions zero-shot across diverse manipulation tasks beyond its training distribution, including mug grasping, towel folding, cap twisting, test tube insertion, USB unplugging, and Rubik's-cube manipulation. With these synthesized actions, we train policies for mug grasping, test tube insertion, cap twisting, and towel folding that achieve high success rates and outperform both naive state-as-action baselines and constant heuristic offsets. These results suggest that robot data can provide supervision for converting action-free kinematic demonstrations into useful training data for robot policies. More videos are available at https://generative-action-synthesis.github.io

## TL;DR

For dexterous hands, kinematic demonstrations from motion-capture gloves and DexUMI-style exoskeletons are easier and faster to collect than demonstrations collected via robot teleoperation, but they record only observed hand motion, not the corresponding joint commands. This missing information is crucial during contact, when applying forces to objects or the environment requires joint commands to differ from the hand's observed configuration.

## Related
<!-- [[other-paper-citekey]] -->
