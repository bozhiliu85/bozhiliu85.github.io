---
title: "Illuminant classification for colour constancy"
excerpt: "My Ph.D. classification-based colour constancy method: cluster white-patch colours into illuminant classes, then classify a new image with a random forest."
collection: portfolio
permalink: /projects/illuminant-classification/
track: paper
category: academic
sort_year: 2016
listed: true
role: "Author"
year: "2015–2016"
icon: imaging
order: 10
---

# Illuminant classification for colour constancy

<div class="bz-meta">
  <span class="bz-tag bz-tag-paper">PAPER TRACK</span>
  <span class="bz-tag bz-tag-role">My role: Author — Ph.D. work, University of Nottingham</span>
  <span class="bz-tag bz-tag-neutral">MVA 2015 · IEEE VCIP 2016</span>
</div>

## Research problem

A digital camera measures reflected light: the RGB value recorded at each pixel is the product of the illuminant spectrum, the surface reflectance and the camera's spectral sensitivity. The same scene photographed under tungsten light and under daylight therefore produces different sensor values, yet human vision still perceives the same colours — the visual system discounts the illuminant. Machines must solve the same problem explicitly, and it is fundamentally ill-posed: many combinations of illuminant and surface reflectance produce identical RGB values, so the illuminant has to be estimated from a single image using statistical priors or learned regularities alone.

My Ph.D. thesis at Nottingham — *Colour Image Understanding: Colour Constancy* — attacked this problem with a **classification-based strategy**. Instead of regressing a continuous illuminant value directly, the problem is discretised: cluster the illuminants actually encountered in the data into classes, and classify a new image into one of them. The predicted class then carries the colour-correction transform, so estimation and correction are a single decision.

## Method

The pipeline runs in four steps: **(1)** extract the white-patch colour (*R*ᴡ, *G*ᴡ, *B*ᴡ) from training images — the RGB values of the most reflective neutral surface in the scene, a physically meaningful anchor; **(2)** cluster these white-patch colours in RGB space into illuminant classes — a data-driven discretisation of illuminant space; **(3)** for a new image, extract features and let a random forest predict which illuminant class it belongs to — each tree votes, and the majority vote is the predicted class, a robust choice for the small training sets available; **(4)** apply that class's colour-correction transform to render the image as if under a canonical illuminant.

<figure class="bz-figure">
  <img src="/images/research/colour-constancy-workflow.png" alt="Classification-based colour constancy workflow: white-patch colour clustering and random-forest illuminant classification" />
  <figcaption>Principle of the classification-based workflow: white-patch colours from training images are clustered into illuminant classes (bottom left), which define the class labels of the forest; for a testing image, extracted features are classified into an illuminant class, whose illuminant RGB drives the colour correction.</figcaption>
</figure>

## Publications

- **Illuminant classification based on random forest** (MVA 2015, poster) — casting illuminant estimation as classification over a sampled illuminant space: white-patch colours are clustered into illuminant classes and a random forest assigns a new image to one class.
- **A classification method for estimating the illuminant of an image** (IEEE VCIP 2016, oral) — extending the classification framework to continuous illuminant estimation. Received the **Best 10% Paper Award**.

## Later work

The estimate-then-correct structure carried through my later illuminant-estimation work: deep reinforcement learning for reliable patch selection (Image and Vision Computing 2019) and IGTN, end-to-end illuminant estimation via deep metric learning ([CVPR 2020](/projects/igtn/)). See the [Colour constancy research area](/research/#colour-constancy) for the full context.

[Back to Projects](/projects/)
