---
layout: "concept"
course: "adgm"
n: 14
slug: "ot"
title: "Optimal transport"
gist: "The cheapest way to reshape one distribution into another: move the sand, pay by the mile."
permalink: "/adgm/ot/"
source_label: "DEEP/GEN Issue 03, p. 6"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F03%20Flows%20%26%20Transport.pdf&p=6"
---

## Two formulations

**Monge:** find a map $$T$$ that pushes $$\mu$$ onto $$\nu$$ and minimizes $$\mathbb{E}\lVert x - T(x)\rVert$$. Each grain goes to exactly one place, so mass can't split.

**Kantorovich:** find a joint distribution (coupling) $$\pi(x, y)$$ with marginals $$\mu$$ and $$\nu$$ that minimizes $$\mathbb{E}_\pi[\text{cost}(x,y)]$$. Mass may split, which makes it a linear program.

## Displacement interpolation

Every grain moves along a straight line from its start to its destination under the optimal plan. Halfway through, you get a distribution halfway between $$\mu$$ and $$\nu$$. Rectified flow builds on that straight-line picture.

## Links

The Wasserstein-1 distance from WGAN is the OT cost with distance as the cost; its dual is the WGAN critic.

> Notes sheet: write the Monge and Kantorovich definitions side by side, with their conditions.

## My notes

<p class="empty">Nothing here yet.</p>
