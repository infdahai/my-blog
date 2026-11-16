---
citekey: "vangasseNestedFieldViewBarriersTeleoperatedMultiRelayChains2026"
title: "Nested Field-of-View Barriers for Teleoperated Multi-Robot Relay Chains"
authors: ["Arthur Vangasse", "Theo Cruz", "Thales Soares", "André Cid", "Vinícius Gonçalves", "Gustavo Freitas", "Luciano Pimenta"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2611.05074"
doi: "10.48550/arXiv.2611.05074"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-11-05
---

# Nested Field-of-View Barriers for Teleoperated Multi-Robot Relay Chains

> Arthur Vangasse, Theo Cruz, Thales Soares, André Cid, Vinícius Gonçalves, Gustavo Freitas, Luciano Pimenta · 2026
> [arXiv](https://arxiv.org/abs/2611.05074) · [PDF](https://arxiv.org/pdf/2611.05074)

## Abstract

Teleoperation of mobile robots in communication-denied environments requires maintaining a communication link while allowing the operator to maneuver freely. We propose a shared-autonomy framework in which a teleoperated leader is followed by a chain of autonomous robots that relays a line of sight to a fixed base station, a geometric proxy for the link. Connectivity is enforced geometrically through visibility-based Control Barrier Functions (CBFs), with each agent computing its control input locally through a quadratic program. A strict visibility constraint guarantees connectivity, but a follower with no independent motion objective remains stationary, stalling the leader at the boundary of the safe set. Relaxing it preserves mobility at the cost of the guarantee. Our framework resolves this conflict through nested hard-soft visibility constraints: a full field-of-view (FoV) constraint enforced strictly to guarantee connectivity and a contracted FoV constraint imposed on each follower as a relaxed behavioral objective that drives it inward before the connectivity boundary is reached. We prove feasibility of the local quadratic programs and forward invariance of the connected, collision-free set under the resulting distributed controller. The contraction parameter shapes follower behavior without affecting the guarantee, which follows from the strict constraint alone. The framework is evaluated in confined and cluttered environments on two simulated systems: a kinematic integrator and software-in-the-loop Crazyflie quadrotors. Compared with a baseline tuned to reach the goal in comparable time, the framework keeps the links far closer to the connected set and moves the followers less.

## TL;DR

Teleoperation of mobile robots in communication-denied environments requires maintaining a communication link while allowing the operator to maneuver freely. We propose a shared-autonomy framework in which a teleoperated leader is followed by a chain of autonomous robots that relays a line of sight to a fixed base station, a geometric proxy for the link.

## Related
<!-- [[other-paper-citekey]] -->
