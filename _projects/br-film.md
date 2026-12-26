---
layout: page
title: BR-FiLM
description: Bounded residual channel-quality conditioning for automatic modulation recognition.
importance: 1
category: wireless-ai
---

**Published at IEEE MILCOM 2026**

[IEEE Xplore](https://ieeexplore.ieee.org/document/11820186/) · [arXiv](https://arxiv.org/abs/2608.18395) · [PDF](https://arxiv.org/pdf/2608.18395)

A short radio burst can look very different as the noise level changes. We asked how much a modulation classifier could gain from knowing the signal-to-noise ratio (SNR), and how much of that gain would remain if it estimated channel quality from the burst itself.

## How BR-FiLM uses channel quality

We added bounded residual feature-wise linear modulation (BR-FiLM) to an MCLDNN classifier. The classifier processes 128 complex in-phase and quadrature (I/Q) samples. A second path uses a single SNR value to adjust the convolutional, recurrent, and dense features.

{% include research_figure.liquid file="br-film-receiver.webp" width="1796" height="400"
   alt="The lower path processes joint and separate I and Q streams. A shared SNR embedding above connects to three sites in the classifier."
   caption="BR-FiLM, Fig. 1. Read the waveform path from left to right. The branches merge before the recurrent layers. The upper path takes one SNR value and sends channel-quality information to three different stages." %}

Each block learns a scale, a shift, and a gate. Bounding the scale and shift limits the size of each correction. When the gate is nearly closed, the classifier passes the original features through almost unchanged.

{% include research_figure.liquid file="br-film-block.webp" width="932" height="568" compact=true
   alt="Inside a BR-FiLM block, the shared SNR embedding produces separate scale, shift, and gate values. The resulting correction is added to the original feature."
   caption="BR-FiLM, Fig. 2. The direct path carries the original feature through. On the other path, the scale and shift are bounded, and a learned gate sets how much of the correction to add." %}

## Accuracy with estimated and known SNR

We tested 11 modulation classes on RadioML 2016.10a across 20 SNR levels from −20 to +18 dB.

<div class="table-responsive" markdown="1">

| Receiver                                        | Overall | SNR ≤ 0 dB |
| :---------------------------------------------- | ------: | ---------: |
| MCLDNN baseline                                 |  61.79% |     37.12% |
| BR-FiLM with channel quality estimated from I/Q |  62.68% |     37.94% |
| BR-FiLM with true SNR supplied                  |  67.74% |     46.44% |

</div>

At low SNR, estimating channel quality from a single burst improved accuracy by **0.82 percentage points**. Supplying the true SNR improved it by **9.32 points**. That gap motivated a [follow-up study on tracking channel quality across bursts]({{ '/projects/dd-u-br-film/' | relative_url }}).

Joint work with Syed Samiul Alam, Haolin Tang, Yanxiao Zhao, Jun Huang, and Min Song.
