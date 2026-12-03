---
layout: "concept"
course: "adgm"
n: 12
slug: "flows"
title: "Normalizing flows"
gist: "Stack invertible layers with cheap Jacobians; coupling layers are the workhorse."
permalink: "/adgm/flows/"
source_label: "DEEP/GEN Issue 03, p. 4"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F03%20Flows%20%26%20Transport.pdf&p=4"
---

## The affine coupling layer (RealNVP)

$$y_1 = x_1, \qquad y_2 = x_2 \odot \exp\big(s(x_1)\big) + t(x_1)$$

Half the dimensions pass through unchanged; the other half get scaled and shifted by functions of the first half. The Jacobian is triangular, so

$$\log\left\lvert\det J\right\rvert = \textstyle\sum s(x_1)$$

and the inverse is one subtraction and one division. $$s$$ and $$t$$ can be any network; they are never inverted. NICE used additive coupling, RealNVP added the scale, Glow added actnorm and invertible 1×1 convolutions.

## The architecture table

| Family | Examples | Density | Sampling | Jacobian |
|---|---|---|---|---|
| Coupling | NICE · RealNVP · Glow | Fast | Fast | Block triangular |
| Autoregressive | MAF · IAF | MAF fast / IAF slow | MAF slow / IAF fast | Triangular |
| Residual | invertible ResNets | Estimated log-det | Fixed-point inverse | Dense |
| Continuous | Neural ODE · FFJORD | ODE solve + trace | ODE solve | Trace replaces det |

## Self-check

> **Why is MAF slow to sample from?** Each dimension needs the ones before it, so sampling runs $$D$$ sequential passes. Density evaluation is one pass.

Dinh et al., *RealNVP* (2017) · Kingma & Dhariwal, *Glow* (2018) · Papamakarios et al., NF survey (2021). Build: RealNVP on 2-D two-moons.

## My notes

<p class="empty">Nothing here yet.</p>
