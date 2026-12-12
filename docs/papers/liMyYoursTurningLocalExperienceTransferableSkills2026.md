---
citekey: "liMyYoursTurningLocalExperienceTransferableSkills2026"
title: "From My Robot to Yours: Turning Local Experience into Transferable Robot Skills"
authors: ["Peiyan Li", "Tianyi Xia", "Yunfan Lou", "Yutao Wang", "Xiyu Zhu", "Tianle Jin", "Chengdong Xu", "Zihan Wang", "Zeding Li", "Junjian Chi", "Qisen Ma", "Wenke Xia", "Zhi Wang", "Wen Ye", "Yixiang Chen", "Jiabing Yang", "Yuan Xu", "Yuze Zhu", "Yide Guan", "Wenxuan Song", "Qiwei Li", "Jun Guo", "Pinxin Liu", "Yingdong Hu", "Dong An", "Keji He", "Chenyang Si", "Shiyu Huang", "Zhibo Pang", "Sizhe An", "Xiao Ma", "Hanwu Liu", "Yan Huang", "Liang Wang", "Tao Kong", "Baoqiu Cui", "Tieniu Tan"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.17072"
doi: "10.48550/arXiv.2612.17072"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-12
---

# From My Robot to Yours: Turning Local Experience into Transferable Robot Skills

> Peiyan Li, Tianyi Xia, Yunfan Lou, Yutao Wang, Xiyu Zhu, Tianle Jin, Chengdong Xu, Zihan Wang, Zeding Li, Junjian Chi, Qisen Ma, Wenke Xia, Zhi Wang, Wen Ye, Yixiang Chen, Jiabing Yang, Yuan Xu, Yuze Zhu, Yide Guan, Wenxuan Song, Qiwei Li, Jun Guo, Pinxin Liu, Yingdong Hu, Dong An, Keji He, Chenyang Si, Shiyu Huang, Zhibo Pang, Sizhe An, Xiao Ma, Hanwu Liu, Yan Huang, Liang Wang, Tao Kong, Baoqiu Cui, Tieniu Tan · 2026
> [arXiv](https://arxiv.org/abs/2612.17072) · [PDF](https://arxiv.org/pdf/2612.17072)

## Abstract

Robot developers accumulate valuable experience when implementing and debugging tasks. To transfer this experience to a new embodiment, camera, or scene, learning-based approaches typically require new data and retraining of model weights. Instead, we investigate whether coding agents can distill this experience into explicit task skills, which another agent can adapt to a different robot without new data or retraining. To validate this possibility, we introduce OpenSauce, a framework and sharing platform that separates platform-agnostic task skills from platform-bound environment MCPs (interfaces that tell the agent how to operate each platform). We evaluate OpenSauce on sim-to-sim, sim-to-real, and real-to-real transfer across eight simulation platforms and two real robot embodiments. Relative to developing from scratch, skills reduce adaptation time by 33.5-46.5% and token use by 29.8-47.7%, and raise mean test success from 41.1% to 93.3% in sim-to-sim, from 30.0% to 89.4% in sim-to-real, and from 30.0% to 94.4% in real-to-real transfer. Compared with representative vision-language-action and world action models, OpenSauce transfers better across platforms (100% vs. at most 61.3% mean success) and generalizes better under scene perturbations (83.3% vs. at most 70.7%), without demonstrations or GPU training and at over 100x lower adaptation cost ($0.88 vs. $192). Moreover, a low-cost open-weight model can adapt a distilled skill at 73.9% lower cost while largely maintaining test success. We also observe that choices familiar from model training, such as when to stop, joint learning across tasks, and example order, affect cost and transfer in distillation. These results suggest that explicit skills are a promising complement to model weights. We release OpenSauce as an open-source robot skill platform and encourage the community to explore this shift from weights to skills.

## TL;DR

Robot developers accumulate valuable experience when implementing and debugging tasks. To transfer this experience to a new embodiment, camera, or scene, learning-based approaches typically require new data and retraining of model weights.

## Related
<!-- [[other-paper-citekey]] -->
