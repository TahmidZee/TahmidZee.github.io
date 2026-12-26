---
layout: page
title: Research
permalink: /research/
description: Near-field localization, adaptive wireless receivers, and vehicular communications.
nav: true
nav_order: 1
---

My research at Virginia Commonwealth University starts with the measurements a wireless receiver has available. A base station may hear several users transmitting the same pilot. A modulation classifier may see only a short burst of noisy in-phase and quadrature (I/Q) samples. I use array geometry, propagation models, and statistical estimation to extract information from these measurements, and train models for decisions such as how many users are present or how much to trust an estimate of channel quality.

<details class="research-index">
  <summary>Jump to a research topic or study</summary>
  <nav aria-label="Research contents">
    <div>
      <a href="#learning-enabled-wireless-sensing-and-localization"><strong>Localization and intelligent surfaces</strong></a>
      <ul>
        <li><a href="#locating-users-who-transmit-the-same-pilot">RSSE: users sharing a pilot</a></li>
        <li><a href="#joint-localization-and-synchronization-in-multipath">Asynchronous localization</a></li>
        <li><a href="#estimating-angle-and-range-with-a-limited-number-of-active-elements">MUSIC and active element selection</a></li>
        <li><a href="#resolving-nearby-sources-with-a-hybrid-mvdr-receiver">Hybrid MVDR receiver</a></li>
        <li><a href="#ris-channel-estimation-and-phase-shifts">RIS phase shifts for NOMA</a></li>
        <li><a href="#fluid-ris-thz-noma">Fluid RIS for THz NOMA</a></li>
        <li><a href="#secure-ris-beam-selection">Secure RIS beam selection</a></li>
      </ul>
    </div>
    <div>
      <a href="#signal-processing-and-machine-learning-for-communications"><strong>Adaptive receivers</strong></a>
      <ul>
        <li><a href="#br-film-with-known-channel-quality">BR-FiLM: known channel quality</a></li>
        <li><a href="#dd-u-br-film-for-blind-streaming-reception">DD-U-BR-FiLM: blind tracking</a></li>
        <li><a href="#dit-amc-and-the-length-of-the-observation-window">DiT-AMC: observation length</a></li>
      </ul>
    </div>
    <div>
      <a href="#trustworthy-connected-systems"><strong>Vehicular communications</strong></a>
      <ul>
        <li><a href="#context-aware-monitoring-for-connected-vehicles">V2X anomaly monitoring</a></li>
        <li><a href="#sharing-sidelink-resources-in-lte-v2x-and-nr-v2x">LTE and NR sidelink scheduling</a></li>
        <li><a href="#sending-harq-redundancy-within-the-original-subframe">Same-subframe HARQ</a></li>
      </ul>
    </div>
  </nav>
</details>

<h2 id="learning-enabled-wireless-sensing-and-localization"><span id="near-field-localization-and-intelligent-surfaces">Near-field localization and intelligent surfaces</span></h2>

### Locating users who transmit the same pilot

In grant-free access, a device can transmit as soon as it has data. Two devices can therefore choose the same pilot sequence, leaving the base station with a mixture and an unknown number of users. A reconfigurable intelligent surface (RIS) gives the receiver several views of that mixture. Changing the surface phases changes how signals from different locations combine. In the near field, wavefront curvature carries information about both direction and range.

I developed **Residual Source-Set Estimation (RSSE)** to count and locate users from these measurements. A first search often finds the strongest user. RSSE refines that user’s position before subtracting the predicted signal, then searches the residual for weaker users. It retains candidates from both searches. A pilot-aware transformer ranks the candidates and estimates how many users share each pilot. To choose among plausible sets, the receiver fits signal gains on one subset of the measurements and checks how well those gains predict the other subset.

{% include research_figure.liquid file="rsse-receiver.webp" width="2028" height="408"
   alt="Three stages connect a search over pilot-labeled locations to a transformer that counts users and a final comparison against the received signal."
   caption="RSSE, Fig. 1. Follow a candidate from left to right. A peak from either search can enter the transformer. The final stage revisits the received signal to decide which combination of candidates fits it best." %}

