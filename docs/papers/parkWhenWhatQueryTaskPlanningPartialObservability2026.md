---
citekey: "parkWhenWhatQueryTaskPlanningPartialObservability2026"
title: "When and What to Query in Robot Task Planning under Partial Observability"
authors: ["Changmin Park", "Seongah Park", "Nayoung Kim", "Sungjin Park", "Gayoung Ryu", "Geonyeong Ko", "Junho Lee", "Changjoo Nam"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.14322"
doi: "10.48550/arXiv.2612.14322"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-11
---

# When and What to Query in Robot Task Planning under Partial Observability

> Changmin Park, Seongah Park, Nayoung Kim, Sungjin Park, Gayoung Ryu, Geonyeong Ko, Junho Lee, Changjoo Nam · 2026
> [arXiv](https://arxiv.org/abs/2612.14322) · [PDF](https://arxiv.org/pdf/2612.14322)

## Abstract

In this paper, we present a method for deciding when a robot should request external information and what it should ask during task planning. A robot with incomplete information may fail to determine the current state of the world, which can lead to task failure. However, resolving all uncertainty through external queries would incur unnecessary costs. Therefore, a robot must determine both when to query and what information to request. To solve this problem, we construct a weighted belief over possible current states. We use belief uncertainty to decide when to query and select the query expected to reduce uncertainty the most. After receiving an answer from an external agent, we update the belief and continue task planning. We evaluate the framework in two robotic domains against existing proactive querying systems during task planning. Our system achieves higher task success rates than the baselines in simulation and in physical robot trials with vision language model or human feedback. Ablation results show that our timing method improves task success and our selection method reduces the number of queries.

## TL;DR

In this paper, we present a method for deciding when a robot should request external information and what it should ask during task planning. A robot with incomplete information may fail to determine the current state of the world, which can lead to task failure.

## Related
<!-- [[other-paper-citekey]] -->
