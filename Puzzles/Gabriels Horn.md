---
type: puzzle
status: draft
updated: 2026-12-09
last_checked: 2026-12-09
tags: [integrals, improper-integrals, paradox, history]
sources: [en.wikipedia.org, mathshistory.st-andrews.ac.uk]
---

# Gabriel's Horn

**Hook:** A horn you could fill with a finite can of paint, but never paint the outside of. Torricelli found it in the 1640s, and it unsettled leading thinkers of his day.

## The shape

Take the curve *y* = 1/*x* for *x* ≥ 1 and spin it around the *x*-axis. You get an endless trumpet that narrows forever. Two [[Glossary#Improper integral|improper integrals]] tell its story:

- **Volume** (stack thin disks of area π/*x*²): ∫₁^∞ π/*x*² d*x* = **π**. Finite.
- **Surface area** is at least ∫₁^∞ 2π/*x* d*x*, which grows like 2π ln *x* without limit. **Infinite.**

The whole trick sits in the gap between 1/*x*² and 1/*x*. The sum of 1/*n*² converges (to π²/6, the [[Basel Problem]]), while the [[Glossary#Harmonic series|harmonic series]] 1/*n* does not.

## The painter's paradox

Fill the horn with π units of paint and you have, it seems, coated the inside with a finite amount. Yet the surface is infinite. The usual resolution, as Wikipedia summarizes it: **real paint has thickness**. Far enough down the throat, the horn is thinner than any coat of paint, so physical paint can neither fill it nor cover it. "Mathematical" paint with zero thickness has no such problem, and infinite area times zero thickness tells you nothing.

## A 17th-century shock

- **Who:** Evangelista Torricelli, Galileo's successor in Florence, had the result by **1641**. It appeared in his *Opera geometrica* (**1644**), per MacTutor, which calls it "a gem of the mathematical literature of the time."
- **Why it stung:** MacTutor says it "went totally against the intuition" of mathematicians then. An infinitely long solid with finite volume broke an old Aristotelian rule of thumb about the finite and the infinite.
- **The arguments:** Wikipedia lists Thomas Hobbes, John Wallis, and Isaac Barrow among those who argued over it. Hobbes was still trying to explain it away in 1672.
- **The name** came later: the archangel Gabriel's trumpet. Torricelli called it an "acute hyperbolic solid."

## Try it

Here is a converse: could a surface of revolution have **finite area but infinite volume**? Wikipedia sketches why, for smooth curves, the answer is essentially no.

<details><summary>Hint</summary>

If the radius stays large somewhere far out, the area is already huge. If it shrinks to zero, the volume of each slice (π*r*²) is tiny compared with its area (about 2π*r*).
</details>

## Go deeper

- [Wikipedia: Gabriel's horn](https://en.wikipedia.org/wiki/Gabriel%27s_horn): the integrals, the paradox, the 17th-century debate, and the converse
- [MacTutor: Evangelista Torricelli](https://mathshistory.st-andrews.ac.uk/Biographies/Torricelli/): his life and the solid's reception

## Next stop

- [[Block Stacking Problem]]: the harmonic series again, this time in a tower of books
- [[Basel Problem]]: why the volume's sum converges
- [[Cavalieri and Fermat]]: the "indivisibles" and tangent tricks of Torricelli's generation
- [[Puzzles]]
