---
citekey: "minelliLearningRelativeActionCreditEscapingLocalMinima2026"
title: "Learning from Relative Action Credit for Escaping Local Minima"
authors: ["Giovanni Minelli", "Giulio Turrisi", "Lorenzo Amatucci", "Victor Barasuol", "Claudio Semini"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2610.38034"
doi: "10.48550/arXiv.2610.38034"
tags: [paper, embodied-ai, "cs.LG", "cs.RO"]
status: unread
rating:
created: 2026-10-31
---

# Learning from Relative Action Credit for Escaping Local Minima

> Giovanni Minelli, Giulio Turrisi, Lorenzo Amatucci, Victor Barasuol, Claudio Semini · 2026
> [arXiv](https://arxiv.org/abs/2610.38034) · [PDF](https://arxiv.org/pdf/2610.38034)

## Abstract

Reinforcement learning holds the promise of robots that learn manipulation skills from interaction alone, without pretrained priors or demonstration data. In practice, on-policy methods such as PPO routinely stall on long-horizon, contact-rich tasks: dense reward shaping carries the policy through stages, yet stitching them together and discovering sparsely rewarded events rarely succeeds. We trace this failure to the missing action discrimination in state-value credit assignment: a state-value critic judges progress only by episode outcomes, so when the policy converges to a partial solution all outcomes coincide, and improvement stops because no action can prove better than another. We therefore extend PPO with an action conditioned value critic which, can compare the executed action with alternatives sampled at the same state and aid the learning signal. Combined with Generalized Advantage Estimation and a bound on exploration noise, we show how the extended algorithm escapes the plateau and completes precise peg insertion within a training budget where PPO with identical exploration fails.

## TL;DR

Reinforcement learning holds the promise of robots that learn manipulation skills from interaction alone, without pretrained priors or demonstration data. In practice, on-policy methods such as PPO routinely stall on long-horizon, contact-rich tasks: dense reward shaping carries the policy through stages, yet stitching them together and discovering sparsely rewarded events rarely succeeds.

## Related
<!-- [[other-paper-citekey]] -->
