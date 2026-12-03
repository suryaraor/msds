---
layout: "concept"
course: "adgm"
n: 16
slug: "vae"
title: "ELBO & VAEs"
gist: "Train an encoder and decoder together by maximizing a lower bound you can backprop through."
permalink: "/adgm/vae/"
source_label: "DEEP/GEN Issue 02, p. 6"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F02%20Adversaries%20%26%20Autoencoders.pdf&p=6"
---

## The decomposition (must-derive #3)

$$\log p(x) = \underbrace{\mathbb{E}_{q}[\log p(x\mid z)] - \mathrm{KL}\big(q(z\mid x)\,\Vert\,p(z)\big)}_{\text{ELBO}} + \underbrace{\mathrm{KL}\big(q(z\mid x)\,\Vert\,p(z\mid x)\big)}_{\text{gap}}$$

Reconstruction minus a pull toward the prior. The gap is zero when $$q$$ equals the true posterior. With Gaussians the prior KL has the closed form from the KL page.

## Reparameterization trick (must-derive #4)

$$z = \mu + \sigma \odot \epsilon, \qquad \epsilon \sim \mathcal{N}(0, I)$$

The sample is now a differentiable function of $$\mu$$ and $$\sigma$$, so the gradient flows through it, with lower variance than the score-function (REINFORCE) estimator.

**Amortized inference:** one encoder serves every $$x$$ instead of fitting $$q$$ per data point. The cost is the amortization gap.

## The family

- **β-VAE** weights the KL by β (disentanglement).
- **IWAE** uses importance-weighted samples for a tighter bound.
- **VQ-VAE** has discrete latents, trained with a straight-through estimator.
- Latent spaces become the basis of latent diffusion.

**Posterior collapse:** the decoder ignores $$z$$. Fixes: KL annealing, free bits, a weaker decoder.

> **Self-check:** why are VAE samples blurry?

## My notes

<p class="empty">Nothing here yet.</p>
