---
title: "PLISR-Net — a reproduction of HUAWEI HDR"
excerpt: "Open reproduction of the algorithmic core of an earlier Ascend-deployed HDR low-light enhancement project: low-light 4× inputs in, normal-light 4× outputs out."
collection: portfolio
permalink: /projects/plisrnet/
track: open
category: industry
sort_year: 2026
listed: true
role: "Solo author — design, implementation, experiments"
year: "2026"
icon: imaging
order: 10
---

# PLISR-Net: a reproduction of HUAWEI HDR

<div class="bz-meta">
  <span class="bz-tag bz-tag-open">OPEN TRACK</span>
  <span class="bz-tag bz-tag-role">My role: Solo author — design, implementation, experiments</span>
  <span class="bz-tag bz-tag-neutral">PyTorch · DIV2K / LOL-v1 / LOL-v2-Real</span>
</div>

**PLISR** stands for **P**rogressive **L**ow-light **I**mage **S**uper-**R**esolution: the task is to take a *low-light, low-resolution* RGB image and output a *normal-light, 4×-upscaled* one, solving exposure restoration and super-resolution in a single network.

**Artifacts:** [Code & pretrained weights](https://github.com/bozhiliu85/PLISR-Net) · [Background: Smartphone HDR enhancement (NDA)](/projects/huawei-hdr/)

## Context

The algorithmic core of PLISR-Net comes from an industrial HDR low-light enhancement project I led for Huawei Technologies (2020–2021), with deployment on first-generation Ascend AI hardware. The engineering details of that production system — Ascend-specific operators, the on-device pipeline, model weights and evaluation data — are confidential and can no longer be reproduced or shared.

PLISR-Net is my independent, from-scratch PyTorch re-implementation of the algorithmic idea on public data, so that the method itself is openly verifiable: a progressive CNN that maps a **low-light, low-resolution RGB image** to a **normal-light 4× super-resolved output**. No Ascend code, weights or confidential material are used; the implementation, training pipeline and all reported numbers are new and reproducible from the repository.

## What I did

1. **Progressive three-stage network (213k parameters, 32-channel; 476k in the 48-channel variant).** A stem feeds three refiner stages; Stage 1 upsamples 2× and predicts a residual on top of a resized copy of the input, Stage 2 repeats this to 4×, and Stage 3 refines the 4× image with a residual head. Every stage predicts a *correction to a base image* rather than the image itself, so colour and exposure never need to be re-invented. Cross-stage feature fusion (concatenation → 1×1 projection → residual block) carries information forward, and the 2× and 4× intermediate outputs are explicitly supervised.

<figure class="bz-figure">
  <img src="/images/plisrnet/architecture.svg" alt="PLISR-Net progressive three-stage architecture" />
  <figcaption>PLISR-Net architecture: three progressive stages with bilinear upsampling, cross-stage feature fusion and residual-on-base outputs. I₁ is the supervised 2× intermediate; I₂ and I₃ are 4× outputs. Drawn for this page; implementation in <code>models/</code> of the repository.</figcaption>
</figure>

2. **Reproducible data and training pipeline.** Synthetic degradation on DIV2K (bicubic 4× downsampling plus gamma 1.5–3.0 darkening, brightness 0.4–0.8, colour jitter and Gaussian noise), real paired fine-tuning on LOL-v1, evaluation-only testing on LOL-v2-Real, and a separate pure-SR track (bicubic-only degradation) that isolates the super-resolution ability from the enhancement ability. Training is phase-based (Phase A synthetic pretraining → Phase B SSIM + intermediate supervision → Phase C real-pair fine-tuning) with resumable checkpoints, experiment logs and 45 CPU-only unit tests; evaluation reports full-image RGB PSNR/SSIM with an optional 8× geometric self-ensemble.

3. **Honest measurement, including negative results.** All numbers come from fixed, seeded protocols; the repository documents what did not work (mixing a second training set degraded both test sets; an added gradient loss had no measurable effect; a VGG16 perceptual loss cleaned colour/noise but did not increase sharpness).

## Outcome

**Low-light restoration** (full-image RGB PSNR / SSIM on official test splits):

| Method | LOL-v1 test (15 images) | LOL-v2-Real test (100 images) |
|---|---:|---:|
| Bicubic ×4 baseline | 7.75 / 0.182 | 9.68 / 0.168 |
| **PLISR-Net (Phase C)** | **17.77 / 0.678** | **18.49 / 0.669** |
| + VGG16 perceptual fine-tune | 17.87 / 0.684 | 18.36 / 0.672 |

<figure class="bz-figure">
  <img src="/images/plisrnet/lowlight-sixpanel-111.png" alt="Low-light restoration six-panel comparison on LOL-v1 test image 111" />
  <figcaption>LOL-v1 test example: input (low-light LR), bicubic ×4, the two stage outputs, the final 4× output and ground truth. The restored image recovers colour and exposure from a severely darkened 4× input.</figcaption>
</figure>

**Pure 4× super-resolution** (bicubic-only degradation, 40 fixed 256×256 DIV2K validation crops):

| Method | PSNR / SSIM | vs bicubic ×4 |
|---|---:|---:|
| Bicubic ×4 baseline | 25.77 / 0.679 | — |
| **PLISR-Net SR (48-channel)** | **26.76 / 0.734** | **+0.98 dB, 40/40 crops better** |
| + 8× self-ensemble | 26.82 / 0.736 | +1.05 dB |

<figure class="bz-figure">
  <img src="/images/plisrnet/sr-crop-0329.png" alt="Native 1:1 crop comparison for super-resolution" />
  <figcaption>Native 1:1 crops (DIV2K val, 160×160): bicubic ×4 vs PLISR-Net vs ground truth. On typical photos the output is visibly crisper than bicubic (+2.3 dB full-image on this sample) while remaining softer than ground truth — an honest limitation of small L1-trained models.</figcaption>
</figure>

**Honest limitations.** Outputs stay softer than ground truth (mean gradient energy ≈ 0.44× of GT); clean-input 4× SR has an inherently small headroom (~+1 dB at this model size), with the smallest gains on extreme high-texture crops; and the original Ascend engineering (real-time on-device pipeline) is deliberately out of scope — this repository covers the algorithm only.

## Compute and training resources

All experiments ran on a single consumer desktop: an **AMD Ryzen 5 5600** (6C/12T), **32 GB** RAM and one **GeForce RTX 3080 (10 GB)**, under PyTorch with mixed-precision (AMP) training. Every run fits in 10 GB of GPU memory at batch size 8 (128×128 HR patches), and the complete unit-test suite runs CPU-only so the repository stays usable without a GPU.

| Training run | Data | Epochs | Wall time |
|---|---|---:|---:|
| Phase A — synthetic pretraining (32-ch) | DIV2K, synthetic degradation | 50 | ~19 min |
| Phase B — SSIM + intermediate supervision | DIV2K, synthetic degradation | 50 | ~20 min |
| Phase C — real-pair fine-tuning | LOL-v1 (485 pairs) | 19 (early stop) | ~2 min |
| 48-channel low-light pretrain + fine-tune | DIV2K + LOL-v1 | 35 + 35 | ~25 min |
| Round-4 extended SR (48-ch, final SR model) | DIV2K, bicubic-only | 120 | ~48 min |

In other words, the full experimental campaign — 15+ training runs across three model sizes and four objectives, plus evaluation on three test sets — costs roughly two GPU-hours in total, which is the point: the method is sized for on-device-class budgets, and the whole study is reproducible on a single gaming GPU.

**One-command usage.** The repository ships the five reported checkpoints in `weights/` (2.6–5.8 MB each), so a new user can run the model on a photo immediately after `pip install`: one command for low-light 4× restoration (`demo/inference.py --checkpoint weights/plisr_lowlight_32ch.pth`), one for pure SR with self-ensemble, and one evaluation command that reproduces every number in the tables above against the official test splits. Training from scratch is optional and fully scripted.

## What I would do next

Ranked by expected impact against the measured limitations above:

1. **Adversarial (GAN) fine-tuning** — the most direct fix for softness: a patch-discriminator term on the final output typically restores high-frequency texture at the cost of ~0.1–0.3 dB PSNR. Would ship as a separate checkpoint next to the PSNR-optimal one.
2. **More SR training data** — the SR track currently trains on 800 DIV2K crops; adding Flickr2K / the full DIV2K validation split is the cheapest way to push past the ~+1 dB plateau.
3. **Capacity and upsampling** — a 64-channel variant and/or replacing bilinear+conv with PixelShuffle upsampling (a deviation from the original Ascend-era design, which was sized for on-device memory).
4. **Real-degradation modelling** — LOL pairs only cover smartphone low-light; a noise/brightness estimator that samples degradation parameters per image (blind SR style) would narrow the synthetic-to-real gap further.
5. **Quantisation-aware export** — mirroring the original deployment path: INT8 QAT of the residual-on-base network to approach real-time on-device budgets on embedded accelerators.

## Transferable method

- **Residual-on-base outputs + intermediate-scale supervision** make small progressive enhancement/SR networks trainable and stable: the network only learns the correction, and the 2× head gives Stage 1 a well-posed task.
- **Separate the degradation domains when reporting**: pretrain on synthetic degradation, fine-tune on real pairs, and keep a bicubic-only SR track so enhancement and upscaling ability can be measured independently instead of being conflated in one number.

[Back to Projects](/projects/)
