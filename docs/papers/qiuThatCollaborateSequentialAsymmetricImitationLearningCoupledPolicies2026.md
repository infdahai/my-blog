---
citekey: "qiuThatCollaborateSequentialAsymmetricImitationLearningCoupledPolicies2026"
title: "Robots that Collaborate: Sequential Asymmetric Imitation for Learning Coupled Robot Policies"
authors: ["Ranpeng Qiu", "Yincong Chen", "Zihao Li", "Yanan Zhou", "Guoqiang Ren", "Weiming Zhi"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2606.16490"
doi: "10.48550/arXiv.2606.16490"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-17
---

# Robots that Collaborate: Sequential Asymmetric Imitation for Learning Coupled Robot Policies

> Ranpeng Qiu, Yincong Chen, Zihao Li, Yanan Zhou, Guoqiang Ren, Weiming Zhi · 2026
> [arXiv](https://arxiv.org/abs/2606.16490) · [PDF](https://arxiv.org/pdf/2606.16490)

## Abstract

Collaborative mobile manipulation requires robots to coordinate with a partially observed partner while physically interacting through shared objects. This is difficult because failures often arise not from poor local skills, but from mistimed waiting, yielding, pulling, releasing, or repositioning. We study this problem with two bimanual mobile manipulators coupled through rigid and deformable objects. We propose Sequential Asymmetric Imitation (SAI), a single-teleoperator curriculum for learning coupled multi-robot behaviors without synchronized dual-operator demonstrations or explicit inter-robot communication. SAI trains Robot A from unilateral demonstrations with a compliant human partner, trains Robot B against the deployed Robot A policy, and then refines Robot A using sparse interventions near coordination failures. This staged process exposes the policies to increasingly realistic partner behaviors, including delay, phase mismatch,insufficient yielding, and interaction conflict. Across real-world dual-robot manipulation tasks, SAI improves task success, phase synchronization, and partner-contingent yielding over independent imitation and curriculum-ablation baselines. These results suggest that physically coupled collaboration can be learned through the structure of the imitation curriculum, rather than through synchronized multi-operator demonstrations or explicit coordination mechanisms. More videos on project page:http://cyc0429.github.io/sai-project-page/

## TL;DR

Collaborative mobile manipulation requires robots to coordinate with a partially observed partner while physically interacting through shared objects. This is difficult because failures often arise not from poor local skills, but from mistimed waiting, yielding, pulling, releasing, or repositioning.

## Related
<!-- [[other-paper-citekey]] -->
