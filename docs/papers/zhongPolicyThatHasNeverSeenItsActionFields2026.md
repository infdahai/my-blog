---
citekey: "zhongPolicyThatHasNeverSeenItsActionFields2026"
title: "A Policy That Has Never Seen Its Robot: Action Fields for Visuomotor Imitation"
authors: ["Qilin Zhong", "Xuji Zhang", "Zichen Zhang", "Jian Di", "Kun Li", "Zerui Li", "Wenjun Lv"]
year: 2026
venue: "arXiv"
url: "https://arxiv.org/abs/2612.01430"
doi: "10.48550/arXiv.2612.01430"
tags: [paper, embodied-ai, "cs.RO"]
status: unread
rating:
created: 2026-12-03
---

# A Policy That Has Never Seen Its Robot: Action Fields for Visuomotor Imitation

> Qilin Zhong, Xuji Zhang, Zichen Zhang, Jian Di, Kun Li, Zerui Li, Wenjun Lv · 2026
> [arXiv](https://arxiv.org/abs/2612.01430) · [PDF](https://arxiv.org/pdf/2612.01430)

## Abstract

Visuomotor policies remain bound to the robot that collected their demonstrations, arm and gripper alike. Cross-embodiment methods remove the robot from the observation but leave a rendered substitute or the real gripper in it to convey the robot-scene relation. However, the policy then still relies on a robot in its view. To address this, we propose the Action Field Policy (AFP), which expresses this relation through where its output is read rather than through the observation or the gripper's position on the table as an input. For every cell of a top-down grid over the table, AFP predicts the action chunk the gripper would execute there and executes only the one at the gripper's cell. Its observation is a heightmap built from RGB-D images with the arm and the gripper deleted. Experiments show that policies trained on a single robot transfer zero-shot to nine simulated robots while retaining 86-100% of their source success rates and from a real xArm7 to a Dobot CR5A while retaining 84-100%, exceeding the best baseline on every task.

## TL;DR

Visuomotor policies remain bound to the robot that collected their demonstrations, arm and gripper alike. Cross-embodiment methods remove the robot from the observation but leave a rendered substitute or the real gripper in it to convey the robot-scene relation.

## Related
<!-- [[other-paper-citekey]] -->
