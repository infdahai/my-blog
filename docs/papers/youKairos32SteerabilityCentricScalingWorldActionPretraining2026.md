---
citekey: "youKairos32SteerabilityCentricScalingWorldActionPretraining2026"
title: "Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents"
authors: ["Shan You", "Fei Wang", "Wenhao Li", "Ruixuan Zhang", "Feng Lv", "Qiming Zhang", "Pu Li", "Zheng Zhang", "Zeyu Liu", "Yuwei Zhang", "Kangkang Zhu", "Zhi Tao", "Cong Wan", "Zhisheng Zheng", "Qiao Tang", "Ziyi Zhang", "Qiang Wu", "Xiaoming Wu", "Xuzeng Fan", "Shaopeng Yin", "Bixuan Jin", "Xiu Su", "Tao Huang", "Chen Change Loy", "Dacheng Tao", "Xiaogang Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.00978"
doi: "10.48550/arXiv.2612.00978"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents

> Shan You, Fei Wang, Wenhao Li, Ruixuan Zhang, Feng Lv, Qiming Zhang, Pu Li, Zheng Zhang, Zeyu Liu, Yuwei Zhang, Kangkang Zhu, Zhi Tao, Cong Wan, Zhisheng Zheng, Qiao Tang, Ziyi Zhang, Qiang Wu, Xiaoming Wu, Xuzeng Fan, Shaopeng Yin, Bixuan Jin, Xiu Su, Tao Huang, Chen Change Loy, Dacheng Tao, Xiaogang Wang · 2026
> [arXiv](https://arxiv.org/abs/2612.00978) · [PDF](https://arxiv.org/pdf/2612.00978)

## Abstract

General-purpose agents excel at reasoning, planning, and tool use, yet reliable physical task completion remains challenging. World-action models (WAMs) can bridge this gap, but physical capability alone does not make them reliably accessible to an agent. We identify steerability as a core WAM requirement in agentic systems: correctly executing the current instruction across temporal granularities and under instruction updates. Pretraining steerable WAMs at scale faces two challenges: episode-level supervision rarely covers multi-granularity instructions, and missing action labels and embodiment heterogeneity hinder capability transfer. We present Kairos 3.2, a steerability-centric foundation WAM that scales egocentric pretraining to 200K hours. Hierarchical instruction trees align behaviors with instructions spanning atomic motions, subtasks, and long-horizon goals. We extract complementary 32-dim latent actions and 256-dim Omni Unified Action Space (OmniUAS) actions, and introduce Latent2Real to transfer large-scale motion priors into cross-embodiment control. A nested MoT-in-MoT architecture combines selective parameter sharing, single-pass future video prediction, and latent-physical action co-denoising; an action-conditioned world model guides action selection in the agent loop. Scaling pretraining from 50K to 200K hours raises real-robot few-shot success from 46.4% to 75.0% (vs. 50.0% real-only) and sequential-subtask success from 46.7% to 63.3%, with strong out-of-distribution, zero-shot, and one-shot transfer. As a shared-checkpoint generalist, Kairos 3.2 outperforms all prior generalists on four benchmarks and surpasses every specialist on RoboCasa50. Paired with an agent averaging 1.09 calls per episode, it achieves state-of-the-art results on LIBERO-Plus (96.5%), RoboTwin 2.0 (90.6%; 91.3% with world-model selection), and RoboCasa50 (84.2%).

## TL;DR

General-purpose agents excel at reasoning, planning, and tool use, yet reliable physical task completion remains challenging. World-action models (WAMs) can bridge this gap, but physical capability alone does not make them reliably accessible to an agent.

## Related
<!-- [[other-paper-citekey]] -->
