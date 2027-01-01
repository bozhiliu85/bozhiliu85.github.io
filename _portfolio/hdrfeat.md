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

## Research problem

Reconstructing an HDR image from multiple differently exposed LDR photographs is hard in dynamic scenes: moving objects are misaligned across exposures, which produces ghosting and blurring. Most deep methods devote their capacity to alignment and merging. HDRfeat shifts the parameter budget to **feature extraction**, showing that richer contextual features make the subsequent merging stage both simpler and more accurate.

## Key contributions

1. **Channel-wise hierarchical rich feature extraction.** Instead of a spatial/level-of-detail hierarchy that downsamples and risks alignment loss, the extractor expands channels within the same spatial scale, preserving fine motion cues from the short- and long-exposure inputs.
2. **Sequential residual attention blocks.** Two shared-weight blocks apply channel attention followed by spatial attention, injecting the medium-exposure reference features into the target exposures so that the network concentrates on regions with large motion.
3. **Lightweight dilated RFDB merger.** The cumbersome dilated residual dense blocks (DRDBs) are replaced by residual feature distillation blocks extended with 2-dilated convolutions, shallow residual blocks and enhanced spatial attention (ESA), capturing wider context at lower computational cost.
4. **End-to-end reconstruction without explicit registration or optical flow**, supported by ablation experiments on attention order and extractor depth and by state-of-the-art results on public benchmarks.

## Network architecture

<figure class="bz-figure">
  <img src="/images/hdrfeat/our_model_3d_1.svg" alt="HDRfeat overall network architecture" />
  <figcaption>Fig. 2. Proposed network architecture: channel-wise hierarchical rich feature extraction with sequential attention blocks, followed by HDR reconstruction via residual feature distillation. Reproduced from Zhu et al., <em>Pattern Recognition Letters</em> 184 (2024) 148–154.</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/hdrfeat/AttentionResidual.svg" alt="Residual attention module bringing reference features into target features" />
  <figcaption>Fig. 3. Residual attention module: attention from the medium-exposed reference features is brought into the short- or long-exposed target features. Reproduced from Zhu et al., <em>Pattern Recognition Letters</em> 184 (2024) 148–154.</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/hdrfeat/attention-detail-fig4.png" alt="Details of channel attention and spatial attention" />
  <figcaption>Fig. 4. Spatial attention pools location-wise average/max features and gates a 7 × 7 convolution with sigmoid; channel attention pools feature-layer-wise average/max features through shared-weight MLPs (64–4–64). Reproduced from Zhu et al., <em>Pattern Recognition Letters</em> 184 (2024) 148–154.</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/hdrfeat/ablation-fig5.svg" alt="Feature-extractor architectures compared in the ablation study" />
  <figcaption>Architectures compared in the ablation study of the feature extraction network, with varying depths and with/without attention modules. Reproduced from Zhu et al., <em>Pattern Recognition Letters</em> 184 (2024) 148–154 (arXiv Fig. 5 / published Fig. 8).</figcaption>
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
  <figcaption>Visual comparison on the Kalantari test set. Arrows highlight ghosting and boundary artifacts; HDRfeat preserves the occluded car-door region with minimal artifacts. Reproduced from Zhu et al., <em>Pattern Recognition Letters</em> 184 (2024) 148–154.</figcaption>
</figure>

## Code and citation

- **Code:** [github.com/CAiM-lab/HDRfeat](https://github.com/CAiM-lab/HDRfeat) (MIT; includes pretrained model and reconstructed results)
- **Paper:** Zhu, L., Zhou, F., **Liu, B.**, &amp; Goksel, O. (2024). *HDRfeat: A feature-rich network for high dynamic range image reconstruction.* **Pattern Recognition Letters**, 184, 148–154. [https://doi.org/10.1016/j.patrec.2024.06.019](https://doi.org/10.1016/j.patrec.2024.06.019) — **corresponding author**
- **Supervision:** First author Zhu Lingkai was a graduate student at Uppsala University, jointly supervised with Prof. Orcun Goksel.

[Back to Projects](/projects/)
