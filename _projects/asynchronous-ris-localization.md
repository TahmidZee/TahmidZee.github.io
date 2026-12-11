---
layout: page
title: Asynchronous Near-Field RIS Localization
description: Jointly estimating user positions, timing offsets, and carrier-frequency offsets from near-field uplink waveforms.
---

**Ongoing PhD research**

Real uplink users need not share a clock or carrier frequency. Timing offsets can be difficult to distinguish from propagation delay, and reflected paths can make it harder to tell which observations belong to the same user.

I’m developing a receiver that uses learned estimates of the user count and fits a physical waveform model to the measurements. The goal is to estimate 3D positions alongside per-user timing and carrier-frequency offsets in multipath.

I built a waveform simulator and benchmarked an initial receiver on 1,000 held-out simulated scenes. The current question is when changing the RIS configuration across measurements gives the receiver enough information to recover users whose direct paths are blocked.

[Related work on shared-pilot collisions with synchronized users]({{ '/projects/rsse/' | relative_url }})
