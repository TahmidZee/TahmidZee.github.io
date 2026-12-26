---
layout: page
title: Collision-Aware Near-Field Localization (RSSE)
description: Recovering 3D user sets from overlapping pilot signals with a reconfigurable intelligent surface.
---

**IEEE ICC 2027 · Under review**

[Preprint on arXiv](https://arxiv.org/abs/2612.36076) · [PDF](https://arxiv.org/pdf/2612.36076)

In grant-free uplinks, multiple users can choose the same pilot. Their signals then overlap, and a stronger user can hide a weaker one. Residual Source-Set Estimation (RSSE) estimates how many users are active and where they are in 3D without being given the user count or separating the users’ signals first.

## Approach

RSSE uses near-field signal models to search for candidate locations across RIS states and frequency tones. It refines strong candidates before subtracting their estimated signals, then searches what remains for weaker users. A pilot-aware transformer estimates how many users share each pilot and ranks candidates. A final measurement-fit check helps choose and refine the set of locations.

## Evaluation

In the submitted study, RSSE recovered the full user set within the paper’s tolerances in **93.9% of 20,000 simulated scenes** with up to three synchronized users, versus **67.8%** for Group-FISTA. Mean processing time was **0.27 seconds per scene** versus **1.71 seconds** for that baseline. When all three users shared a pilot, complete-set recovery was **91.2%**. These are simulation results for synchronized users. [Asynchronous localization]({{ '/projects/asynchronous-ris-localization/' | relative_url }}) is a separate, ongoing study.

Joint work with Syed Samiul Alam, Haolin Tang, Changqing Luo, Wei Wang, and Yanxiao Zhao.
