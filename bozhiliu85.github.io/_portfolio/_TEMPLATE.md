<!--
  PROJECT PAGE TEMPLATE — how to add a new project to https://bozhiliu85.github.io/projects/

  1. Copy this file to _portfolio/<your-slug>.md (no leading underscore).
  2. Fill in the front matter below. /projects/ lists projects in two sections,
     Academic above and Industry below, each newest-first by `sort_year`.
  3. Only entries with `listed: true` appear in the directory. Set `listed: true`
     once the project has verifiable public material (paper DOI, public code or
     paper figures), or a cleared demonstration description with an explicit
     confidentiality / simulated-data notice (e.g. `csi-siteeval.md`); otherwise
     keep `listed: false` so it does not appear yet.
  4. Do NOT edit _pages/projects.html when adding a project.

  Front matter fields:
    title     : directory entry title and page heading
    excerpt   : one-line project summary (also used as page excerpt)
    collection: portfolio                       (always)
    permalink : /projects/<your-slug>/          (must match the filename slug)
    category  : academic | industry             (section on /projects/)
    listed    : true | false                    (show in /projects/ only when true)
    sort_year : integer start year, e.g. 2026   (section sorts newest first)
    track     : open | paper | nda              (evidence metadata inside the project page)
    role      : short role label, e.g. "Project Lead", "Corresponding author"
    year      : e.g. "2026" or "2024–2025"
    order     : optional legacy field
    icon      : optional legacy field (directory entries do not display icons)

  Legacy icon names are defined in _includes/bz-icon.html.
  For NDA pages: keep the NDA notice, never publish code, client data or confidential figures,
  and describe the method with a four-step .bz-flow diagram. If the data are simulated,
  state explicitly that all data are simulated, the real data belong to the government /
  client, and the model is for demonstration purposes only.
-->

---
title: "PROJECT TITLE"
excerpt: "One sentence describing the problem and approach."
collection: portfolio
permalink: /projects/your-slug/
category: academic
listed: true
sort_year: 2026
track: open
role: "Your role"
year: "2026"
icon: imaging
order: 9
---

<div class="bz-meta">
  <span class="bz-tag bz-tag-open">OPEN TRACK</span>
  <span class="bz-tag bz-tag-role">My role: ...</span>
  <span class="bz-tag bz-tag-neutral">2026</span>
</div>

<!-- For NDA pages, replace the first tag with bz-tag-nda and add:
<div class="bz-nda-notice"><strong>NDA notice.</strong> Source code, data and client-specific details are confidential and not published.</div>
-->

**Artifacts:** [Code](https://github.com/bozhiliu85/...) · [Paper / Report](...)

## Context

What problem or constraint motivated the work, in one or two sentences.

## What I did

Concrete technical actions and decisions, with clear attribution of what collaborators did.

## Outcome

Verifiable outputs: repository, paper, patent, deployment, or documented review result. Do not invent numbers.

## Transferable method

One or two reusable steps someone else could apply to a similar problem.

<!-- Optional four-step method diagram (recommended for NDA projects):
<div class="bz-flow" aria-label="Method flow">
  <div class="bz-flow-step"><strong>Step 1</strong><span>short note</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>Step 2</strong><span>short note</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>Step 3</strong><span>short note</span></div>
  <div class="bz-flow-arrow">&rarr;</div>
  <div class="bz-flow-step"><strong>Step 4</strong><span>short note</span></div>
</div>
-->

[Back to Projects](/projects/)
