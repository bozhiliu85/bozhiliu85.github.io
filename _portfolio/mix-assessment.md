---
title: "Mix-material uniformity assessment — industrial vision system"
excerpt: "Automatic, image-based assessment of particle and fibre mixing uniformity, reconstructed from the original connected-component + histogram method."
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
  <span class="bz-tag bz-tag-nda">DEMO · RECONSTRUCTION</span>
  <span class="bz-tag bz-tag-role">My role: Principal Investigator</span>
  <span class="bz-tag bz-tag-neutral">2020</span>
</div>

<div class="bz-nda-notice">
  <strong>Reconstruction &amp; demonstration notice.</strong> The original system, images and measurement data are no longer available. The method below was reconstructed from the original approach — image binarisation, connected-component analysis and histogram distribution — and re-implemented on simulated data. All images and values on this page are simulated and are shown for demonstration purposes only.
</div>

## Overview

Industrial vision project with Beijing University of Chemical Technology (Principal Investigator of this project component, 2020; funding allocated from a larger project). The premix combines two materials with different shapes — roughly spherical granules and long thin fibres — and its quality depends on how evenly the two are distributed. Manual visual inspection was subjective and slow, so the system assessed mixing uniformity automatically from microscope-style images of the premix surface.

The original method was classical image analysis rather than deep learning: binarise the image, label connected components, measure how component sizes and material content are distributed across the field, and read out separation, content and uniformity indicators in a desktop inspection tool operated beside the production line.

## Detection pipeline

<figure class="bz-figure">
  <img src="/images/mix-assess/pipeline.svg" alt="Five-stage pipeline of the mixing uniformity assessment method" />
  <figcaption>Fig. 1. Detection pipeline: flattening and binarisation, connected-component labelling, component classification, histogram distribution, and uniformity metrics with a quality verdict. Reconstructed from the original method.</figcaption>
</figure>

## Method reconstruction

1. **Flatten and binarise.** A global background estimate flattens the illumination; Otsu's threshold on the flattened grey image separates dark material from the light background. The two materials are then split chromatically — the dark non-orange mask carries fibres, the orange mask carries granules — so that shape classification never mixes the two.
2. **Connected components.** An 8-neighbour labelling turns each mask into individual objects. For every component the area, elongation, bounding-box fill and equivalent diameter are measured.
3. **Classify components.** Shape rules sort each object into single particle, merged particle clump, isolated fibre or merged fibre network. Agglomerates are flagged separately using a disc-shaped morphological opening: thin fibres disappear while compact dark clumps survive.
4. **Histogram distribution.** The equivalent-diameter histogram of compact components is the clumping signature: an even mix gives a narrow peak of single-granule sizes, while agglomeration adds a heavy tail of much larger components.
5. **Uniformity metrics.** Separation is the share of each material's area that stays outside merged components; content is the area coverage per material; overall uniformity is derived from the block-level coefficient of variation of material coverage over an 8 × 6 grid. Each image yields a readout, and batch averages drive the pass / re-mix verdict.

## Reconstructed demonstration

To verify the method is reproducible without the original materials, a simulator generates premix images with the same ingredients — orange granules, dark fibres, light background — at three controlled mixing levels (uniform, moderate clumping, agglomerated), with the same material dosage in every sample. The reconstructed pipeline then processes them exactly like the original system.

<figure class="bz-figure">
  <img src="/images/mix-assess/samples_masks.png" alt="Simulated premix images and their binarised material masks" />
  <figcaption>Fig. 2. Simulated input images (left) and binarised material masks (right) for a uniform mix and an agglomerated mix (simulated data).</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/mix-assess/components_classified.png" alt="Connected-component classification of the two simulated samples" />
  <figcaption>Fig. 3. Connected-component classification: single particles, merged particle clumps, isolated fibres, merged fibre networks, and agglomerates flagged by the disc-opening test (simulated data).</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/mix-assess/histogram_distribution.png" alt="Equivalent-diameter histograms for the uniform and agglomerated samples" />
  <figcaption>Fig. 4. Histogram distribution of compact components: the agglomerated mix adds the heavy tail that the original method used as its clumping signature (simulated data).</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/mix-assess/metrics_readout.png" alt="Extracted metrics across the three simulated mixing levels" />
  <figcaption>Fig. 5. Extracted metrics across the three mixing levels: uniformity and separation decrease with clumping while the agglomerate fraction rises, and the material content stays at the same dosage (simulated demonstration values).</figcaption>
</figure>

The reconstructed metrics separate the three levels exactly as the original system was designed to do: overall uniformity falls from 74% to 64% to 45%, particle separation from 91% to 67%, and the agglomerate fraction rises from 0% to 3.7%, while both materials hold a constant dosage — confirming the pipeline is faithful to the original connected-component + histogram approach.

## Scope

No original images, measurement data or source code are published here. The project context follows the CV entry (Beijing University of Chemical Technology, 2020); every figure and value on this page comes from the reconstruction simulation and serves only to demonstrate the method.

[Back to Projects](/projects/)
