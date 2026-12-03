---
layout: "concept"
course: "adgm"
n: 13
slug: "cnf"
title: "Continuous normalizing flows"
gist: "Infinitely many layers, one ODE: a network gives the velocity and the determinant becomes a trace."
permalink: "/adgm/cnf/"
source_label: "DEEP/GEN Issue 03, p. 5"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F03%20Flows%20%26%20Transport.pdf&p=5"
---

## The model

$$\frac{dx}{dt} = v_\theta(x, t)$$

Neural ODE (Chen et al., 2018): the network gives the velocity, an ODE solver gives the path.

## Instantaneous change of variables (must-derive #12)

$$\frac{d \log p(x_t)}{dt} = -\operatorname{tr}\left(\frac{\partial v}{\partial x}\right)$$

A discrete flow pays for a determinant at every layer; in continuous time the log-density changes at the rate of the divergence of the velocity field.

## Hutchinson's trace estimator

$$\mathbb{E}\big[\epsilon^\top A\,\epsilon\big] = \operatorname{tr}(A) \quad \text{when } \operatorname{Cov}(\epsilon) = I$$

One vector–Jacobian product with a random $$\epsilon$$ estimates the trace without bias. FFJORD uses it to avoid building the full Jacobian.

## The catch

Curved paths need many small ODE steps, which is slow. Rectified flow is about making the paths straight.

## My notes

<p class="empty">Nothing here yet.</p>
