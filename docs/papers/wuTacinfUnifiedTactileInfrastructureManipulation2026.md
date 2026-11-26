---
citekey: "wuTacinfUnifiedTactileInfrastructureManipulation2026"
title: "Tacinf: A Unified Tactile Infrastructure for Robot Manipulation"
authors: ["Qiwei Wu", "Xiangyu Chen", "Xin Xiang", "Rui Zhang", "Yihang Kang", "Weiran Chen", "Zikang Xie", "Yangfan Li", "Tao Wang", "Xiangzheng Wang", "Tianyi Bi", "Zhiyan Zhang", "Xianpeng Wang", "Mingqian Zhou", "Yan Yu", "Chuanyu Li", "Wenjie Zhang", "Tao Li", "Weihua Zhang", "Renjing Xu", "Junjie Lai"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.29240"
doi: "10.48550/arXiv.2611.29240"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-25
---

# Tacinf: A Unified Tactile Infrastructure for Robot Manipulation

> Qiwei Wu, Xiangyu Chen, Xin Xiang, Rui Zhang, Yihang Kang, Weiran Chen, Zikang Xie, Yangfan Li, Tao Wang, Xiangzheng Wang, Tianyi Bi, Zhiyan Zhang, Xianpeng Wang, Mingqian Zhou, Yan Yu, Chuanyu Li, Wenjie Zhang, Tao Li, Weihua Zhang, Renjing Xu, Junjie Lai · 2026
> [arXiv](https://arxiv.org/abs/2611.29240) · [PDF](https://arxiv.org/pdf/2611.29240)

## Abstract

Force-aware manipulation requires robots to infer appropriate interaction forces from task context and tactile feedback. We present Tacinf, a low-cost, modular infrastructure that enables policies to predict robot actions and fingertip forces from task language, vision, and touch. Task instructions can optionally specify the desired force level. Tacinf integrates simulation data synthesis and tactile benchmarking (Tabero), vision-tactile-language-action (VTLA) policy learning, handheld data collection using the same gripper as robot deployment (Tacumi), and task-aligned sim-to-real evaluation (Taco). Together, these components form an integrated workflow connecting data collection from multiple sources, foundation-model training, and hardware deployment. We validate each component, including the simulation data, benchmark, controller, and Tacumi, and are releasing the full stack as open source. A foundation model fine-tuned solely on tactile simulation data transfers zero-shot to different real-robot tasks. Across eight policy variants, mean task success rates are strongly correlated between simulation and the real robot (Pearson r=0.998, mean maximum rank violation MMRV=0.010). For the four policies with reported force measurements, mean grip force is higher under firm instructions than under gentle instructions on all three tasks in both domains. When both object positions and instances are randomized, a mixture of teleoperation, simulation, and Tacumi data raises mean real-robot task success from 20% with teleoperation alone to 60%.

## TL;DR

Force-aware manipulation requires robots to infer appropriate interaction forces from task context and tactile feedback. We present Tacinf, a low-cost, modular infrastructure that enables policies to predict robot actions and fingertip forces from task language, vision, and touch.

## Related
<!-- [[other-paper-citekey]] -->
