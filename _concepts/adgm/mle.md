---
layout: "concept"
course: "adgm"
n: 2
slug: "mle"
title: "Maximum likelihood (MLE)"
gist: "Pick the parameters that make the training data most probable, which is the same as minimizing forward KL."
permalink: "/adgm/mle/"
source_label: "DEEP/GEN Issue 01, p. 4"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F01%20Likelihood%20%26%20Energy.pdf&p=4"
---

## The idea

Maximum likelihood picks the $$\theta$$ that makes the training data most probable. Expand the KL; the entropy of $$p_{\text{data}}$$ doesn't depend on $$\theta$$, so

$$\arg\max_\theta\ \mathbb{E}_{p_{\text{data}}}[\log p_\theta(x)] = \arg\min_\theta\ \mathrm{KL}(p_{\text{data}}\,\Vert\,p_\theta)$$

**MLE minimizes forward KL.** Must-derive result #1.

## Measuring it

$$\text{bpd} = \frac{\text{NLL}}{D \ln 2}$$

Bits per dimension: negative log-likelihood per pixel, in bits. Other metrics to know: NLL, FID, IS, precision/recall.

## Self-check

> **Why can a model have good likelihood but bad samples, and the reverse?** Likelihood rewards covering all the data; sample quality rewards precision. The two don't have to agree.

## Read and build

- CS236 lectures 1–2 · Prince, *Understanding Deep Learning*, Ch. 14
- Build: fit a Gaussian mixture to 2-D data with EM, then sample from it.

## My notes

<p class="empty">Nothing here yet.</p>
