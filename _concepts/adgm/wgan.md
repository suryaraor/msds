---
layout: "concept"
course: "adgm"
n: 10
slug: "wgan"
title: "Wasserstein GAN (WGAN-GP)"
gist: "When real and fake don't overlap, JSD goes flat; Wasserstein distance keeps giving a gradient."
permalink: "/adgm/wgan/"
source_label: "DEEP/GEN Issue 02, p. 4"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F02%20Adversaries%20%26%20Autoencoders.pdf&p=4"
---

## Kantorovich–Rubinstein duality (must-derive #10)

$$W(p, q) = \sup_{\lVert f\rVert_L \le 1}\ \mathbb{E}_p[f] - \mathbb{E}_q[f]$$

The critic $$f$$ must be 1-Lipschitz.

## The classic toy case

Real data sits at 0 and the generator at $$\theta$$. For any $$\theta \ne 0$$ the supports don't overlap, so $$\mathrm{JSD} = \log 2$$ whatever $$\theta$$ is, and its gradient is zero. $$W = \lvert\theta\rvert$$ still says which way to move.

## Keeping the critic Lipschitz

| Method | Paper | How |
|---|---|---|
| Weight clipping | original WGAN (Arjovsky et al., 2017) | Clamp every weight to a small box |
| Gradient penalty | WGAN-GP (Gulrajani et al., 2017) | $$\lambda\,\mathbb{E}_{\hat x}\big(\lVert\nabla D(\hat x)\rVert - 1\big)^2$$ at random interpolates $$\hat x$$ |
| Spectral norm | Miyato et al., 2018 | Divide each layer by its top singular value |

## The GAN loss table

| Loss | Divergence | When D is perfect |
|---|---|---|
| Original (minimax) | JSD | Gradient vanishes |
| Non-saturating | same fixed point | Stronger early gradients |
| WGAN | W (Lipschitz critic) | Still useful when supports don't overlap |

## My notes

<p class="empty">Nothing here yet.</p>
