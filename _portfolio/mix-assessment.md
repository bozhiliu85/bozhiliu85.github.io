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
  <strong>Materials notice.</strong> The system photographs, premix images and software screenshots below are <strong>original project materials</strong> — the project itself is not confidential. The original measurement data and source code are no longer available, so the method is additionally re-implemented and demonstrated on simulated data; the reconstructed pipeline is also verified directly on the original images (Fig. 7).
</div>

## Overview

Industrial vision project with Beijing University of Chemical Technology (Principal Investigator of this project component, 2020; funding allocated from a larger project). The premix combines two materials with different shapes — roughly spherical granules and long thin fibres — and its quality depends on how evenly the two are distributed. Manual visual inspection was subjective and slow, so the system assessed mixing uniformity automatically from microscope-style images of the premix surface.

The method was classical image analysis rather than deep learning: binarise the image, label connected components, measure how component sizes and material content are distributed across the field, and read out separation, content and uniformity indicators in a desktop inspection tool operated beside the production line.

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

## Method reconstruction

Because the original data and code are no longer available, the pipeline was re-implemented from the original approach and verified in two ways: directly on the original images above, and on controlled simulated data.

1. **Flatten and binarise.** A global background estimate flattens the illumination; Otsu's threshold on the flattened grey image separates dark material from the light background. The two materials are then split chromatically — the dark non-orange mask carries fibres, the orange mask carries granules — so that shape classification never mixes the two.
2. **Connected components.** An 8-neighbour labelling turns each mask into individual objects. For every component the area, elongation, bounding-box fill and equivalent diameter are measured.
3. **Classify components.** Shape rules sort each object into single particle, merged particle clump, isolated fibre or merged fibre network. Agglomerates are flagged separately using a disc-shaped morphological opening: thin fibres disappear while compact dark clumps survive.
4. **Histogram distribution.** The equivalent-diameter histogram of compact components is the clumping signature: an even mix gives a narrow peak of single-granule sizes, while agglomeration adds a heavy tail of much larger components.
5. **Uniformity metrics.** Separation is the share of each material's area that stays outside merged components; content is the area coverage per material; overall uniformity is derived from the block-level coefficient of variation of material coverage over an 8 × 6 grid.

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

The project itself is not confidential; the original photographs, premix images and software screenshots above come from the project's own material. No measurement dataset or source code is published here, and all simulated figures and values serve only to demonstrate and verify the method.

[Back to Projects](/projects/)
