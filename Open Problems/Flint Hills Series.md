---
type: open-problem
status: draft
updated: 2026-12-26
last_checked: 2026-12-26
tags: [series, convergence, pi, irrationality, ai, lean]
sources: [mathworld.wolfram.com, en.wikipedia.org, arxiv.org, github.com/openai/math]
---

# Flint Hills Series

**Hook:** Here is an infinite sum any calculus student can write down: 1/(*n*³ sin² *n*), added up over *n* = 1, 2, 3, ... Does it converge? The usual convergence tests don't settle it. The answer depends on how well fractions can imitate π.

**Status (as of 2026-12-26): convergence claimed, not peer reviewed.** It would follow from an OpenAI paper about π, released in October 2026.

## Why it's tricky

The 1/*n*³ part shrinks fast, and 1 + 1/2³ + 1/3³ + ... converges easily. The trouble is sin² *n* in the denominator (angles in radians). Sine is zero at multiples of π. No whole number *is* a multiple of π, but some come very close, and then the term **spikes**.

- **22 is nearly 7π**, because 22/7 is nearly π. That term is about **1.2**, while its neighbours are about 0.0001.
- **355 is nearly 113π**, because 355/113 is *very* nearly π. That term is about **24.6**.
- The first 100,000 terms add up to about **30.3145**. A single term, *n* = 355, supplies about 80% of that.

So the sum *looks* settled at 30.31. But could some gigantic *n* sit so close to a multiple of π that it wrecks everything? A computer can't rule that out by adding more terms.

**Try it:** put a calculator in radians and find sin 355. Then square it, multiply by 355³, and take the reciprocal.

> **Answer:** sin 355 ≈ −0.0000301, and the term comes out near 24.6.

## The link to π

The **[[Glossary#Irrationality measure|irrationality measure]]** μ of a number says how closely fractions can hug it: roughly, the best fractions *p*/*q* miss by about 1/*q*^μ. Every irrational number has μ of at least 2.

- If π had measure μ, the worst spikes would be about *n*^(2μ − 5) in size. Terms of a convergent series must shrink to zero, so μ can't be above **5/2**. (Max Alekseyev, 2011)
- Going the other way, μ below 5/2 is **enough** for convergence. (Alex Meiburg, 2022)

Mathematicians expected μ(π) = 2, the value almost every number has. *Proving* it was another matter. The best bound was about 7.103 (Zeilberger and Zudilin, 2019), and a September 2026 preprint by Yufei Bai trimmed it to about 7.102. Nowhere near 2.5.

## The 2026 claim

- **What:** OpenAI's paper *The Irrationality Exponent of π Is 2*, dated Sep 24 and released Oct 6, 2026 in a batch of AI-generated manuscripts. Convergence of the Flint Hills series is a corollary.
- **What was checked by computer:** the statement about π has a Lean proof, and *MathWorld* reports an independent check of it. OpenAI's own notes say the step to the Flint Hills series is "outside this selected statement." That step is the part Meiburg's 2022 argument covers.
- **What wasn't:** no peer review. Wikipedia describes the proof as under review as of Dec 22, 2026, while *MathWorld* states it as proved.
- **A different attempt, withdrawn:** a 2025 preprint claiming convergence was withdrawn by its author in September 2026 over serious errors.

**The name:** Clifford Pickover named it after the Flint Hills of Kansas in *The Mathematics of Oz* (2002).

## Why it connects to calculus

It is a convergence question straight out of a second-semester course, and it shows what the tests take for granted: that you know roughly how big the terms are. Here, knowing that *is* the problem.

## Go deeper (checked 2026-12-26)

- [Flint Hills Series](https://mathworld.wolfram.com/FlintHillsSeries.html), *MathWorld* (updated Dec 22, 2026), and [Wikipedia](https://en.wikipedia.org/wiki/Flint_Hills_series). Free.
- [On convergence of the Flint Hills series](https://arxiv.org/abs/1104.5100), Alekseyev, arXiv 2011, and [Bounds on irrationality measures and the Flint-Hills series](https://arxiv.org/abs/2208.13356), Meiburg, arXiv 2022 (preprints)
- [What OpenAI's Lean file covers](https://github.com/openai/math/blob/main/lean/docs/017.md) (company source)
- [The irrationality measure of π is at most 7.1018...](https://arxiv.org/abs/2609.11276), Bai, arXiv preprint, Sep 2026

## Next stop

- [[Is Pi Plus e a Fraction|Is π + e a Fraction?]]: another easy question about π that was out of reach until 2026
- [[Ant on a Rubber Rope]]: a series that *does* go to infinity, and saves an ant
- [[Irrationality of Zeta Values]]: what other famous sums add up to
- [[Proof Assistants and Lean]]: what a computer check does and doesn't cover
- [[Open Problems]]
