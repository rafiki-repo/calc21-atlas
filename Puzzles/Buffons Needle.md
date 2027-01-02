---
type: puzzle
status: draft
updated: 2027-01-02
last_checked: 2027-01-02
tags: [probability, integration, pi, geometric-probability]
sources: [jehps.net (Gorroochurn and Levin 2013), mathworld.wolfram.com, en.wikipedia.org, gtfp.cs.rhul.ac.uk]
---

# Buffon's Needle

**Hook:** Drop a needle on a striped floor. If the needle is as long as the stripes are wide, it lands across a line with probability exactly **2/π**. No circle in sight, and one easy integral explains it. The story everyone tells about it (that Buffon did this to measure π) seems to be wrong.

## Try it

Parallel lines are 1 unit apart. The needle is 1 unit long. What fraction of drops cross a line?

Two things are random: the distance *x* from the needle's middle to the nearest line (0 to ½), and the angle *θ* between needle and lines (0 to π/2).

<details><summary>Answer</summary>

The needle reaches ½ sin *θ* toward the line, so it crosses when *x* ≤ ½ sin *θ*. Draw every possible drop as a point in a rectangle, *θ* along the bottom and *x* up the side. The crossings are the points **under a sine curve**:

- area under the curve: ∫₀^(π/2) ½ sin *θ* d*θ* = ½
- area of the whole rectangle: ½ · π/2 = π/4
- ratio: ½ ÷ π/4 = **2/π ≈ 0.637**

So π comes from the angles: the needle can point any way round. For a shorter needle of length ℓ on lines *d* apart, the answer is 2ℓ/(π*d*).
</details>

## The noodle shortcut

**Joseph-Émile Barbier** found a route in 1860 that skips the integral. Bend the needle into any shape you like: the *average number* of crossings depends only on its length. So bend it into a circle of diameter *d*, which always meets the lines exactly twice. Length π*d* gives 2 crossings, so length ℓ gives 2ℓ/(π*d*) on average. A short straight needle can only cross once, so that average is also its probability. It is nicknamed **Buffon's noodle**.

## Who actually measured π?

- **Not Buffon, it seems.** The French naturalist Georges-Louis Leclerc, Comte de Buffon raised the problem in 1733 and published his solution in 1777. Historians Prakash Gorroochurn and Bruce Levin (2013) find no evidence that he used it to estimate π. His solution doesn't even name π: it uses the area under a [[Glossary#Cycloid|cycloid]].
- **Laplace** suggested using it to estimate π, in 1812.
- **Rudolf Wolf**, in Zurich, tried it in 1850, reportedly the first to do so: 5,000 throws, π ≈ 3.1596.
- **Mario Lazzarini** reported 3,408 throws in 1901 and got **355/113**, correct to six decimal places.

## Too good to be true

Lazzarini's result has been doubted for a century. Three clues:

- **The needle was 5/6 of the gap,** which makes the estimate (5/3) × throws ÷ crossings. That can equal 355/113 only if the number of throws is a multiple of 213. He stopped at 3,408 = 213 × 16.
- **One crossing decides it.** 1,808 crossings gives 355/113. One more or one fewer gives 3.140 or 3.143.
- **The method is slow.** With a needle as long as the gap, the typical error after 10,000 throws is still about 0.024 (our calculation).

The mathematician Julian Coolidge wrote in 1925 that it was "much to be feared" that Lazzarini "watched his step." One later reading, by Hans van Maanen (2018), is that the article was never meant to be taken seriously. Why 355/113 is such a good fraction is its own story: see [[Flint Hills Series]].

## Go deeper (checked 2027-01-02)

- [On Two Historical Aspects of Buffon's Needle Problem](https://www.jehps.net/decembre2013/GorroochurnLevin.pdf), Gorroochurn and Levin, 2013, free PDF: the myth, and Buffon's own argument
- [Buffon's needle problem](https://en.wikipedia.org/wiki/Buffon%27s_needle_problem), Wikipedia: long needles, the noodle, and the Lazzarini critique
- [Buffon's Needle Problem](https://mathworld.wolfram.com/BuffonsNeedleProblem.html), MathWorld: formulas and how precise the estimate is
- [Buffon sources](https://gtfp.cs.rhul.ac.uk/pulskamp/Buffon/buffon.html), Richard Pulskamp: a list of historical trials and original texts

## Next stop

- [[Basel Problem]]: π again, with no circle again
- [[Gaussian Integral]]: and again, under the bell curve
- [[Flint Hills Series]]: what 355/113 does to an innocent-looking sum
- [[Brachistochrone]]: the cycloid, in its most famous role
- [[Puzzles]]
