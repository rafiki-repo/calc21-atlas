---
type: application
status: draft
updated: 2026-12-23
last_checked: 2026-12-22
tags: [biology, optimization, derivatives, tangent-line, decision-making]
sources: [en.wikipedia.org (Marginal value theorem), pmc.ncbi.nlm.nih.gov (Vásquez and Kacelnik 2000), ora.ox.ac.uk (Scholey, Apps, and Humphries 2026), cdmlab.wustl.edu (Zalabak et al. 2026)]
---

# Marginal Value Theorem

**Hook:** You're picking apples. The easy ones are gone and each new one takes longer. When do you walk to the next tree? In 1976 the ecologist Eric Charnov answered with a derivative, and some birds and flies act roughly as if they had read him.

*(Not to be confused with the [[Glossary#Mean value theorem|mean value theorem]], though both compare a slope with an average.)*

## The rule

Let *g*(*t*) be the food gained after *t* minutes in a patch. It rises quickly, then flattens. Getting to the next patch costs *T* minutes and earns nothing. The long-run rate is

$$R(t) = \frac{g(t)}{t + T}$$

Set *R*′(*t*) = 0 and the quotient rule leaves one clean condition:

$$g'(t) = \frac{g(t)}{t + T}$$

**Leave when the rate you are earning right now drops to your average rate overall, travel included.** Not when the patch is empty.

**In a picture:** mark a point *T* minutes to the *left* of zero on the time axis and draw the line from there that just touches the curve *g*. The touching point is the time to go; the line's slope is the best possible rate.

## What it predicts

- **Longer trips, longer stays.** If the next tree is far, it pays to pick this one cleaner.
- **A richer world, shorter stays.** When the average is high, a fading patch loses its appeal sooner.

## Try it

A patch yields *g*(*t*) = 100(1 − *e*^(−*t*/5)) berries after *t* minutes. How long is the best stay if the next patch is 2 minutes away? 10 minutes?

<details><summary>Answer</summary>

The condition becomes *e*^(*t*/5) = 1 + (*t* + *T*)/5, which needs a calculator. For *T* = 2, *t* ≈ **3.9 minutes**, leaving about 46% of the berries behind. For *T* = 10, *t* ≈ **7.5 minutes**, leaving about 22%.
</details>

## Does nature obey?

Roughly, yes; exactly, often not.

- **Great tits** stayed longer in patches that were farther apart (Cowie, 1977).
- **Dung flies:** the model puts the best mating time at about 40 minutes; the observed average was 36.
- **Starlings** matched the predictions well when alone. With a flock next door, they chose to feed more slowly on that side, cutting their own gain rate by about 24% (Vásquez and Kacelnik, 2000).
- **People and rats** vary a lot in when they leave. A 2026 *Communications Psychology* paper (68 people in two datasets, 8 rats) finds that adding randomness to the choice is enough to explain it.
- **People also plan ahead.** In a 2026 *Cognition* study, players harvested on one island while two others were on offer. They broadly followed Charnov's rule, but also weighed what the *other* islands were worth, especially the players who planned most. In simulations, a bit of that paid off.

**The fine print:** the model assumes the forager knows the average rate, and it ignores predators, company, and uncertainty.

## Go deeper (checked 2026-12-22)

- [Marginal value theorem](https://en.wikipedia.org/wiki/Marginal_value_theorem), Wikipedia: the tangent picture, the animal tests, and the criticisms
- [Foraging rate versus sociality in the starling](https://pmc.ncbi.nlm.nih.gov/articles/PMC1690504), Vásquez and Kacelnik, *Proceedings of the Royal Society B* (2000). Free.
- [Stochastic choice drives variability in patch foraging decisions in humans and rats](https://doi.org/10.1038/s44271-026-00465-0), Scholey, Apps, and Humphries, *Communications Psychology* (2026). Open access. (final version dated Aug 7, 2026; checked 2026-12-23)
- [Model-based planning in structured foraging environments](https://cdmlab.wustl.edu/papers/ZalabakEtAl_2026_Cognition.pdf), Zalabak, Bustamante, and Kool, *Cognition* 267 (2026). PDF on the authors' lab site. (checked 2026-12-23)

## Next stop

- [[Glossary#Tangent line|Tangent line]]: the whole theorem is one of these
- [[Pursuit Curves]]: when dinner runs away instead of running out
- [[SIR Epidemic Model]]: another place where a rate crossing a threshold decides everything
- [[Applications]]
