---
type: resource
status: draft
updated: 2026-12-31
last_checked: 2026-12-31
cost: DLMF and Rubi free; Gradshteyn and Ryzhik is commercial
aliases: [DLMF, Gradshteyn and Ryzhik, Abramowitz and Stegun]
tags: [integrals, reference, special-functions, history, errata]
sources: [dlmf.nist.gov, nvlpubs.nist.gov, physicstoday.aip.org, arxiv.org, rulebasedintegration.org, en.wikipedia.org]
---

# Integral Tables

**Hook:** Before the "integrate" button there was the big book of answers. One began as a Depression-era jobs program. Another carried a mistake by Cauchy, "the Father of rigour," that went uncaught for about 185 years.

## The shelf

| Reference | What it is | Cost |
|---|---|---|
| **[DLMF](https://dlmf.nist.gov/)** (Digital Library of Mathematical Functions) | The US standards agency NIST's online reference: 36 chapters of formulas, graphs, and definitions, with rotatable 3D plots. The place to look when a computer answers "erf" or "elliptic integral" and you want to know what that is. Updated quarterly (version 1.2.9, Dec 15, 2026) | Free |
| **Abramowitz and Stegun**, *Handbook of Mathematical Functions* (1964) | The DLMF's paper ancestor: 1,046 pages, 29 chapters, mostly number tables | Dover reprint |
| **Gradshteyn and Ryzhik**, *Table of Integrals, Series, and Products* | The giant list of integrals. Started in Russia in 1943 with about 5,000 formulas; the 8th English edition (2014) has over 10,000 entries | Commercial |
| **[Rubi](https://rulebasedintegration.org/)** | A table that applies itself: 6,700+ integration rules arranged as a decision tree, able to show each step. Its authors report that it beats Maple and Mathematica on their own test set of 72,000+ problems | Free; add-on for computer algebra systems |

## A handbook built by the unemployed

In 1938 a New Deal agency, the WPA, opened the **Mathematical Tables Project** in New York. It hired 450 clerks to compute functions by hand, under mathematician **Gertrude Blanch**. Two of its veterans, **Milton Abramowitz** and **Irene Stegun**, went on to edit the *Handbook*. Abramowitz died in 1958 with the book unfinished, and Stegun saw it through to print in 1964.

It has sold over 150,000 government copies, plus an estimated three to six times that in commercial reprints. Its web successor dropped the number tables: your phone does those now.

## Can you trust the table?

Mostly. Not entirely.

- **The Cauchy slip.** In 1815 Cauchy evaluated some convergent integrals correctly, then differentiated them under the integral sign, which wasn't allowed there. Out came "values" for integrals such as ∫₀^∞ *x* sin(*x*²) sin(*x*) d*x*, which has no value: it never settles down. David Bierens de Haan's 1858 table copied it, and Gradshteyn and Ryzhik included it from 1963. **Erik Talvila** spotted it in 2000 while browsing a table "on a dull Sunday afternoon." It has since been removed. (This is the fine print on the [[Feynman Integration Trick]].)
- **The proofreaders.** **Victor Moll** (Tulane) and George Boros set out to *prove* every entry in Gradshteyn and Ryzhik, and found the task "monumental." More than 30 papers have covered about 900 entries. Moll now co-edits the book.

## Spot the misprint

The 6th edition listed this as entry 3.248.5:

$$\int_0^\infty \frac{dx}{(1+x^2)^{3/2}\sqrt{\varphi+\sqrt{\varphi}}} = \frac{\pi}{2\sqrt6}\approx 0.6413, \qquad \varphi = 1+\frac{4x^2}{3(1+x^2)^2}$$

It is wrong. Can a quick estimate catch it? (Hint: φ is always between 1 and 4/3, and ∫₀^∞ d*x*/(1+*x*²)^(3/2) = 1.)

<details><summary>Answer</summary>

No, and that's the lesson. Putting in the largest and smallest φ traps the integral between about 0.634 and 0.707. The printed value fits comfortably. The true value is 0.66638 (this Atlas checked it numerically). A plausible wrong answer is the hardest kind to notice.

The editors deleted the entry. In 2018 Juan Arias de Reyna found the exact value, which needs two elliptic integrals. Which *similar* integral really equals π/(2√6)? He said he still had no good answer.
</details>

## Good for / not good for

- **Good for:** definite integrals with exact answers, named functions, and checking a computer algebra system against a second source.
- **Not good for:** learning to integrate. The tables give answers, not reasons.

## Sources (checked 2026-12-31)

- [Handbook of Mathematical Functions](https://nvlpubs.nist.gov/nistpubs/sp958-lide/html/135-139.html), NIST history: the *Handbook*, Abramowitz, and Stegun
- [NIST's Digital Library of Mathematical Functions](https://physicstoday.aip.org/features/nists-digital-library-of-mathematical-functions), *Physics Today*
- [Some divergent trigonometric integrals](https://arxiv.org/abs/math/0101011), Erik Talvila, arXiv (a version was due in the *American Mathematical Monthly*)
- [True value of an integral in Gradshteyn and Ryzhik's table](https://arxiv.org/abs/1801.09640), Juan Arias de Reyna, arXiv preprint, 2018
- Wikipedia: [Mathematical Tables Project](https://en.wikipedia.org/wiki/Mathematical_Tables_Project) (450 clerks, Blanch); [Gradshteyn and Ryzhik](https://en.wikipedia.org/wiki/Gradshteyn_and_Ryzhik) (editions, Moll's count)

## Next stop

- [[Integrals With No Formula]]: why some answers need a named function
- [[Machines That Integrate]]: the programs that made the big book optional
- [[Cauchy and Bolzano]]: the Father of rigour on a better day
- [[Graphing and Computer Algebra Tools]]: the button
- [[Resources]]
