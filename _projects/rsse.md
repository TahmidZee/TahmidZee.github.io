---
layout: page
title: Collision-Aware Near-Field RIS Localization (RSSE)
description: Joint user detection, pilot association, and 3D localization from grant-free uplink signals with an unknown number of users.
---

**Under review at IEEE ICC 2027** · [arXiv](https://arxiv.org/abs/2612.36076) · [Paper (PDF)](https://arxiv.org/pdf/2612.36076)

Suppose a base station detects two distinct pilots. It could be hearing two users, or three users with two of them sharing a pilot. Even with the correct count, the receiver still has to determine which pilot each user sent and where each transmitter is.

I developed **Residual Source-Set Estimation (RSSE)** to jointly estimate the number of active users, their pilot assignments, and their 3D positions. The receiver works directly on the combined signal, without knowing the user count or first separating the transmissions.

## How the receiver separates users who share a pilot

A reconfigurable intelligent surface (RIS) changes the phase of the reflected signal across successive measurements. Two users sending the same pilot can produce different responses as the surface changes. In the near field, wavefront curvature provides information about range in addition to direction. RSSE uses these differences to test which locations could have produced the observed signals.

{% include research_figure.liquid file="rsse-receiver.webp" width="2028" height="408"
   alt="Three stages connect a search over pilot-labeled locations to a transformer that counts users and a final comparison against the received signal."
   caption="RSSE, Fig. 1. The receiver proposes 3D positions, estimates how many users sent each pilot, and checks which combination of positions best explains the measurements." %}

1. **Propose locations for each pilot.** RSSE searches the full observation, refines a candidate’s position, subtracts its estimated signal, and searches again. It retains candidates from both searches so it can revisit an early choice.
2. **Estimate how many users share each pilot.** Several nearby peaks can come from one transmitter. A Transformer compares candidates across pilots, estimates the count for each pilot, and ranks the candidate positions.
3. **Check entire sets against the measurements.** For each proposed set, RSSE fits the signal gains on one part of the measurements and predicts the other part. It then swaps the two parts, combines the prediction errors with the Transformer scores, and refines the selected positions.

## How often did the receiver recover every user?

We tested **20,000 simulated scenes with zero to three synchronized users**. The base station had to recover the correct number of users, match each user to the right pilot, and locate every user within the stated tolerances. A single missed or extra user counted as a failure.

<div class="table-responsive" markdown="1">

| Measure                                                     |      RSSE | Group-FISTA |
| :---------------------------------------------------------- | --------: | ----------: |
| Complete recovery across all scenes                         | **93.9%** |       67.8% |
| Complete recovery in the forced three-user collision subset |     91.2% |       74.4% |
| Mean processing time per scene                              |    0.27 s |      1.71 s |

</div>

We matched users one to one. Each estimate had to fall within 1° in azimuth, 0.5° in elevation, and the larger of 25 cm or 10% of the true range. An empty scene required zero detections.

Half the scenes used independent pilot selection. A quarter forced two users to share a pilot, and the remaining quarter forced all three to share one. The second row reports only the last group. Processing times exclude sounding and calibration.

## What did the Transformer contribute?

The largest improvement came from estimating **how many users were active**. The physics-only receiver recovered the complete set in **73.3%** of scenes. Replacing only its estimate of the total count with the Transformer’s prediction raised recovery to **92.2%**. Full RSSE reached **93.9%** using per-pilot counts and candidate rankings.

## What did the residual search contribute?

The Transformer can only rank locations the search finds. When users share a pilot, a stronger signal can obscure a weaker one. Searching again after subtraction raised weak-user candidate recall from **17.3% to 97.3%**. This measures how often the search found a candidate near a weaker user before ranking.

{% include research_figure.liquid file="rsse-residual-search.webp" width="1032" height="516" compact=true
   alt="Two angular maps of the same pilot. The top candidate lies near the stronger user before cancellation and near the weaker user afterward."
   caption="RSSE, Fig. 2. These two users transmitted the same pilot with a 30 dB received-power gap. The stars mark their true directions. The square marks the strongest candidate at each stage, before the receiver chooses the final positions." %}

## Simulation and implementation

I built a GPU-accelerated pipeline with PyTorch and NVIDIA Sionna and ran the experiments with Slurm. I generated 150,000 training scenes using the 3GPP TR 38.901 clustered delay line model for the base station–RIS link. Training, model selection, threshold tuning, and testing used separate realizations of that channel.

The simulation used a 3.5 GHz carrier, 100 MHz of bandwidth, an 8 × 8 base station array, and a 16 × 16 RIS. The receiver used an estimated base station–RIS channel and observations from 64 surface configurations and 64 frequency tones.

## Beyond synchronized users

This study assumed synchronized users. In my [ongoing work on asynchronous localization]({{ '/projects/asynchronous-ris-localization/' | relative_url }}), the receiver must also estimate each user’s timing and carrier frequency offsets and determine which paths belong to the same transmission.

Joint work with Syed Samiul Alam, Haolin Tang, Changqing Luo, Wei Wang, and Yanxiao Zhao.
