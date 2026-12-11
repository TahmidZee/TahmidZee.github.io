---
layout: page
title: Research
permalink: /research/
description: Wireless communications, signal processing, and machine learning.
nav: true
nav_order: 1
---

I build wireless receivers that combine models of how signals propagate with learned estimates. At VCU, I focus on near-field localization and on receivers that adapt to changing channel conditions.

## Learning-enabled wireless sensing and localization

**Shared pilots.** In grant-free access, users can transmit on the same pilot, so their signals overlap. Our [RSSE study]({{ '/projects/rsse/' | relative_url }}) uses residual search to find weaker users, then combines a learned user count with a check against the received measurements. In 20,000 simulated scenes with up to three synchronized users, it recovered 93.9% of complete user sets, compared with 67.8% for Group-FISTA. The paper is under review at IEEE ICC 2027.

**Asynchronous uplinks.** In [ongoing work]({{ '/projects/asynchronous-ris-localization/' | relative_url }}), I’m extending the localization problem to users whose clocks and carrier frequencies are not aligned. I combine learned user counting with waveform fitting to estimate 3D positions and synchronization offsets in multipath. I’m testing when coded surface measurements can help if the direct path is blocked.

### Related work on intelligent surfaces

In reconfigurable intelligent surface (RIS) systems, estimating the channel and choosing surface phase shifts are closely related problems. Our ICCCN 2026 paper combines a channel-reconstruction network with a phase-prediction network, using measurements from only 6% of the RIS elements.

In the paper’s simulations, the hybrid training strategy improves throughput by 32% and energy efficiency by 37% over fixed-weight training. These are comparisons within the simulated RIS–NOMA setting, not field-deployment results.

<figure class="project-figure">
  <ol class="method-pipeline" aria-label="RIS–NOMA inference pipeline">
    <li><strong>Partial CSI</strong><span>Measurements from active RIS elements</span></li>
    <li><strong>DSRNetV2</strong><span>Reconstruct full channel information</span></li>
    <li><strong>PhaseNet</strong><span>Predict surface phase shifts</span></li>
    <li><strong>RIS–NOMA link</strong><span>Evaluate throughput and energy efficiency</span></li>
  </ol>
  <figcaption>Overview of the joint estimation and phase-prediction approach in our ICCCN 2026 paper.</figcaption>
</figure>

[ICCCN paper · IEEE Xplore](https://ieeexplore.ieee.org/document/11662608)

For localization, I investigate learned covariance estimates alongside array-processing methods such as MUSIC and MVDR. The [hybrid RIS localization project]({{ '/projects/ris-localization/' | relative_url }}) uses spatial spectra to estimate source angles and ranges without supplying the number of sources in advance. Related published work studies deep-learning-based angle-of-arrival and distance estimation in IRS systems.

[IRS localization journal article](https://www.zealpress.com/index.php/jaicde/article/view/692)

## Signal processing and machine learning for communications

Automatic modulation recognition identifies a signal’s modulation from its I/Q samples. At low signal-to-noise ratios, noise can obscure the features that distinguish modulation types.

In [DD-U-BR-FiLM]({{ '/projects/dd-u-br-film/' | relative_url }}), a manuscript in preparation, we study a receiver that estimates SNR from the received bursts, tracks it with a Kalman filter, and makes smaller corrections to the classifier when the estimate is uncertain. The aim is to use channel history without assuming the receiver has access to the true SNR.

Our MILCOM 2026 paper introduces **BR-FiLM**, which uses channel-quality information to make bounded, gated adjustments to a classifier’s intermediate features. The original I/Q feature path is retained. On RadioML 2016.10a, the reported low-SNR accuracy increases from 37.12% to 46.44% relative to MCLDNN.

[BR-FiLM paper · arXiv](https://arxiv.org/abs/2608.18395) · [Method and evaluation]({{ '/projects/br-film/' | relative_url }})

In a separate implementation, [DiT-AMC]({{ '/projects/dit-amc/' | relative_url }}) explores diffusion regularization during transformer training while keeping classification inference single-pass.

## Trustworthy connected systems

My connected-vehicle research examines communication reliability and abnormal operating conditions in V2X and edge-assisted systems.

Our ITEC 2026 paper studies unsupervised functional-security monitoring without labeled attack data. A central finding is that calibrating anomaly thresholds separately for network-slice and weather contexts substantially improves detection in the paper’s synthetic stress tests. In that small snapshot dataset, a deterministic autoencoder outperforms the conditional generative models at the chosen operating point.

[ITEC paper · IEEE Xplore](https://ieeexplore.ieee.org/document/11593013) · [V2X work and earlier studies]({{ '/projects/cv2x-systems/' | relative_url }})

For research collaborations, please [email me](mailto:{{ site.data.socials.email }}).
