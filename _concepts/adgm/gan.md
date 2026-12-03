---
layout: "concept"
course: "adgm"
n: 9
slug: "gan"
title: "GAN minimax game"
gist: "A forger and a critic; plug in the best critic and the game becomes Jensen–Shannon divergence."
permalink: "/adgm/gan/"
source_label: "DEEP/GEN Issue 02, p. 3"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F02%20Adversaries%20%26%20Autoencoders.pdf&p=3"
---

## The game

$$\min_G \max_D\ V(G,D) = \mathbb{E}_{p_d}[\log D(x)] + \mathbb{E}_z[\log(1 - D(G(z)))]$$

$$D$$ wants to label real as 1 and fake as 0. $$G$$ wants $$D$$ fooled.

## The optimal critic (must-derive #9)

$$D^*(x) = \frac{p_d(x)}{p_d(x) + p_g(x)}, \qquad V(G, D^*) = -\log 4 + 2\,\mathrm{JSD}(p_d\,\Vert\,p_g)$$

Training $$G$$ against a perfect $$D$$ minimizes Jensen–Shannon divergence. $$-\log 4$$ is the value at the optimum, when $$p_g = p_d$$ and $$D^* = \tfrac12$$ everywhere.

## In practice

- **Non-saturating loss:** the generator maximizes $$\log D(G(z))$$ instead of minimizing $$\log(1 - D(G(z)))$$. Same fixed point, stronger gradients when $$D$$ easily rejects the fakes.
- **f-GAN** generalizes the trick: any f-divergence has a variational lower bound through the convex conjugate $$f^*$$.
- A GAN is an **implicit model**: it samples in one pass but can't evaluate a likelihood.

Goodfellow et al., 2014 · Nowozin et al., *f-GAN*, 2016.

## My notes

<p class="empty">Nothing here yet.</p>
