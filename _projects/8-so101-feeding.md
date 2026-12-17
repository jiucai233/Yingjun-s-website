---
layout: page
title: "SO-101 Snack Feeding with ACT"
description: An SO-101 arm picks up a snack and brings it to a seated person's mouth, fully autonomously — teleop data, ACT training, and deployment in the RIO framework
category: robot-learning
importance: 2
short_title: "SO-101 · Snack Feeding"
stat: "~15 s"
stat_label: "per feed"
tags: ["ACT", "LeRobot", "RIO"]
preview: "assets/video/so101-feeding-preview.mp4"
cover_pos: "60% 40%"
github: https://github.com/jiucai233/rio/tree/so101-feeding
img: assets/img/so101-feeding-cover.jpg
---

{% assign feeding_poster_url = "assets/img/so101-feeding-poster.jpg" | relative_url %}
{% include video.liquid path="assets/video/so101-feeding-demo.mp4" class="img-fluid rounded z-depth-1" poster=feeding_poster_url autoplay=true loop=true muted=true controls=true caption="✓ Fully autonomous rollout — grasp → feed → return to rest (third-person view)" %}

**[Code (RIO fork, `so101-feeding` branch)](https://github.com/jiucai233/rio/tree/so101-feeding)**

## TL;DR

- **Task:** pick a snack up from the table and hold it 3–5 cm in front of a seated person's mouth. Once the person takes it, the arm returns to its rest pose. No teleoperation at test time.
- **Data:** 20 clean demonstrations (8,715 frames), snack positions on a 3×3 grid.
- **Result:** in well-covered grid cells the arm completes grasp → feed → return in about 15 s. In cells with few demonstrations it hovers above the snack and never descends.

## Rollout

<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/so101-feeding-1-reach.jpg" class="img-fluid rounded z-depth-1" caption="1. Start" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/so101-feeding-2-grasp.jpg" class="img-fluid rounded z-depth-1" caption="2. Grasp" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/so101-feeding-3-lift.jpg" class="img-fluid rounded z-depth-1" caption="3. Lift" %}
  </div>
</div>
<div class="row mt-3">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/so101-feeding-4-to-mouth.jpg" class="img-fluid rounded z-depth-1" caption="4. Bring to mouth" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/so101-feeding-5-feed.jpg" class="img-fluid rounded z-depth-1" caption="5. Feed" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="lazy" path="assets/img/so101-feeding-6-return.jpg" class="img-fluid rounded z-depth-1" caption="6. Return to rest" %}
  </div>
</div>

## Data Pipeline

```
Leader-follower teleoperation (RIO, macOS, 30 Hz)
  → raw .vla trajectories (2 cameras + joint state + action)
  → LeRobot v3 dataset (fill missing servo readings, trim idle start/end frames)
  → train ACT (LeRobot) on an RTX 4090
  → deploy back in RIO, inference on the Mac
```

- **Cameras:** a front camera for the scene and a wrist camera for the gripper, both 640×480.
- **State and action:** 6-D (5 joint angles plus gripper opening). Actions are the leader arm's joint positions.
- **Data:** 31 demonstrations recorded, 20 kept after filtering, 8,715 frames at 30 fps.

## Model

| Item            | Setting                                                  |
| --------------- | -------------------------------------------------------- |
| Policy          | ACT (Action Chunking with Transformers), LeRobot 0.6.2   |
| Vision backbone | ResNet-18, ImageNet-pretrained                           |
| Transformer     | 4 encoder layers, 1 decoder layer, dim 512, 8 heads      |
| CVAE            | 32-D latent, KL weight 10                                |
| Action chunk    | 100 steps (~3.3 s), re-predicted at the halfway point    |
| Training        | AdamW, lr 1e-5, batch 4, 100k steps, ~2 h on an RTX 4090 |
| Inference       | ~48 ms per call on an M1 Pro (MPS)                       |

## Limitations & Next Steps

The policy generalizes poorly to grid cells with few demonstrations: there the arm hovers above the snack and never descends. Next step is to record about 50 demonstrations with a consistent grasp so every cell is covered, then retrain.

## Tech Stack

**LeRobot · ACT · PyTorch · RIO · Apple MPS · SO-101**
