---
layout: "concept"
course: "adgm"
n: 1
slug: "kl"
title: "KL divergence"
gist: "The yardstick for how far a model is from the data, and why its direction matters."
permalink: "/adgm/kl/"
source_label: "DEEP/GEN Issue 01, p. 4"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F01%20Likelihood%20%26%20Energy.pdf&p=4"
---

## The idea

$$\mathrm{KL}(p\,\Vert\,q) = \mathbb{E}_{p}\big[\log p(x) - \log q(x)\big]$$

KL is never negative (prove it with Jensen's inequality) and it is zero only when $$p = q$$. It is **not symmetric**, and that asymmetry matters:

- **Forward KL**, $$\mathrm{KL}(p_{\text{data}}\,\Vert\,p_\theta)$$, punishes the model for missing any region where data lives. The fit spreads out to cover every mode (*mode-covering*).
- **Reverse KL**, $$\mathrm{KL}(p_\theta\,\Vert\,p_{\text{data}})$$, punishes the model for putting mass where there is no data, so it locks onto one mode (*mode-seeking*).

## Closed form to know (must-derive #2)

$$\mathrm{KL}\big(\mathcal{N}(\mu,\sigma^2)\,\Vert\,\mathcal{N}(0,1)\big) = \tfrac12\left(\mu^2 + \sigma^2 - \log\sigma^2 - 1\right)$$

You reuse it in the VAE's ELBO. Derive it for the scalar and the diagonal case.

## Self-check

> **Which KL direction does MLE minimize?** Forward, $$\mathrm{KL}(p_{\text{data}}\,\Vert\,p_\theta)$$. It is mode-covering.

## My notes

<p class="empty">Nothing here yet.</p>
