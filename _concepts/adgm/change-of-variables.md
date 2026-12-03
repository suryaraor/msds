---
layout: "concept"
course: "adgm"
n: 3
slug: "change-of-variables"
title: "Change of variables"
gist: "Probability mass is conserved: stretch a region and its density drops by the Jacobian determinant."
permalink: "/adgm/change-of-variables/"
source_label: "DEEP/GEN Issue 03, p. 3"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F03%20Flows%20%26%20Transport.pdf&p=3"
---

## The formula (must-derive #11)

$$\log p_x(x) = \log p_z(f(x)) + \log\left\lvert\det \frac{\partial f}{\partial x}\right\rvert$$

$$f$$ maps data $$x$$ to noise $$z$$. Evaluate the noise density, then add the log-volume change. That $$\log\lvert\det J\rvert$$ term is the correction every flow pays to turn noise density into data density.

## Why it constrains the model

- It only works if $$f$$ is **invertible** and the Jacobian is **square**. That is why a flow must keep the dimension unchanged: the latent $$z$$ has as many dimensions as the data.
- A general determinant costs $$O(D^3)$$. Flows are designed so it's cheap: a **triangular** Jacobian has determinant equal to the product of its diagonal, so the log-det is a sum.
- In continuous time the same formula becomes a **trace** (see continuous normalizing flows).

## Self-check

> **Why must a flow keep the dimension unchanged?** The change-of-variables formula needs an invertible map with a square Jacobian.

## My notes

<p class="empty">Nothing here yet.</p>
