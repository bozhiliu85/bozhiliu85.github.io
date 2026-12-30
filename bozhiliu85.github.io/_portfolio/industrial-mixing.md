---
title: "Industrial material-mixing uniformity assessment"
excerpt: "An image-based computer vision method for quantifying mixing uniformity."
collection: portfolio
permalink: /projects/industrial-mixing/
track: nda
category: industry
sort_year: 2020
listed: false
role: "Project Lead & PI"
year: "2020"
icon: lab
order: 5
---

<div class="bz-meta">
  <span class="bz-tag bz-tag-nda">NDA TRACK</span>
  <span class="bz-tag bz-tag-role">My role: Project Lead &amp; PI</span>
  <span class="bz-tag bz-tag-neutral">2020</span>
</div>

<div class="bz-nda-notice">
  <strong>NDA notice.</strong> Industrial images, system code and client-specific thresholds are confidential. The page shows the analysis logic only.
</div>

## Context

In chemical and materials production, mixing uniformity is often judged by sampling or subjective inspection. A collaboration with Beijing University of Chemical Technology (2020) asked whether a camera image could give a repeatable, quantitative measure instead.

## What I did

As **Project Lead and designated PI** for this project component, I proposed an image-analysis approach combining **connected-component analysis** with **histogram-distribution analysis**, and led requirements analysis, technical solution design, team coordination and delivery. Postgraduate students implemented the system; I do not claim the implementation as personal coding.

## Outcome

A quantitative image-based assessment method for material-mixing uniformity, delivered within the project scope. Client data and system code are not public.

## Method in diagrams &amp; words

<div class="bz-flow" aria-label="Mixing uniformity method flow">
  <div class="bz-flow-step"><strong>Image acquisition</strong><span>controlled surface capture</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>Connected components</strong><span>separate unmixed regions</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>Histogram analysis</strong><span>distribution of region sizes</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>Uniformity score</strong><span>quantitative report</span></div>
</div>

## Transferable method

When visual quality must become a number, separate *finding the anomalous regions* (connected components) from *measuring how they are distributed* (histogram statistics). That split makes the score interpretable to non-vision stakeholders.

[Back to Projects](/projects/)
