---
citekey: "liCrossWAMImagineExecuteRefineZeroShotCrossEmbodiment2026"
title: "CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation"
authors: ["Qiwei Li", "Jun Guo", "Xicheng Gong", "Nan Sun", "Peiyan Li", "Xinghang Li", "Tao Kong", "Yadong Mu", "Jiahuan Zhou"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.05268"
doi: "10.48550/arXiv.2612.05268"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-05
---

# CrossWAM: Imagine, Execute, Refine for Zero-Shot Cross-Embodiment Manipulation

> Qiwei Li, Jun Guo, Xicheng Gong, Nan Sun, Peiyan Li, Xinghang Li, Tao Kong, Yadong Mu, Jiahuan Zhou · 2026
> [arXiv](https://arxiv.org/abs/2612.05268) · [PDF](https://arxiv.org/pdf/2612.05268)

## Abstract

Generalist robot policies, including vision-language-action (VLA) models and world-action models (WAMs), are typically pre-trained on data from many embodiments and then fine-tuned for one fixed robot, camera, and control interface. This coupling makes a trained policy difficult to reuse once the robot morphology or the camera configuration changes, even when the task and the underlying object dynamics are unchanged. We therefore study zero-shot cross-embodiment transfer, in which a policy trained on a single source embodiment must control robots never seen during training, under camera configurations never seen either, without collecting any target demonstration. Our starting point is that, how a task should unfold (how objects move and how contacts form) is largely independent of the robot that executes it, whereas the source robot's appearance is tightly bound to one particular arm and camera. Building on this observation, CrossWAM comprises three components. First, we make the imagined future of a world-action model embodiment-agnostic, removing the source arm by video inpainting and re-expressing its motion as an abstract gripper trace. Second, because a viewpoint change reprojects the same world state onto different pixels and thereby biases the predicted actions, we close the loop with an \textit{imagination--observation refiner} that compares the imagined future against what actually happened after execution and corrects the actions not yet executed. Third, an asynchronous denoising schedule assigns fewer denoising steps to near-future frames, reducing first-video latency by $48.5\%$. On the bimanual RoboTwin~2.0 benchmark, which jointly varies embodiment and camera pose, CrossWAM improves success rate by up to $22.1\%$ over the strongest prior method, and real-robot experiments on two platforms confirm that it transfers under simultaneous embodiment and viewpoint shift.

## TL;DR

Generalist robot policies, including vision-language-action (VLA) models and world-action models (WAMs), are typically pre-trained on data from many embodiments and then fine-tuned for one fixed robot, camera, and control interface. This coupling makes a trained policy difficult to reuse once the robot morphology or the camera configuration changes, even when the task and the underlying object dynamics are unchanged.

## Related
<!-- [[other-paper-citekey]] -->
