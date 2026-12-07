---
citekey: "zhangBioAgentWorldInteractiveDigitalTwinsScalableSkillLearning2026"
title: "BioAgent-World: Interactive Digital Twins for Scalable Robot Skill Learning"
authors: ["Gaojing Zhang", "Changwen Chen", "Zichen Luo", "Yuhan Wang", "Jialiang Li", "Wenzhao Lian"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.38930"
doi: "10.48550/arXiv.2611.38930"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# BioAgent-World: Interactive Digital Twins for Scalable Robot Skill Learning

> Gaojing Zhang, Changwen Chen, Zichen Luo, Yuhan Wang, Jialiang Li, Wenzhao Lian · 2026
> [arXiv](https://arxiv.org/abs/2611.38930) · [PDF](https://arxiv.org/pdf/2611.38930)

## Abstract

Collecting high-quality demonstrations on real robots is costly, motivating the use of simulation to scale up robot skill learning. However, visually accurate reconstructions can still misrepresent the physical interactions and state transitions required for real-world execution. To bridge this gap, we present BioAgent-World, a framework that constructs interactive digital twins from real observations for scalable robot skill learning. Rather than relying solely on visual appearance, our framework infers geometric, mechanical, and functional scene properties and verifies them through physical measurements and interaction tests. When observations are ambiguous, it actively refines the scene by selecting new viewpoints that most efficiently reduce task-execution uncertainty. Guided by these validated twins, a skill agent generates demonstrations under constrained randomization, while persistent object-state memory ensures multi-step consistency and feeds real-world execution discrepancies back into model refinement. Across 11 laboratory skills, three policy backbones, and 1,320 real-world skill trials, policies trained only on our synthetic data retain 87.39--92.22\% of the macro-averaged success rate of real-data policies under matched training-data budgets. Furthermore, BioAgent-World uses eight NVIDIA RTX 4090 GPUs for rendering and data collection, generating 2,200 accepted trajectories in 7.54 hours, compared to 36.8 hours for real collection. These results establish interaction-validated digital twins as a practical, scalable data engine for real-world robot manipulation in laboratory environments.

## TL;DR

Collecting high-quality demonstrations on real robots is costly, motivating the use of simulation to scale up robot skill learning. However, visually accurate reconstructions can still misrepresent the physical interactions and state transitions required for real-world execution.

## Related
<!-- [[other-paper-citekey]] -->
