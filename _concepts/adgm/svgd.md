---
layout: "concept"
course: "adgm"
n: 8
slug: "svgd"
title: "SVGD"
gist: "Stein variational gradient descent: particles pulled toward high density and pushed apart by a kernel."
permalink: "/adgm/svgd/"
source_label: "DEEP/GEN Issue 01, p. 8"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F01%20Likelihood%20%26%20Energy.pdf&p=8"
---

## Stein's identity

$$\mathbb{E}_{p}\big[s_p(x)\,f(x)^\top + \nabla_x f(x)\big] = 0, \qquad s_p = \nabla_x \log p$$

Holds for any nice $$f$$ and needs no $$Z$$.

## The update (must-derive #8)

$$\phi^*(x) = \mathbb{E}_{x'\sim q}\big[\underbrace{k(x',x)\,\nabla_{x'}\log p(x')}_{\text{driving force}} + \underbrace{\nabla_{x'} k(x',x)}_{\text{repulsive force}}\big]$$

- **Driving force:** kernel-weighted gradients pull particles toward high density.
- **Repulsive force:** the kernel gradient pushes particles apart so they spread over $$p$$.

Qiang Liu co-created SVGD and the kernel Stein discrepancy (KSD), a goodness-of-fit test built on the same identity. Expect both to be tested in depth.

## Self-check

> **What does the repulsive term do with only one particle?** Nothing. With an RBF kernel $$\nabla k(x,x) = 0$$, so SVGD reduces to gradient ascent on $$\log p$$: MAP estimation.

## Read and build

Liu & Wang, *Stein Variational Gradient Descent* (NeurIPS 2016) · Liu, Lee & Jordan, *Kernelized Stein Discrepancy* (ICML 2016). Build SVGD with an RBF kernel and the median-heuristic bandwidth on a 2-D banana distribution, and animate the particles.

## My notes

<p class="empty">Nothing here yet.</p>
