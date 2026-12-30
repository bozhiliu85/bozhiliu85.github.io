---
title: "CSI SiteEval — computing infrastructure site suitability evaluator"
excerpt: "A configuration-driven, policy-grounded demonstration model for evaluating computing-infrastructure site suitability."
collection: portfolio
permalink: /projects/csi-siteeval/
track: nda
category: industry
listed: true
sort_year: 2026
role: "Model design & engineering"
year: "2026"
icon: policy
order: 8
---

<div class="bz-meta">
  <span class="bz-tag bz-tag-nda">DEMO · CONFIDENTIAL</span>
  <span class="bz-tag bz-tag-role">My role: Model design &amp; engineering</span>
  <span class="bz-tag bz-tag-neutral">2026</span>
</div>

<div class="bz-nda-notice">
  <strong>Confidentiality &amp; demonstration notice.</strong> Due to classified information, all data used in this model are simulated. The real data belong to the government and are not disclosed. This model is presented for demonstration purposes only.
</div>

## Overview

CSI SiteEval is a configuration-driven evaluation model for assessing the suitability of computing-infrastructure and data-centre sites. It combines policy compliance gates with five-dimension scoring (water, power, network, land, business), a 10-year system-dynamics simulation and uncertainty analysis, so that site rankings respond transparently to changes in policy thresholds and workload profiles.

The evaluation enforces hard constraints before scoring, couples resource trade-offs inside the dynamic equations rather than treating them as independent criteria, and keeps indicators, weights and policy thresholds in JSON so scenario changes require no engine edits.

## Evaluation pipeline

<figure class="bz-figure">
  <img src="/images/csi-siteeval/evaluation_pipeline.svg" alt="Five-stage evaluation pipeline of CSI SiteEval" />
  <figcaption>Fig. 1. Evaluation pipeline: compliance gates, five-dimension scoring, TOPSIS/SMAA ranking, 10-year system dynamics and uncertainty analysis, driven by a single configuration layer. From the project's design documentation.</figcaption>
</figure>

## Interface (demonstration build)

The figures below show the English interface of the demonstration build. **All displayed names, scores, curves and financial figures are simulated or range-calibrated sample values**, not official statistics or assessment results.

<figure class="bz-figure">
  <img src="/images/csi-siteeval/dashboard_overview.png" alt="Overview view of the CSI SiteEval dashboard" />
  <figcaption>Fig. 2. Overview — composite score, five-dimension suitability radar, policy compliance gates, indicator contribution and key bottlenecks (simulated values).</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/csi-siteeval/dashboard_dynamics.png" alt="System dynamics view of the CSI SiteEval dashboard" />
  <figcaption>Fig. 3. System dynamics — causal loop diagram and 10-year compute supply, occupancy, power headroom and cash-flow evolution with explicit construction and approval delays (simulated values).</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/csi-siteeval/dashboard_sensitivity.png" alt="Sensitivity and uncertainty view of the CSI SiteEval dashboard" />
  <figcaption>Fig. 4. Sensitivity and uncertainty — Morris factor screening, Monte Carlo score distribution and grade probabilities under indicator perturbation (simulated values).</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/csi-siteeval/dashboard_config.png" alt="Configuration and extensibility view of the CSI SiteEval dashboard" />
  <figcaption>Fig. 5. Configuration and extensibility — dimension weights and policy knobs defined in JSON rather than engine code, with changes applied and re-evaluated from the interface.</figcaption>
</figure>

## Scope

No source code, real datasets, client names or numerical results are published here. All illustrated values are simulated and intended solely to demonstrate the evaluation framework; they are not official statistics, investment appraisals, or a substitute for statutory permits and reviews.

[Back to Projects](/projects/)
