---
title: "Smartphone HDR enhancement"
excerpt: "Lightweight architecture design for real-time HDR photography on Ascend AI hardware."
collection: portfolio
permalink: /projects/huawei-hdr/
track: nda
category: industry
sort_year: 2020
listed: false
role: "Project Lead"
year: "2020–2021"
icon: camera
order: 4
---

<div class="bz-meta">
  <span class="bz-tag bz-tag-nda">NDA TRACK</span>
  <span class="bz-tag bz-tag-role">My role: Project Lead</span>
  <span class="bz-tag bz-tag-neutral">2020–2021</span>
</div>

<div class="bz-nda-notice">
  <strong>NDA notice.</strong> Source code, model weights and evaluation data are confidential and not published. This page describes only the problem, the public-facing method and my role.
</div>

## Context

Real-time HDR enhancement on a smartphone camera has tight latency, memory and power constraints, while still needing to preserve highlights and shadow detail. The work was an industrial collaboration with Huawei Technologies Co., Ltd. (2020–2021), with deployment targeted at first-generation Ascend AI hardware.

## What I did

As **Project Lead**, I led requirements analysis, technical solution design, team coordination and delivery, and proposed a lightweight network architecture with a **three-stage downsampling / upsampling** structure. Postgraduate students carried out programming and model implementation under my guidance; the code is not claimed as my personal implementation.

## Outcome

A real-time HDR exposure approach based on U-Net-style networks was deployed on first-generation Ascend AI chips. Detailed benchmarks and implementation files remain under NDA. An open PyTorch re-implementation of the algorithmic core, built afterwards on public data, is available separately: [PLISR-Net](/projects/plisrnet/).

## Method in diagrams &amp; words

<div class="bz-flow" aria-label="Smartphone HDR method flow">
  <div class="bz-flow-step"><strong>Multi-exposure input</strong><span>phone camera burst</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>3-stage downsampling</strong><span>lightweight feature extraction</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>3-stage upsampling</strong><span>U-Net-style reconstruction</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>On-device output</strong><span>Ascend AI deployment</span></div>
</div>

## Transferable method

For edge deployment, design the architecture around the hardware budget first (stages, parameters, memory traffic), then validate visual quality — rather than compressing a large model after the fact.

[Back to Projects](/projects/)
