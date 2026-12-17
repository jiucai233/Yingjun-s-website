---
layout: page
title: "SCOPE: Slice-Consistent PET Reconstruction with 2D BBDM"
description: Medical image reconstruction addressing noise and slice inconsistency in PET imaging using 2D Brownian Bridge Diffusion Models
category: cv
importance: 5
short_title: "SCOPE · PET Reconstruction"
tags: ["Diffusion", "Medical imaging"]
img: assets/img/SCOPEProject.jpg
---

## Background

Positron Emission Tomography (PET) scanning is a critical tool in clinical diagnosis — used for detecting cancer, evaluating brain function, and monitoring cardiovascular disease. However, **low-dose PET images** suffer from two major challenges:

1. **High noise levels** — due to reduced radiotracer dose.
2. **Slice inconsistency** — when reconstructing 3D volumes from 2D PET slices, adjacent slices can appear visually inconsistent, reducing diagnostic reliability.

**SCOPE** (Slice-COnsistent PET rEconstruction) is a method designed to address both problems simultaneously.

## Method — 2D BBDM (Brownian Bridge Diffusion Model)

SCOPE leverages a **2D Brownian Bridge Diffusion Model (BBDM)** — a generative diffusion model — for image-to-image translation from low-dose to standard-dose PET.

### Key Ideas

**Brownian Bridge Diffusion**
Instead of starting from pure noise, a Brownian bridge diffusion process maps the low-dose image directly to its standard-dose counterpart, which suits paired image-to-image translation.

**Slice Consistency**
Reconstructing 3D volumes slice by slice causes visible jumps between neighbouring slices; SCOPE is built to keep adjacent 2D slices consistent so the 3D volume stays smooth.

**GAN Baselines**
The project also includes GAN-based denoising and image-to-image translation baselines for comparison.

## My Contributions

Built in the Computer Vision team of the Yonsei Data Science Lab's 2025 Spring modeling project (4 members).

- Worked on the 2D BBDM pipeline for slice-consistent PET reconstruction.
- Designed and ran experiments on low-dose PET datasets to evaluate reconstruction quality.
- Evaluated using standard medical imaging metrics (SSIM, PSNR, FID) against baseline denoising models.

## Results & Impact

- SCOPE produced PET reconstructions with significantly improved slice consistency compared to baseline 2D denoising approaches.
- The approach demonstrates the potential of diffusion models in clinical medical imaging workflows.

## Tech Stack

**PyTorch · Diffusion Models · BBDM · Medical Imaging (PET/MRI) · Python · NumPy**
