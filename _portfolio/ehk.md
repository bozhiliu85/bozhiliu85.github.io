---
title: "EHK — hierarchical knowledge embedding for visual saliency"
excerpt: "Embedding local, global and semantic saliency knowledge to overcome scarce eye-tracking labels."
collection: portfolio
permalink: /projects/ehk/
track: paper
category: academic
sort_year: 2020
listed: true
role: "Author"
year: "2020"
icon: imaging
order: 7
---

# Visual Saliency via Embedding Hierarchical Knowledge in a Deep Neural Network

<div class="bz-meta">
  <span class="bz-tag bz-tag-paper">PAPER TRACK</span>
  <span class="bz-tag bz-tag-role">My role: Author</span>
  <span class="bz-tag bz-tag-neutral">IEEE TIP 29, 8490–8505</span>
</div>

## Research problem

Eye-tracking ground truth for visual saliency is expensive to collect, so training a large DNN from scratch overfits. Instead of generic pre-training from recognition tasks, this work embeds **task-specific hierarchical knowledge** from existing saliency models into the network, so that the limited eye-tracking labels only need to tune a small fraction of parameters.

## Key contributions

1. **Hierarchical knowledge embedding.** Three teacher models supply learning targets in sequence — a local model (ITTI), a global model (BMS), and a semantic model (DVA) — each used to fix the parameters of a corresponding sub-network before fine-tuning on eye-tracking data.
2. **Nested sub-networks preserve lower-level cues.** Earlier networks are nested inside later ones and their features are concatenated, so local and global saliency knowledge carries through into the semantic stage; individual predictions approach or exceed their teachers.
3. **Data-efficient parameter budget.** About **92.5% of network parameters** are fixed using generated saliency maps, leaving only ~7.5% to be tuned by scarce eye-tracking labels.
4. **Centre-prior weighting in the loss.** A Gaussian centre-prior weight map G emphasizes errors near the image centre, and the model generalizes across four public saliency databases **without database-specific fine-tuning**.

## Network architecture

<figure class="bz-figure">
  <img src="/images/papers/ehk-local-fig1.jpg" alt="Network architecture to learn knowledge from the local saliency model" />
  <figcaption>Fig. 1. Network architecture to learn knowledge from the local saliency model Tₗ (ITTI); the five orange convolution layers are fixed by the teacher's saliency maps. Reproduced from Zhou et al., <em>IEEE Transactions on Image Processing</em> 29, 2020.</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/papers/ehk-global-fig2.png" alt="Network architecture to learn knowledge from the global saliency model" />
  <figcaption>Fig. 2. Network architecture to learn knowledge from the global saliency model Tg (BMS), reusing the fixed local sub-network and adding four convolution layers. Reproduced from Zhou et al., <em>IEEE Transactions on Image Processing</em> 29, 2020.</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/papers/ehk-semantic-fig3.png" alt="Network architecture to learn knowledge from the semantic saliency model" />
  <figcaption>Fig. 3. Network architecture to learn knowledge from the semantic saliency model Ts (DVA), inheriting local and global kernels (orange, yellow) and fixing the red-dotted layers. Reproduced from Zhou et al., <em>IEEE Transactions on Image Processing</em> 29, 2020.</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/papers/ehk-architecture-fig4.png" alt="Overall network architecture for hierarchical knowledge embedding" />
  <figcaption>Fig. 4. Overall network architecture to predict visual saliency: local, global and semantic sub-networks are nested hierarchically, their features concatenated before the final layers, and the output supervised by both saliency and fixation maps. Reproduced from Zhou et al., <em>IEEE Transactions on Image Processing</em> 29, 2020.</figcaption>
</figure>

<figure class="bz-figure">
  <img src="/images/papers/ehk-weightmap-fig5.png" alt="Illustration of the centre-prior weight map G" />
  <figcaption>Fig. 5. Illustration of the centre-prior weight map G (160 × 120, μx = 77.63, μy = 57.17, σx = 40.94, σy = 24.90; range scaled to [0, 255] for display). Reproduced from Zhou et al., <em>IEEE Transactions on Image Processing</em> 29, 2020.</figcaption>
</figure>

## Selected results

Across four public saliency databases (PASCAL-S, MIT1003, DUT-OMRON, OSIE) and eight distribution- and location-based metrics (CC, EMD, KL, SIM, AUC-J, sAUC, NSS, IG), the model outperforms classical and state-of-the-art competitors **without database-specific fine-tuning**. The three individual predictions approach — and on some metrics exceed — their teacher models (ITTI, BMS, DVA), because lower-level knowledge is carried into the higher-level sub-networks. On OSIE, including the centre-prior weight map G in the loss improves sAUC from 0.78 to 0.81, CC from 0.78 to 0.79 and SIM from 0.64 to 0.66 (Table XI).

<figure class="bz-figure">
  <img src="/images/papers/ehk-visual-fig9.png" alt="Visual comparison of saliency prediction" />
  <figcaption>Fig. 9. Visual comparison between two teacher-model configurations on OSIE: (a) input, (b) ground truth, (c) default case (ITTI, BMS, DVA), (d) alternative case (SUN, HFT, DINet). Reproduced from Zhou et al., <em>IEEE Transactions on Image Processing</em> 29, 2020.</figcaption>
</figure>

## Citation

- Zhou, F., Yao, R., Liao, G., **Liu, B.**, &amp; Qiu, G. (2020). *Visual Saliency via Embedding Hierarchical Knowledge in a Deep Neural Network.* **IEEE Transactions on Image Processing**, 29, 8490–8505. [https://doi.org/10.1109/TIP.2020.3016464](https://doi.org/10.1109/TIP.2020.3016464)

[Back to Projects](/projects/)
