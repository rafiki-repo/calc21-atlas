---
type: story
status: draft
updated: 2027-01-01
last_checked: 2026-11-30
tags: [history, rigor, continuity, differentiability, fractals]
sources: [mathshistory.st-andrews.ac.uk (Weierstrass), quantamagazine.org (Jan 23, 2025), en.wikipedia.org (Weierstrass function), math.cmu.edu (Tice notes)]
---

# Weierstrass Function

**Hook:** In 1872 a Berlin professor showed the world a curve that is unbroken everywhere and has a slope nowhere. A leading French mathematician called such functions a "deplorable evil." Today functions like it model stock prices.

## The belief it broke

Most 19th-century mathematicians assumed a [[Glossary#Continuity|continuous]] function could fail to have a slope only at a few isolated corner points, like |*x*| at 0. *Quanta* reports that **André-Marie Ampère** claimed a proof of this in 1806, and it went unchallenged for decades.

## The monster

On **18 July 1872**, **Karl Weierstrass** presented a counterexample to the Royal Prussian Academy of Sciences in Berlin:

> *W*(*x*) = Σ *a*ⁿ cos(*b*ⁿπ*x*), summed over *n* = 0, 1, 2, ...

Here 0 < *a* < 1, *b* is an odd whole number, and *ab* > 1 + 3π/2. Each new cosine wave is smaller (shrinking by *a*) but wigglier (faster by *b*). Because the waves shrink, the sum converges to a continuous curve. Because the wiggles speed up faster than they shrink, no tangent line ever settles: the function is **continuous everywhere and [[Glossary#Differentiable|differentiable]] nowhere**. Zoom in anywhere and it still looks jagged.

## The reaction

- **Henri Poincaré** called it "an outrage against common sense" and **Charles Hermite** a "deplorable evil" (translations as quoted by *Quanta*). Others waved it off as useless.
- **It was not quite the first.** Bernard **Bolzano** built a similar function around 1831, but it was published only in 1922. **Riemann** had suggested an example in 1861, but MacTutor notes that his candidate does have a derivative at some points.

## Why it still matters

- **Rigor.** It showed that intuition about curves cannot be trusted, which pushed calculus toward exact definitions. *Quanta* credits Weierstrass with recasting the vague wording of [[Cauchy and Bolzano]] for [[Glossary#Limit|limits]] and continuity as precise formulas, and MacTutor quotes him being called "the father of modern analysis."
- **Monsters are normal.** In 1931 **Stefan Banach** proved that, in a precise sense, a *typical* continuous function is nowhere differentiable. The smooth functions of textbooks are the rare ones.
- **Fractals before the word.** The graph is roughly self-similar. Its fractal ([[Glossary#Hausdorff dimension|Hausdorff]]) dimension had been conjectured to be 2 + log_*b*(*a*), and Weixiao Shen proved it in 2018.
- **Randomness.** Paths of [[Glossary#Brownian motion|Brownian motion]], the model behind stock prices and diffusing particles, are also continuous and nowhere differentiable. Handling them needed a new calculus: see [[Stochastic Calculus]] and [[Rough Paths]].

## A side note on the man

Weierstrass taught at secondary schools until he was about 40, and later recalled the "unending dreariness and boredom" of those years. In Berlin, he privately taught Sofia Kovalevskaya, since women could not enrol at the university (MacTutor).

## Go deeper

- [The Jagged, Monstrous Function That Broke Calculus](https://www.quantamagazine.org/the-jagged-monstrous-function-that-broke-calculus-20250123/), *Quanta Magazine* (Jan 2025). A readable history, with animations. Free.
- [Monstrous Functions](https://www.math.cmu.edu/~iantice/notes/monstrous_functions.pdf), Ian Tice, CMU Math Club talk notes (2018). A full proof for a variant of the function, at undergraduate analysis level. Free PDF.
- [Weierstrass](https://mathshistory.st-andrews.ac.uk/Biographies/Weierstrass/), MacTutor biography. Free.

## Next stop

- [[Do Fourier Series Converge]]: when adding up waves gives back the function, and when it fails
- [[Calculus on Fractals]]: what calculus does when there is no tangent line
- [[Riemann and the Integral]]: a monster from 1854 that jumps everywhere and still has an area
- [[Cauchy and Bolzano]]: the first definitions of limit and continuity, 50 years earlier
- [[Cavalieri and Fermat]]: the loose "infinitely thin" methods that rigor had to clean up
- [[Stochastic Calculus]]: calculus for paths that look like this one
- [[Space-Filling Curves]]: the next monster, 18 years later: a curve that fills a square
- [[Nonstandard Analysis]]: a different, 20th-century answer to the rigor problem
- [[Stories]]
