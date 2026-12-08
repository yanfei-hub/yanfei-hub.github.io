---
layout: single
title: "Research"
permalink: /research/
author_profile: true
---

I develop methods for studying treatment decisions that recur over the course of illness. One example is the choice between restarting an immune checkpoint inhibitor and beginning another systemic therapy. At that visit, the reason for stopping the earlier course, the patient's functional status, and recovery from toxicity all matter. Some of this information may appear only in notes. I am studying how to recover it from the record as it stood before the next treatment began.

This problem brings together three parts of my research. Multimodal deep learning helps characterize the patient at the decision point. Target trial emulation defines who faced the choice, which strategies to compare, and when follow-up begins. Policy learning asks whether the preferred strategy might change with the patient's history. Across all three, I examine where patients with comparable histories actually received different treatments. That distinction matters when deciding how much weight to give a model's estimate for the patient in front of us.

## Featured research directions

### Target Trial Emulation with EHR

<img src="/images/research/target-trial-ehr.png" alt="Target Trial Emulation with EHR" width="760">

**Reconstructing clinically meaningful treatment comparisons from routine clinical records.**

This work develops operational target trial frameworks for electronic health records, with emphasis on:

- treatment action reconstruction from routine EHR data
- decision-time aligned treatment evaluation
- support-aware restriction before comparing strategies
- clinically interpretable longitudinal treatment contrasts

[Paper](https://www.nature.com/articles/s41746-026-02563-z) | [Code](https://github.com/yanfei-hub/EHR-Target-Trail-Emulation)

---

### Longitudinal Treatment Strategies in Routine Care

<img src="/images/research/longitudinal-treatment-strategies.png" alt="Longitudinal treatment strategies" width="760">

**Defining treatment histories that better reflect how chronic care actually evolves over time.**

This line of work studies longitudinal treatment strategies such as:

- add-on versus monotherapy strategies
- early versus delayed treatment intensification
- treatment persistence, gaps, restarts, and switching
- sustained exposure and lag-aware treatment effects

These projects aim to define treatment histories and comparisons that remain clinically meaningful when medication use changes over time.

---

### Interpretable Disease Progression and Decision-Oriented Modeling

<img src="/images/research/disease-progression-modeling.png" alt="Disease progression modeling" width="760">

**Building longitudinal models that support interpretation, uncertainty awareness, and decision relevance.**

This work includes:

- interpretable disease trajectory modeling
- uncertainty-aware longitudinal prediction
- decision-facing representations of evolving patient state
- connections between predictive structure and causal questions

Application areas include Alzheimer’s disease and neurodegeneration, cancer outcomes and treatment safety, cardiovascular adverse events, chronic disease progression, and drug repurposing using longitudinal clinical data.
