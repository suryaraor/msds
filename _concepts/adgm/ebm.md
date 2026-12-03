---
layout: "concept"
course: "adgm"
n: 5
slug: "ebm"
title: "Energy-based models"
gist: "Any network can be the energy; the price is a normalizing constant Z nobody can compute."
permalink: "/adgm/ebm/"
source_label: "DEEP/GEN Issue 01, p. 6"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F01%20Likelihood%20%26%20Energy.pdf&p=6"
---

## The model

$$p_\theta(x) = \frac{\exp(-E_\theta(x))}{Z_\theta}, \qquad Z_\theta = \int \exp(-E_\theta(x))\,dx$$

Low energy means high probability. $$Z$$ integrates over every possible $$x$$, so it is intractable in high dimensions: the likelihood can't be evaluated and plain MLE can't run directly.

## The trick that keeps coming back

$$\nabla_x \log p_\theta(x) = -\nabla_x E_\theta(x) - \underbrace{\nabla_x \log Z_\theta}_{=\,0}$$

$$Z$$ depends on $$\theta$$ but not on $$x$$, so the **score is free**. Langevin, SVGD and score matching all run on it.

## Five ways around Z

| Estimator | Needs | Note |
|---|---|---|
| MLE + MCMC | samples from $$p_\theta$$ | Exact gradient, but an MCMC chain at every step |
| Contrastive divergence | short chains | Cheap but biased |
| Score matching | $$\nabla s_\theta$$ | Matches $$\nabla \log p$$, which has no $$Z$$ |
| Denoising score matching | noisy data | Links EBMs to diffusion |
| NCE | a noise distribution | Classify data vs noise |

**In the master table:** exact likelihood no ($$Z$$ intractable) · sampling slow (MCMC) · failure mode: mixing, biased short-run chains.

## Read

Song & Kingma, *How to Train Your EBMs* (2021) · Du & Mordatch, *Implicit Generation and Generalization in EBMs* (2019) · CS236 notes.

## My notes

<p class="empty">Nothing here yet.</p>
