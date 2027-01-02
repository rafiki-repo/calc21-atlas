---
type: puzzle
status: draft
updated: 2027-01-02
last_checked: 2027-01-02
tags: [volume, integration, cavalieri, recreational]
sources: [en.wikipedia.org, mathworld.wolfram.com]
---

# Napkin Ring Problem

**Hook:** Drill a hole straight through the center of a ball, so that the hole is exactly 6 inches long. How much of the ball is left? Nobody has told you the size of the ball. **You don't need it.**

## Try it

What remains is a band, shaped like a napkin ring, 6 inches tall. The ball could be a grapefruit or a planet. Find the volume of the band.

<details><summary>The sneaky answer</summary>

If the puzzle has an answer at all, it can't depend on the size of the ball. So pick the easiest ball: one exactly 6 inches across, with a hole of width zero. Nothing is removed. The answer is the volume of a 6-inch ball, **36π ≈ 113.1 cubic inches**.
</details>

<details><summary>The honest answer</summary>

The trick above *assumes* the size doesn't matter. Calculus proves it. Let the ball have radius *R* and the hole have length *h*. By Pythagoras, the hole has radius √(*R*² − *h*²/4). Slice the band at height *y* above the middle. The slice is a flat ring:

- outer circle: π(*R*² − *y*²)
- minus the hole: π(*R*² − *h*²/4)
- leaves **π(*h*²/4 − *y*²)**. The *R* has gone.

Integrate from −*h*/2 to *h*/2 and you get **π*h*³/6**. With *h* = 6, that is 36π.
</details>

## Why it feels wrong

A bigger ball gives a band that is longer around, but also thinner, and the two effects cancel exactly.

Push it to the extreme. Drill a 6-inch-long hole through a ball the size of the Earth: the hole is almost as wide as the planet, and the band is a 6-inch-tall hoop around the equator. By our arithmetic, its thickest part is **under half a nanometer**, about the width of a couple of atoms. Its volume is still 113.1 cubic inches.

## It was Cavalieri's idea

Look at the slice again: π(*h*²/4 − *y*²) is also the slice of a plain ball of diameter *h*. Two solids, same height, matching slices, same volume. That is [[Glossary#Cavalieri's principle|Cavalieri's principle]] from the 1630s, and it solves the puzzle with no integral at all.

## Where it comes from

- **Seki Kōwa**, in 17th-century Japan, studied this solid. Wikipedia, citing Smith and Mikami's 1914 history, says he called it an "arc-ring."
- **Samuel I. Jones** asked for the volume in a 1912 puzzle book, without noticing that the ball's size drops out (per Wikipedia).
- **Martin Gardner** included it in his 1959 puzzle collection and called it an "incredible problem" (per MathWorld).

## Go deeper (checked 2027-01-02)

- [Napkin ring problem](https://en.wikipedia.org/wiki/Napkin_ring_problem), Wikipedia: diagrams, both proofs, and the history
- [Spherical Ring](https://mathworld.wolfram.com/SphericalRing.html), MathWorld: volume, surface area, and Gardner references

## Next stop

- [[Cavalieri and Fermat]]: the friar whose slices do all the work
- [[Ibn al-Haytham]]: slicing a sphere 600 years earlier
- [[Snowplow Problem]]: another puzzle that seems to be missing a number
- [[Gabriels Horn|Gabriel's Horn]]: a solid that is strange in the opposite way
- [[Puzzles]]
