---
type: puzzle
status: draft
updated: 2026-12-27
last_checked: 2026-12-24
tags: [history, calculus-of-variations, physics, 17th-century, classic-problem]
sources: [mathshistory.st-andrews.ac.uk (Brachistochrone), "Knobloch 2012 (Documenta Mathematica)", en.wikipedia.org (Brachistochrone curve)]
---

# Brachistochrone

**Hook:** What shape of slide gets you down fastest? Not the straight one, although it is the shortest. Johann Bernoulli dared Europe to find the answer in 1696. Newton, by his family's account, did it overnight after a day at the Mint.

## The puzzle

A bead slides without friction from A to a lower point B, not directly beneath. Which curve takes the **least time**? (*Brachistos* is Greek for "shortest," *chronos* for "time.")

**The trade-off:** drop steeply at first and you pick up speed early, but you travel further. The best curve balances the two.

<details><summary>Answer</summary>

An upside-down **cycloid**: the path of a point on the rim of a rolling wheel.
</details>

## How much does it save?

Our own calculation, starting from rest with *g* = 9.8 m/s²:

| Path, 1 m across and 1 m down | Time |
|---|---|
| Straight line | 0.639 s |
| Quarter circle (vertical start) | 0.592 s |
| **Cycloid** | **0.583 s** |

Go 2 m across and 1 m down and the winner saves about 20% on the straight line. It also dips roughly 3 cm **below** the finish and climbs back up. Whenever B is further across than π/2 times the drop, going too low is the fastest way there.

## Bernoulli's trick: ask a ray of light

Light takes the quickest route between two points, which is why it bends on entering water. So Bernoulli sliced the plane into thin layers and pretended the bead was light speeding up from one layer to the next. The refraction law says (sine of the angle from vertical) / speed stays constant. After falling a height *y* the speed is √(2*gy*). Let the layers become infinitely thin and the [[Glossary#Differential equation|differential equation]] that appears is the cycloid's.

**Bonus:** Huygens had shown in 1659 that a bead on a cycloid reaches the bottom in the same time *wherever it starts*. One curve, two prizes.

## The contest

- **June 1696:** Bernoulli poses the problem in *Acta Eruditorum*. Leibniz solves it within a week and says it tempted him as the apple tempted Eve. At his request the deadline is stretched to Easter 1697.
- **January 29, 1697:** the challenge reaches Newton at 4 p.m. By 4 a.m. he has it, according to his niece, Catherine Conduitt. He sends it in unsigned. Bernoulli says he knew the author "from the claw of the lion."
- **May 1697:** solutions are out from Johann, his brother **Jacob**, Newton, Tschirnhaus, and l'Hôpital (sources differ on whether l'Hôpital's was printed in full).
- **The fallout:** Leibniz remarked that only people versed in *his* calculus could have solved it. Newton's follower Fatio de Duillier took offence, and in 1699 called Leibniz the "second inventor." Eberhard Knobloch dates the start of the calculus war to that reply; see [[Newton vs Leibniz]].

## Why it mattered

Ordinary calculus finds the best *number*. This puzzle asks for the best *curve*. The Bernoulli brothers' quarrel over harder versions led to the **[[Glossary#Calculus of variations|calculus of variations]]**. Euler gave it a general equation in 1744, Lagrange a cleaner method in 1760.

*A common slip:* many accounts say Galileo wrongly guessed a circular arc. MacTutor says so too. Knobloch argues that Galileo only compared paths along a circle, where he was right, and never posed the general question.

## Go deeper (checked 2026-12-24)

- [The brachistochrone problem](https://mathshistory.st-andrews.ac.uk/HistTopics/Brachistochrone/), MacTutor. The challenge, the solvers, and what came after. Free.
- [Leibniz and the Brachistochrone](https://ems.press/content/book-chapter-files/27346), Eberhard Knobloch (*Documenta Mathematica*, 2012). Four pages on the letters, the apple, and the Galileo myth. Free PDF.
- [Brachistochrone curve](https://en.wikipedia.org/wiki/Brachistochrone_curve), Wikipedia. Full derivations and an animation. Free.

## Next stop

- [[LHopital and Bernoulli]]: what else Johann Bernoulli was selling in 1696
- [[Pursuit Curves]]: more curves defined by how something moves
- [[Cristiana De Filippis]]: the calculus of variations today
- [[Euler Buckling]]: Euler's 1744 book put the same tools to work on bending rods
- [[Alessio Figalli]]: best shapes three centuries on, from crystals to melting ice
- [[Puzzles]]
