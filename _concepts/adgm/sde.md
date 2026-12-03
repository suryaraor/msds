---
layout: "concept"
course: "adgm"
n: 18
slug: "sde"
title: "Score SDEs & the PF-ODE"
gist: "In continuous time noising is an SDE; its reverse needs only the score and has a deterministic ODE twin."
permalink: "/adgm/sde/"
source_label: "DEEP/GEN Issue 04, p. 5"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F04%20Diffusion%20%26%20Scores.pdf&p=5"
---

## The three equations (must-derive #15)

$$\text{forward:}\quad dx = f\,dt + g\,dW$$

$$\text{reverse:}\quad dx = \big[f - g^2\,\nabla_x \log p_t(x)\big]\,dt + g\,d\bar W$$

$$\text{PF-ODE:}\quad dx = \big[f - \tfrac12 g^2\,\nabla_x \log p_t(x)\big]\,dt$$

The probability-flow ODE has the same marginals $$p_t$$ as the SDE, with no noise.

**VP** (variance preserving) is DDPM in continuous time. **VE** (variance exploding) adds noise without shrinking the signal.

## The unification

DDPM $$\epsilon$$-prediction, denoising score matching and SDE score estimation train the same thing up to scaling: an estimate of $$\nabla \log p_t$$.

| Sampler | Type | Note |
|---|---|---|
| Reverse SDE | stochastic | many steps |
| PF-ODE | deterministic | exact likelihood |
| DDIM | deterministic | skips steps |

## Self-check

> **Why can the PF-ODE compute exact likelihoods?** It is a continuous flow, so the CNF trace formula applies.

Song et al., *Score-Based Generative Modeling through SDEs* (ICLR 2021) · Yang Song, *Estimating Gradients of the Data Distribution* (blog).

## My notes

<p class="empty">Nothing here yet.</p>
