---
title: "Medical imaging AI"
excerpt: "Ultrasound enhancement, CT segmentation and LLM-assisted report generation."
collection: portfolio
permalink: /projects/medical-imaging-ai/
track: nda
category: industry
sort_year: 2024
listed: false
role: "Research Lead"
year: "2024–2025"
icon: medical
order: 6
---

<div class="bz-meta">
  <span class="bz-tag bz-tag-nda">NDA TRACK</span>
  <span class="bz-tag bz-tag-role">My role: Research Lead</span>
  <span class="bz-tag bz-tag-neutral">2024–2025</span>
</div>

<div class="bz-nda-notice">
  <strong>NDA &amp; clinical-data notice.</strong> Patient data, clinical annotations, code and model weights are not published. This page describes the research conception and system architecture only.
</div>

## Context

At the National Supercomputing Center Tianjin (October 2024 – June 2025), medical imaging AI work was carried out with clinical collaborators who supplied medical expertise and annotations. Three related directions were initiated under a National Key R&D Programme project on computing- and data-driven biomedical and materials research.

## What I did

I led research conception and technical solution design, defined experimental protocols and quantitative evaluation criteria, and contributed directly to coding and validation, while a graduate intern and an LLM Ph.D. researcher undertook much of the programming under my guidance.

Three directions:

1. **Ultrasound image enhancement** — a CycleGAN-based approach guided by physician-annotated lesion regions so that enhancement preserves clinically relevant structures.
2. **Pulmonary embolism CT analysis** — a U-Net-based segmentation approach integrated with 3D reconstruction for visualisation and analysis.
3. **LLM-assisted medical imaging report generation** — system architecture integrating LLMs, retrieval-augmented generation (RAG) and image-processing techniques, with clinical partners defining data requirements and evaluation criteria.

## Outcome

Research directions, architectures and evaluation criteria were established and taken into implementation with clinical and LLM collaborators. Clinical datasets and performance figures are not public.

## Method in diagrams &amp; words

<div class="bz-flow" aria-label="Medical imaging AI architecture">
  <div class="bz-flow-step"><strong>Clinical input</strong><span>ultrasound / CT / reports</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>Structure-aware model</strong><span>lesion-guided CycleGAN · U-Net</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>3D &amp; RAG layer</strong><span>reconstruction · retrieval</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>Clinical evaluation</strong><span>physician criteria</span></div>
</div>

## Transferable method

In clinical AI, the evaluation criteria and the annotation protocol are part of the method, not an afterthought: involve physicians before designing the loss or the report-generation prompt, and keep the human-in-the-loop boundary explicit.

[Back to Projects](/projects/)