Why keep both searches? If two users share a pilot, choosing the first peak and subtracting its signal commits the receiver to a decision made while both users are still present. An error in that first position leaves energy behind that can be mistaken for another source. RSSE refines the position and fits a complex gain before subtraction, but still allows the final stage to reconsider the first choice. The transformer narrows the pool to at most 64 candidates. For each pilot it has three slots, each of which can propose a location or remain empty.

The last stage asks a different question from the ranker. Could this _combination_ of locations explain the signal at the array? The receiver divides its observations across RIS states, tones, and antennas. It fits the users’ gains on one partition, uses those gains to predict the other partition, then reverses the two. A set that happens to fit noise in one partition is less convincing if it predicts the other poorly.

We evaluated RSSE on **20,000 simulated scenes with up to three synchronized users**, using 64 RIS configurations and 64 frequency tones. Success required the correct user count and pilot assignments. Every estimated position also had to fall within 1° in azimuth, 0.5° in elevation, and the larger of 0.25 m or 10% of the user’s range.

<div class="table-responsive" markdown="1">

| Test-set measure                  | RSSE         | Group-FISTA  |
| :-------------------------------- | :----------- | :----------- |
| Complete user set recovered       | 93.9%        | 67.8%        |
| Complete set, three-way collision | 91.2%        | 74.4%        |
| Mean processing time per scene    | 0.27 seconds | 1.71 seconds |

</div>

{% include research_figure.liquid file="rsse-residual-search.webp" width="1032" height="516" compact=true
   alt="Two angular maps of the same pilot. The top candidate lies near the stronger user before cancellation and near the weaker user afterward."
   caption="RSSE, Fig. 2. These two users transmitted the same pilot with a 30 dB received-power gap. The stars mark their true directions. The square marks the strongest candidate at each stage, before the receiver chooses the final positions." %}

The residual-search experiment helps explain those results. Adding the second search raised weak-user candidate recall from 17.3% to 97.3% before learned ranking. Refining the strong user before cancellation then improved the accuracy of the final set. Counting accounts for much of the improvement. Giving the physics-only selector the learned total user count raised complete-set recovery from 73.3% to 92.2%. The full receiver reached 93.9% by also deciding which pilots and locations belong in the set. The training, model-selection, threshold-tuning, and test sets used separate base-station–RIS channel realizations. These results concern synchronized transmissions, a restriction that motivates the next study.

