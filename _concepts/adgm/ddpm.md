---
layout: "concept"
course: "adgm"
n: 17
slug: "ddpm"
title: "DDPM & DDIM"
gist: "Destroy data slowly with Gaussian noise, train a network to predict the noise, rebuild step by step."
permalink: "/adgm/ddpm/"
source_label: "DEEP/GEN Issue 04, p. 4"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F04%20Diffusion%20%26%20Scores.pdf&p=4"
---

## Forward process

$$q(x_t \mid x_0) = \mathcal{N}\big(\sqrt{\bar\alpha_t}\,x_0,\ (1 - \bar\alpha_t)\,I\big), \qquad \bar\alpha_t = \textstyle\prod_{s\le t}(1 - \beta_s)$$

Jump to any step in closed form. The noise schedule decides how fast signal turns into noise.

## Training (must-derive #14)

$$L = \mathbb{E}\,\big\lVert \epsilon - \epsilon_\theta(x_t, t)\big\rVert^2$$

Predict the noise that was added. Noise prediction is a scaled score:

$$\nabla \log p_t(x_t) \approx -\frac{\epsilon_\theta(x_t,t)}{\sqrt{1 - \bar\alpha_t}}$$

## DDIM

Keeps the trained network but makes the reverse process deterministic, so it can skip steps.

## Self-check

> **How is a diffusion model a hierarchical VAE?** Each $$x_t$$ is a latent; the forward process is a fixed encoder, and training maximizes an ELBO.

Ho, Jain & Abbeel, *DDPM* (2020) · Song, Meng & Ermon, *DDIM* (2021) · Lilian Weng, *What are Diffusion Models?* Build: a tiny DDPM on 2-D data; compare step counts with rectified flow.

## My notes

<p class="empty">Nothing here yet.</p>
