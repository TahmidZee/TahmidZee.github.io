---
layout: page
title: Research
permalink: /research/
description: Near-field localization, adaptive wireless receivers, and vehicular communications.
nav: true
nav_order: 1
---

I study what a wireless receiver can infer from limited measurements. My PhD work combines signal processing and machine learning to count and locate transmitters, resolve overlapping signals, and recognize modulation in noise.

<h2 id="learning-enabled-wireless-sensing-and-localization"><span id="near-field-localization-and-intelligent-surfaces">Near-field localization</span></h2>

<h3 id="locating-users-who-transmit-the-same-pilot">Joint user detection and 3D localization under pilot collisions</h3>

In grant-free access, several users can choose the same pilot. I developed **Residual Source-Set Estimation (RSSE)** to recover the number of users, their pilot assignments, and their 3D positions directly from overlapping signals. A Transformer estimates how many users share each pilot. The receiver then checks which combination of positions best predicts the measurements across different configurations of a reconfigurable intelligent surface (RIS).

Across 20,000 simulated scenes with up to three synchronized users, RSSE recovered the complete user set in **93.9%** of scenes, compared with **67.8%** for Group-FISTA. Mean processing time was 0.27 seconds per scene for RSSE and 1.71 seconds for Group-FISTA.

[Full study]({{ '/projects/rsse/' | relative_url }}) ·
<a id="fig-rsse-receiver" href="{{ '/projects/rsse/#fig-rsse-receiver' | relative_url }}">Receiver diagram</a> ·
<a id="fig-rsse-residual-search" href="{{ '/projects/rsse/#fig-rsse-residual-search' | relative_url }}">Residual search example</a> ·
[arXiv](https://arxiv.org/abs/2612.36076) · Under review at IEEE ICC 2027

<h3 id="joint-localization-and-synchronization-in-multipath">Joint 3D localization and synchronization with one base station</h3>

**Ongoing PhD research.** I’m studying how to locate multiple users when each device has its own clock and a signal can arrive along several paths. The receiver must associate those paths with the right users while estimating each user’s 3D position, timing offset, and carrier frequency offset.

I built a waveform simulator and prototype receiver for a single base station and an RIS. I’m adding indoor ray tracing with NVIDIA Sionna RT to investigate when changing the surface configuration improves localization under blockage and multipath. [Asynchronous localization]({{ '/projects/asynchronous-ris-localization/' | relative_url }})

<h3 id="resolving-nearby-sources-with-a-hybrid-mvdr-receiver">Earlier localization work</h3>

In my [hybrid MVDR implementation]({{ '/projects/ris-localization/' | relative_url }}), a neural network estimates spatial covariance and a beamformer locates sources without a known user count. [Code and CPU examples](https://github.com/TahmidZee/ris-localization-mvdr)

<p id="estimating-angle-and-range-with-a-limited-number-of-active-elements">In a <a href="https://www.zealpress.com/index.php/jaicde/article/view/692">related study</a>, we used a MUSIC spectrum to estimate angle and range and studied which surface elements to activate for sensing.</p>

<h2 id="signal-processing-and-machine-learning-for-communications"><span id="adaptive-receivers-and-modulation-recognition">Adaptive wireless receivers</span></h2>

<h3 id="br-film-with-known-channel-quality">How channel quality affects modulation recognition</h3>

At SNRs of 0 dB and below on RadioML 2016.10a, accuracy was 37.12% for MCLDNN, 37.94% for BR-FiLM with estimated channel quality, and 46.44% with the true SNR.

<a id="fig-br-film-receiver" href="{{ '/projects/br-film/#fig-br-film-receiver' | relative_url }}">Receiver diagram</a> ·
<a id="fig-br-film-block" href="{{ '/projects/br-film/#fig-br-film-block' | relative_url }}">Conditioning block</a> ·
[BR-FiLM results]({{ '/projects/br-film/' | relative_url }}) · [IEEE MILCOM 2026](https://ieeexplore.ieee.org/document/11820186/)

<p id="dd-u-br-film-for-blind-streaming-reception"><a id="fig-dd-u-br-film-receiver" href="{{ '/projects/dd-u-br-film/' | relative_url }}">Streaming modulation recognition</a> explores whether earlier bursts help estimate channel quality. Manuscript in preparation.</p>

<p id="dit-amc-and-the-length-of-the-observation-window"><a href="{{ '/projects/dit-amc/' | relative_url }}">DiT-AMC</a> uses a diffusion objective during training and classifies each observation in one forward pass.</p>

## Intelligent surfaces for wireless communications

<h3 id="fluid-ris-thz-noma">Updating a THz channel estimate after the surface moves</h3>

Moving the surface elements changes the channel. I designed and implemented a method that reprojects the estimated propagation paths onto the new geometry, avoiding a second round of pilots. [Under review at IEEE ICC 2027]({{ '/publications/#alam2027thznoma' | relative_url }})

<h3 id="secure-ris-beam-selection">Secure RIS beam selection</h3>

We study how unreliable pilot measurements affect beam selection and how to protect a link when a reflected signal can also reach an eavesdropper. [Under review at IEEE TCCN]({{ '/publications/#alamrisbeamsecurity' | relative_url }})

<h3 id="ris-channel-estimation-and-phase-shifts"><span id="choosing-ris-phase-shifts-from-partial-channel-measurements">RIS phase shifts from partial measurements</span></h3>

We used measurements from 64 of 1,024 surface elements to estimate channels and predict phase shifts for users sharing a link. I evaluated how training for both channel reconstruction and achievable sum rate affected performance. [IEEE ICCCN 2026](https://ieeexplore.ieee.org/document/11662608)

<h2 id="trustworthy-connected-systems"><span id="vehicular-communications-and-reliability">Vehicular communications</span></h2>

<p id="context-aware-monitoring-for-connected-vehicles">In synthetic vehicle-network tests, calibrating anomaly thresholds by network slice and weather detected roughly two to four times as many anomalies at a fixed 1% false-positive rate. <a href="https://ieeexplore.ieee.org/document/11593013">IEEE ITEC+EATS 2026</a></p>

<p id="sharing-sidelink-resources-in-lte-v2x-and-nr-v2x">I also studied how vehicles share sidelink resources in LTE and 5G NR. <span id="sending-harq-redundancy-within-the-original-subframe">My undergraduate thesis examined sending redundancy in the original subframe to reduce retransmission delay.</span> <a href="{{ '/projects/cv2x-systems/' | relative_url }}">V2X studies</a></p>

[All publications]({{ '/publications/' | relative_url }}) · [Project archive]({{ '/projects/' | relative_url }}) · [Field Notes]({{ '/notes/' | relative_url }})
