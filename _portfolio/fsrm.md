---
title: "FSRM — feature selection and reweighting for visual saliency"
excerpt: "A lightweight saliency-aware module that selects and reweights feature channels in hierarchical fusion networks."
collection: portfolio
permalink: /projects/fsrm/
track: paper
category: academic
sort_year: 2021
listed: true
role: "Corresponding author"
year: "2021"
icon: imaging
order: 8
---

# Visual Saliency via Selecting and Reweighting Features in Hierarchical Fusion Network

<div class="bz-meta">
  <span class="bz-tag bz-tag-paper">PAPER TRACK</span>
  <span class="bz-tag bz-tag-role">My role: Corresponding author</span>
  <span class="bz-tag bz-tag-neutral">IEEE Signal Processing Letters 28, 1749–1753</span>
</div>

## Research problem

Deep saliency models fuse multi-level features from pre-trained backbones, but usually concatenate all channels indiscriminately. Channels describing scene distractors can therefore leak into the predicted saliency map, and channel attention alone only reweights them without removing them. FSRM addresses feature selection and reweighting together rather than treating saliency prediction as pure feature extraction.

## Key contributions

1. **Saliency knowledge in channel selection.** The saliency-inspired global pooling (SIGP) descriptor combines a 2D Gaussian centre prior fitted to the SALICON average saliency map with channel rarity measured by Otsu-thresholded activation counts, identifying which channels are truly saliency-related.
2. **Select-and-reweight in one lightweight module.** A single learnable transformation matrix simultaneously squeezes the channel count by half and reshapes the importance descriptor, followed by channel-wise reweighting — thus discarding distractor channels instead of merely attenuating them.
3. **General and plug-in.** FSRM fits directly into hierarchical fusion architectures and reduces parameters; ablations show it outperforms SENet, CBAM and ECA and transfers to multiple backbones (EHK, MLNet, DVA).

## Network architecture

<figure class="bz-figure">
  <img src="/images/papers/fsrm-architecture-fig1.jpg" alt="Single-stream, hierarchical-fusion and FSRM-equipped architectures" />
  <figcaption>Fig. 1. Architectures of deep saliency prediction models: (a) single-stream, (b) hierarchical fusion, and (c) the proposed architecture performing adaptive feature selection and reweighting within hierarchical fusion. Reproduced from Zhou, Chen &amp; Liu, <em>IEEE Signal Processing Letters</em> 28, 2021.</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/papers/fsrm-module-fig2.jpg" alt="Architecture of the feature selection and reweighting module" />
  <figcaption>Fig. 2. Architecture of FSRM: the transformation matrix Wᵢ is shared to squeeze both the feature Fᵢ and its importance descriptor vᵢ. Reproduced from Zhou, Chen &amp; Liu, <em>IEEE Signal Processing Letters</em> 28, 2021.</figcaption>
</figure>

## Selected results

On PASCAL-S and MIT1003, the FSRM-equipped hierarchical fusion network achieves the best performance among ITTI, MLNet, SAM, DVA, MxSalNet, GazeGan and EHK across sAUC, CC, NSS, EMD and SIM. Two ablations on DUT-OMRON show that FSRM outperforms SENet, CBAM and ECA as a replacement module, and that adding FSRM also improves other hierarchical fusion backbones (MLNet and DVA), confirming its generality.

<figure class="bz-figure">
  <img src="/images/papers/fsrm-comparison-fig3.png" alt="Visual comparison of saliency models" />
  <figcaption>Fig. 3. Visual comparisons of different saliency models on a simple scene (PASCAL-S, top) and a complex scene (MIT1003, bottom). Reproduced from Zhou, Chen &amp; Liu, <em>IEEE Signal Processing Letters</em> 28, 2021.</figcaption>
</figure>

## Citation

- Zhou, F., Chen, J., &amp; **Liu, B.** (2021). *Visual Saliency via Selecting and Reweighting Features in Hierarchical Fusion Network.* **IEEE Signal Processing Letters**, 28, 1749–1753. [https://doi.org/10.1109/LSP.2021.3104757](https://doi.org/10.1109/LSP.2021.3104757) — corresponding author

[Back to Projects](/projects/)
