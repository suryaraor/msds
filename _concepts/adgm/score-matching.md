---
layout: "concept"
course: "adgm"
n: 7
slug: "score-matching"
title: "Score matching"
gist: "Learn the arrows, not the density: fit s(x) ≈ ∇ log p(x) with a loss that never needs the true score."
permalink: "/adgm/score-matching/"
source_label: "DEEP/GEN Issue 04, p. 3"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F04%20Diffusion%20%26%20Scores.pdf&p=3"
---

## Hyvärinen score matching (must-derive #6)

$$J(\theta) = \mathbb{E}_{p}\Big[\tfrac12\lVert s_\theta(x)\rVert^2 + \operatorname{tr}\big(\nabla_x s_\theta(x)\big)\Big]$$

Integration by parts swaps the unknown true score for a trace. The trace needs $$D$$ backward passes in high dimensions; **sliced** score matching projects onto random directions to estimate it cheaply.

## Denoising score matching (must-derive #7)

$$\mathbb{E}\,\Big\lVert s_\theta(\tilde x) + \frac{\tilde x - x}{\sigma^2}\Big\rVert^2, \qquad \tilde x = x + \sigma\epsilon$$

The target $$-(\tilde x - x)/\sigma^2 = -\epsilon/\sigma$$ is known because you added the noise yourself. That line is the whole of diffusion training: DDPM's $$\epsilon$$-prediction loss is the same objective up to scaling.

> "Regress onto the noise you added. That's the score."

## Self-check

> **Why does score matching not need Z?** $$\log Z$$ is constant in $$x$$, so $$\nabla_x$$ removes it. The loss only ever touches the score.

## My notes

<p class="empty">Nothing here yet.</p>
