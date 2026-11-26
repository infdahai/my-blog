---
citekey: "liRoboPROPerturbationResilientObstacleAwareBenchmarkManipulation2026"
title: "RoboPRO: A Perturbation-Resilient and Obstacle-Aware Benchmark for Robotic Manipulation"
authors: ["Zhiyuan Li", "Charles Eret", "Dingsheng Liu", "Xuan Zhao", "Joshua Choi", "Yangzheng Wu", "Tongtong Cao", "Yingxue Zhang", "Amir Rasouli"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.26971"
doi: "10.48550/arXiv.2611.26971"
tags: [paper, embodied-ai, "cs.CV", "cs.RO"]
status: unread
rating:
created: 2026-11-24
---

# RoboPRO: A Perturbation-Resilient and Obstacle-Aware Benchmark for Robotic Manipulation

> Zhiyuan Li, Charles Eret, Dingsheng Liu, Xuan Zhao, Joshua Choi, Yangzheng Wu, Tongtong Cao, Yingxue Zhang, Amir Rasouli · 2026
> [arXiv](https://arxiv.org/abs/2611.26971) · [PDF](https://arxiv.org/pdf/2611.26971)

## Abstract

Object manipulation in the real world requires robotic policies to be robust to contextual perturbations and capable of safe planning in cluttered scenes. However, the majority of existing robotics benchmarks contain clean tabletop environments with success rate as the sole metric, leaving two critical deployment questions unanswered: does the policy manipulate safely under real conditions and what does lead to its failure? To this end, we present RoboPRO, a Robotics benchmark for Perturbation-Resilient and Obstacle-aware planning, which unifies various axes of robustness in manipulation. RoboPRO comprises 80 diverse bimanual atomic and compositional tasks across four furnished indoor environments, with a total of 16,000 demonstrations and 5.6K diverse language instructions. The scenes are populated with different numbers of distractors (non-targets), ranging from clean, involving only target objects, to densely populated to impose both visual and operational clutter. Moreover, we propose two safety-aware event metrics to determine unsafe contact between the robot and the environment or distractors. Our evaluation protocol consists of a per-factor analysis of three key perturbations, namely visual, linguistic, and object-level, with different levels of distractor densities. We conduct extensive experiments on RoboPRO using state-of-the-art manipulation policies to analyze the impact of visual and operational clutter, perturbations, and instructional diversity. Our findings indicate clutter can drastically reduce success and increase non-target collision, different perturbations have different effects on the performance, and that training data composition affects overall performance. Our findings highlight the key challenges for manipulation in real-world conditions and motivate future research in this domain. Project page: https://robopro-bench.github.io/RoboPRO/

## TL;DR

Object manipulation in the real world requires robotic policies to be robust to contextual perturbations and capable of safe planning in cluttered scenes. However, the majority of existing robotics benchmarks contain clean tabletop environments with success rate as the sole metric, leaving two critical deployment questions unanswered: does the policy manipulate safely under real conditions and what does lead to its failure?

## Related
<!-- [[other-paper-citekey]] -->
