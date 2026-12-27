---
type: concept
status: draft
updated: 2026-12-27
last_checked: 2026-12-11
tags: [strange-calculi, stochastic-calculus, probability, finance]
sources: [mathunion.org, ocw.mit.edu, nualart.ku.edu]
---

# Stochastic Calculus

**Hook:** Ordinary calculus needs curves smooth enough to have a slope. A pollen grain jostled by water molecules traces a path with no slope anywhere. Kiyosi Itô built a calculus for it anyway.

## The problem

**[[Glossary#Brownian motion|Brownian motion]]** is the jittery random path of a small particle being hit by invisible molecules. As a mathematical object it is strange:

- It is **nowhere differentiable**, so there is no slope at any point.
- Over any stretch of time its path has **infinite length**.
- Its typical distance from the start grows like the **square root of time**, not like time itself.

So if a quantity is pushed by both ordinary forces and random kicks, the usual derivative breaks down.

## Itô's fix

Starting in the 1940s, **[[Kiyosi Ito|Kiyosi Itô]]** (1915–2008) developed **stochastic analysis**: a way to define integrals against random paths and to write **stochastic differential equations** (SDEs). An SDE is a differential equation that includes a noise term.

The key change is to the chain rule. Over a short time *dt*, a random kick is about the size of √*dt*. Its square is about *dt*, which is too big to throw away. **Itô's formula** is the chain rule with an extra second-derivative term that captures this. Shorthand: (*dB*)² = *dt*.

## Why it matters

- **Finance:** option pricing grew out of Itô's ideas. See [[Black-Scholes Equation]].
- **Biology:** random changes in population size and gene frequencies, for example the chance that a gene takes over a population.
- **Physics and engineering:** noisy signals, and controlling systems that are pushed around at random.
- **AI image generators:** [[Diffusion Models]] turn static into pictures by running a noise-adding SDE backwards.

In 2006 Itô became the first winner of the **Gauss Prize** for applications of mathematics, "for laying the foundations of the theory of Stochastic Differential Equations and Stochastic Analysis." In his thank-you remarks he said that, since he worked in pure mathematics, the award was unexpected.

## Further out: Malliavin calculus

Itô's calculus integrates *along* a random path. **Malliavin calculus** differentiates *with respect to* the path itself: nudge the whole random path a little and ask how an outcome responds. David Nualart's course notes call it "a stochastic calculus of variations" on Brownian paths, introduced by **Paul Malliavin** in the 1970s to give a probabilistic proof of Hörmander's hypoellipticity theorem (roughly: when noise spreads out enough to give smooth probability densities). Its main tools are a derivative and an integration-by-parts rule. Today it is used to prove those densities exist and are smooth, and, through Stein's method, to measure how close a random quantity is to a bell curve.

**The one-line version:** on a single bell-curve variable, the derivative is *f*′, its partner is *xf* − *f*′, and integration by parts against the bell curve links the two. Apply the partner repeatedly to 1 and the Hermite polynomials fall out: *x*, *x*² − 1, *x*³ − 3*x*, ...

## Go deeper

- [MIT 18.642, Week 14: Stochastic calculus](https://ocw.mit.edu/courses/18-642-topics-in-mathematics-with-applications-in-finance-fall-2024/pages/week-14/), MIT OpenCourseWare (Fall 2024). Two lectures on Itô integrals, Itô's formula, and SDEs, ending with the Black-Scholes equation. Video and slides. Free (CC BY-NC-SA). Assumes probability and multivariable calculus.
- [Malliavin Calculus and Normal Approximations](https://nualart.ku.edu/sites/nualart/files/documents/updated/Course_Malliavin_Calculus_accessible.pdf), David Nualart (University of Kansas), course notes (free PDF). Starts with the one-variable bell-curve case above. Graduate level.
- [Gauss Prize 2006](https://www.mathunion.org/imu-awards/carl-friedrich-gauss-prize/carl-friedrich-gauss-prize-applications-mathematics-2006), International Mathematical Union. Citation and press releases. The [popular press release](https://www.maths.tcd.ie/EMIS/mirror/IMU/medals/2006/gauss_popular_eng.pdf) (mirror) explains Itô's work with no equations.

## Next stop

- [[Black-Scholes Equation]]: the most famous application
- [[Rough Paths]]: how Terry Lyons made the theory work path by path
- [[Martin Hairer]]: random noise in space as well as time
- [[Fractional Calculus]]: a different way of stretching the derivative
- [[SIR Epidemic Model]]: a deterministic model that stochastic versions add noise to
- [[Diffusion Models]]: SDEs at work in generative AI
- [[Weierstrass Function]]: the 1872 ancestor of curves with no slope anywhere
- [[Frontiers]]
