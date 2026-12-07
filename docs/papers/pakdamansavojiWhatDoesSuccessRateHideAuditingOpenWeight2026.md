---
citekey: "pakdamansavojiWhatDoesSuccessRateHideAuditingOpenWeight2026"
title: "What Does the Success Rate Hide? Auditing Open-Weight Code-as-Policy Benchmarks for Deployment"
authors: ["Sajjad Pakdamansavoji"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.02930"
doi: "10.48550/arXiv.2612.02930"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-12-04
---

# What Does the Success Rate Hide? Auditing Open-Weight Code-as-Policy Benchmarks for Deployment

> Sajjad Pakdamansavoji · 2026
> [arXiv](https://arxiv.org/abs/2612.02930) · [PDF](https://arxiv.org/pdf/2612.02930)

## Abstract

Code-as-policy agents write programs that control robots, and benchmarks rank them by success rate. Their leaderboards focus on large frontier models, often behind closed APIs, and leave out what a deployment team needs: results for small open-weight models, what is lost by choosing a smaller one, and an evaluation the team can inspect. We re-run a published benchmark with 21 open-weight models (0.6B-32B parameters) on a machine we control, at API levels ranging from a privileged API that reads object poses from the simulator to a sensor API that offers only what a real robot provides. We find three gaps in what the success rate reports. First, it does not separate programs that raise an error, and so hand a retry loop an error message, from programs that fail silently, running to completion while moving the arm wrongly; with the privileged API, larger models fail less often, but nearly always silently. Second, the score is only as sound as the protocol behind it: seventeen bugs in our own pipeline produced plausible scores instead of errors, several of them in the serving stack that a closed API hides. Third, pass/fail is too coarse: a score of zero covers both one-line fixes and rewrites, and privileged-API scores do not transfer to the sensor API, where success falls from 26.5% to 2.8%. We turn these gaps into recommendations for deployment evaluation and will release the failing programs with verified minimal repairs, a defect taxonomy and a claims register that recomputes every number.

## TL;DR

Code-as-policy agents write programs that control robots, and benchmarks rank them by success rate. Their leaderboards focus on large frontier models, often behind closed APIs, and leave out what a deployment team needs: results for small open-weight models, what is lost by choosing a smaller one, and an evaluation the team can inspect.

## Related
<!-- [[other-paper-citekey]] -->
