---
title: "RASSDL — HDR tone mapping"
excerpt: "Region-adaptive self-supervised deep learning for parameter-free HDR tone mapping."
collection: portfolio
permalink: /projects/rassdl/
track: open
category: academic
sort_year: 2022
listed: true
role: "Corresponding author"
year: "2022"
icon: imaging
order: 1
---

# RASSDL: Tone mapping high dynamic range images based on region-adaptive self-supervised deep learning

<div class="bz-meta">
  <span class="bz-tag bz-tag-open">OPEN TRACK</span>
  <span class="bz-tag bz-tag-role">My role: Corresponding author</span>
  <span class="bz-tag bz-tag-neutral">Signal Processing: Image Communication 102 (2022) 116595</span>
</div>

## Research problem and approach

Tone mapping compresses HDR radiance maps into standard dynamic range images for display. Traditional operators need tedious per-image parameter tuning, while supervised deep methods lack paired HDR/SDR ground truth and typically learn from targets selected by an image-quality metric (TMQI) among existing tone-mapping results — a choice that can suppress local detail.

RASSDL trains a CNN on local image patches with a **self-supervising target generated from the input itself**. Linear mapping (LM) preserves relative contrast and naturalness but loses detail; histogram equalization mapping (HEM) reveals fine detail but tends to over-enhance. For each patch, the target is a combination of LM and HEM weighted by an adaptive parameter α estimated from the patch's information content (KL divergence between its histogram and a uniform distribution). A VGG perceptual loss replaces pixel-wise MSE, and a long skip connection with three ResBlocks (concatenation rather than addition) keeps the network fully convolutional — parameter-free and applicable to images of arbitrary size.

## Architecture

<figure class="bz-figure">
  <img src="/images/rassdl/architecture-fig5.jpg" alt="RASSDL tone mapping network architecture" />
  <figcaption>Fig. 5. Architecture of the tone mapping network: 8 convolution layers, 4 batch-normalisation layers, a long skip connection, and three ResBlocks with concatenation. Reproduced from Zhou et al., <em>Signal Processing: Image Communication</em> 102 (2022) 116595.</figcaption>
</figure>

## Selected results

Evaluated on HDR-Eye, Anyhere and Stanford-HDRI against 14 classical and state-of-the-art TMOs. Compared with the deep-learning baseline RanaTMO:

| Database | TMQI: RanaTMO → **Ours** | MOS: RanaTMO → **Ours** |
|---|---:|---:|
| HDR-Eye | 0.8917 → **0.9335** | 0.6792 → **0.8567** |
| Anyhere | 0.8762 → **0.9021** | 0.7875 → **0.8458** |
| Stanford-HDRI | 0.9142 → **0.9223** | 0.5750 → **0.8375** |

RASSDL ranks first in TMQI on HDR-Eye and Anyhere, first in MOS (30-subject pairwise comparison) on all three databases, and lowest BTMQI on HDR-Eye and Anyhere. The cost is **online self-supervised training** at test time: 58.83 s per 1920×1080 image with external-data pre-training, versus 181.81 s with standard initialisation and 0.97–6.51 s for most competing TMOs.

<figure class="bz-figure">
  <img src="/images/rassdl/visual-comparison-fig9.jpg" alt="Visual comparison of tone mapping results" />
  <figcaption>Fig. 9. Visual comparison on Scene 1 from the HDR-Eye database: (a)–(n) are 14 competing TMOs and (o) is RASSDL. Reproduced from Zhou et al., <em>Signal Processing: Image Communication</em> 102 (2022) 116595.</figcaption>
</figure>

## Code and citation

- **Code:** [github.com/bozhiliu85/RASSDL](https://github.com/bozhiliu85/RASSDL) (Python / PyTorch; data preprocessing, training and reproduction scripts)
- **Paper:** Zhou, F., Liao, G., Duan, J., **Liu, B.**, & Qiu, G. (2022). *Tone mapping high dynamic range images based on region-adaptive self-supervised deep learning.* **Signal Processing: Image Communication**, 102, 116595. [https://doi.org/10.1016/j.image.2021.116595](https://doi.org/10.1016/j.image.2021.116595) — corresponding author

[Back to Projects](/projects/)
