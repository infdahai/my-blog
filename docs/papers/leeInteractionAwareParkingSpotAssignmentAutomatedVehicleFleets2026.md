---
citekey: "leeInteractionAwareParkingSpotAssignmentAutomatedVehicleFleets2026"
title: "Interaction-Aware Parking Spot Assignment for Automated Vehicle Fleets via Direct Policy Search"
authors: ["Haewoo Lee", "Seungtaek Kim", "Chaeho Lim", "Seibum Ben Choi"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.02973"
doi: "10.48550/arXiv.2612.02973"
tags: [paper, embodied-ai, "cs.MA", "cs.RO", "eess.SY"]
status: unread
rating:
created: 2026-12-04
---

# Interaction-Aware Parking Spot Assignment for Automated Vehicle Fleets via Direct Policy Search

> Haewoo Lee, Seungtaek Kim, Chaeho Lim, Seibum Ben Choi · 2026
> [arXiv](https://arxiv.org/abs/2612.02973) · [PDF](https://arxiv.org/pdf/2612.02973)

## Abstract

This paper studies parking spot assignment for fleets of automated vehicles that enter a shared lot. The spot given to each vehicle sets its own travel distance, but also how often its maneuver blocks, or is blocked by, those of other vehicles. Existing strategies either use hand-designed spacing rules, which are hard to generalize, or predict each vehicle's own parking time, which ignores the delay a decision causes for other vehicles. We propose an interpretable state-feedback policy that gives each vehicle the free spot with the lowest cost. The cost combines state features, such as interference with the targets of active vehicles at the spot and along the route to it, and the deviation from a target route length that adapts to remaining demand. Its 13 parameters are optimized directly on the episode-level fleet objective by direct policy search with the cross-entropy method. We compare the policy with random, closest-spot, data-driven, and customized spacing strategies from prior work in a closed-loop multi-vehicle simulator on a real lot layout. With 30 to 340 vehicles in empty and partially occupied lots, it is significantly faster than the best baseline in 37 of 40 scenarios, mainly because vehicles wait less at the entrance under high demand. One parameter vector works from light to saturated demand without retuning. When the arrival time of the next vehicle is known, an extension with one more parameter is significantly faster than the best baseline in 39 of 40 scenarios.

## TL;DR

This paper studies parking spot assignment for fleets of automated vehicles that enter a shared lot. The spot given to each vehicle sets its own travel distance, but also how often its maneuver blocks, or is blocked by, those of other vehicles.

## Related
<!-- [[other-paper-citekey]] -->
