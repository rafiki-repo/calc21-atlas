---
type: concept
status: draft
updated: 2026-12-23
last_checked: 2026-12-23
tags: [strange-calculi, fractals, laplacian, heat-equation, differential-equations]
sources: [Strichartz 1999 (Notices of the AMS, UConn copy), en.wikipedia.org (Analysis on fractals), arXiv 1110.5816, arXiv 1803.04698, arXiv 2001.03821 (history), uu.nl]
---

# Calculus on Fractals

**Hook:** Take a triangle, cut out the middle, and repeat forever. What's left has no smooth patch anywhere, so no tangent lines. Yet you can still ask how heat spreads through it, or what note it plays. The trick is to skip the first derivative and start with the second.

## The problem

The shape is the **Sierpinski gasket**: three half-size copies of itself, touching at single points. It is too thin to have area and too crinkled to have length. Its [[Glossary#Hausdorff dimension|Hausdorff dimension]] is log 3 / log 2 ≈ 1.585. An ordinary derivative needs a direction to move in, and here there is hardly any room to move.

## The fix: averages instead of slopes

On a line, the second derivative measures how far a point's value sits from the **average of its neighbors**. That idea survives on a fractal. In 1989 **Jun Kigami** turned it into a definition:

1. Approximate the gasket by a network of dots: 3 corners, then 6 dots, then 15, and so on.
2. At each dot, add up (neighbor's value − own value).
3. Multiply by the right scaling factor and let the network get infinitely fine.

The limit is a **[[Glossary#Laplacian|Laplacian]]**, the operator behind heat, waves, and vibration. The surprise is the factor in step 3. On a line, halving the spacing means multiplying by **4**. On the gasket it is **5**.

## Try it

Hold the three corners of a gasket at 100°, 0°, and 0° and wait until the temperature settles. What are the temperatures at the three midpoints?

<details><summary>Answer</summary>

**40°, 40°, and 20°.** The rule is "two-fifths, two-fifths, one-fifth": each midpoint takes 2/5 of each corner beside it and 1/5 of the corner opposite. Check: a 40° dot has neighbors at 100, 0, 40, and 20, which average 40. Now use the same rule inside the top triangle (corners 100, 40, 40): its midpoints are 64, 64, and 52. Repeat forever and you have the exact temperature everywhere, without solving a differential equation.
</details>

## Where it gets strange

Robert Strichartz's 1999 survey collects the oddities:

- **The second derivative comes first.** There is a good Laplacian but, in his words, "no completely satisfactory analog of the gradient." Try telling a calculus class.
- **Trapped vibrations.** Some waves live entirely in one small corner and never leave it.
- **No speed limit.** On this ideal gasket, waves have no maximum speed. His way out: true fractals don't exist in nature, so the model breaks down at the scale of molecules.
- **Squaring is forbidden.** If a non-constant function has a Laplacian in this sense, its square does not. So much for the product rule.
- **A second dimension.** Counting the vibration frequencies gives 2 log 3 / log 5 ≈ 1.365, the **spectral dimension**, not 1.585. The same shape has different sizes for geometry and for heat.

## Does anything real look like this?

At small scale, for a few generations, yes. In 2018 a Utrecht University team arranged carbon monoxide molecules on copper to confine electrons to a Sierpinski triangle a few nanometers across. They report that the electrons' wavefunctions inherit the fractal's dimension, about 1.58 (*Nature Physics*, 2019).

## Who built it

Physicists got there first: R. Rammal and G. Toulouse worked out the gasket's spectrum in 1983-84, and probabilists had Brownian motion on it before the Laplacian was written down directly. Kigami's construction was extended to a wider family of fractals that, like the gasket, fall apart when you remove a few points.

## Go deeper (checked 2026-12-23)

- [Analysis on Fractals](https://alexander-teplyaev.media.uconn.edu/wp-content/uploads/sites/1703/2024/05/analysis-on-fractals-notices-AMS-converted.pdf), Robert Strichartz, *Notices of the AMS* (November 1999; free PDF on a UConn site). The standard short survey. Written for mathematicians, but the first three pages are readable with some linear algebra.
- [Analysis on fractals](https://en.wikipedia.org/wiki/Analysis_on_fractals), Wikipedia. A short stub with the main books, including Kigami's *Analysis on Fractals* (2001) and Strichartz's *Differential Equations on Fractals* (2006), both commercial.
- [Exact Spectral Asymptotics on the Sierpinski Gasket](https://arxiv.org/abs/1110.5816), Strichartz (arXiv, 2011). Seven pages on an exact formula for counting the gasket's frequencies. Advanced.
- [Electrons in 1.58 dimensions? What the frac!](https://www.uu.nl/en/news/electrons-in-158-dimensions-what-the-frac), Utrecht University news (2018), and the [paper on arXiv](https://arxiv.org/abs/1803.04698).

## Next stop

- [[Weierstrass Function]]: the 1872 curve that first broke the tangent line
- [[Semyon Dyatlov]]: waves and fractals again, from the opposite side
- [[p-adic Calculus]]: another world where a zero derivative tells you very little
- [[Time Scales Calculus]]: calculus on sets full of gaps
- [[Frontiers]]
