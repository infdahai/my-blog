---
citekey: "liDatasetPolicyGeneralizingDexterityThroughAgenticComposition2026"
title: "Dataset as Policy: Generalizing Dexterity through Agentic Composition"
authors: ["Jingliang Li", "Daoyuan Zhu", "Jindou Jia", "Jiahua Dong", "Tuo An", "Yuxuan Hu", "Yuman Gao", "Jianfei Yang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.14378"
doi: "10.48550/arXiv.2612.14378"
tags: [paper, embodied-ai, "cs.AI", "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-12-11
---

# Dataset as Policy: Generalizing Dexterity through Agentic Composition

> Jingliang Li, Daoyuan Zhu, Jindou Jia, Jiahua Dong, Tuo An, Yuxuan Hu, Yuman Gao, Jianfei Yang · 2026
> [arXiv](https://arxiv.org/abs/2612.14378) · [PDF](https://arxiv.org/pdf/2612.14378)

## Abstract

Imitation learning has brought fine manipulation to multi-fingered robot hands, but every new object, scene, or task still calls for new teleoperated demonstrations and further training. Coding agents built on large language models follow new instructions without robot data, yet they struggle to produce the contact-rich finger motion that dexterous manipulation requires. We present Dataset as Policy (DaP), in which a coding agent adapts and composes contact motions from human demonstrations into programs for new tasks. We segment a public 300-hour teleoperation dataset of two 22-DoF tactile hands at changes in hand-object contact into contact snippets, short segments in which a hand grasps, manipulates, or releases an object. Snippets with compatible hand states are linked into a graph, so that motions from different demonstrations can be composed. Given a new instruction, the agent plans a path on this graph, fits each snippet to the object with stereo vision and fingertip touch, and writes the motions that no snippet covers. On a real robot, DaP unscrews the caps of three unseen bottles, picks and places under flashing colored light, and completes an eight-stage task absent from the dataset, without policy training or new demonstrations. Over these tasks, it succeeds in 80% of trials, against 18% for a coding agent without contact snippets and 0% for a VLA model fine-tuned on the same dataset. DaP also turns verified runs into demonstrations that teach a VLA model a new task, which the model then performs faster than DaP.

## TL;DR

Imitation learning has brought fine manipulation to multi-fingered robot hands, but every new object, scene, or task still calls for new teleoperated demonstrations and further training. Coding agents built on large language models follow new instructions without robot data, yet they struggle to produce the contact-rich finger motion that dexterous manipulation requires.

## Related
<!-- [[other-paper-citekey]] -->
