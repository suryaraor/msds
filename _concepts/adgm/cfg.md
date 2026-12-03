---
layout: "concept"
course: "adgm"
n: 19
slug: "cfg"
title: "Classifier-free guidance"
gist: "One network trained with and without the condition, then pushed past the conditional prediction."
permalink: "/adgm/cfg/"
source_label: "DEEP/GEN Issue 04, p. 6"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F04%20Diffusion%20%26%20Scores.pdf&p=6"
---

## The formula

$$\tilde\epsilon = (1 + w)\,\epsilon_\theta(x, c) - w\,\epsilon_\theta(x)$$

$$w = 0$$ is the plain conditional model. Larger $$w$$ extrapolates away from the unconditional prediction.

## How it came about

**Classifier guidance** came first: add the gradient of a separate classifier, $$\nabla \log p(c\mid x)$$, to the score. It needs a classifier trained on noisy inputs.

**Classifier-free guidance** drops that classifier. During training the condition $$c$$ is sometimes blanked out, so the same network learns $$\epsilon_\theta(x, c)$$ and $$\epsilon_\theta(x)$$. At sampling time you mix the two with weight $$w$$.

## Self-check

> **What does a larger guidance weight w do?** Samples match the condition more closely and vary less: fidelity up, diversity down.

## Beyond the basics

EDM (Karras et al., 2022) · consistency models (Song et al., 2023) · rectified flow · latent diffusion (Rombach et al., 2022, Stable Diffusion).

Ho & Salimans, *Classifier-Free Diffusion Guidance* (2022).

## My notes

<p class="empty">Nothing here yet.</p>
