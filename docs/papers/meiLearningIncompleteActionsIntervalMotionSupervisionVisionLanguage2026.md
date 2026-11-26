---
citekey: "meiLearningIncompleteActionsIntervalMotionSupervisionVisionLanguage2026"
title: "Learning from Incomplete Actions: Interval Motion Supervision for Vision-Language-Action Policies"
authors: ["Yunpeng Mei", "Chenyu Wang", "Xiaowen Zhu", "Chenbo Xin", "Hongjie Cao", "Yiyuan Li", "Chengye Zhang", "YuAn Wang", "Gang Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.27171"
doi: "10.48550/arXiv.2611.27171"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-24
---

# Learning from Incomplete Actions: Interval Motion Supervision for Vision-Language-Action Policies

> Yunpeng Mei, Chenyu Wang, Xiaowen Zhu, Chenbo Xin, Hongjie Cao, Yiyuan Li, Chengye Zhang, YuAn Wang, Gang Wang · 2026
> [arXiv](https://arxiv.org/abs/2611.27171) · [PDF](https://arxiv.org/pdf/2611.27171)

## Abstract

Visual labeling of egocentric demonstrations often leaves contiguous gaps in action supervision. Reliable poses around a gap still provide its net translation and rotation. We use this information to train vision-language-action policies while preserving ordinary flow matching on reliable local actions. A composition objective constrains the aggregate motion of missing-action estimates, combining multiple fixed windows when a gap exceeds the policy horizon. A shared interval branch learns from reliable endpoints and supplies the composition target. On LIBERO with 20% of demonstrations and 70.5% missing actions, the main method achieves 87.9% mean success over three training runs. In one paired comparison with matched observation exposure and training cost, its advantage over masking is 10.5%. On Ego-informed RoboTwin gaps, success is 45.4%, versus 40.3% for masking. On five real-robot tasks, mean success is 59.6%, versus 54.8% for interval flow matching alone and 48.8% for masking.

## TL;DR

Visual labeling of egocentric demonstrations often leaves contiguous gaps in action supervision. Reliable poses around a gap still provide its net translation and rotation.

## Related
<!-- [[other-paper-citekey]] -->
