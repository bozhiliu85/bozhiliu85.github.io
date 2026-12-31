---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

{% include base_path %}

<p class="bz-intro">Four research areas, from the physics of image formation to clinical AI. Each area introduces the underlying scientific problem, summarises my own work, and links to the project pages with full case studies.</p>

## Colour constancy

A digital camera measures reflected light: the RGB value recorded at each pixel is the product of the illuminant spectrum, the surface reflectance and the camera's spectral sensitivity. The same shirt photographed indoors under tungsten light and outdoors under daylight therefore produces different sensor values, yet human vision still perceives the shirt as the same colour — the visual system discounts the illuminant. Machines must solve the same problem explicitly, and it is fundamentally ill-posed: many combinations of illuminant and surface reflectance produce identical RGB values, so the illuminant chromaticity has to be estimated from a single image using statistical priors or learned regularities alone.

Accurate illuminant estimation is the first step of colour-correct image pipelines — without it, white balance, colour transfer and cross-camera matching all inherit the bias.

<figure class="bz-figure">
  <img src="/images/research/colour-constancy-illuminants.jpg" alt="The same garden scene captured under bluish, yellowish, reddish and neutral illumination" />
  <figcaption>The same scene captured under bluish, yellowish, reddish and neutral illumination: a colour-constant observer perceives the same garden, while a camera records four different images — estimating the illuminant is what closes this gap (illustrative figure).</figcaption>
</figure>

The classification-based pipeline I developed in my Ph.D. work runs in four steps: **(1)** extract the white-patch colour (*R*ᴡ, *G*ᴡ, *B*ᴡ) from training images — the RGB values of the most reflective neutral surface in the scene; **(2)** cluster these white-patch colours in RGB space into illuminant classes; **(3)** for a new image, extract features and let a classifier — a random forest in my 2015 method — predict which illuminant class it belongs to; **(4)** apply that class's colour-correction transform to render the image as if under a canonical illuminant. Later work replaced the hand-crafted features and the classifier with deep networks trained end-to-end, but the estimate-then-correct structure stayed the same.

<figure class="bz-figure">
  <img src="/images/research/colour-constancy-workflow.png" alt="Classification-based colour constancy workflow: white-patch colour clustering and illuminant classification" />
  <figcaption>Principle of the classification-based colour constancy workflow from my Ph.D. work: white-patch colours from training images are clustered into illuminant classes (bottom left); for a testing image, extracted features are classified into an illuminant class, which drives the colour correction.</figcaption>
</figure>

### My work

This is where my research started: my Ph.D. thesis at Nottingham was *Colour Image Understanding: Colour Constancy*.

- **Illuminant classification based on random forest** (MVA 2015) — casting estimation as classification over a sampled illuminant space.
- **A classification method for estimating the illuminant of an image** (VCIP 2016) — extending classification to continuous estimation.
- **Deep reinforcement learning-based patch selection** (Image and Vision Computing 2019) — learning which image patches carry reliable illuminant cues.
- **IGTN: end-to-end illuminant estimation via deep metric learning** (CVPR 2020) — illuminant-consistent and discriminative features trained with a triplet loss.

<div class="bz-meta">
  <span class="bz-tag bz-tag-role">Project page: <a href="/projects/igtn/">IGTN — illuminant estimation via deep metric learning</a></span>
</div>

## High dynamic range (HDR) imaging

Real-world scenes span five or more orders of magnitude of luminance, from deep shadows to bright highlights, while cameras and displays capture and reproduce only a small window of that range. HDR imaging bridges this gap in three directions: recovering the camera response function so multiple exposures can be fused, reconstructing a full HDR image from limited inputs, and tone mapping — compressing the HDR result back into a displayable range without losing the percept of dynamic range. Each direction is a trade-off between faithfulness to the scene, computational cost and robustness to real capture conditions.

<figure class="bz-figure">
  <img src="/images/research/hdr-dynamic-range.png" alt="Dynamic range of real scenes versus human vision, cameras and displays" />
  <figcaption>Why HDR is needed: real scenes span about fourteen orders of magnitude of luminance, while consumer cameras capture roughly three and conventional displays reproduce two to three — HDR imaging works across capture, reconstruction and display to close this gap (illustrative figure).</figcaption>
</figure>

### My work

My HDR work covers the full chain from academic methods to industrial systems:

- **Camera response function recovery for HDR imaging** (2018) — an experimental technique for recovering the CRF that fusions rely on.
- **A brightness-adaptive kernel prediction network for inverse tone mapping** (Neurocomputing 2021) — expanding SDR content towards HDR displays.
- **RASSDL: region-adaptive self-supervised tone mapping** (Signal Processing: Image Communication 2022) — parameter-free HDR tone mapping with an adaptive content-based mixing weight and a VGG perceptual loss.
- **HDRfeat: feature-rich HDR reconstruction** (Pattern Recognition Letters 2024) — channel-then-spatial attention over multi-exposed inputs with lightweight residual blocks.
- **Industrial HDR systems** — HDR microscopy hardware and prototypes (PrecisIM, 2015–2017) and lightweight real-time HDR for smartphone photography on Ascend AI hardware (2020–2021); both under NDA and not listed as case studies.

<div class="bz-meta">
  <span class="bz-tag bz-tag-role">Project pages: <a href="/projects/hdrfeat/">HDRfeat</a> · <a href="/projects/rassdl/">RASSDL</a></span>
</div>

## Image quality assessment (IQA) and visual saliency

Quality is inherently subjective: the same image receives different scores from different observers, and "good quality" has no ground truth the way a correct label does. IQA therefore has to learn the relationship between image statistics and human judgement — and the judgement itself has to be collected first, through subjective experiments. The task is hardest for synthesized images such as super-resolved ones, whose artifacts are unlike the classical distortions IQA models were designed for. Visual saliency asks the complementary question: instead of how good an image looks, where do human observers actually look? Both tasks model human perception, and both are constrained by scarce, expensive human-labelled data.

<figure class="bz-figure">
  <img src="/images/research/iqa-saliency-overview.svg" alt="How image quality assessment and visual saliency are studied: subjective data, objective models and saliency prediction" />
  <figcaption>How the field approaches perception: human judgement is collected as the ground truth, objective models learn to predict it, and visual saliency predicts where observers look — all constrained by scarce human-labelled data.</figcaption>
</figure>

### My work

- **Direct application of CNN features to image quality assessment** (VCIP 2018) — how far generic deep features already carry perceptual information.
- **QADS &amp; SIS: visual quality assessment for super-resolved images** (IEEE TIP 2019) — a subjective database of 590 super-resolved images, and a quality metric built on structure–texture decomposition.
- **EHK: hierarchical knowledge embedding for visual saliency** (IEEE TIP 2020) — embedding local, global and semantic saliency knowledge into a network with 92.5% of parameters fixed, against scarce eye-tracking labels.
- **FSRM: feature selection and reweighting for visual saliency** (IEEE Signal Processing Letters 2021) — a lightweight saliency-aware module that selects and reweights channels in hierarchical fusion networks.

<div class="bz-meta">
  <span class="bz-tag bz-tag-role">Project pages: <a href="/projects/vqa/">QADS &amp; SIS</a> · <a href="/projects/ehk/">EHK</a> · <a href="/projects/fsrm/">FSRM</a></span>
</div>

## Medical imaging AI

Medical imaging turns physical measurements into diagnostic evidence, and deep learning now helps detect, segment and classify disease from that evidence. The scientific difficulty is less the network than the data: expert annotation is scarce and expensive, scanners and clinical centres shift the data distribution, and errors have clinical consequences — so annotation protocols, physician-in-the-loop evaluation and explicit human boundaries are part of the method itself, not afterthoughts. My medical imaging work spans histopathology, radiology and, most recently, industrial clinical AI systems.

<figure class="bz-figure">
  <img src="/images/research/medical-imaging-overview.svg" alt="Medical imaging AI directions across academic and industrial tracks" />
  <figcaption>Two tracks of medical imaging work: the academic collaboration at Nottingham on histopathology and cancer classification, and the industrial clinical AI system directions at the National Supercomputing Center Tianjin (2024–2025, NDA).</figcaption>
</figure>

### My work

**Academic collaboration, University of Nottingham (2019–2020):**

- **Look, investigate, and classify: deep hybrid attention for breast cancer classification** (ISBI 2019).
- **Attention by selection: a deep selective attention approach to breast cancer classification** (IEEE Transactions on Medical Imaging 2020) — selecting diagnostically relevant patches instead of dense attention.
- **Dual adaptive pyramid network for cross-stain histopathology image segmentation** (MICCAI 2019).
- **Marker-controlled superpixel nuclei segmentation and automatic counting on immunohistochemistry staining images** (Bioinformatics 2020).
- **Soft tissue removal in X-ray images by half window dark channel prior** (ICIP 2019).

**Industrial clinical AI, National Supercomputing Center Tianjin (2024–2025):** led research conception and solution design for ultrasound image enhancement (lesion-guided CycleGAN), pulmonary embolism CT segmentation with 3D reconstruction, and LLM-assisted imaging report generation with RAG. Clinical datasets and performance figures are not public.

<div class="bz-meta">
  <span class="bz-tag bz-tag-role">Project pages for this area will be added as materials become available.</span>
</div>

[Back to Home](/)
