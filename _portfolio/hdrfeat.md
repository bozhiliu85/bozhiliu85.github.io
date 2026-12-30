---
title: "HDRfeat — feature-rich HDR reconstruction"
excerpt: "A feature-rich network for high dynamic range image reconstruction from multi-exposed LDR images."
collection: portfolio
permalink: /projects/hdrfeat/
track: open
category: academic
sort_year: 2024
listed: true
role: "Corresponding author"
year: "2024"
icon: imaging
order: 3
---

# HDRfeat: A feature-rich network for high dynamic range image reconstruction

<div class="bz-meta">
  <span class="bz-tag bz-tag-open">OPEN TRACK</span>
  <span class="bz-tag bz-tag-role">My role: Corresponding author</span>
  <span class="bz-tag bz-tag-neutral">Pattern Recognition Letters 184 (2024) 148–154</span>
</div>

## Research problem and approach

Reconstructing an HDR image from multiple differently exposed LDR photographs is hard in dynamic scenes: moving objects are misaligned across exposures, which produces ghosting and blur. Existing deep methods devote most of their capacity to alignment and merging. HDRfeat instead shifts the parameter budget to **feature extraction**: a channel-wise hierarchical extractor expands channels at the same spatial scale (avoiding alignment loss from downsampling), a sequential residual attention block injects the medium-exposure reference into short and long exposures (channel attention then spatial attention), and a lightweight dilated residual feature distillation (RFDB) head reconstructs the HDR image.

## Architecture

<figure class="bz-figure">
  <img src="/images/hdrfeat/our_model_3d_1.svg" alt="HDRfeat network architecture" />
  <figcaption>Fig. 2. Proposed network architecture: channel-wise hierarchical rich feature extraction with sequential attention blocks, followed by residual feature distillation for HDR reconstruction. Reproduced from Zhu et al., <em>Pattern Recognition Letters</em> 184 (2024) 148–154.</figcaption>
</figure>

## Selected results

On the Kalantari test set (15 scenes), HDRfeat achieves the best reported score on all five image-quality metrics while running end-to-end without an explicit registration or optical-flow stage.

| Method | PSNR-T ↑ | PSNR-L ↑ | SSIM-T ↑ | SSIM-L ↑ | HDR-VDP-2 ↑ |
|---|---:|---:|---:|---:|---:|
| Previous best (Niu et al., 2021) | 43.92 | 41.57 | 0.9925 | 0.9898 | 65.81 |
| **HDRfeat (ours)** | **44.11** | **41.79** | **0.9931** | **0.9912** | **66.74** |

Average inference: **51.67 ms**, **1,664.91k parameters**. Ablation: depth 3 with sequential (channel → spatial) attention wins 4 of 5 metrics and outperforms the parallel attention variant (PSNR-T 44.11 vs 43.86).

<figure class="bz-figure">
  <img src="/images/hdrfeat/comparison2.png" alt="Visual comparison on dynamic scenes" />
  <figcaption>Fig. 6. Visual comparison on the Kalantari test set. Arrows highlight ghosting and boundary artifacts; HDRfeat preserves the occluded car-door region with minimal artifacts. Reproduced from Zhu et al., <em>Pattern Recognition Letters</em> 184 (2024) 148–154.</figcaption>
</figure>

## Code and citation

- **Code:** [github.com/CAiM-lab/HDRfeat](https://github.com/CAiM-lab/HDRfeat) (MIT; includes pretrained model and reconstructed results)
- **Paper:** Zhu, L., Zhou, F., **Liu, B.**, &amp; Goksel, O. (2024). *HDRfeat: A feature-rich network for high dynamic range image reconstruction.* **Pattern Recognition Letters**, 184, 148–154. [https://doi.org/10.1016/j.patrec.2024.06.019](https://doi.org/10.1016/j.patrec.2024.06.019) — **corresponding author**

[Back to Projects](/projects/)
