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

## Research problem and approach

Deep saliency models fuse multi-level features from pre-trained backbones, but usually concatenate all channels indiscriminately. Channels describing scene distractors can therefore leak into the predicted saliency map, and channel attention alone only reweights them without removing them.

The **Feature Selection and Reweighting Module (FSRM)** builds a channel-importance descriptor with saliency-inspired global pooling (SIGP): a 2D Gaussian centre prior fitted to the SALICON average saliency map, combined with channel rarity measured by Otsu-thresholded activation counts. A single learnable transformation matrix then simultaneously **squeezes the channel count by half** and reshapes the importance descriptor, followed by channel-wise reweighting. Embedded in a hierarchical fusion network (EHK backbone), FSRM both highlights saliency-related channels and discards distractor channels, reducing parameter count as well.

## Architecture

<figure class="bz-figure">
  <img src="/images/papers/fsrm-module-fig2.png" alt="Architecture of the feature selection and reweighting module" />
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
