---
citekey: "liuRobotaRSIUnifiedHarnessPreTrainingConsolidationPost2026"
title: "Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents"
authors: ["Yunze Liu", "Jing Wang", "Jin Cao", "Haonan Ge", "Wenkun He", "Zhuoyang Zhang", "Dantong Niu", "Yunong Liu", "Boyi Li", "Zhen Dong", "Yuke Zhu", "Linxi \"Jim\" Fan", "Song Han", "Han Cai"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.13193"
doi: "10.48550/arXiv.2612.13193"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-10
---

# Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents

> Yunze Liu, Jing Wang, Jin Cao, Haonan Ge, Wenkun He, Zhuoyang Zhang, Dantong Niu, Yunong Liu, Boyi Li, Zhen Dong, Yuke Zhu, Linxi "Jim" Fan, Song Han, Han Cai · 2026
> [arXiv](https://arxiv.org/abs/2612.13193) · [PDF](https://arxiv.org/pdf/2612.13193)

## Abstract

Robota-RSI automates recursive self-improvement of robot-use harnesses. Coding agents revise harness instructions and executable tools using execution feedback while model weights remain fixed. Pre-training learns one shared strategy and executable library across source tasks. Consolidation packages tool compositions, checks, and recovery into skills exposed as native tools, producing Robota-Harness. Post-training adapts the strategy of a separate copy to each target task, retaining the inherited skills. On 34 RoboDojo configurations, Robota-Harness raises Opus 5.5 success from 9.1% to 49.4%. On jointly successful layouts, it runs 1.49 times faster and reduces model cost by 45.5% relative to the pretrained harness. The Opus-pretrained and consolidated harnesses transfer unchanged to PEAR and GPT-6.2 Astra. Direct reuse of Robota-Harness yields 24.4% and 65.3% success, respectively. With a platform adapter, the same strategy and tools also transfer to LIBERO-Long, raising Opus 5.5 success from 56% to 80% on unseen initial states. On ten RoboWild tasks, post-training from Robota-Harness reaches mean final task progress of 0.488 versus 0.293 from scratch after 30 updates per task. Post-training in a real-to-sim reconstruction of a dual-arm YAM cell transfers to the real robot for Mahjong Kong and Logo Assembly.

## TL;DR

Robota-RSI automates recursive self-improvement of robot-use harnesses. Coding agents revise harness instructions and executable tools using execution feedback while model weights remain fixed.

## Related
<!-- [[other-paper-citekey]] -->
