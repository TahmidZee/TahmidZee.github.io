---
layout: page
title: Research
permalink: /research/
description: Near-field localization, adaptive wireless receivers, and vehicular communications.
nav: true
nav_order: 1
---

My research at Virginia Commonwealth University starts with the measurements a wireless receiver has available. A base station may hear several users transmitting the same pilot. A modulation classifier may see only a short burst of noisy in-phase and quadrature (I/Q) samples. I use array geometry, propagation models, and statistical estimation to extract information from these measurements, and train models for decisions such as how many users are present or how much to trust an estimate of channel quality.

<nav class="research-contents" aria-label="Research topics">
  <a href="#learning-enabled-wireless-sensing-and-localization">Localization and intelligent surfaces</a>
  <a href="#signal-processing-and-machine-learning-for-communications">Adaptive receivers</a>
  <a href="#trustworthy-connected-systems">Vehicular communications</a>
</nav>

## Near-field localization and intelligent surfaces

{: #learning-enabled-wireless-sensing-and-localization }

### Locating users who transmit the same pilot

In grant-free access, a device can transmit as soon as it has data. Two devices can therefore choose the same pilot sequence, leaving the base station with a mixture and an unknown number of users. A reconfigurable intelligent surface (RIS) gives the receiver several views of that mixture. Changing the surface phases changes how signals from different locations combine. In the near field, wavefront curvature carries information about both direction and range.

I developed **Residual Source-Set Estimation (RSSE)** to count and locate users from these measurements. A first search often finds the strongest user. RSSE refines that user’s position before subtracting the predicted signal, then searches the residual for weaker users. It retains candidates from both searches. A pilot-aware transformer ranks the candidates and estimates how many users share each pilot. To choose among plausible sets, the receiver fits signal gains on one subset of the measurements and checks how well those gains predict the other subset.

We evaluated RSSE on **20,000 simulated scenes with up to three synchronized users**, using 64 RIS configurations and 64 frequency tones. Success required the correct user count and pilot assignments. Every estimated position also had to fall within 1° in azimuth, 0.5° in elevation, and the larger of 0.25 m or 10% of the user’s range.

<div class="table-responsive" markdown="1">

| Test-set measure               | RSSE         | Group-FISTA  |
| :----------------------------- | :----------- | :----------- |
| Complete user set recovered    | 93.9%        | 67.8%        |
| All three users on one pilot   | 91.2%        | 74.4%        |
| Mean processing time per scene | 0.27 seconds | 1.71 seconds |

</div>

The residual-search experiment helps explain those results. Adding the second search raised weak-user candidate recall from 17.3% to 97.3% before learned ranking. Refining the strong user before cancellation then improved the accuracy of the final set. The manuscript is under review at IEEE ICC 2027. [RSSE project]({{ '/projects/rsse/' | relative_url }})

### Joint localization and synchronization in multipath

In my ongoing PhD work, each transmitter can have its own timing and carrier-frequency offset. A late arrival can reflect a longer propagation path, a transmitter clock offset, or both. Frequency offsets also cause phase to drift across observations. With several simultaneous users, the receiver has to associate these effects with the right transmitter before it can interpret an arrival as a position.

I built a waveform simulator for asynchronous uplinks and developed a receiver that combines learned user counting with waveform fitting. For each proposed user set, the physical model relates 3D positions, timing offsets, and frequency offsets to the received signals. I benchmarked an initial receiver on **1,000 held-out simulated scenes**. My current experiments focus on blocked direct paths. When a user reaches the base station through reflections, I’m testing whether changing the RIS configuration gives the receiver enough independent observations to distinguish that user from its neighbors. [Asynchronous localization project]({{ '/projects/asynchronous-ris-localization/' | relative_url }})

### Estimating angle and range with a limited number of active elements

Our 2025 journal paper studies which surface elements need to sense the incoming signal. We use a modified MUSIC estimator to construct a spatial spectrum, whose peaks indicate likely angles and ranges. One convolutional network, RefineNet, learns to refine the estimates from that spectrum. A second, ElementNet, addresses the hardware question by selecting how many sensing elements to activate and where to place them. On the DeepMIMO dataset, eight active elements achieved 90% of the best localization accuracy reported in the study. [Journal article](https://www.zealpress.com/index.php/jaicde/article/view/692)

In a related implementation, I use learning one step earlier, when estimating spatial covariance. A network predicts covariance factors from the RIS measurements, channel information, and surface codes. I blend its estimate with the sample covariance and use the result in a minimum-variance distortionless response (MVDR) spatial search. The receiver derives the source count from peaks in the angle–range spectrum. This design lets me inspect how a covariance estimate changes the peaks, including whether two nearby sources can be resolved. [MVDR implementation](https://github.com/TahmidZee/ris-localization-mvdr) · [Near-field experiments](https://github.com/TahmidZee/ris-localization-nearfield)

### Choosing RIS phase shifts from partial channel measurements

{: #ris-channel-estimation-and-phase-shifts }

For our ICCCN 2026 paper, the objective was to improve a communication link by configuring the surface. We considered multiple users sharing resources through non-orthogonal multiple access (NOMA). The choice of phase shifts affects their received signal strengths and the interference between them. Measuring the channel at every element of a large surface would increase the pilot overhead.

<figure class="project-figure">
  <ol class="method-pipeline" aria-label="Channel estimation and phase prediction">
    <li><strong>Measure</strong><span>Observe 64 of 1,024 RIS elements</span></li>
    <li><strong>Reconstruct</strong><span>DSRNetV2 estimates the full channel</span></li>
    <li><strong>Configure</strong><span>PhaseNet predicts surface phase shifts</span></li>
    <li><strong>Evaluate</strong><span>Measure sum rate, fairness, and energy efficiency</span></li>
  </ol>
  <figcaption>Each predicted phase configuration is evaluated on the simulated multiuser link.</figcaption>
</figure>

I evaluated how the training objective affected the link. We first emphasized channel reconstruction, then increased the weight given to the achievable sum rate. Across five simulation runs, the progressive strategy achieved a mean sum rate of **12.79 bits/s/Hz**, compared with **9.67 bits/s/Hz** with fixed loss weights. Energy efficiency increased from **1.79 to 2.46 Mbits/J**. Evaluating the link this way showed how a change in channel estimation translated into delivered data per unit of bandwidth and energy. [ICCCN paper on IEEE Xplore](https://ieeexplore.ieee.org/document/11662608)

## Adaptive receivers and modulation recognition

{: #signal-processing-and-machine-learning-for-communications }

### BR-FiLM with known channel quality

A short I/Q burst can look quite different at high and low signal-to-noise ratios (SNRs), even when the transmitter uses the same modulation. In our BR-FiLM paper, I designed a feature-wise conditioning block to test how much a classifier could gain if the receiver knew the SNR. The classifier extracts features from the I/Q signal. A separate path embeds the supplied SNR and uses it to scale and shift intermediate features. A gate controls the strength of each bounded correction.

We inserted the block at the convolutional, recurrent, and dense stages of an MCLDNN classifier. On RadioML 2016.10a, mean accuracy across the evaluated SNRs rose from **61.79% to 67.74%**. At SNRs of **0 dB and below**, accuracy rose from **37.12% to 46.44%**. This experiment used the true SNR for each burst. The paper was accepted at IEEE MILCOM 2026. [Paper on arXiv](https://arxiv.org/abs/2608.18395) · [BR-FiLM project]({{ '/projects/br-film/' | relative_url }})

### DD-U-BR-FiLM for blind streaming reception

In the streaming follow-up, the receiver must infer channel quality from the waveform. A single burst can give an ambiguous SNR estimate because its amplitude statistics also depend on the modulation. Earlier bursts from the same link can help, but an estimate carried forward across a sudden blockage may already be stale.

I built a receiver that estimates SNR under several possible modulation classes and combines those estimates using the classifier’s probabilities. A Kalman filter tracks the estimate and its uncertainty across bursts. As uncertainty grows, the receiver reduces the size of its feature corrections. The tracker carries three floating-point values, **12 bytes per active link**, between bursts.

Across four classifiers, the draft reports gains over single-burst baselines of **1.24–4.23 percentage points** on simulated time-varying links. Mean gains were **0.38–1.91 points** on streams assembled from RadioML 2018.01a captures. On synthetic streams that held the modulation class fixed, accuracy fell by **0.24–1.14 points**. The behavior depends on how both the channel and the transmitted modulation change over time. This manuscript is in preparation. [DD-U-BR-FiLM project]({{ '/projects/dd-u-br-film/' | relative_url }})

### DiT-AMC and the length of the observation window

DiT-AMC is my transformer implementation for classifying modulation from I/Q windows. During training, an auxiliary diffusion objective regularizes the transformer’s token representations. At inference, the receiver predicts modulation in a single classifier pass. It also has an SNR-prediction head, which lets me examine how classification changes with the receiver’s estimate of channel quality.

The receiver can pool evidence from several 128-sample windows. In one evaluation configuration it starts with four windows and considers more, up to sixteen, if the decision confidence is low. The code records both classification accuracy and the average number of windows used. Looking at these together shows what an additional observation costs and when it helps. [DiT-AMC code](https://github.com/TahmidZee/dit-amc)

## Vehicular communications and reliability

{: #trustworthy-connected-systems }

### Context-aware monitoring for connected vehicles

An unusual network measurement can indicate an unsafe operating condition, but ordinary behavior also varies with network load and the service a vehicle is using. I led a study of whether a monitor could recognize abnormal combinations of performance indicators using unlabeled observations from vehicle-to-everything (V2X) and edge systems.

We evaluated six unsupervised model families, including isolation forests, nearest-neighbor methods, and deterministic and variational autoencoders. We compared their anomaly scores under five-fold cross-validation and calibrated the alarm threshold at a **1% false-positive rate**. Setting thresholds for each combination of network slice and weather detected roughly **two to four times as many anomalies** in synthetic stress tests as a single global threshold. On this small snapshot dataset, a deterministic autoencoder outperformed the conditional generative models at that operating point. I presented the work at ITEC+EATS 2026 in Novi, Michigan. [ITEC paper on IEEE Xplore](https://ieeexplore.ieee.org/document/11593013)

### Sharing sidelink resources in LTE-V2X and NR-V2X

My review examines how vehicles choose time and frequency resources for direct communication when their neighbors and interference levels change rapidly. It follows the scheduling decision across LTE-V2X Modes 3 and 4 and NR-V2X Modes 1 and 2. Under network scheduling, a base station assigns resources. Under autonomous selection, a vehicle uses its observations of the channel to choose a transmission opportunity.

The practical question is what information is available before a packet’s deadline. Sensing and semi-persistent reservations can support periodic safety messages, while collisions and the need for retransmission put pressure on the same resource pool. The review traces how proposed allocation schemes handle these constraints across the two standards. [Review on arXiv](https://arxiv.org/abs/2401.15756)

### Sending HARQ redundancy within the original subframe

My undergraduate thesis at the Islamic University of Technology examined the time cost of retransmission on the C-V2X sidelink. Hybrid automatic repeat request (HARQ) gives the receiver additional coded information for decoding a packet. Sending that information in a later subframe takes time, which matters when a safety message has a short useful lifetime.

We studied a scheme that places the original transmission and its redundancy versions within the same subframe. We used throughput simulations to evaluate the trade-off between making redundancy available sooner and committing radio resources to it up front. [Thesis record]({{ '/publications/#yeaser2021harq' | relative_url }}) · [V2X project]({{ '/projects/cv2x-systems/' | relative_url }})
