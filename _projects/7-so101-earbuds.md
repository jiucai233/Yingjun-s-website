---
layout: page
title: "SO-101: Putting Earbuds Back in the Case"
description: Real-robot imitation learning on a low-cost 6-DoF arm — ACT vs SmolVLA vs Diffusion Policy vs π0.5, 83 demos, 160 evaluated rollouts
category: robot-learning
importance: 1
short_title: "SO-101 · Earbuds into Case"
stat: "4/20"
stat_label: "placements"
tags: ["ACT", "π0.5", "SmolVLA"]
preview: "assets/video/so101-earbuds-preview.mp4"
github: https://github.com/jiucai233/SO-101-earbuds
img: assets/img/so101-earbuds-cover.jpg
---

{% assign earbuds_poster_url = "assets/img/so101-earbuds-poster.jpg" | relative_url %}
{% include video.liquid path="assets/video/so101-earbuds-demo.mp4" class="img-fluid rounded z-depth-1" poster=earbuds_poster_url autoplay=true loop=true muted=true controls=true caption="✓ Autonomous rollout (ACT v1+v2) — left: overhead front camera, right: wrist camera" %}

**[Code](https://github.com/jiucai233/SO-101-earbuds)** ·
**[Report (PDF)](https://github.com/jiucai233/SO-101-earbuds/blob/main/report/SO-101-earbuds-report.pdf)** ·
**[Model](https://huggingface.co/jiucai233/act_so101_earbuds_v1v2)** ·
**[Dataset v1](https://huggingface.co/datasets/jiucai233/so101_earbuds_v1)** ·
**[Dataset v2](https://huggingface.co/datasets/jiucai233/so101_earbuds_v2)**

## TL;DR

- **Task:** a low-cost 6-DoF SO-101 arm learns _"put the earbuds back to the case"_ from 83 teleoperated demonstrations.
- **Hard part:** small, dark targets (~25 px in the overhead view), gripper pads that look like earbuds in the wrist view, and USB camera glitches in the data.
- **Best result:** ACT trained on two merged recording sessions reaches **7/20 sustained grasps and 4/20 verified placements** on the real robot, ahead of SmolVLA and π0.5.

## Challenges

{% include figure.liquid loading="eager" path="assets/img/so101-earbuds-challenges.jpg" class="img-fluid rounded z-depth-1" caption="(a) Overhead view: the earbuds span ~25 px next to the dark case. (b) Wrist view: the black anti-slip pads look like earbuds. (c) A torn USB frame next to its repaired neighbor." %}

## Data Pipeline

```
Leader arm teleop (30 Hz)  →  front + wrist cameras (640×480) + 6-D joint state/action
      │
      ├─ v1: 33 episodes, 36.6k frames
      └─ v2: 50 episodes, 40.1k frames
      │
      ▼
1. Trim idle start/end frames
2. Repair USB-glitched camera frames (~0.7%, 15-band detector → nearest clean frame)
3. Cap post-grasp pauses to 6 frames
      │
      ▼
v1+v2 clean: 83 episodes, 62.7k frames  →  ACT training (RTX 4090)  →  real-time inference on Mac (MPS)
```

## Model (ACT, best run)

| Item        | Setting                                                          |
| ----------- | ---------------------------------------------------------------- |
| Vision      | 2 × ResNet-18 (front, wrist)                                     |
| Transformer | d=512, 8 heads, 4 encoder / 1 decoder layers, CVAE latent 32     |
| Action      | 100-step chunks, 1 observation frame                             |
| Training    | 80k steps, batch 8, lr 1e-5, KL weight 10, image augmentation on |
| Params      | 51.6M                                                            |
| Inference   | Apple M1 Pro (MPS), 29.6 Hz                                      |

Also compared: SmolVLA, Diffusion Policy, and π0.5 (4.1B, served from a remote GPU with asynchronous inference + Real-Time Chunking).

## Results

20 real-robot episodes per configuration. A grasp counts if the earbud is held for at least 2 s; a placement counts only if the earbud is seated in the case.

| Config                  | Grasp ≥ 2 s | Placement |
| ----------------------- | ----------: | --------: |
| ACT v2 raw              |        0/20 |      0/20 |
| ACT v2 cleaned          |        1/20 |      0/20 |
| SmolVLA v2              |        1/20 |      0/20 |
| π0.5 v2 (RTC)           |        7/20 |      0/20 |
| **ACT v1+v2**           |    **7/20** |  **4/20** |
| ACT v1+v2, camera moved |        6/20 |      1/20 |

{% include figure.liquid loading="lazy" path="assets/img/so101-earbuds-results.png" class="img-fluid rounded z-depth-1" caption="Grasp and placement counts across configurations." %}

Merging the two recording sessions was the biggest single win (0 → 4/20 placements). π0.5 matched ACT on grasping but never completed a placement.

## Rollouts

{% include figure.liquid loading="lazy" path="assets/img/so101-earbuds-sequence.jpg" class="img-fluid rounded z-depth-1" caption="✓ A successful rollout: approach → grasp → insert → seated (case LED turns on). Top: front camera. Bottom: wrist camera." %}

## What I Changed

- **Data cleaning:** trimming, glitch-frame repair, and pause capping (above).
- **More diverse data:** merged two recording sessions instead of tuning a single one.
- **Real-time control on Mac:** skipped redundant per-tick image preprocessing (ACT tick 2.7 ms → 0.6 ms, 11–18 Hz → 29.6 Hz), tolerated camera timeouts, and stopped camera polling during resets.
- **Remote π0.5 (Async + RTC):** fixed the server's latency estimate being locked by the 6 s CUDA warmup, and added a serial-port keepalive while the model loads.

## Tech Stack

**LeRobot · PyTorch · ACT · SmolVLA · Diffusion Policy · π0.5 · Hugging Face Hub · Apple MPS · SO-101**
