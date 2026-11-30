---
title: "Data-driven model reduction of fluid sloshing with spectral submanifolds"
excerpt: "Reduced-order models of sloshing in a tank, learned from the measured free-surface elevation at a single point using spectral submanifolds (SSMs). A 2D SSM model reproduces the decaying sloshing motion with 1.13% error and recovers the experimental backbone curve."
date: 2025-04-19
info: "Young ERCOFTAC Graduate School · Montestigliano, Italy · April 2025"
authors: "Benjamin Musci, **Harshith Gowrachari**, Peter Kalmar, Yi Ting Char"
header:
  teaser: portfolio/fluid-sloshing-ssm.jpg
pdf: /files/FluidSloshingSSM_presentation.pdf
github: https://github.com/harshith-gowrachari/FluidSloshingSSM
share: false
---

![2D spectral submanifold and predicted sloshing decay](/images/portfolio/fluid-sloshing-ssm-results.jpg)

Group project at the Young ERCOFTAC Graduate School on *Data-Driven Model Reduction for Dynamical Systems* (Montestigliano, Italy, April 2025), with Benjamin Musci, Peter Kalmar and Yi Ting Char. Lectures by Prof. George Haller (ETH Zurich); school organised by Peter Schmid, Shervin Bagheri and Taraneh Sayadi.

Spectral submanifolds (SSMs) are very low-dimensional invariant manifolds that attract nearby trajectories and are tangent to spectral subspaces (eigenspaces) of a nonlinear system's linearisation at a steady state. Because the essential nonlinear dynamics take place on them, the dynamics restricted to an SSM give a reduced-order model that typical trajectories follow closely, whether they settle to a fixed point, a periodic or quasi-periodic motion, or a chaotic attractor.

Earlier work modelled sloshing from the horizontal position of the fluid's centre of mass ([Cenedese et al., *Nature Communications*, 2022](https://doi.org/10.1038/s41467-022-28518-y)). We instead used the elevation of the free surface at a single point in the tank, and built models through delay embedding, spectrogram-based truncation of the data, and SSM identification. At 200 mm from the wall, a 2D SSM with a 7th-order reduced model reproduced the unforced decay with a normalised mean trajectory error of 1.13%, and its backbone curve matched the one estimated from the experiment. Model quality depended on where the elevation was measured and on the truncation time; points about 200 mm from the walls gave accurate predictions.

<span class="pub-links">[PDF](/files/FluidSloshingSSM_presentation.pdf) [GitHub](https://github.com/harshith-gowrachari/FluidSloshingSSM)</span>
