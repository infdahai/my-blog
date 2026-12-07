---
citekey: "navasardyanRoboGradeMeasuringExecutionQualityBeyondBinarySuccess2026"
title: "RoboGrade: Measuring Robotic Execution Quality Beyond Binary Success"
authors: ["Zaruhi Navasardyan", "Tatul Danielyan", "Mark Hamazaspyan", "Hrant Davtyan"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.40931"
doi: "10.48550/arXiv.2611.40931"
tags: [paper, embodied-ai, "cs.AI", "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# RoboGrade: Measuring Robotic Execution Quality Beyond Binary Success

> Zaruhi Navasardyan, Tatul Danielyan, Mark Hamazaspyan, Hrant Davtyan · 2026
> [arXiv](https://arxiv.org/abs/2611.40931) · [PDF](https://arxiv.org/pdf/2611.40931)

## Abstract

Evaluating robotic manipulation solely through binary task success overlooks substantial differences in execution quality. Executions with identical outcomes may differ in intermediate progress, harmful events, retry attempts, and recoverability. These distinctions are particularly important as vision language models (VLMs) and learned reward models are increasingly used to evaluate robotic behavior and guide policy improvement. However, existing datasets employ heterogeneous outcome definitions, and it remains unclear whether current evaluation methods adequately capture execution quality beyond task completion. We introduce RoboGrade, a unified framework and benchmark for multidimensional evaluation of robot execution, comprising approximately 2,300 manipulation episodes from 23 sources spanning 15 robotic embodiments and 729 task groups. We establish a task-grounded annotation protocol covering task completion, progress, harmful events and their severity, retries, and recoverability. Building on these dimensions, we propose the Robotic Execution Quality Score (REQS), a standardized 0--5 measure of overall execution quality. We validate REQS against independent human pairwise preferences, achieving 80\% agreement, close to human-to-human consistency as well as validate the downstream utility of REQS for training data selection, especially on small scales. Using this framework, we systematically benchmark open-weight and proprietary VLMs on their ability to assess execution quality from visual evidence. Our results reveal that, despite strong performance in task success recognition, current VLMs struggle to reliably assess broader execution quality dimensions. These findings highlight the gap between recognizing task outcomes and evaluating the quality of robotic behavior. We publicly release the benchmark, annotations, scoring and evaluation framework.

## TL;DR

Evaluating robotic manipulation solely through binary task success overlooks substantial differences in execution quality. Executions with identical outcomes may differ in intermediate progress, harmful events, retry attempts, and recoverability.

## Related
<!-- [[other-paper-citekey]] -->
