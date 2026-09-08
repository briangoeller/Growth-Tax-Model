# Growth-Tax-Model

> A multiplier-based framework for federal tax policy.

This repository hosts the artifacts for **Growth-Indexed Taxation: A Multiplier-Based Framework for Federal Tax Policy** — a working paper proposing that federal income tax rates be indexed to an industry's measured economic output multiplier rather than to the absolute magnitude of income earned.

The narrative entry point lives at **[briangoeller.github.io/Buildaburger](https://briangoeller.github.io/Buildaburger/)** under the *Growth-Indexed Taxation* burger. This repo holds the documents the burger page links to.

https://doi.org/10.5281/zenodo.22663368
---

## The framework, in one paragraph

The U.S. federal tax code optimizes for income magnitude and is allocation-blind. A dollar earned in semiconductor manufacturing is taxed identically to a dollar earned in high-frequency arbitrage. **Growth-Indexed Taxation (GITS)** flips the organizing variable: industries are sorted into five tiers indexed to their BEA Type II output multipliers, with operational rates rising from Tier 1 (highest-multiplier, productive) to Tier 5 (lowest-multiplier, speculative). A separate passive-income schedule is anchored to the Tier 3 *fulcrum* (29%) and applied as the midpoint between each tier's operational rate and the fulcrum. An annual recalibration mechanic, modeled on the Federal Reserve's Open Market Committee, sets the tier rates within statutory ranges using updated BEA data — converting the tax schedule from a static code provision into a dynamic fiscal policy instrument.

A revenue model at FY2023 baseline projects approximately **$5.63 trillion gross** and **$5.07 trillion net** of a 10% avoidance drag, against a current federal receipts baseline of $4.44 trillion — roughly **+14% above baseline**, within an uncertainty range of ±30% at the 90% confidence level.

---

## What's in here

| File | What it is |
|---|---|
| **`Growth-Indexed-Taxation-White-Paper.docx`** | The full five-part working paper. Part I: the problem with magnitude-based taxation. Part II: the framework (multipliers, tier structure, placement methodology). Part III: the passive income schedule and fulcrum. Part IV: the revenue model. Part V: implementation, recalibration mechanic, anti-avoidance architecture, phase-in, constitutional considerations. |
| **`Growth-Indexed-Taxation-Supplementary.docx`** | A standalone supplementary section addressing the most common first-hearing objection: that near-zero or negative rates on Tier 1 industries imply a logic of nationalization. They don't, and the analogy that does the work is the mortgage interest deduction. |
| **`revenue-model.html`** | A standalone interactive revenue model. Adjust the five tier rates, the avoidance drag, the taxable share of GDP, and see the projection recompute live. The fulcrum (Tier 3 operational rate) drives the passive schedule for the other four tiers via the midpoint formula. No build step, no dependencies — just open the file. |

---

## How to use the revenue model

The HTML file is self-contained. Open it in any modern browser. Inputs on the right; outputs and tier-by-tier breakdown on the left. The defaults match the values used in the white paper.

The structural points worth playing with:

- **Move the fulcrum (Tier 3).** The passive schedule for every other tier moves with it. Watch how the framework's revenue posture changes when you raise the central rate vs. when you raise the top.
- **Push Tier 1 negative.** The rate can go below zero (refundable credits territory). See what that does to net revenue, and read the supplementary section for why this doesn't imply nationalization.
- **Increase the avoidance drag.** The white paper argues the framework still beats baseline at a 20% drag. Verify that yourself by setting the slider.

---

## The revenue model's honest claim

The model is a static, structural, order-of-magnitude estimate. It is **not a forecast.** The central revenue estimate carries an uncertainty range of approximately ±30% at the 90% confidence level. The honest case for the framework isn't that it raises a specific amount of additional revenue. The honest case is that it raises revenue at all while producing a capital allocation signal the current code lacks. The structural argument operates independently of the revenue point estimate.

---

## Citation

> Goeller, B. (2026). *Growth-Indexed Taxation: A Multiplier-Based Framework for Federal Tax Policy*. Working paper, first draft. Available from <https://briangoeller.github.io/Buildaburger/> and <https://github.com/briangoeller/Growth-Tax-Model>.

---

## Status & related work

- **Status:** working paper, first draft. Open to critique and refinement.
- **Companion piece:** the [Multiplier Model](https://briangoeller.github.io/Buildaburger/burger.html?id=multiplier-model) burger develops the underlying skill-amplification thesis that GITS extends to a policy claim.
- **What's deliberately not here yet:** a worker-equity and ownership-cap proposal that grew out of the same conversation. It was pulled out to preserve focus and is reserved for a separate future document.

---

*This repository is part of the [Buildaburger](https://briangoeller.github.io/Buildaburger/) working index.*
