---
type: story
status: draft
updated: 2026-12-26
last_checked: 2026-12-10
tags: [history, rigor, continuity, dimension, monsters, applications]
sources: [americanscientist.org (Hayes, "Crinkly Curves," May-June 2013), en.wikipedia.org (Space-filling curve)]
---

# Space-Filling Curves

**Hook:** A pencil line, never lifted, that passes through every single point of a square. In 1890 Peano proved one exists. About 90 years later a version of it was routing Meals on Wheels drivers around Atlanta.

## The shock that started it

In 1877 **Georg Cantor** showed that a square has *no more points* than a line segment: the two can be matched up one to one. He wrote to a colleague, "I see it, but I don't believe it" (as quoted by Brian Hayes). But Cantor's matching scatters neighbors everywhere. So the next question was: can you do it **continuously**, as a single unbroken curve?

## The monsters

- **One to one is impossible.** A continuous map from a segment onto a square cannot hit every point exactly once (a result going back to Eugen Netto in the late 1870s). A space-filling curve has to pass through some points more than once.
- **Peano, 1890.** **Giuseppe Peano** gave the first continuous curve that covers the whole square. He defined it purely by formulas, with no picture at all.
- **Hilbert, 1891.** **David Hilbert** simplified the construction and drew it: split the square into four, visit the quarters in a U-shape, and repeat inside each quarter forever. The limit of these ever-finer zigzags fills the square.
- **No smooth version.** No space-filling curve can be [[Glossary#Differentiable|differentiable]]. Like the [[Weierstrass Function]], these curves showed that "continuous" allows far stranger things than anyone had pictured, and that dimension needed an honest definition.

## Useful monsters

Finite stages of these curves keep **nearby points nearby**, which turns 2D problems into 1D ones. Hayes's examples:

- **Delivery routes.** John Bartholdi and colleagues at Georgia Tech planned Meals on Wheels routes in Atlanta by sorting addresses along a space-filling curve, using a map, printed tables, and Rolodex cards. For random locations such tours run about 25% longer than the best possible, with almost no computation.
- **Printing grays** (halftoning) and **faster matrix multiplication** (Bader and Zenger, 2006), by ordering data along the curve.

## Go deeper

- [Crinkly Curves](https://www.americanscientist.org/sites/americanscientist.org/files/2013416124139665-2013-05Hayes.pdf), Brian Hayes, *American Scientist* (May-June 2013). The best plain-language tour: Cantor, Peano, Hilbert, and the applications, with diagrams. Free PDF reprint.
- [Space-filling curve](https://en.wikipedia.org/wiki/Space-filling_curve), Wikipedia. Definitions, Netto's theorem, and which shapes can be filled (the Hahn-Mazurkiewicz theorem). Free.

## Next stop

- [[Inscribed Square Problem]]: a question that is still open only because continuous curves can be this strange
- [[Weierstrass Function]]: the other 19th-century monster, unbroken but slope-free
- [[Cauchy and Bolzano]]: where the definition of continuity came from
- [[Block Stacking Problem]]: another place where the obvious answer turned out wrong
- [[Stories]]
