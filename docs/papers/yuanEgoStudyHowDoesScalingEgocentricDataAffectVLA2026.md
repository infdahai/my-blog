---
citekey: "yuanEgoStudyHowDoesScalingEgocentricDataAffectVLA2026"
title: "EgoStudy: How Does Scaling Egocentric Data Affect VLA and WAM Pretraining?"
authors: ["Puzhen Yuan", "Yanjiang Guo", "Yichen Liu", "Xiang Zhu", "Qingzhou Lu", "Chenxin Liu", "Tun Ban", "Haodong Yan", "Zhide Zhong", "Jianyu Chen"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.30490"
doi: "10.48550/arXiv.2611.30490"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-26
---

# EgoStudy: How Does Scaling Egocentric Data Affect VLA and WAM Pretraining?

> Puzhen Yuan, Yanjiang Guo, Yichen Liu, Xiang Zhu, Qingzhou Lu, Chenxin Liu, Tun Ban, Haodong Yan, Zhide Zhong, Jianyu Chen · 2026
> [arXiv](https://arxiv.org/abs/2611.30490) · [PDF](https://arxiv.org/pdf/2611.30490)

## Abstract

Egocentric human manipulation data offer a scalable resource for training dexterous robot policies. However, how effectively robots can learn and benefit from these data remains unclear due to the embodiment gap between humans and robots. We present EgoStudy, a systematic, controlled study of egocentric data for robot learning. Holding the robot dataset fixed, we vary the scale and diversity of egocentric data, data processing strategies, and co-training configurations. We investigate three questions: (1) Which data processing and pretraining choices most effectively exploit egocentric data? (2) Which components of robot action prediction benefit most from scaling these data? (3) How do scaling effects differ between vision-language-action models (VLAs) and world-action models (WAMs)? Our experiments yield three main findings. First, data diversity, alignment between trajectories, and detailed language annotations are key factors in effective transfer. Second, scaling egocentric data yields larger gains in predicting end-effector translation than in predicting fine-grained finger movements. Third, WAMs perform better when egocentric data are limited, whereas VLAs exhibit greater gains as the amount of egocentric data increases. Together, these findings provide practical guidance on processing and using egocentric data to train VLAs and WAMs, while clarifying the benefits and limitations of scaling these data.

## TL;DR

Egocentric human manipulation data offer a scalable resource for training dexterous robot policies. However, how effectively robots can learn and benefit from these data remains unclear due to the embodiment gap between humans and robots.

## Related
<!-- [[other-paper-citekey]] -->
