---
type: concept
status: draft
updated: 2026-12-27
last_checked: 2026-11-29
tags: [strange-calculi, rough-paths, stochastic-calculus, machine-learning]
sources: [hairer.org (Friz & Hairer), mathunion.org, maths.ox.ac.uk, arXiv 1603.03788, arXiv 2206.14674]
---

# Rough Paths

**Hook:** Itô's calculus handles random paths, but it is fragile: replace the noise with a smooth look-alike that seems perfectly reasonable, and the answers can head somewhere else. In the 1990s Terry Lyons fixed this by recording one extra thing about the path: the area it sweeps out.

## The problem

To solve an equation driven by a signal *X* you need integrals like ∫ *Y* d*X*.

- **Young's limit (1936).** L. C. Young showed this integral makes sense if the two paths are rough but not *too* rough: in technical terms, their Hölder exponents must add up to more than 1.
- **Brownian motion misses the cut.** A [[Glossary#Brownian motion|Brownian]] path has Hölder exponent just below ½, so ½ + ½ falls short.
- **Itô's workaround is probabilistic.** [[Stochastic Calculus]] defines the integral on average, using probability. That works, but the solution is not a continuous function of the noise. Friz and Hairer's textbook shows that no reasonable way of measuring the distance between paths makes it continuous. In their words, solving such equations is "an analytically ill-posed task."

## Lyons' fix

**Don't feed the equation the path alone. Feed it the path plus its iterated integrals**: for two coordinates, roughly the signed **area** the path sweeps out between two times. A path bundled with this extra data is a **rough path**.

With that bundle, the solution becomes a deterministic, *continuous* function of the input. All the randomness, and the choice between Itô and Stratonovich conventions, is moved into building the area term. Friz and Hairer call Lyons' 1998 paper the landmark of the theory, which he developed through the mid-1990s.

## What grew out of it

- **Regularity structures.** [[Martin Hairer]] extended the ideas to random *partial* differential equations that previously had no meaning, such as the KPZ equation for growing interfaces. His 2014 Fields Medal citation names "the creation of a theory of regularity structures."
- **Signatures in machine learning.** The **signature** of a path is the full list of its iterated integrals. K. T. Chen studied it in the 1950s. It works as a set of features for streams of data such as pen strokes, sensor readings, or price series. Chevyrev and Kormilitzin's primer demonstrates it on handwritten digits.

Lyons is the Wallis Professor of Mathematics at Oxford, and his recent work centres on signature methods for data.

## Go deeper (checked 2026-11-29)

- [A Primer on the Signature Method in Machine Learning](https://arxiv.org/abs/1603.03788), Ilya Chevyrev and Andrey Kormilitzin (arXiv, 2016, revised 2025). The gentlest entry point: assumes only real analysis and integration, with worked examples.
- [Signature Methods in Machine Learning](https://arxiv.org/abs/2206.14674), Terry Lyons and Andrew McLeod (arXiv survey, accepted by *EMS Surveys in Mathematical Sciences*). Examples with online notebooks.
- [A Course on Rough Paths](https://hairer.org/notes/RoughPaths.pdf), Peter Friz and Martin Hairer (2nd ed., Springer Universitext, 2020; commercial book, with a PDF posted on Hairer's site). Chapter 1 gives the problem and the fix; graduate level.
- [Fields Medals 2014](https://www.mathunion.org/imu-awards/fields-medal/fields-medals-2014), International Mathematical Union: Hairer's citation.

## Next stop

- [[Stochastic Calculus]]: the Itô calculus that rough paths rebuild pathwise
- [[Kiyosi Ito|Kiyosi Itô]]: the founder whose integral needs the extra area term
- [[Martin Hairer]]: who carried the idea to partial differential equations
- [[Diffusion Models]]: another place where noisy differential equations meet machine learning
- [[Frontiers]]
