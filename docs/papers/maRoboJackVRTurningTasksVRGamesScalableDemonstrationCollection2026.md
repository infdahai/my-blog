---
citekey: "maRoboJackVRTurningTasksVRGamesScalableDemonstrationCollection2026"
title: "RoboJackVR: Turning Robot Tasks into VR Games for Scalable Demonstration Collection"
authors: ["Ben Ma", "Jixuan Cai"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.33731"
doi: "10.48550/arXiv.2611.33731"
tags: [paper, embodied-ai, "cs.HC", "cs.RO"]
status: unread
rating:
created: 2026-11-27
---

# RoboJackVR: Turning Robot Tasks into VR Games for Scalable Demonstration Collection

> Ben Ma, Jixuan Cai · 2026
> [arXiv](https://arxiv.org/abs/2611.33731) · [PDF](https://arxiv.org/pdf/2611.33731)

## Abstract

Scaling robot demonstration datasets requires collection systems that accommodate more participants and diverse tasks, yet teleoperation barriers and task-adaptation effort limit this expansion. We present RoboJackVR, a standalone virtual reality (VR) game in which players manipulate simulated robots to execute combat skills and contribute demonstrations. MuJoCo simulation and demonstration recording run locally on the headset, removing the need for an external PC or simulation server during collection. Tutorials, skill selection, combat consequences, and character progression organize repeated task attempts within a continuing game. Task contracts declare assets, controls, resets, success criteria, and recording semantics; separate game configurations specify guidance, attempt groups, skill effects, and course placement. Shared bindings connect these declarations to task execution, outcome handling, and recording, allowing tasks to reuse the game flow while retaining their control and success semantics. Batch tools package supported resources and generate configurations, with manual adaptation and review for new interfaces and unsupported predicates. We instantiate the approach with SO101-Nexus-derived and LIBERO tasks. On the 66 LIBERO-90 tasks covered by the collected data, ACT policies trained solely on VR demonstrations retain approximately 91% of the full-standard simulation-demonstration baseline's success rate on held-out initial states, averaged over four training seeds. These results support the utility of play-collected VR demonstrations for policy learning in this setting.

## TL;DR

Scaling robot demonstration datasets requires collection systems that accommodate more participants and diverse tasks, yet teleoperation barriers and task-adaptation effort limit this expansion. We present RoboJackVR, a standalone virtual reality (VR) game in which players manipulate simulated robots to execute combat skills and contribute demonstrations.

## Related
<!-- [[other-paper-citekey]] -->
