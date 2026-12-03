---
layout: "concept"
course: "adgm"
n: 6
slug: "cd"
title: "Contrastive divergence"
gist: "Push energy down at the data, up at model samples, and keep the MCMC chains short."
permalink: "/adgm/cd/"
source_label: "DEEP/GEN Issue 01, p. 7"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F01%20Likelihood%20%26%20Energy.pdf&p=7"
---

## The gradient (must-derive #5)

$$\nabla_\theta \log p_\theta(x) = -\nabla_\theta E_\theta(x) + \mathbb{E}_{x'\sim p_\theta}\big[\nabla_\theta E_\theta(x')\big]$$

- **Positive phase:** lower the energy at the data point. Easy: it uses the training data.
- **Negative phase:** raise the energy at samples from the current model. Those need MCMC, usually Langevin.

## Three ways to get negative-phase samples

| Method | How | Trade-off |
|---|---|---|
| Full MCMC chain | run to convergence | Right gradient, far too slow per step |
| Contrastive divergence | a few steps started at the data | Cheap; samples haven't mixed, so the gradient is biased |
| Persistent chains | keep chains alive in a replay buffer | More total steps, no restart |

## The catch

A chain that hasn't mixed returns samples that aren't from $$p_\theta$$. Training then learns a model that matches the *sampler* instead of the data.

> **Self-check:** why do short-run MCMC chains bias EBM training?

## My notes

<p class="empty">Nothing here yet.</p>
