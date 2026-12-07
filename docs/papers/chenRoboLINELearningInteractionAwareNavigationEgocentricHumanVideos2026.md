---
citekey: "chenRoboLINELearningInteractionAwareNavigationEgocentricHumanVideos2026"
title: "RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos"
authors: ["Mingfei Chen", "Amrita Mazumdar", "Elie Aljalbout", "Alperen Degirmenci", "Shengze Wang", "Claudia D'Arpino", "Christian Jacobsen", "Yashraj Narang", "Eli Shlizerman", "Shalini De Mello", "Koki Nagano"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.06297"
doi: "10.48550/arXiv.2612.06297"
tags: [paper, embodied-ai, "cs.AI", "cs.CV", "cs.HC", "cs.RO"]
status: unread
rating:
created: 2026-12-05
---

# RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos

> Mingfei Chen, Amrita Mazumdar, Elie Aljalbout, Alperen Degirmenci, Shengze Wang, Claudia D'Arpino, Christian Jacobsen, Yashraj Narang, Eli Shlizerman, Shalini De Mello, Koki Nagano · 2026
> [arXiv](https://arxiv.org/abs/2612.06297) · [PDF](https://arxiv.org/pdf/2612.06297)

## Abstract

For general-purpose and humanoid robots to be useful in human-centric worlds (e.g., homes, clinics, and offices), they must be able to navigate safely in dynamic, multi-person environments and interact with people during an ongoing task. While existing works study social navigation or conversational interaction in isolation, we address both together and formulate this fundamental capability as interaction-aware navigation, pursuing a destination while orienting toward live speakers within a natural reaction window even when the speaker is independent of the destination. We present RoboLINE, the first multimodal framework for learning this task. Learning this capability presents three key challenges: (1) multi-person audiovisual dynamics are hard to simulate, motivating learning from egocentric multi-human videos; (2) raw human demonstrations entangle orientation changes due to navigation with spontaneous head turns; and (3) human-robot differences in physical and safety constraints prevent naive retargeting from humans to robots. RoboLINE addresses these challenges by grounding 3D entity-aware visual perception with spatial audio to forecast gaze toward active speakers as timed Look controls, decoupling speaker orientation from navigation, and adapting learned human motion into safe humanoid actions via real-to-sim reinforcement learning and retargeting. Across unseen and zero-shot scenes, RoboLINE achieves state-of-the-art collision-free arrival, path efficiency, and timely orientation toward active speakers, streaming 10 FPS perception with <100 ms gaze forecasting and 0.45 s per 2 s action chunk on a single GPU.

## TL;DR

For general-purpose and humanoid robots to be useful in human-centric worlds (e.g., homes, clinics, and offices), they must be able to navigate safely in dynamic, multi-person environments and interact with people during an ongoing task. While existing works study social navigation or conversational interaction in isolation, we address both together and formulate this fundamental capability as interaction-aware navigation, pursuing a destination while orienting toward live speakers within a natural reaction window even when the speaker is independent of the destination.

## Related
<!-- [[other-paper-citekey]] -->
