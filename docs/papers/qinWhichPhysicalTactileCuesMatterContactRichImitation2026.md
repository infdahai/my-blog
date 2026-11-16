---
citekey: "qinWhichPhysicalTactileCuesMatterContactRichImitation2026"
title: "Which Physical Tactile Cues Matter for Contact-Rich Imitation Learning? A Controlled Real-Robot Study"
authors: ["Xuhao Qin", "Xiyan Huang", "Haoyu Dong", "Xi Zhang", "Chenxi Xiao"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.06673"
doi: "10.48550/arXiv.2611.06673"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-06
---

# Which Physical Tactile Cues Matter for Contact-Rich Imitation Learning? A Controlled Real-Robot Study

> Xuhao Qin, Xiyan Huang, Haoyu Dong, Xi Zhang, Chenxi Xiao · 2026
> [arXiv](https://arxiv.org/abs/2611.06673) · [PDF](https://arxiv.org/pdf/2611.06673)

## Abstract

Vision-based tactile sensors capture multiple aspects of physical interaction within a single image stream, including contact appearance, geometry, indentation depth, and tangential deformation. However, existing visuo-tactile policies often directly process tactile observations as images, making it difficult to determine which physical cues contribute to policy learning. This paper presents a controlled real-robot study that compares physically interpretable tactile signals using the LeRobot platform, enhanced with our visuo-tactile perception system. From the same tactile stream, we derive tactile RGB images, normal/depth maps, and marker-flow fields, representing contact appearance, geometry, and tangential deformation, respectively. Using identical task demonstrations and the same policy backbone, we evaluate the individual and combined contributions of these tactile cues. We further compare tactile encoders and visuo-tactile fusion strategies. Evaluation across 720 real-robot trials yields four key findings: (1) tactile perception substantially improves the overall success rate from 57.8% to 78.9%, although its contribution varies across task stages; (2) marker flow is the most effective individual cue, achieving a success rate of 74.4% and playing a particularly important role in regulating established contact; (3) cue-factorized encoding consistently improves performance, highlighting that different physical cues require tailored processing techniques; and (4) although the effectiveness of tactile fusion is task-dependent, cross-attention offers a lightweight solution with performance comparable to that of pretrained tactile encoders.

## TL;DR

Vision-based tactile sensors capture multiple aspects of physical interaction within a single image stream, including contact appearance, geometry, indentation depth, and tangential deformation. However, existing visuo-tactile policies often directly process tactile observations as images, making it difficult to determine which physical cues contribute to policy learning.

## Related
<!-- [[other-paper-citekey]] -->
