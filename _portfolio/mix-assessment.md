---
title: "Mix-material uniformity assessment — industrial vision system"
excerpt: "Automatic, image-based assessment of particle and fibre mixing uniformity, built on connected-component analysis and histogram distribution."
collection: portfolio
permalink: /projects/mix-assessment/
track: nda
category: industry
listed: true
sort_year: 2020
role: "Principal Investigator · Algorithm design & software"
year: "2020"
icon: policy
order: 9
---

<div class="bz-meta">
  <span class="bz-tag bz-tag-nda">INDUSTRY PROJECT</span>
  <span class="bz-tag bz-tag-role">My role: Principal Investigator</span>
  <span class="bz-tag bz-tag-neutral">2020</span>
</div>

<div class="bz-nda-notice">
  <strong>Materials notice.</strong> The system photographs, premix images and software screenshots below are <strong>original project materials</strong>. The source code was developed under an NDA and cannot be shared, so this page presents the algorithm as a demonstration: the pipeline is re-implemented from the original approach, verified directly on the original images (Fig. 7) and characterised on simulated data.
</div>

## Overview

Industrial vision project with Beijing University of Chemical Technology (Principal Investigator of this project component, 2020; funding allocated from a larger project). The premix combines two materials with different shapes — roughly spherical granules and long thin fibres — and its quality depends on how evenly the two are distributed. In the recorded recipe the white matrix is glass microspheres acting as the base material; the two assessed materials are the yellowish phenolic microspheres and the black carbon fibres. Manual visual inspection was subjective and slow, so the system assessed mixing uniformity automatically from microscope-style images of the premix surface.

The method was classical image analysis rather than deep learning: binarise the image, separate the two materials, and judge uniformity from how the material content is distributed across the field — a patch-level material histogram compared against the uniform distribution — reading out separation, content and uniformity indicators in a desktop inspection tool operated beside the production line.

## Detection pipeline

<figure class="bz-figure">
  <img src="/images/mix-assess/pipeline.svg" alt="Five-stage pipeline of the mixing uniformity assessment method" />
  <figcaption>Fig. 1. Detection pipeline: flattening and binarisation, connected-component labelling, component classification, histogram distribution, and uniformity metrics with a quality verdict. Reconstructed from the original method.</figcaption>
</figure>

## Original system

The inspection setup was a desktop vision station placed beside the production line, with a dedicated Chinese-language inspection interface.

<figure class="bz-figure">
  <img src="/images/mix-assess/orig_equipment.png" alt="On-site inspection station with the premix image on screen" />
  <figcaption>Fig. 2. On-site inspection station — camera-side premix imaging and the desktop assessment software (original project photograph).</figcaption>
</figure>

Two representative premix fields with the masks produced by the original system show the two situations the software had to distinguish: an evenly distributed mix and a mix containing a large dark agglomerate.

<figure class="bz-figure">
  <img src="/images/mix-assess/orig_pair_1.png" alt="Original premix image and the mask produced by the original system, sample 1" />
  <figcaption>Fig. 3. Sample 1 — evenly distributed granules and fibres; the original system's binarised mask on the right (original project images).</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/mix-assess/orig_pair_2.png" alt="Original premix image and the mask produced by the original system, sample 2 with agglomerate" />
  <figcaption>Fig. 4. Sample 2 — a large dark agglomerate dominates the field and appears as one connected mass in the mask (original project images).</figcaption>
</figure>

The interface reports, per material: separation degree, content share and uniformity for the current image together with batch averages, and raises a pass / re-mix verdict with configurable thresholds.

<figure class="bz-figure">
  <img src="/images/mix-assess/orig_software.png" alt="Chinese-language inspection software of the original system" />
  <figcaption>Fig. 5. Original inspection software — image browsing, binarisation, threshold configuration and the detection-result panel (original screenshot).</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/mix-assess/orig_readouts.png" alt="Per-image metric readouts of the original software" />
  <figcaption>Fig. 6. Per-image readouts — separation, content and uniformity values for the current image and the batch average (original screenshots).</figcaption>
</figure>

## The original method

The project's progress reports document the original algorithm in detail. Its core is a patch-level distribution test:

