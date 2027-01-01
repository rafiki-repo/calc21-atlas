---
type: open-problem
status: draft
updated: 2027-01-01
last_checked: 2026-12-26
aliases: ["Square peg problem", "Toeplitz conjecture"]
tags: [geometry, curves, continuity, integrals, limits]
sources: [en.wikipedia.org, quantamagazine.org, arxiv.org, terrytao.wordpress.com]
---

# Inscribed Square Problem

**Hook:** Draw any loop that doesn't cross itself, as wobbly as you like. Are there always four points on it that make a perfect square? Otto Toeplitz asked in 1911. For every loop you could draw by hand, the answer is yes. For *every* loop, nobody knows.

**Status (as of 2026-12-26): open.** Proved for smooth curves and many others; unproved for curves that are merely [[Glossary#Continuity|continuous]].

## The question

A loop with no crossings is a **[[Glossary#Jordan curve|Jordan curve]]**. The square's corners must lie on the loop; its sides may poke outside.

**Try it:** find the square in the ellipse *x*²/4 + *y*² = 1.

> **Answer:** by symmetry, try corners where *x* = ±*y*. Then *x*²(1/4 + 1) = 1, so *x* = 2/√5 ≈ 0.894. The side is about 1.79.

## What's known

| Curves | Who |
|---|---|
| Piecewise analytic curves, polygons included | Arnold Emch, 1916, using the [[Glossary#Intermediate value theorem\|intermediate value theorem]] |
| Smooth curves | Lev Schnirelmann, 1929 |
| "Locally monotone" curves, which covers convex ones | Walter Stromquist, 1989 |
| Two graphs joined at their ends, each with slope limited to less than 1 | [[Terence Tao]], 2017 |
| Curves of finite length that enclose more than half the area of a circle of the same diameter | Joshua Greene and Andrew Lobb, preprint 2024 (revised Dec 16, 2026) |

**Rectangles went further than squares.** In 2020, during lockdown, Greene and Lobb proved that every *smooth* loop contains a rectangle of *every* shape. The trick starts with Herbert Vaughan in the 1970s: pairs of points on a loop form a **Möbius strip**, and rectangles are places where that strip bumps into itself.

A preprint by Tomohiro Asano and Yuichi Ike claims the same for every loop of **finite length**, squares included. It isn't peer reviewed. An error in it was fixed in the Dec 10, 2026 version. If it holds, any loop still in doubt is infinitely long, as many fractals are.

## Why not just take a limit?

Here is the calculus trap. Any rough loop can be approximated by smooth ones, and each smooth one has a square. So follow the squares to the limit?

The squares might **shrink to a point** on the way. Then the limit gives you four copies of the same point, which is no square at all. "Every approximation has it" does not mean "the limit has it."

**Tao's way in was an integral.** Instead of counting squares, he slid a square with three corners on the curve and watched the fourth. A combination of four area integrals stays exactly zero along the way. If no square ever fit, that would force a region with real area to have area zero, a contradiction. It works for his two-graph loops; he left conjectures for the rest.

## Go deeper (checked 2026-12-26)

- [New Geometric Perspective Cracks Old Problem About Rectangles](https://www.quantamagazine.org/new-geometric-perspective-cracks-old-problem-about-rectangles-20200625/), *Quanta*, Jun 25, 2020. The Möbius strip story, with pictures. Free.
- [Inscribed square problem](https://en.wikipedia.org/wiki/Inscribed_square_problem), Wikipedia: solved cases, one by one
- [Tao's blog post](https://terrytao.wordpress.com/2016/11/22/an-integration-approach-to-the-toeplitz-square-peg-problem/) and [paper](https://arxiv.org/abs/1611.07441) on the integration approach. Technical, but the opening is readable.
- [Floer homology and square pegs](https://arxiv.org/abs/2404.05179), Greene and Lobb, and [The Rectifiable Rectangular Peg Problem](https://arxiv.org/abs/2412.21057), Asano and Ike (arXiv preprints; heavy going)

## Next stop

- [[Erdos Similarity Conjecture|Erdős Similarity Conjecture]]: which patterns can a set of points never avoid?
- [[Moving Sofa Problem]]: another shape puzzle you can explain in one sentence
- [[Weierstrass Function]]: the kind of roughness that causes the trouble
- [[Space-Filling Curves]]: how strange "merely continuous" can get
- [[Kakeya Conjecture]]: turn a needle instead of fitting a square
- [[Wobbly Table]]: Emch's quarter-turn idea, put to work in a café
- [[Open Problems]]
