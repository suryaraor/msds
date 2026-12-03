---
layout: "concept"
course: "adgm"
n: 20
slug: "ar-lm"
title: "Autoregressive LMs"
gist: "Factor the likelihood with the chain rule: the likelihood is exact, the sampling is sequential."
permalink: "/adgm/ar-lm/"
source_label: "DEEP/GEN Issue 02, p. 7"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F02%20Adversaries%20%26%20Autoencoders.pdf&p=7"
---

## The model

$$\log p(x) = \sum_i \log p(x_i \mid x_{<i})$$

Exact likelihood with no bound and no $$Z$$. Training on cross-entropy with teacher forcing **is** MLE.

$$\text{perplexity} = \exp\Big(-\tfrac{1}{N}\textstyle\sum \log p\Big)$$

Transformers enforce the order with a **causal mask**: position $$i$$ can only attend to positions before it. Text is first split by **BPE** tokenization. Earlier autoregressive models did the same with pixels (PixelCNN) and audio (WaveNet).

**Exposure bias:** in training the model always sees true prefixes; at generation time it sees its own, mistakes included.

## Decoding strategies

| Strategy | What it does | Trade-off |
|---|---|---|
| Greedy | take the most likely token | deterministic; can loop |
| Beam | keep the k best partial sequences | higher probability, still bland |
| Temperature | sample from softmax(logits / T) | T trades diversity against coherence |
| Top-k | sample from the k most likely tokens | fixed k whatever the shape |
| Nucleus (top-p) | smallest set with mass ≥ p | adapts to how peaked p is |

## Self-check

> **Why is autoregressive likelihood exact but sampling sequential?** Each factor is a normalized softmax; each token needs the ones before it.
>
> **What does nucleus sampling fix that top-k does not?** A fixed k is too many when p is peaked and too few when it is flat.

Vaswani et al. (2017) · Holtzman et al., *Neural Text Degeneration* (2020) · Kaplan et al., *Scaling Laws* (2020).

## My notes

<p class="empty">Nothing here yet.</p>