1. **Binarisation with a dual-threshold strategy.** Each image is converted to luminance and tiled into overlapping patches. Two thresholding strategies are combined: a global threshold runs first — with an early-exit rule — then an adaptive threshold. If any patch exceeds 45% material pixels, the image is immediately judged non-uniform; otherwise the adaptive threshold produces the final material masks. The 45% cut-off was deliberately calibrated: at 50%, a genuinely non-uniform sample would have scored better (lower divergence) than a uniform one.
2. **Uniformity as a distribution test.** The material fraction of each patch — its share of material pixels — is collected into a histogram. A perfectly uniform mix gives every patch the same amount of material, so the histogram collapses onto the uniform distribution; the KL divergence between the two serves as the uniformity score — the smaller the divergence, the more uniform the mix.
3. **Multi-material separation.** In the granule-and-fibre recipe, fibres are isolated by subtracting the granule binary mask from the combined material mask. In the fibre-free recipe, the two microsphere types (glass and phenolic) are separated on the saturation channel. With two granule sizes, large particles separate on the hue component and small ones on the saturation component.
4. **Shadows and capture protocol.** Uneven illumination casts dark regions that are not material; the assessment therefore used only the central region of each image as valid data, and the reports fixed the capture protocol — 10× magnification, 1600 × 1200 resolution, more even lighting — after earlier image batches had degraded.
5. **Verdicts.** With few labelled images available, scores were mapped to empirical levels — two classes ("uniform" / "non-uniform"), later four ("non-uniform", "fairly non-uniform", "fairly uniform", "uniform") — and the quantified score let users set their own acceptance threshold. The reports also asked for grouped validation images at every level, which shaped the validation workflow.

The same framework was designed for transfer: the reports describe parallel development for the second recipe and explicitly preserve the algorithm structure across material configurations.

## Method reconstruction

Because the source code is covered by an NDA and cannot be shared, the pipeline was re-implemented from the original approach — as documented in the progress reports above — and verified in two ways: directly on the original images above, and on controlled simulated data.

1. **Flatten and binarise.** A global background estimate flattens the illumination; Otsu's threshold on the flattened grey image separates dark material from the light background. The two materials are then split chromatically — the dark non-orange mask carries fibres, the orange mask carries granules — so that shape classification never mixes the two.
2. **Connected components.** An 8-neighbour labelling turns each mask into individual objects. For every component the area, elongation, bounding-box fill and equivalent diameter are measured.
3. **Classify components.** Shape rules sort each object into single particle, merged particle clump, isolated fibre or merged fibre network. Agglomerates are flagged separately using a disc-shaped morphological opening: thin fibres disappear while compact dark clumps survive.
4. **Histogram distribution.** The equivalent-diameter histogram of compact components is the clumping signature: an even mix gives a narrow peak of single-granule sizes, while agglomeration adds a heavy tail of much larger components.
5. **Uniformity metrics.** Separation is the share of each material's area that stays outside merged components; content is the area coverage per material; overall uniformity is derived from the block-level coefficient of variation of material coverage over an 8 × 6 grid — the same deviation-from-uniform principle as the original patch-histogram KL-divergence score.

Applied to the two original images, the reconstructed pipeline reproduces the original system's masks — including the agglomerate in sample 2, which it flags at 4.5% of the field — confirming the re-implementation is faithful to the original method.

<figure class="bz-figure">
  <img src="/images/mix-assess/orig_pipeline_check.png" alt="Reconstructed pipeline applied to the original images, compared with the original masks" />
  <figcaption>Fig. 7. Verification on the original images — the reconstructed pipeline's masks (right) closely reproduce the original system's masks (centre); thresholds were re-tuned to the small originals (original images, reconstructed processing).</figcaption>
</figure>

## Simulation study

To characterise the metrics quantitatively, a simulator generates premix images with the same ingredients at three controlled mixing levels (uniform, moderate clumping, agglomerated), with the same material dosage in every sample.

<figure class="bz-figure">
  <img src="/images/mix-assess/samples_masks.png" alt="Simulated premix images and their binarised material masks" />
  <figcaption>Fig. 8. Simulated input images (left) and binarised material masks (right) for a uniform mix and an agglomerated mix (simulated data).</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/mix-assess/components_classified.png" alt="Connected-component classification of the two simulated samples" />
  <figcaption>Fig. 9. Connected-component classification: single particles, merged particle clumps, isolated fibres, merged fibre networks, and agglomerates flagged by the disc-opening test (simulated data).</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/mix-assess/histogram_distribution.png" alt="Equivalent-diameter histograms for the uniform and agglomerated samples" />
  <figcaption>Fig. 10. Histogram distribution of compact components: the agglomerated mix adds the heavy tail that the original method used as its clumping signature (simulated data).</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/mix-assess/metrics_readout.png" alt="Extracted metrics across the three simulated mixing levels" />
  <figcaption>Fig. 11. Extracted metrics across the three mixing levels: uniformity and separation decrease with clumping while the agglomerate fraction rises, and the material content stays at the same dosage (simulated demonstration values).</figcaption>
</figure>

The reconstructed metrics separate the three levels exactly as the original system was designed to do: overall uniformity falls from 74% to 64% to 45%, particle separation from 91% to 67%, and the agglomerate fraction rises from 0% to 3.7%, while both materials hold a constant dosage.

## Scope

This page is a demonstration of the algorithm. The source code was developed under an NDA and is not shared; all simulated figures and values serve only to illustrate and verify the method.

[Back to Projects](/projects/)
