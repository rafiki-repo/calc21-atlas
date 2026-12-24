---
type: application
status: draft
updated: 2026-12-24
last_checked: 2026-12-24
tags: [engineering, surveying, greens-theorem, line-integral, instruments, history]
sources: [tildesites.bowdoin.edu (Pietraho), rekeninstrumenten.nl (van der Salm 2026), science.uva.nl (museum), en.wikipedia.org (Planimeter), persweb.wabash.edu (Foote)]
---

# Planimeter

**Hook:** Trace the outline of a lake on a map with a small metal arm. When you get back to where you started, a dial shows the lake's area. No grid, no formula, no battery. It is an integral with a hinge.

## How to use one

A **polar planimeter** is two rods joined at an elbow. One end is pinned to the paper. The other end is a tracing point you push once around the shape. A small wheel on the tracing arm rolls and skids as you go. Multiply its net turning by the instrument's scale factor and you have the area.

## Why it works

- **The wheel is picky.** Its axle lies along the arm, so it turns only when the arm moves *sideways*. Slide the arm lengthwise and the wheel just skids.
- **Sideways motion sweeps area.** An arm of length *L* moving sideways a distance *s* sweeps out area *Ls*. Forward counts as plus, backward as minus.
- **The extra cancels.** Go once around with the pin outside the shape. The elbow only swings back and forth on its circle, so everything swept outside the shape is counted once each way. What remains is the area inside:

$$\text{area} = L \times (\text{net distance rolled by the wheel})$$

(If the pin sits *inside* the shape, the elbow goes all the way round, and a fixed constant must be added.)

**The calculus version** is [[Glossary#Green's theorem|Green's theorem]]: a line integral around a boundary equals a double integral over the inside. Choose a [[Glossary#Vector field|vector field]] whose curl is 1 everywhere, such as (0, *x*), and the double integral is simply the area:

$$\oint_C x\,dy = \iint_R 1\,dA$$

The planimeter is a machine for a line integral of this kind. Like the [[Fundamental Theorem of Calculus]], it learns about the inside by visiting only the edge.

## Try it

A planimeter's tracing arm is 10 cm long and its wheel is 6 cm around. You trace a leaf, with the pin outside it. The wheel turns forward 5 times and backward 3½ times. How big is the leaf?

<details><summary>Answer</summary>

Net turning is 1½ turns, or 9 cm of rolling. Area = 10 × 9 = **90 cm²**. The backward turns are not an error; they are the subtraction.
</details>

## The version with no wheel

Around 1875 the Danish cavalry officer and mathematician **Holger Prytz** wanted something cheaper. His "hatchet" planimeter is a bent rod: a point at one end, a chisel edge at the other, no moving parts. Trace the shape with the point and the chisel trails behind like a bicycle's back wheel, ending a little to one side of where it began. **Area ≈ rod length × that sideways shift.**

It is only an approximation, and a longer rod does better: on one ellipse, Robert Foote (Wabash College) found an error of 26% with a rod of length 5 and about 5% with length 20. A half-open penknife will do as one.

## A little history

- **1814:** the German surveyor Johann Martin Hermann devises an area-measuring instrument based on a cone. It is then forgotten. (Some accounts say 1818.) Johannes Oppikofer builds another conical one in 1827.
- **1854:** the Swiss mathematician **Jakob Amsler** makes the polar version: two rods and a wheel. A 2026 study by Simon van der Salm says his firm made more than 50,000 by the late 19th century, mainly for surveying, mapmaking, and engineering.
- **The twist:** according to the same study, Amsler did not know Green's theorem. George Green, a self-taught miller's son, had died in 1841 with his work little known. Amsler had his own geometric argument, close to the one above.
- **1930 and later:** firms such as Siemens & Halske were still making them; the University of Amsterdam's collection has an East German model from 1969. Digital maps took over late in the 20th century.

## Go deeper (checked 2026-12-23)

- [The planimeter](https://tildesites.bowdoin.edu/~tpietrah/hugo/math1800/docs/labs/lab_planimeter/), Thomas Pietraho (Bowdoin College). A multivariable calculus lab that derives the instrument from Green's theorem, with exercises. Free.
- [A Mathematical Explanation of the Polar Planimeter](https://www.rekeninstrumenten.nl/Publicaties/The_Polar_Planimeter_of_Jakob_Amsler_Engelse_Versie_Definitief_June_2026.pdf), Simon van der Salm (2nd ed., June 2026; free PDF). Both proofs, Amsler's and Green's, plus the history. By an independent researcher; self-published.
- [Planimeter](https://www.science.uva.nl/museum/planimeter.html), University of Amsterdam computer museum. One page, one diagram, the geometric proof.
- [Prytz Planimeters](https://persweb.wabash.edu/facstaff/footer/Planimeter/Prytz/Prytz.htm), Robert Foote (Wabash College), with a [how-to and error examples](https://persweb.wabash.edu/facstaff/footer/Planimeter/Prytz/PrytzArea.htm) (checked 2026-12-24). His paper, [Geometry of the Prytz Planimeter](https://arxiv.org/abs/math/9808070), is advanced. Free.
- [Planimeter](https://en.wikipedia.org/wiki/Planimeter), Wikipedia. Types of planimeter and a second derivation.

## Next stop

- [[CT Scans]]: another machine that finds the inside from the outside
- [[PID Controller]]: a second integral built into hardware
- [[Pursuit Curves]]: the family the hatchet's trailing edge belongs to
- [[Rough Paths]]: where the area swept by a path becomes part of the theory
- [[Fundamental Theorem of Calculus]]: the one-dimensional version of the trick
- [[Applications]]
