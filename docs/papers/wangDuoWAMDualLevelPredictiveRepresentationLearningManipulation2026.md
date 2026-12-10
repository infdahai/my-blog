---
citekey: "wangDuoWAMDualLevelPredictiveRepresentationLearningManipulation2026"
title: "DuoWAM: Dual-Level Predictive Representation Learning for Robot Manipulation"
authors: ["Zihang Wang", "Xuanhan Wang", "Huaxin Pei", "Kun Ren", "Hao Huang", "Mengkai Shi", "Jianming Hu", "Shuo Feng"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.12636"
doi: "10.48550/arXiv.2612.12636"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# DuoWAM: Dual-Level Predictive Representation Learning for Robot Manipulation

> Zihang Wang, Xuanhan Wang, Huaxin Pei, Kun Ren, Hao Huang, Mengkai Shi, Jianming Hu, Shuo Feng · 2026
> [arXiv](https://arxiv.org/abs/2612.12636) · [PDF](https://arxiv.org/pdf/2612.12636)

## Abstract

Future prediction provides a way to learn scene changes for robot manipulation, yet how to use future information in demonstrations to learn representations that better support control remains an open question. We propose DuoWAM, which learns predictive representations at two levels: encoding changes within samples and organizing relations across samples. Within samples, we learn dense latent dynamics indexed by camera view, spatial location, and future time from current and future observations, allowing future observations to provide both prediction targets and structured conditions describing scene changes. Across samples, we construct behavioral relations from current robot states and future action sequences and use them to supervise representation similarities within a batch, thereby organizing the representation space. DuoWAM achieves an overall success rate of 85.2% across seven perturbation categories on LIBERO-Plus, improving upon the base predictive policy by 5.3 percentage points under the same policy-training configuration. It also achieves an average success rate of 52.5% across 24 kitchen manipulation tasks on RoboCasa.

## TL;DR

Future prediction provides a way to learn scene changes for robot manipulation, yet how to use future information in demonstrations to learn representations that better support control remains an open question. We propose DuoWAM, which learns predictive representations at two levels: encoding changes within samples and organizing relations across samples.

## Related
<!-- [[other-paper-citekey]] -->
