---
layout: "concept"
course: "adgm"
n: 4
slug: "langevin"
title: "Langevin dynamics"
gist: "Roll downhill on log p, add a little noise; run it long enough and the samples come from p."
permalink: "/adgm/langevin/"
source_label: "DEEP/GEN Issue 01, p. 5"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F01%20Likelihood%20%26%20Energy.pdf&p=5"
---

## The update

$$x_{k+1} = x_k + \epsilon\,\nabla_x \log p(x_k) + \sqrt{2\epsilon}\,z, \qquad z \sim \mathcal{N}(0, I)$$

The **drift** term climbs toward high density. The **noise** term keeps it exploring, so it *samples* instead of just finding the peak.

## Why it's the default EBM sampler

The update needs only the gradient of $$\log p$$. For an energy model $$\nabla_x \log p(x) = -\nabla_x E(x)$$, so the partition function $$Z$$ disappears. Langevin comes back in diffusion models.

It belongs to the MCMC family the course covers: Langevin, Hamiltonian Monte Carlo (HMC) and Metropolis–Hastings.

## Watch out

Chains that run too few steps don't mix between modes. In EBM training this shows up as biased short-run chains.

## Build

Simulate it on a 2-D mixture of Gaussians in about 30 lines of PyTorch. Same week: Markov chains, stationary distributions, Brownian motion, what $$dx = f\,dt + g\,dW$$ means, Euler–Maruyama.

## My notes

<p class="empty">Nothing here yet.</p>
