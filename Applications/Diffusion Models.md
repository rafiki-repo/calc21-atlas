---
type: application
status: draft
updated: 2026-12-06
last_checked: 2026-12-06
tags: [machine-learning, stochastic-calculus, differential-equations, generative-ai]
sources: [arxiv.org (2011.13456, 2006.11239, 2112.10752, 2210.02747, 2403.03206), yang-song.net, github.com/CompVis]
---

# Diffusion Models

**Hook:** Many AI image generators work by taking a picture, dissolving it into static, and learning to run the film backwards. The "backwards" part is a stochastic differential equation.

## The idea

1. **Forward: add noise.** Take a real image and add a little random noise, over and over, until only static is left. Written as a continuous process, this is a **[[Glossary#Stochastic differential equation (SDE)|stochastic differential equation]]**: an ordinary drift plus random kicks, the same kind of equation as in [[Stochastic Calculus]].
2. **Backward: remove it.** A 1982 result by Anderson (cited by Song et al.) says the time-reversed process is also an SDE. The only thing it needs that you don't already know is the **score**: the [[Glossary#Gradient|gradient]] of the log-probability of the noisy images at each moment. Roughly, an arrow pointing toward "more like a real image."
3. **Learn the arrow.** Train a neural network to estimate the score, then start from fresh static and step the reverse SDE forward with a numerical solver, much like **Euler's method** with dice. Out comes a new image.

The same paper shows there is also a **non-random ODE** (the "probability flow") that turns noise into images along the same distributions, which allows exact likelihood calculations.

## The papers behind it

- **2020: DDPM.** Jonathan Ho, Ajay Jain, and Pieter Abbeel, "Denoising Diffusion Probabilistic Models" (arXiv preprint). Its abstract says the models are "inspired by considerations from nonequilibrium thermodynamics."
- **2021: the SDE view.** Yang Song and five co-authors, "Score-Based Generative Modeling through Stochastic Differential Equations" (ICLR 2021, oral). It unified earlier noise-and-denoise methods as discretizations of one SDE picture.
- **2022: making it cheap.** Robin Rombach and co-authors, "High-Resolution Image Synthesis with Latent Diffusion Models" (CVPR 2022), ran diffusion in a compressed "latent" space. The **Stable Diffusion** repository describes itself as a latent text-to-image diffusion model built on that work, with Stability AI and Runway.
- **2022-24: drop the randomness.** Flow matching (Lipman and four co-authors, arXiv 2022) trains a network to follow a plain **ordinary** differential equation, a [[Glossary#Vector field|vector field]] that carries noise to data, and treats the usual diffusion paths as one special case. *Rectified flow* takes the simplest path, a straight line between noise and image; Esser and 16 co-authors (arXiv, 2024) report that at scale it beat standard diffusion setups for text-to-image generation. Generating an image is then a job for an off-the-shelf ODE solver.

## The fine print

The calculus is clean; the practice is engineering. Results depend heavily on network design, training data, and how the reverse equation is discretized. Image quality is reported with benchmark scores (FID, Inception score) that measure resemblance to training data, not correctness.

## Go deeper

- [Generative Modeling by Estimating Gradients of the Data Distribution](https://yang-song.net/blog/2021/score/), Yang Song's blog: the score, noise levels, and the reverse SDE, with animations. Free; assumes some probability.
- [Song et al. (2021) on arXiv](https://arxiv.org/abs/2011.13456): the primary paper.
- [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747), Lipman et al., arXiv 2022, and [Scaling Rectified Flow Transformers](https://arxiv.org/abs/2403.03206), Esser et al., arXiv 2024: the ODE-only route (checked 2026-12-06).

## Next stop

- [[Stochastic Calculus]]: Itô's calculus for random paths, the language of step 1
- [[Backpropagation and the Chain Rule]]: how the score network gets trained
- [[Physics-Informed Neural Networks]]: another place where networks and differential equations meet
- [[Applications]]
