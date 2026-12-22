---
type: application
status: draft
updated: 2026-12-22
last_checked: 2026-12-22
tags: [engineering, structures, differential-equations, eigenvalues, history]
sources: [en.wikipedia.org (Euler's critical load), web.mst.edu (Euler history page, after Gere and Timoshenko), arXiv 2303.18126 (Bistafa), jimclifford.ca (text of Hodgkinson 1840), pmc.ncbi.nlm.nih.gov (Pomares et al. 2021)]
---

# Euler Buckling

**Hook:** Squeeze a plastic ruler from both ends. Nothing happens, nothing happens, then it suddenly bows sideways. In 1744 Euler worked out exactly when, and the answer is a differential equation that only has a curved solution at special loads.

## The setup

Take a long, thin column, pinned at both ends, and push down on it with a force *P*. If it bends sideways by *w*(*x*), the push creates a bending moment *Pw*, and beam theory says that moment equals −*EI w*″. Put them together:

$$EI\,w'' + P\,w = 0$$

*E* measures the material's stiffness and *I* (the second moment of area) measures how the cross-section resists bending.

## What the calculus tells you

- **Straight is always a solution.** *w* = 0 works for any load. The question is when a *bent* solution also exists.
- **Sines, and a catch.** The general solution is *w* = *A* cos(λ*x*) + *B* sin(λ*x*) with λ² = *P*/(*EI*). Both ends pinned forces *A* = 0 and sin(λ*L*) = 0, so λ*L* must be a multiple of π. Only special loads allow a bend: an [[Glossary#Eigenvalue|eigenvalue]] problem.
- **The first one is the danger.** The smallest is **Euler's critical load**, *P*cr = π²*EI* / *L*². The buckled shape is half a sine wave.
- **Length hurts, squared.** Double the length and the column buckles at a quarter of the load. Other end conditions (a fixed end, a free end) swap *L* for an "effective length" *KL*; the form of the formula stays the same.

## The fine print

The formula assumes a perfectly straight, uniform, slender column loaded exactly down its axis, which stays below its yield stress. Short, stubby columns crush before they buckle; for those, engineers use other rules, such as J. B. Johnson's 1893 parabolic formula. Real columns are never perfect, so design codes add safety factors.

## A little history

Euler derived the critical load in 1744, in *Methodus inveniendi lineas curvas*, his book on the [[Glossary#Calculus of variations|calculus of variations]]. A class page at Missouri S&T, drawing on Gere and Timoshenko's *Mechanics of Materials*, credits him as the first to derive it and the first to solve the related "elastica" problem of a bent elastic rod.

**The buckling formula was a by-product.** Sylvio Bistafa's history (an arXiv preprint, 2023) traces the chain:

- **1690-91:** Jacob Bernoulli challenges mathematicians to find the shape of a hanging cord, then poses the **[[Glossary#Elastica|elastica]]**: the shape of a bent elastic strip.
- **October 1742:** Daniel Bernoulli writes to Euler suggesting the elastica is the shape that **minimizes the bending energy**, roughly the integral of 1/*R*² along the strip, where *R* is the radius of curvature. He reached a fourth-order equation he could not solve.
- **1744:** Euler solves it in an appendix, *De curvis elasticis*, sorting the bent shapes into **nine classes**. The column formula drops out of the simplest case, a nearly straight strip on the edge of bending. The full shapes need elliptic integrals.

**Then engineers tested it.** The theory met the iron nearly a century later:

- **1840:** Eaton Hodgkinson, in a paper read to the Royal Society, reports breaking a long series of cast-iron pillars. Euler's theory says strength falls as length **squared**; his cast iron followed roughly the **1.7th** power, though long wrought-iron pillars came close to Euler's square. Flat-ended pillars held about three times as much as round-ended ones. He also could not find Euler's sudden moment of buckling: real pillars started to bend slightly under very small loads.
- **1889:** Friedrich Engesser and Armand Considère independently patch the formula for stockier columns, where the metal starts to yield: replace the stiffness *E* with a reduced value. Engesser's choice, the **tangent modulus**, is the *slope* of the stress-strain curve at that load, a derivative.
- **1946-47:** After decades of rival versions, F. R. Shanley argues that the tangent modulus is the right one to use for the load where bending begins.

## Go deeper

- [Euler's critical load](https://en.wikipedia.org/wiki/Euler%27s_critical_load), Wikipedia. The derivation, the assumptions, and the general fourth-order version for other end conditions. Free.
- [Leonhard Euler](https://web.mst.edu/jthomas/classes/2211/lessons/history/euler/index.html), Missouri S&T mechanics course history page. Short. Free.
- [Euler's variational approach to the elastica](https://arxiv.org/abs/2303.18126), Sylvio R. Bistafa (arXiv preprint, 2023, no journal listed). The 1690-1744 story, with Euler's figures. Free. (checked 2026-12-12)
- The classic English translation of Euler's appendix is Oldfather, Ellis, and Brown, "Leonhard Euler's Elastic Curves," *Isis* 20 (1933), pp. 72-160 (on JSTOR, subscription).

- [Experimental Researches on the Strength of Pillars of Cast Iron](https://jimclifford.ca/philosophical-transactions-ocr-1665-1869/articles/jstor-108229/), Eaton Hodgkinson, *Philosophical Transactions* (1840), as machine-read text, so expect scanning errors in the numbers. Free. (checked 2026-12-22)
- [Safety Issues in Buckling of Steel Structures](https://pmc.ncbi.nlm.nih.gov/articles/PMC8618944), Pomares et al. (2021). Its introduction sums up the story from Euler to Shanley. Free. (checked 2026-12-22)

## Next stop

- [[PID Controller]]: the other engineering classic on the shelf
- [[Basel Problem]]: Euler again, and π² again, this time from an infinite sum
- [[Glossary#Fourier series]]: the same sine waves, used to build any periodic signal
- [[Applications]]
