---
type: puzzle
status: draft
updated: 2026-12-28
last_checked: 2026-12-28
tags: [intermediate-value-theorem, continuity, geometry, recreational]
sources: [arxiv.org math/0511490, divisbyzero.com]
---

# Wobbly Table

**Hook:** Your café table rocks. Don't fold a napkin. **Turn the table.** On bumpy ground, somewhere within about a quarter turn, all four feet touch down. A first-year calculus theorem says so.

## The puzzle

A perfectly made square table stands on uneven ground, and one foot hovers. Why must turning it on the spot work?

## Why it works

Watch one pair of opposite feet, and keep the other pair on the ground.

1. **Now:** the watched pair hovers *above* the ground.
2. **After a quarter turn:** each pair has moved to where the other pair started. If the first pair is still kept on the ground, the watched pair would have to be *below* it.
3. **In between:** the height changes [[Glossary#Continuity|continuously]] from plus to minus. By the [[Glossary#Intermediate value theorem|intermediate value theorem]], it is zero somewhere. There, all four feet touch.

## Try it: the four-line version

Simplify: the feet sit on a circle, and *g*(*θ*) is the ground's height at angle *θ*. Four feet at the corners of a square can all touch exactly when the two diagonals have equal height sums. So define

> *h*(*θ*) = [*g*(*θ*) + *g*(*θ* + 180°)] − [*g*(*θ* + 90°) + *g*(*θ* + 270°)]

**Question 1:** what is *h*(*θ* + 90°) in terms of *h*(*θ*)? Why does that finish the proof?
**Question 2:** the ground is *g*(*θ*) = 3 cos 2*θ* + cos *θ* (in millimetres). How far do you turn from *θ* = 0?

<details><summary>Answers</summary>

**1.** The brackets swap, so *h*(*θ* + 90°) = −*h*(*θ*). If *h* is positive now, it is negative a quarter turn later, so it is zero in between.

**2.** The cos *θ* terms cancel: they only *tilt* the table, and a tilted table doesn't wobble. What's left is *h* = 12 cos 2*θ*, which is zero at **45°**.
</details>

## The fine print

The rough argument is old. Martin Gardner printed it in *Scientific American* in 1973. Making it rigorous for a real table, with a solid top and legs that tilt, took until the 2000s. Bill Baritompa, Rainer Löwen, [[Burkard Polster]], and Marty Ross proved that turning works for any **rectangular** table, if:

- **the ground isn't too steep:** no line between two points of it rises by more than about **35.26°** (that's arctan 1/√2). This is a [[Glossary#Lipschitz continuous|Lipschitz]] condition;
- **the legs are long enough:** at least half the table's diagonal.

A rectangle may need up to a half turn, because a quarter turn doesn't map it onto itself.

**When it fails:** if one *leg* is short, no turning helps. And a tiled floor can have small cliffs, so the height jumps and the theorem no longer applies.

## Go deeper (checked 2026-12-28)

- ["Mathematical Table Turning Revisited"](https://arxiv.org/abs/math/0511490) (arXiv, 2005; later in the *Mathematical Intelligencer*): starts at the café, ends with practical advice. The first four pages are very readable. Free.
- ["Wobbly tables and the intermediate value theorem"](https://divisbyzero.com/2008/09/11/wobbly-tables-and-the-intermediate-value-theorem/), Dave Richeson's *Division by Zero* blog, Sep 2008: how he uses it to teach the theorem. Free.

## Next stop

- [[Inscribed Square Problem]]: the same quarter-turn idea, used in the 1910s to find squares on curves, and still not enough for every curve
- [[Block Stacking Problem]]: more trouble at the edge of a table
- [[Cauchy and Bolzano]]: who first proved the intermediate value theorem
- [[Burkard Polster]]: one of the table turners
- [[Puzzles]]
