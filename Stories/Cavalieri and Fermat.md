---
type: story
status: draft
updated: 2027-01-02
last_checked: 2026-11-30
tags: [history, integration, derivatives, 17th-century, indivisibles]
sources: [mathshistory.st-andrews.ac.uk (Cavalieri, Fermat, The rise of calculus), en.wikipedia.org (Adequality)]
---

# Cavalieri and Fermat

**Hook:** Thirty years before Newton, an Italian friar was slicing shapes into "indivisible" lines, and a French lawyer was finding maxima by pretending two unequal things were equal. Between them they had most of calculus, minus the theory.

## Cavalieri: area from slices

- **Who:** **Bonaventura Cavalieri** (1598-1647), a friar of the Jesuati order and professor at Bologna. He called himself a disciple of Galileo, who backed his bid for the Bologna chair. Cavalieri wrote him more than 100 letters between 1619 and 1641.
- **The book:** *Geometria indivisibilibus* (written by 1627, published 1635). It treats a flat shape as a stack of parallel lines and a solid as a stack of parallel planes.
- **Cavalieri's principle:** if two solids have the same height and every horizontal slice of one has the same area as the matching slice of the other, the two volumes are equal. (Same for areas with lines.) It is still taught in school geometry; see [[Glossary#Cavalieri's principle|the Glossary]].
- **The power rule, by pattern:** MacTutor reports that Cavalieri found the area under *x*ⁿ from 0 to *a* is *a*ⁿ⁺¹/(*n* + 1) by checking several values of *n* and guessing the rest. Today that is ∫₀ᵃ *x*ⁿ d*x*.
- **The pushback:** the Jesuit Paul Guldin objected that lines, however many, can never add up to a surface. MacTutor sides with Cavalieri on the main point, but notes that the method had no rigorous foundation. That gap took until the 19th century to close (see [[Weierstrass Function]]).

## Fermat: slopes from "almost equal"

- **Who:** **Pierre de Fermat** (1601-1665), a lawyer in Toulouse who did mathematics in his spare time and published little.
- **The method:** his *Method for determining maxima and minima and tangents* circulated in Paris around 1636. Its trick, which he called **adequality**, goes like this, for the largest value of *bx* − *x*²:
  1. Nudge *x* to *x* + *e* and set the two values "adequal."
  2. Cancel what matches and divide by *e*: you get *b* ≈ 2*x* + *e*.
  3. Throw away the leftover *e*: *b* = 2*x*, so the maximum is at *x* = *b*/2.
- In modern terms, that is setting the [[Glossary#Derivative|derivative]] equal to zero. Fermat also used it for tangents, and computed areas under curves such as *y* = *x*ᵖ by summing powers.
- **The quarrel:** Descartes attacked the tangent method, then conceded that "it is very good" (per MacTutor).
- **What "adequal" meant** is still argued over. Some historians read it as "approximately equal," others as a deliberate pseudo-equality that is made exact by dropping *e*. Katz, Schaps, and Shnider (2013) read *e* as a small, even infinitesimal, increment, in the spirit of [[Nonstandard Analysis]].
- **The credit:** MacTutor notes that Lagrange later called Fermat "the inventor of the calculus." Recognition came late, partly because his notation was old-fashioned even then (Boyer, as quoted by MacTutor).

## Is it calculus?

Close, but not quite. Each had one half: Cavalieri the integral, Fermat the derivative. Neither stated the link between them, the [[Fundamental Theorem of Calculus]]. MacTutor's history credits Barrow with seeing the two as inverses and Newton with first stating the theorem clearly, in 1666.

## Go deeper

- [The rise of calculus](https://mathshistory.st-andrews.ac.uk/HistTopics/The_rise_of_calculus/), MacTutor (St Andrews): Cavalieri, Fermat, Roberval, Torricelli, and Barrow in one page. Free.
- [Cavalieri](https://mathshistory.st-andrews.ac.uk/Biographies/Cavalieri/) and [Fermat](https://mathshistory.st-andrews.ac.uk/Biographies/Fermat/), MacTutor biographies. Free.
- [Almost equal: the method of adequality from Diophantus to Fermat and beyond](https://arxiv.org/abs/1210.7750), Katz, Schaps, and Shnider, *Perspectives on Science* (2013); free arXiv copy. The historians' argument over Fermat's *e*. Scholarly and fairly technical.

## Next stop

- [[Ibn al-Haytham]]: the same slicing idea, 600 years earlier
- [[Newton vs Leibniz]]: who joined the two halves, and the fight over credit
- [[Weierstrass Function]]: the 19th century finally makes "infinitely thin" rigorous, and finds monsters
- [[Napkin Ring Problem]]: Cavalieri's principle as a party trick
- [[Stories]]
