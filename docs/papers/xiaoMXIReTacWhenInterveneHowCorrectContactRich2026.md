---
citekey: "xiaoMXIReTacWhenInterveneHowCorrectContactRich2026"
title: "MXI-ReTac: When to Intervene and How to Correct in Contact-Rich Visuotactile Manipulation"
authors: ["Wen Xiao", "Shihao Zhou", "Jian Qiao", "Wenyuan Sheng", "Feng Yan", "Jialong Peng", "Yuxin Liu", "Haozheng Wang", "Lin Ma", "Chao Yang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.37034"
doi: "10.48550/arXiv.2611.37034"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-01
---

# MXI-ReTac: When to Intervene and How to Correct in Contact-Rich Visuotactile Manipulation

> Wen Xiao, Shihao Zhou, Jian Qiao, Wenyuan Sheng, Feng Yan, Jialong Peng, Yuxin Liu, Haozheng Wang, Lin Ma, Chao Yang · 2026
> [arXiv](https://arxiv.org/abs/2611.37034) · [PDF](https://arxiv.org/pdf/2611.37034)

## Abstract

Tactile signals have been widely studied for improving vision-language-action (VLA) policies. However, when and how to apply tactile corrections during action-chunk execution remain underexplored. We first build Tactile Simple Baseline from existing designs as a reference policy with both tactile history and within-chunk residual feedback. To address how to correct, we extract correction targets from disagreements between overlapping successive plans without additional data collection. From these targets, Replanning-Disagreement Distillation (RD) trains a lightweight head for execution-time residual correction. To address when to correct, we integrate this head into ReTac, a reliability-aware visuotactile policy. During planning, its Action Validity Expert (AVE) weights visual and tactile attention by observation reliability. During execution, AVE chooses among keeping the plan, applying residual corrections, and replanning early, while continuously adjusting residual strength. Across nine simulated tasks, ReTac achieves mean success rates of 87.8% on six UniVTAC tasks and 64.2% on three OpenViTac tasks. In zero-shot cross-embodiment transfer without target fine-tuning, it reaches 66.0% across arms and 77.7% across grippers. Finally, it averages 63.8% across four real-world UMI tasks.

## TL;DR

Tactile signals have been widely studied for improving vision-language-action (VLA) policies. However, when and how to apply tactile corrections during action-chunk execution remain underexplored.

## Related
<!-- [[other-paper-citekey]] -->
