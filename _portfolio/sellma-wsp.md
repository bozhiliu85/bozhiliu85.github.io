---
title: "Weight editing for Swedish — a controlled experiment"
excerpt: "Does a targeted weight edit restore an existing ability or create a new one?"
collection: portfolio
permalink: /projects/sellma-wsp/
track: open
category: academic
sort_year: 2026
listed: true
role: "Author"
year: "2026"
icon: network
order: 2
---

<div class="bz-meta">
  <span class="bz-tag bz-tag-open">OPEN TRACK</span>
  <span class="bz-tag bz-tag-role">My role: Author of the study</span>
  <span class="bz-tag bz-tag-neutral">2026</span>
</div>

**Artifacts:** [Repository](https://github.com/bozhiliu85/sellma-wsp) · [Research note](https://github.com/bozhiliu85/sellma-wsp/blob/main/RESEARCH_NOTE.md) · [Report PDF](https://github.com/bozhiliu85/sellma-wsp/blob/main/REPORT.pdf) · [Results](https://github.com/bozhiliu85/sellma-wsp/blob/main/RESULTS.md)

## Context

In weight-space programming, a targeted edit can improve a model's output — but it is easy to confuse **restoring a capability the model already had** with **creating a capability it never learned**. The repository tests that distinction on synthetic Swedish language data, using a small CPU-only character-level transformer in NumPy (about 20 seconds per full 5-seed run, no model downloads).

## What I did

Designed the controlled comparison and built the reproducible experiment: a known "collapse" direction is injected into the weights, then compared against an oracle removal, a random edit and a feedback-based estimate, with a decoding-only control across 5 seeds.

## Outcome

The stated one-line result in the repository: a targeted edit restores Swedish accuracy from **0.50 back to 0.84** when the ability was present, but cannot lift a model that never learned Swedish above its own **0.16 ceiling** — editing behaves as a repair tool, not as a way to teach a language. Full metrics, configurations and example generations are in `results/`.

<p class="bz-footnote">This is a self-contained research note and report, not a peer-reviewed journal publication.</p>

## Transferable method

Separate "repair" from "teach" before attributing a gain to an intervention: include a condition where the capability was never present, and a decoding-only control. Small synthetic setups are often enough to make the logic falsifiable.

<div class="bz-flow" aria-label="Experiment flow">
  <div class="bz-flow-step"><strong>Build baseline</strong><span>synthetic Swedish / English</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>Inject collapse</strong><span>known weight direction</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>Compare edits</strong><span>oracle · random · feedback</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>Control &amp; measure</strong><span>5 seeds · decoding control</span></div>
</div>

[Back to Projects](/projects/)
