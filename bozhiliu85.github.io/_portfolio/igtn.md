---
title: "IGTN — illuminant estimation via deep metric learning"
excerpt: "End-to-end colour constancy through illuminant-consistent and discriminative features."
collection: portfolio
permalink: /projects/igtn/
track: paper
category: academic
sort_year: 2020
listed: true
role: "Author"
year: "2020"
icon: imaging
order: 5
---

# End-to-End Illuminant Estimation based on Deep Metric Learning

<div class="bz-meta">
  <span class="bz-tag bz-tag-paper">PAPER TRACK</span>
  <span class="bz-tag bz-tag-role">My role: Author</span>
  <span class="bz-tag bz-tag-neutral">CVPR 2020, 3616–3625</span>
</div>

## Research problem and approach

Under a single illuminant, any patch of a scene should yield the same illuminant estimate. Direct CNN regression from image content violates this: different scene contents lead to different predictions. IGTN reframes colour constancy as **deep metric learning** — first embed images into an illuminant-consistent and discriminative feature (ICDF) space, then estimate the illuminant value from that embedding.

A Deep Illuminant Network (DIN) combines AlexNet semantic features (up to FC6) with a **learnable colour histogram** whose bin centres and widths are trained end-to-end, pooled at three spatial pyramid scales. Three weight-sharing DINs form a triplet network trained with illuminant-guided triplet loss and angular loss: images under the same or similar illuminant are pulled together regardless of scene content, while images under different illuminants are pushed apart. Feature grouping and illuminant estimation are trained jointly, with no separate illuminant-clustering step.

## Architecture

<figure class="bz-figure">
  <img src="/images/papers/igtn-architecture-fig1.png" alt="Illuminant-Guided Triplet Network architecture" />
  <figcaption>Fig. 1. Architecture of the Illuminant-Guided Triplet Network (IGTN): three weight-sharing Deep Illuminant Networks map inputs into the ICDF space, from which the illuminant is estimated. Reproduced from Xu et al., <em>CVPR 2020</em>, 3616–3625.</figcaption>
</figure>

## Selected results

Mean / median angular error (degrees, lower is better) on the two standard colour-constancy benchmarks:

| Dataset | Best prior method | **IGTN (ours)** |
|---|---:|---:|
| Color Checker | 1.61 / 0.86 (FFCC-2ch+S+M) | **1.58 / 0.92** |
| NUS 8-Camera | 1.99 / 1.31 (FFCC-4 channels) | **1.85 / 1.24** |

On Color Checker, worst-25% error drops to 3.70° (prior best 3.78°); on NUS, best-25% error is 0.36°. On a high-dynamic-range dataset with four exposures per scene, IGTN yields the lowest average variance of estimated chromaticity across exposure settings (σ̄r = 2.62×10⁻⁴, σ̄g = 2.27×10⁻⁵), showing content- and exposure-insensitive estimation.

<figure class="bz-figure">
  <img src="/images/papers/igtn-eta-fig2.png" alt="Mean angular error versus illuminant-difference threshold" />
  <figcaption>Fig. 2. Mean angular error on the two datasets as a function of the illuminant-difference threshold η used to construct triplet inputs; best performance at η = 3. Reproduced from Xu et al., <em>CVPR 2020</em>, 3616–3625.</figcaption>
</figure>

## Citation

- Xu, B., Liu, J., Hou, X., **Liu, B.**, &amp; Qiu, G. (2020). *End-to-End Illuminant Estimation Based on Deep Metric Learning.* **Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)**, 3616–3625. [https://doi.org/10.1109/CVPR42600.2020.00367](https://doi.org/10.1109/CVPR42600.2020.00367)

[Back to Projects](/projects/)
