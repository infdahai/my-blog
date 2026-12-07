---
citekey: "singhTouchBeforeYouHarvestSimulatorTactileRipenessGrading2026"
title: "Touch Before You Harvest: A Simulator for Tactile Ripeness Grading in Robotic Tomato Harvesting"
authors: ["Rajmeet Singh", "Manveen Kaur", "Appaso Gadade", "Shahpour Alirezaee"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.01556"
doi: "10.48550/arXiv.2612.01556"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# Touch Before You Harvest: A Simulator for Tactile Ripeness Grading in Robotic Tomato Harvesting

> Rajmeet Singh, Manveen Kaur, Appaso Gadade, Shahpour Alirezaee · 2026
> [arXiv](https://arxiv.org/abs/2612.01556) · [PDF](https://arxiv.org/pdf/2612.01556)

## Abstract

Tomato harvesting robots judge ripeness from colour, which fails at night and cannot detect overripe fruit. Firmness, the quantity that growers and postharvest standards actually use, can only be measured by touching the fruit. This paper presents a browser-based harvesting simulator in which a Franka arm on a mobile base squeeze-tests every tomato with compliant Fin Ray fingers carrying an elongated vision-based tactile skin. Gel images are rendered from a two-body Hertz contact between gel and fruit, so that fruit firmness shapes the tactile signal. A Hertz fit of force against finger closure with gel-compliance compensation recovers the fruit modulus in physical units without training labels, and the modulus is mapped to the six USDA ripeness stages plus an overripe class; only stages 4-6 are cut. Pendulous fruit swing on their pedicels under position-based dynamics, so the hand pushes neighbouring fruit aside instead of penetrating them. Over 20 simulated layouts (855 tomatoes), the squeeze test estimated the modulus with 3.1% mean absolute error, cut no unripe or overripe fruit (against 45.1% wrong cuts without it), raised ripe-fruit throughput from 44.2 to 55.6 per hour, and was unaffected by darkness, where colour accuracy fell to 59.5%. Comparisons with re-implemented method families, ablations and Monte-Carlo sensitivity studies identify the encoder zero offset and within-stage firmness variability as the dominant limits to expect on hardware. All results are obtained in simulation.

## TL;DR

Tomato harvesting robots judge ripeness from colour, which fails at night and cannot detect overripe fruit. Firmness, the quantity that growers and postharvest standards actually use, can only be measured by touching the fruit.

## Related
<!-- [[other-paper-citekey]] -->
