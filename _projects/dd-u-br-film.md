---
layout: page
title: Blind Streaming Modulation Recognition (DD-U-BR-FiLM)
description: Tracking channel quality across bursts without access to the true signal-to-noise ratio.
---

**Manuscript in preparation**

The original [BR-FiLM study]({{ '/projects/br-film/' | relative_url }}) supplied the classifier with the true signal-to-noise ratio (SNR). This follow-up asks whether a receiver can infer enough about channel quality from the bursts it receives to help classify modulation as conditions change.

## Approach

The receiver estimates SNR from each I/Q burst and tracks it across bursts with a Kalman filter. When the estimate is uncertain, it makes smaller adjustments to the classifier’s features. The tracker keeps **12 bytes of persistent state per link**, compared with **1.0–8.6 kB** for the GRU and transformer baselines. These figures exclude model parameters and intermediate activations.

[See how the receiver updates its SNR estimate across bursts]({{ '/research/#fig-dd-u-br-film-receiver' | relative_url }}).

## Preliminary evaluation

Across four classifiers, the draft reports gains of **1.24–4.23 percentage points** over single-burst baselines on simulated time-varying links. Mean gains on streams assembled from RadioML 2018.01a captures were **0.38–1.91 points**. Gains depended on the stream conditions. The simulations with fixed modulation across bursts showed small accuracy drops.

Joint work with Syed Samiul Alam, Haolin Tang, Yanxiao Zhao, Jun Huang, and Min Song.
