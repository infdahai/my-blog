---
citekey: "heMOSTMemoryObjectStatesTaskProgressLongHorizon2026"
title: "MOST: Memory of Object States and Task Progress for Long-Horizon Mobile Manipulation"
authors: ["Diqi He", "Jinbang Guo", "Yijun Shen", "Zhiwei Yu", "Huan Yang", "Dingwen Zhang", "Junwei Han", "Zhongyuan Wang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.00734"
doi: "10.48550/arXiv.2611.00734"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-04
---

# MOST: Memory of Object States and Task Progress for Long-Horizon Mobile Manipulation

> Diqi He, Jinbang Guo, Yijun Shen, Zhiwei Yu, Huan Yang, Dingwen Zhang, Junwei Han, Zhongyuan Wang · 2026
> [arXiv](https://arxiv.org/abs/2611.00734) · [PDF](https://arxiv.org/pdf/2611.00734)

## Abstract

Long-horizon embodied manipulation requires policies to act on information that is no longer visible. Modified objects may leave the field of view, while completed subtasks continue to constrain future actions. Existing approaches extend temporal context through recurrent state updates, test-time training, or storage and retrieval of past observations. As horizons grow, these mechanisms can still leave the policy to infer task state from long, redundant, and viewpoint-dependent visual experience. We argue that long-horizon agents benefit not merely from remembering more, but from remembering task-relevant state changes and progress. We propose Memory of Object States and Task Progress (MOST), a policy-internal memory framework that compresses multi-view observations into temporal tokens. Historical and predictive future tokens are explicitly supervised with object states and subtask progress, structuring memory around what has changed in the world and what has already been accomplished. The resulting memory directly conditions action generation within a single end-to-end policy, without an external planner or retrieval stage. We further introduce RoboCasa-Long, a benchmark of multi-minute, multi-stage mobile manipulation tasks. Across RoboCasa365, RoboCasa-Long, and real-world robot experiments, MOST consistently outperforms Xiaomi-Robotics-1 (XR-1), the previous state-of-the-art model. It raises average success from 65.9% to 72.1% on RoboCasa365, average maximum task progress from 20.83% to 42.22% on RoboCasa-Long, and real-world success from 6.66% to 43.33%. MOST also outperforms a matched visual-history memory variant, showing that effective long-horizon memory depends not only on how much experience is retained, but on whether it preserves decision-relevant progress and world-state changes.

## TL;DR

Long-horizon embodied manipulation requires policies to act on information that is no longer visible. Modified objects may leave the field of view, while completed subtasks continue to constrain future actions.

## Related
<!-- [[other-paper-citekey]] -->
