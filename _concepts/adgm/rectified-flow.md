---
layout: "concept"
course: "adgm"
n: 15
slug: "rectified-flow"
title: "Rectified flow & flow matching"
gist: "Learn a velocity field by plain regression on straight-line interpolations; reflow straightens the paths."
permalink: "/adgm/rectified-flow/"
source_label: "DEEP/GEN Issue 03, p. 7"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F03%20Flows%20%26%20Transport.pdf&p=7"
---

## The objective (must-derive #13)

$$X_t = t\,X_1 + (1 - t)\,X_0$$

$$\min_v\ \mathbb{E}\,\big\lVert (X_1 - X_0) - v(X_t, t)\big\rVert^2$$

Regress the velocity onto the straight-line direction from noise $$X_0$$ to data $$X_1$$. No adversary, no likelihood.

## Why it works

The straight lines from random pairs cross each other. The learned ODE can't cross itself, so it rewires the pairs: its paths keep the same marginals as the interpolation, and its transport cost never goes up.

## Reflow

Pair each $$X_0$$ with the $$X_1$$ the ODE sends it to, then train again. The new paths are straighter, and straight paths can be integrated in very few Euler steps.

## Self-check

> **Why do straighter paths need fewer ODE steps?** On a straight path with constant velocity one Euler step is exact. Curvature is what forces small steps.

Liu, Gong & Liu, *Flow Straight and Fast* (ICLR 2023) · Lipman et al., *Flow Matching for Generative Modeling* (2023). Build: a Gaussian → mixture before and after one reflow, sampled with one Euler step.

## My notes

<p class="empty">Nothing here yet.</p>
