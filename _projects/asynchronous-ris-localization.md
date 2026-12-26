---
layout: page
title: Asynchronous Near-Field Localization in Grant-Free Networks
description: Joint estimation of 3D positions, timing offsets, and carrier frequency offsets for multiple unsynchronized users with one base station and a reconfigurable intelligent surface.
---

**Ongoing PhD research**

I’m studying when a single base station and a reconfigurable intelligent surface (RIS) can locate multiple users in 3D without a shared clock. The receiver must estimate each user’s position, timing offset, and carrier frequency offset from overlapping transmissions, even when users choose the same pilot.

## Why timing and position are hard to separate

A signal can arrive later because the transmitter is farther away or because it started transmitting later. A single arrival time cannot distinguish the two. Reflections add a second ambiguity. Several arrivals can come from one device, while several devices can send the same pilot.

My [RSSE study]({{ '/projects/rsse/' | relative_url }}) assumed synchronized users. In this project, each transmitter also has its own carrier frequency offset. That offset changes the phase of the received signal over time, making it harder to compare measurements across RIS configurations.

## What can a reconfigurable surface tell us?

Consider a direct path and a path reflected by the RIS. If they carry the same transmission, subtracting their arrival times cancels the unknown transmit time. The remaining delay difference depends on the geometry. The challenge is to identify the right pair of paths when transmissions overlap, or to locate a user when the direct path is blocked.

I built a waveform simulator and a prototype receiver to study this problem. I’m modeling the direct and RIS-reflected signals together and varying the surface configuration across measurements. My goal is to determine when the extra observations help the receiver resolve users and estimate their positions and offsets jointly.

## Testing indoor propagation

I’m extending the simulator with indoor ray tracing in NVIDIA Sionna RT. By varying room geometry, blockage, and user density, I can study when the RIS helps the receiver count and locate users and when those measurements remain ambiguous.
