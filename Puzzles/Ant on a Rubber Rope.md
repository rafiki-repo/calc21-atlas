---
type: puzzle
status: draft
updated: 2027-01-02
last_checked: 2026-12-21
tags: [series, harmonic-series, logarithm, recreational, paradox]
sources: [en.wikipedia.org (Ant on a rubber rope), math.hmc.edu (Math Fun Facts)]
---

# Ant on a Rubber Rope

**Hook:** An ant sets off along a 1 km rubber rope at 1 cm per second. Meanwhile, the rope stretches by 1 km **every second**. The ant is losing ground by a factor of 100,000 to one. Does it ever reach the far end? **Yes.** It just needs vastly longer than the age of the universe.

## Why it gets there

The trick is to stop measuring in centimetres and measure in **fractions of the rope**. Because the rope stretches evenly, stretching never changes what fraction the ant has covered; it carries the ant along with it.

So only the crawling counts. In a simpler version (Francis Su's *Math Fun Facts*, citing Martin Gardner), a 1-metre rope grows by a metre at the end of each second. The worm covers 1/100 of the rope in second 1, 1/200 in second 2, 1/300 in second 3, and so on. Its total fraction after *N* seconds is

**(1/100) × (1 + 1/2 + 1/3 + ... + 1/*N*)**

That is a partial sum of the [[Glossary#Harmonic series|harmonic series]], which grows without bound. Once the bracket passes 100, the worm has arrived.

## How long is "eventually"?

The harmonic series grows only about as fast as ln *N* (plus [[Glossary#Euler's constant|Euler's constant]], about 0.577). Reaching 100 takes roughly *e*^99.4 ≈ **1.5 × 10⁴³ seconds**, around 10³⁵ years. The universe is about 1.4 × 10¹⁰ years old.

The original rope, stretching smoothly, is worse. Wikipedia's calculus solution gives the time as (*c*/*v*)(*e*^(*v*/*α*) − 1) for rope length *c*, stretch rate *v*, and ant speed *α*. With the numbers above that is about ***e*^100,000 seconds**, a number with more than 43,000 digits. "Gets there" is true only in the mathematical sense.

## Try it

What if the rope doubled in length every second instead of growing by a fixed amount?

<details><summary>Answer</summary>

Then the ant's gains are 1/100, 1/200, 1/400, ... of the rope: a **geometric series**, which adds up to only 2/100. The ant never gets more than 2% of the way. Wikipedia notes that faster-growing stretches can strand the ant for good, citing Mark McCartney's "Extending the rubber rope" (2013).
</details>

## Go deeper (checked 2026-12-21)

- [Ant on a rubber rope](https://en.wikipedia.org/wiki/Ant_on_a_rubber_rope), Wikipedia: the calculus solution, the series argument, and variants where the ant fails
- [Inchworm on a Rubber Rope](https://math.hmc.edu/funfacts/?p=222), *Math Fun Facts* (Francis Su, Harvey Mudd College): the step-by-step version above
- Martin Gardner, *aha! Gotcha: Paradoxes to Puzzle and Delight* (W. H. Freeman, 1982), pp. 145-146: the puzzle book version (print)

## Next stop

- [[Flint Hills Series]]: a series nobody could settle for years
- [[Block Stacking Problem]]: the same harmonic series lets a stack of books lean forever
- [[Snowplow Problem]]: a logarithm decides that ending too
- [[Gabriels Horn|Gabriel's Horn]]: 1/*x* refuses to settle down again
- [[Kempner Series]]: cross out the 9s, and the ant's series stops growing
- [[Puzzles]]
