---
citekey: "qiaoSemanticsContactStagewiseFrameworkRobustContactRichManipulation2026"
title: "Semantics-to-Contact: A Stagewise Framework for Robust Contact-Rich Manipulation"
authors: ["Guanren Qiao", "Ruixiang Ouyang", "Sheng Xu", "Yueci Deng", "Yunxin Tai", "Kui Jia", "Guiliang Liu"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.07532"
doi: "10.48550/arXiv.2611.07532"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-07
---

# Semantics-to-Contact: A Stagewise Framework for Robust Contact-Rich Manipulation

> Guanren Qiao, Ruixiang Ouyang, Sheng Xu, Yueci Deng, Yunxin Tai, Kui Jia, Guiliang Liu · 2026
> [arXiv](https://arxiv.org/abs/2611.07532) · [PDF](https://arxiv.org/pdf/2611.07532)

## Abstract

Contact-rich manipulation requires precise control under complex contact dynamics while remaining robust to diverse visual conditions. However, real-world reinforcement learning often overfits to the visual appearance of training scenes. We propose Semantics-to-Contact (S2C), a stagewise framework for visually robust contact-rich manipulation. The insight is to decompose the problem into two stages: semantic focusing and contact refinement. In the first stage, a vision-language model localizes task-relevant regions across visually diverse scenes, providing coarse spatial guidance and reducing the burden of exploration. In the second stage, a real-world human-in-the-loop residual reinforcement learning policy learns fine-grained contact behaviors within the localized region using force feedback. To further improve visual robustness, we introduce an object-centric visual augmentation strategy that randomizes background appearance while preserving the robot and task-relevant objects. Experiments on six contact-rich real-world manipulation tasks exhibit that S2C consistently improves success rates over strong baselines and maintains reliable performance under significant visual and positional variations. These results demonstrate that stagewise semantic focusing and contact refinement provide a practical path toward visually robust real-world contact-rich manipulation. Our demos can be seen in https://edem-ai.github.io/S2C/.

## TL;DR

Contact-rich manipulation requires precise control under complex contact dynamics while remaining robust to diverse visual conditions. However, real-world reinforcement learning often overfits to the visual appearance of training scenes.

## Related
<!-- [[other-paper-citekey]] -->
