---
title: "NRVSR — noise-robust video super-resolution"
excerpt: "Noise-robust video super-resolution trained only on clean images."
collection: portfolio
permalink: /projects/nrvsr/
track: paper
category: academic
sort_year: 2021
listed: true
role: "Corresponding author"
year: "2021"
icon: imaging
order: 4
---

# Noise Robust Video Super-Resolution Without Training on Noisy Data

<div class="bz-meta">
  <span class="bz-tag bz-tag-paper">PAPER TRACK</span>
  <span class="bz-tag bz-tag-role">My role: Corresponding author</span>
  <span class="bz-tag bz-tag-neutral">ICIG 2021, LNCS 12890, 353–365</span>
</div>

## Research problem and approach

CNN-based video super-resolution (VSR) amplifies noise when applied to noisy low-resolution frames, while existing noise-robust methods require paired clean/noisy training data. NRVSR removes that requirement: the network is trained **only on clean images** and still super-resolves noisy inputs at test time.

The key component is a **non-local spatio-temporal module** that performs motion estimation and compensation by matching patches between the reference and neighbouring frames. Because image signal is correlated across frames while noise is assumed uncorrelated, non-local matching both aligns motion and suppresses noise; the noise level is estimated at test time to set the Gaussian kernel scale automatically. Multiple inter-frame feature fusion blocks then aggregate complementary information from the aligned frames before a reconstruction module (RFAnet) maps the fused features to the high-resolution output.

## Architecture

<figure class="bz-figure">
  <img src="/images/papers/nrvsr-architecture-fig2.png" alt="NRVSR framework" />
  <figcaption>Fig. 2. The NRVSR framework: non-local spatio-temporal alignment, stacked inter-frame feature fusion modules, and a reconstruction model. Reproduced from Zhou et al., <em>ICIG 2021</em>, LNCS 12890, 353–365.</figcaption>
</figure>

## Selected results

Evaluated on REDS4 at 4× scale under additive Gaussian noise and multiplicative speckle noise, without any noisy training data. Average PSNR (dB) / SSIM over the four test clips:

| Setting | EDVR | TDAN | **NRVSR (ours)** |
|---|---:|---:|---:|
| 0.05 Gaussian | 27.51 / 0.72 | 27.19 / 0.72 | **28.51 / 0.80** |
| 0.1 Speckle | 28.33 / 0.78 | 27.91 / 0.77 | **29.18 / 0.82** |

NRVSR also leads on 0.01 Gaussian (29.61 / 0.84) and 0.05 Speckle (29.60 / 0.84), outperforming the single-image baselines EDSR and ESRGAN as well as the VSR baselines.

<figure class="bz-figure">
  <img src="/images/papers/nrvsr-comparison-fig5.png" alt="Qualitative comparison under Gaussian noise" />
  <figcaption>Fig. 5. Qualitative comparison on REDS4 (clip015) with 0.05 Gaussian noise for 4× video super-resolution. Reproduced from Zhou et al., <em>ICIG 2021</em>, LNCS 12890, 353–365.</figcaption>
</figure>

## Citation

- Zhou, F., Lu, Z., Luo, H., Yang, C., &amp; **Liu, B.** (2021). *Noise Robust Video Super-Resolution Without Training on Noisy Data.* **International Conference on Image and Graphics (ICIG)**, LNCS 12890, 353–365. [https://doi.org/10.1007/978-3-030-87361-5_29](https://doi.org/10.1007/978-3-030-87361-5_29) — corresponding author

[Back to Projects](/projects/)
