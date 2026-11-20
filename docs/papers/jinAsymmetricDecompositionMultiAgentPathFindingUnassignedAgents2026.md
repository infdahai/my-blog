---
citekey: "jinAsymmetricDecompositionMultiAgentPathFindingUnassignedAgents2026"
title: "Asymmetric Decomposition for Multi-Agent Path Finding with Unassigned Agents"
authors: ["Xi Jin", "Chen Qian", "Renjun Zhang", "Guowei Wu", "Xiaobo Li", "Jun Jiang", "Weiwei Shang"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.24108"
doi: "10.48550/arXiv.2611.24108"
tags: [paper, embodied-ai, "cs.MA", "cs.RO"]
status: unread
rating:
created: 2026-11-20
---

# Asymmetric Decomposition for Multi-Agent Path Finding with Unassigned Agents

> Xi Jin, Chen Qian, Renjun Zhang, Guowei Wu, Xiaobo Li, Jun Jiang, Weiwei Shang · 2026
> [arXiv](https://arxiv.org/abs/2611.24108) · [PDF](https://arxiv.org/pdf/2611.24108)

## Abstract

Robots without assigned tasks may obstruct active robots, while routing them to designated parking locations can cause unnecessary travel. This article proposes flow-oracle conflict-based search (FOCBS) for Multi-Agent Path Finding with unassigned agents (MAPF-UA). FOCBS searches over assigned-agent paths using conflict-based search (CBS) and routes targetless unassigned agents through a min-cost flow oracle. When the selected assigned-agent paths leave unassigned agents no collision-free paths, flow-conflict branching converts min-cut blockers into assigned-agent constraints, which guide the search without excluding optimal solutions. A batched zero-cost warm start accelerates the oracle, and start-avoiding tie-breaking reduces unassigned-agent movement. For feasible instances on finite graphs, we prove termination and global minimization of assigned-agent sum of service time, measured by last-arrival times. Unassigned-agent movement is minimized conditional on the selected assigned-agent paths, without a global lexicographic optimality guarantee. Benchmark experiments show that FOCBS scales well with the number of unassigned agents, and ablation studies show that, compared with discarding non-completable assigned-agent paths, flow-conflict branching solves substantially more instances while retaining optimality. Simulation and physical-robot experiments demonstrate plan executability, with laboratory tests reducing fleet travel by 40.8% relative to the parking-based coordination baseline. The source code and related resources are available at https://github.com/Chin-hsi/focbs

## TL;DR

Robots without assigned tasks may obstruct active robots, while routing them to designated parking locations can cause unnecessary travel. This article proposes flow-oracle conflict-based search (FOCBS) for Multi-Agent Path Finding with unassigned agents (MAPF-UA).

## Related
<!-- [[other-paper-citekey]] -->
