---
citekey: "muppidiLiveImitationLearningMinutes2026"
title: "Live Imitation: Robot Learning in Minutes"
authors: ["Aneesh Muppidi", "Lars Ankile", "John Hua Yao", "Ajay Sridhar", "Brian Kim", "Chelsea Finn"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.16126"
doi: "10.48550/arXiv.2612.16126"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-12
---

# Live Imitation: Robot Learning in Minutes

> Aneesh Muppidi, Lars Ankile, John Hua Yao, Ajay Sridhar, Brian Kim, Chelsea Finn · 2026
> [arXiv](https://arxiv.org/abs/2612.16126) · [PDF](https://arxiv.org/pdf/2612.16126)

## Abstract

Learning a reliable policy for a new manipulation task still takes hours or days of wall-clock time. Prior research has made significant progress optimizing for sample-efficient rather than time-efficient learning, often by collecting offline demonstrations and then using online human interventions and experience to improve the policy with imitation or reinforcement learning (RL). We find that a strikingly simple algorithm, which we call live imitation, can improve both the time and sample efficiency of learning over more complex prior approaches. Its core principle is to update the policy as quickly as possible: performing gradient steps concurrently with intervention collection and deploying the latest weights at every policy query, even mid-episode. We start this process from a randomly initialized policy, bypassing offline demonstration collection and pretraining. When precise human corrections are hard to provide, the data collected during live imitation can also seed residual RL, again without offline data. Across nine real-world bimanual tasks, live imitation, with optional RL, reaches 88 to 100% success on seven tasks in 17 to 40 minutes from robot power-on, and 63 to 69% on the two hardest tasks within an hour. On three of the four tasks where we compare against prior methods, it reaches high success before they even begin online learning. With the same online learning time, live imitation, with optional RL, outperforms prior human-in-the-loop imitation and RL methods by 12 to 25 percentage points with comparable or fewer online samples, even though these past methods use significant offline data and training.

## TL;DR

Learning a reliable policy for a new manipulation task still takes hours or days of wall-clock time. Prior research has made significant progress optimizing for sample-efficient rather than time-efficient learning, often by collecting offline demonstrations and then using online human interventions and experience to improve the policy with imitation or reinforcement learning (RL).

## Related
<!-- [[other-paper-citekey]] -->