The manuscript is under review at IEEE ICC 2027. [Preprint on arXiv](https://arxiv.org/abs/2612.36076) · [PDF](https://arxiv.org/pdf/2612.36076) · [RSSE project]({{ '/projects/rsse/' | relative_url }})

### Joint localization and synchronization in multipath

In my ongoing PhD work, each transmitter can have its own timing and carrier-frequency offset. A late arrival can reflect a longer propagation path, a transmitter clock offset, or both. Frequency offsets also cause phase to drift across observations. With several simultaneous users, the receiver has to associate these effects with the right transmitter before it can interpret an arrival as a position.

I built a waveform simulator for asynchronous uplinks and developed a receiver that combines learned user counting with waveform fitting. For each proposed user set, the physical model relates 3D positions, timing offsets, and frequency offsets to the received signals. I benchmarked an initial receiver on **1,000 held-out simulated scenes**. My current experiments focus on blocked direct paths. When a user reaches the base station through reflections, I’m testing whether changing the RIS configuration gives the receiver enough independent observations to distinguish that user from its neighbors.

A useful way to see the difference from RSSE is to imagine two users at different ranges whose bursts arrive at nearly the same time. An arrival time alone cannot tell the receiver which user is closer when their clocks are independent. A change in RIS configuration supplies another observation of their spatial responses. But if a transmitter’s carrier frequency is offset, its phase also changes between observations. A receiver that attributes all of that change to geometry can choose a plausible position for the wrong reason.

I use the simulator to separate three questions: did the receiver count the users correctly, did it associate each fitted offset with the right user, and do the fitted positions still explain the waveform when the direct path is blocked? Counting correctly is only the first test. The 1,000-scene benchmark is an initial evaluation of the asynchronous receiver and is separate from the synchronized RSSE results above. [Asynchronous localization project]({{ '/projects/asynchronous-ris-localization/' | relative_url }})

### Estimating angle and range with a limited number of active elements

Our 2025 journal paper studies which surface elements need to sense the incoming signal. We use a modified MUSIC estimator to construct a spatial spectrum, whose peaks indicate likely angles and ranges. One convolutional network, RefineNet, learns to refine the estimates from that spectrum. A second, ElementNet, addresses the hardware question by selecting how many sensing elements to activate and where to place them. On the DeepMIMO dataset, eight active elements achieved 90% of the best localization accuracy reported in the study.

The two networks answer different design questions. RefineNet operates after the array has been sampled: it has access to the peak structure of the MUSIC spectrum and can refine a location estimate. ElementNet changes what the estimator can observe in the first place. Two choices with the same number of active elements can span different parts of the aperture, giving different phase differences for the same incident wave. The eight-element result is therefore tied to the element selection and the simulated channels in this study. [Journal article](https://www.zealpress.com/index.php/jaicde/article/view/692)

### Resolving nearby sources with a hybrid MVDR receiver

In a related implementation, I use learning one step earlier, when estimating spatial covariance. A network predicts covariance factors from the RIS measurements, channel information, and surface codes. I blend its estimate with the sample covariance and use the result in a minimum-variance distortionless response (MVDR) spatial search. The receiver derives the source count from peaks in the angle–range spectrum. This design lets me inspect how a covariance estimate changes the peaks, including whether two nearby sources can be resolved.

To see why the covariance matters, consider scanning two candidate locations at nearly the same angle. In the near field, the steering vectors can still differ because their ranges produce different wavefront curvature. MVDR uses the covariance estimate to suppress interference while preserving the response for the location under test. A poor estimate can merge peaks or create extra ones. Blending the sample and learned matrices gives me a direct way to vary how much the search relies on the actual snapshots.

The implementation exposes the intermediate spectrum and a two-dimensional peak detector. I can inspect whether a missed source disappeared in the covariance-to-spectrum step or whether two peaks survived but the detector merged them. That distinction is useful when varying the noise level, the number of sources, or their angular and range separation. [MVDR implementation](https://github.com/TahmidZee/ris-localization-mvdr) · [Near-field experiments](https://github.com/TahmidZee/ris-localization-nearfield)

<h3 id="ris-channel-estimation-and-phase-shifts"><span id="choosing-ris-phase-shifts-from-partial-channel-measurements">Choosing RIS phase shifts from partial channel measurements</span></h3>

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

The receiver observes an 8 × 8 subset of a 32 × 32 surface. DSRNetV2 uses convolutions at different spatial scales to infer the missing complex channel coefficients. PhaseNet then uses the reconstruction to select all 1,024 phase shifts. The choice has to work for both users: the stronger user first decodes the weaker user’s data, and imperfect interference cancellation leaves some of that signal behind. Maximizing the stronger user’s rate alone can give a misleading picture of the link.

This is why we trained against a communication objective as well as a reconstruction error. Two estimates with similar average error can predict different relative phases at the receiver. Once the surface combines signals from many elements, those phase differences can change both the desired power and the residual interference. The training objective also penalizes configurations that push the weaker user below its target rate.

I evaluated how the training objective affected the link. We first emphasized channel reconstruction, then increased the weight given to the achievable sum rate. Across five simulation runs, this strategy increased mean sum rate by **32%** over fixed-weight training, from 9.67 to 12.79 bits/s/Hz. Energy efficiency improved by **37%**, from 1.79 to 2.46 Mbits/J. [ICCCN paper on IEEE Xplore](https://ieeexplore.ieee.org/document/11662608)

<h3 id="fluid-ris-thz-noma">Updating a terahertz channel estimate after the surface moves</h3>

On a fixed surface, the controller chooses how each element shifts the phase of a reflected wave. A fluid reconfigurable intelligent surface can also move its elements. That extra freedom creates a timing problem: by the time the surface reaches its new configuration, the channel estimate used to choose the movement describes the old one.

In our work on terahertz (THz) links with non-orthogonal multiple access (NOMA), we ask whether the receiver needs a second round of pilots. We estimate the propagation paths from the original measurements, then use the new element positions to calculate how those paths combine after movement. A learned controller uses the updated channel to choose reflection phases for the users sharing the link.

[Manuscript under review at IEEE ICC 2027]({{ '/publications/#alam2027thznoma' | relative_url }})

<h3 id="secure-ris-beam-selection">Protecting RIS beam selection in smart cities</h3>

An RIS can direct a stronger signal toward a user on a city street, but the same reflection can also improve reception at a nearby eavesdropper. A controller that monitors only the intended user’s data rate can miss a loss of confidentiality. We study this problem when a neural network selects a beam from pilot measurements at a small subset of surface elements.

We examine how reliable that decision remains when some measurements are untrustworthy. Our defense changes how the receiver represents the pilots before selecting a beam. We evaluate the secrecy rate alongside the intended user’s rate, and measure how much the protection costs when the pilots are reliable.

[Manuscript under review at IEEE Transactions on Cognitive Communications and Networking (TCCN)]({{ '/publications/#alamrisbeamsecurity' | relative_url }})

<h2 id="signal-processing-and-machine-learning-for-communications"><span id="adaptive-receivers-and-modulation-recognition">Adaptive receivers and modulation recognition</span></h2>

### BR-FiLM with known channel quality

A short I/Q burst can look quite different at high and low signal-to-noise ratios (SNRs), even when the transmitter uses the same modulation. In our BR-FiLM paper, I designed a feature-wise conditioning block to test how much a classifier could gain if the receiver knew the SNR. The classifier extracts features from the I/Q signal. A separate path embeds the supplied SNR and uses it to scale and shift intermediate features. A gate controls the strength of each bounded correction.

{% include research_figure.liquid file="br-film-receiver.webp" width="1796" height="400"
   alt="The lower path processes joint and separate I and Q streams. A shared SNR embedding above connects to three sites in the classifier."
   caption="BR-FiLM, Fig. 1. Read the waveform path from left to right. The branches merge before the recurrent layers. The upper path takes one SNR value and sends channel-quality information to three different stages." %}

Each decision uses 128 complex samples. The convolutional front end sees the joint I/Q waveform as well as the I and Q streams separately. After fusion, recurrent layers can use the order of the samples, and a dense layer combines the evidence for the final modulation decision. All three conditioning sites receive the same SNR embedding but learn their own response to it. This lets us inspect whether channel quality matters most when forming local features, following them through time, or making the decision.

{% include research_figure.liquid file="br-film-block.webp" width="932" height="568" compact=true
   alt="Inside a BR-FiLM block, the shared SNR embedding produces separate scale, shift, and gate values. The resulting correction is added to the original feature."
   caption="BR-FiLM, Fig. 2. The direct path carries the original feature through. On the other path, the scale and shift are bounded, and a learned gate sets how much of the correction to add." %}

The scale and shift coefficients are each bounded by 0.25 before gating. A small gate therefore leaves the original I/Q features nearly unchanged. When we inspected the learned gates, the one at the first dense layer was the strongest across most SNRs. The convolutional and recurrent gates varied more in the noisy and transition regions. The classifier used the same piece of side information differently at different depths.

We compared the conditioned receiver with the same MCLDNN classifier without BR-FiLM. On RadioML 2016.10a, mean accuracy across the evaluated SNRs rose from **61.79% to 67.74%**. At SNRs of **0 dB and below**, accuracy rose from **37.12% to 46.44%**. The test covered 11 modulation classes at 20 SNR levels from −20 to +18 dB. These gains used the true SNR for each burst.

What happens if the SNR has to come from the burst itself? With a blind quality estimator, overall accuracy reached **62.68%**, and low-SNR accuracy reached **37.94%**. Both were above the unconditioned baseline, but much of the known-SNR gain disappeared. That gap is the starting point for the streaming receiver below.

Published in the proceedings of IEEE MILCOM 2026. [IEEE Xplore](https://ieeexplore.ieee.org/document/11820186/) · [arXiv](https://arxiv.org/abs/2608.18395) · [BR-FiLM project]({{ '/projects/br-film/' | relative_url }})

### DD-U-BR-FiLM for blind streaming reception

BR-FiLM takes the SNR of each burst as an input. In DD-U-BR-FiLM, the receiver has to estimate it. One burst can be ambiguous because its amplitude statistics depend on the modulation as well as the noise. Earlier bursts from the same link can help, but an estimate carried forward across a sudden blockage may already be stale.

I built a receiver that estimates SNR under several possible modulation classes and combines those estimates using the classifier’s probabilities. A Kalman filter tracks the estimate and its uncertainty across bursts. As uncertainty grows, the receiver reduces the size of its feature corrections. The tracker carries three floating-point values, **12 bytes per active link**, between bursts.

{% include research_figure.liquid file="dd-u-br-film-receiver.webp" width="1764" height="972"
   alt="A burst feeds the classifier and a blind SNR estimator. A switch chooses the prior or a provisional estimate. After classification, a Kalman tracker stores the updated channel state for the next burst."
   caption="DD-U-BR-FiLM draft, Fig. 2(a). Follow the top row for the current burst’s modulation decision. Then follow the green arrows down to the tracker: the class probabilities help update the SNR estimate that the next burst starts with." %}

Before classification, the receiver compares a blind SNR estimate from the new burst with the prediction from previous bursts. If the two agree, it uses the prediction. If they differ enough to suggest a sudden change, it makes a provisional adjustment for the current burst. Only after classification does it commit an update to memory. It weights each class-specific SNR estimate by the probability of that modulation, so disagreement between plausible classes increases the uncertainty passed to the next burst.

How much memory does tracking require as more links become active? The GRU and transformer baselines store **1.0–8.6 kB per link** between bursts. DD-U-BR-FiLM stores only the three values needed by the Kalman tracker. This comparison counts persistent state for each link, excluding the model weights shared across links.

I also studied where in the radio front end the burst is sampled. An oversampled waveform before matched filtering can retain out-of-band noise that helps estimate SNR. A short symbol-rate burst after filtering does not provide the same evidence. The value of tracking past bursts therefore depends on what the front end has already discarded.

Across four classifiers, the draft reports gains over single-burst baselines of **1.24–4.23 percentage points** on simulated time-varying links. Mean gains were **0.38–1.91 points** on streams assembled from RadioML 2018.01a captures. On synthetic streams that held the modulation class fixed, accuracy fell by **0.24–1.14 points**. The behavior depends on how both the channel and the transmitted modulation change over time. This manuscript is in preparation. [DD-U-BR-FiLM project]({{ '/projects/dd-u-br-film/' | relative_url }})

### DiT-AMC and the length of the observation window

DiT-AMC is my transformer implementation for classifying modulation from I/Q windows. During training, an auxiliary diffusion objective regularizes the transformer’s token representations. At inference, the receiver predicts modulation in a single classifier pass. It also has an SNR-prediction head, which lets me examine how classification changes with the receiver’s estimate of channel quality.

The diffusion objective acts on the learned tokens. During training I perturb those representations and ask the model to recover their clean values while it also learns the modulation label. The receiver does not iterate through a denoising chain when it sees a new burst. This makes it possible to study the effect of the training objective separately from the cost of using a longer observation at test time.

The receiver can pool evidence from several 128-sample windows. In one evaluation configuration it starts with four windows and considers more, up to sixteen, if the decision confidence is low. The code records both classification accuracy and the average number of windows used. Looking at these together shows what an additional observation costs and when it helps.

For the multiwindow evaluation, windows are grouped under a common modulation and SNR. A confident early decision can stop after the first group. An ambiguous one can collect more evidence and pool the window representations before deciding. This answers a different question from DD-U-BR-FiLM: here I am varying the number of observations spent on one classification, whereas the streaming receiver maintains an estimate of a changing link from one burst to the next. [DiT-AMC code](https://github.com/TahmidZee/dit-amc)

<h2 id="trustworthy-connected-systems"><span id="vehicular-communications-and-reliability">Vehicular communications and reliability</span></h2>

### Context-aware monitoring for connected vehicles

An unusual network measurement can indicate an unsafe operating condition, but ordinary behavior also varies with network load and the service a vehicle is using. I led a study of whether a monitor could recognize abnormal combinations of performance indicators using unlabeled observations from vehicle-to-everything (V2X) and edge systems.

We worked with 1,000 snapshots rather than labeled sequences of incidents. Each snapshot contains measurements such as latency, jitter, and packet loss alongside operating context. A high delay on its own is hard to interpret. A delay that is unusual for that service and inconsistent with the other measurements is a better reason to investigate. An anomaly score ranks snapshots by this kind of departure. Calibration then determines how far a snapshot must depart before the monitor raises an alarm.

We evaluated six unsupervised model families, including isolation forests, nearest-neighbor methods, and deterministic and variational autoencoders. We compared their anomaly scores under five-fold cross-validation and calibrated the alarm threshold at a **1% false-positive rate**. Setting thresholds for each combination of network slice and weather detected roughly **two to four times as many anomalies** in synthetic stress tests as a single global threshold. On this small snapshot dataset, a deterministic autoencoder outperformed the conditional generative models at that operating point.

We tested three ways of setting the threshold: one for the whole network, one per slice, and one per slice and weather condition. The most specific rule falls back to a broader group when calibration data are scarce. Comparing these at the same false-alarm target separates improvements in threshold choice from improvements in the underlying anomaly score. The stress tests measure sensitivity to injected changes in snapshots. They do not establish an incident-detection rate on a deployed vehicle network. I presented the work at ITEC+EATS 2026 in Novi, Michigan. [ITEC paper on IEEE Xplore](https://ieeexplore.ieee.org/document/11593013)

### Sharing sidelink resources in LTE-V2X and NR-V2X

My review examines how vehicles choose time and frequency resources for direct communication when their neighbors and interference levels change rapidly. It follows the scheduling decision across LTE-V2X Modes 3 and 4 and NR-V2X Modes 1 and 2. Under network scheduling, a base station assigns resources. Under autonomous selection, a vehicle uses its observations of the channel to choose a transmission opportunity.

The practical question is what information is available before a packet’s deadline. Sensing and semi-persistent reservations can support periodic safety messages, while collisions and the need for retransmission put pressure on the same resource pool. The review traces how proposed allocation schemes handle these constraints across the two standards.

LTE Mode 4 illustrates the problem. A transmitting vehicle senses past resource use and can reserve resources for later periodic messages. A neighbor can use those reservations when it chooses its own resources, but the two vehicles do not necessarily hear the same set of transmitters. A reservation pattern that works well for regular beacons may also be a poor fit for a newly arrived, time-critical packet. Reading the LTE and NR proposals side by side helped me distinguish changes to the reservation decision from changes to sensing or retransmission. Those mechanisms affect different parts of the time between packet arrival and successful delivery. [Review on arXiv](https://arxiv.org/abs/2401.15756)

### Sending HARQ redundancy within the original subframe

My undergraduate thesis at the Islamic University of Technology examined the time cost of retransmission on the C-V2X sidelink. Hybrid automatic repeat request (HARQ) gives the receiver additional coded information for decoding a packet. Sending that information in a later subframe takes time, which matters when a safety message has a short useful lifetime.

We studied a scheme that places the original transmission and its redundancy versions within the same subframe. We used throughput simulations to evaluate the trade-off between making redundancy available sooner and committing radio resources to it up front.

The comparison follows one packet from its first coded transmission to the point when the receiver has all the redundancy available for combining. In the LTE sidelink setting we studied, a later blind repetition occupies another transmission opportunity even if the receiver could already decode the first copy. Moving redundancy into the original subframe changes when the decoder can use it. It also asks the scheduler for resources in that same subframe, when another vehicle might need them.

We varied the redundancy configuration and compared throughput across SNRs. At poor signal quality the key question is whether additional coded observations let the receiver decode more packets. At higher SNR the cost of providing redundancy to packets that would already decode becomes more important. The simulations address that throughput trade-off. They are not a measurement of end-to-end latency in road traffic. [Thesis record]({{ '/publications/#yeaser2021harq' | relative_url }}) · [V2X project]({{ '/projects/cv2x-systems/' | relative_url }})
