---
layout: "concept"
course: "adgm"
n: 11
slug: "mode-collapse"
title: "Mode collapse"
gist: "The generator covers only a few of the data's modes and keeps fooling the critic with them."
permalink: "/adgm/mode-collapse/"
source_label: "DEEP/GEN Issue 02, p. 5"
source_url: "https://suryarao.in/magazine/#read=data%2Fdeep-gen%2F02%20Adversaries%20%26%20Autoencoders.pdf&p=5"
---

## What it looks like

The test bed is the **8-Gaussian ring**: eight small clusters around a circle. A vanilla GAN often lands on a few of them and stays there. Training is unstable too: the two players chase each other instead of settling.

## Why metrics matter

- **FID** compares feature statistics of real and generated images.
- **Precision / recall** separate "samples look real" from "samples cover the data."

## In the master table

GAN: likelihood no (implicit) · sampling fast (one pass) · latent yes · main failure mode: mode collapse and instability.

## Architectures (high level)

DCGAN (convolutional generator and critic) · conditional GANs (generate given a label $$c$$) · StyleGAN.

## Build

Train a vanilla GAN and WGAN-GP on the 8-Gaussian ring. Watch mode collapse happen, then watch the fix work.

## My notes

<p class="empty">Nothing here yet.</p>
