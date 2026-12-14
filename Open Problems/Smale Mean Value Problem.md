---
type: open-problem
status: draft
updated: 2026-12-14
last_checked: 2026-12-14
tags: [polynomials, critical-points, mean-value-theorem, complex-analysis, ai, lean]
sources: [en.wikipedia.org, mathworld.wolfram.com, github.com/tadamcz/mean-value-problem, arxiv.org, hexagonmath.org]
---

# Smale Mean Value Problem

**Hook:** In 1981 Stephen Smale proved a polynomial "mean value" bound with the constant 4, and guessed that the true answer was 1. In autumn 2026 an AI found a counterexample to his guess, and a string of preprints followed, ending with a claim that 4, his first rough estimate, was exactly right.

## The question

The **[[Glossary#Mean value theorem|mean value theorem]]** from first-year calculus ties a secant slope (an average) to a derivative at one point. Smale asked for a version for complex polynomials, built around the **[[Glossary#Critical point|critical points]]** (where *p*′ = 0):

> For a polynomial *p* of degree at least 2 and any point *z*, is there a critical point *c* with
> |*p*(*z*) − *p*(*c*)| / |*z* − *c*| ≤ *K* · |*p*′(*z*)| ?

In words: the **[[Glossary#Divided difference|slope of the chord]]** from *z* to some flat spot is never much steeper than the slope at *z* itself.

- **Smale (1981)** proved it with ***K* = 4**, and asked whether *K* = 1 works (or even (*d* − 1)/*d* for degree *d*).
- *K* can't go below (*d* − 1)/*d*: the polynomial *z*ᵈ − *d* *z* forces it. So "1" was the natural guess.
- **Before 2026:** the guess held for special families (Tischler, 1989: all roots real, or all the same size) and for small degrees. The best general bounds crept just under 4, such as Crane's 2007 bound for degree 8 and up, but no bound below 4 was known for all degrees at once (Wikipedia).

Same family of questions as the [[Sendov Conjecture]]: where do a polynomial's flat spots sit relative to everything else it does?

## Status (checked 2026-12-14)

| When | What | Standing |
|---|---|---|
| Sep 2026 | A pre-release OpenAI model, **GPT-6 Astra**, working autonomously inside an Epoch AI test run, produced a **Lean-checked disproof of *K* = 1**. Its repository (maintained by Tom Adamczewski) says no human steered the search; it took about 15 hours and cost about $265. The polynomial's degree is "very large" and left unspecified | Machine-checked; the README says the proof account "has not been checked by a human mathematician" |
| Oct 15, 2026 | **Aneesh Jatar and Tuen Wai Ng** recast the problem in terms of univalent (one-to-one) maps of the disk and built counterexamples of large degree with ratio above **1.1018**. The same construction shows two related constants in Smale's 1981 paper (his "Problems 1A and 1B") cannot be lowered | Preprint, arXiv 2610.21472 |
| Oct 26, 2026 | **Adamczewski and Matthew Colbrook** give a human-readable account of why counterexamples exist (a geometric condition on a curve's boundary) and an explicit example of **degree 29,984**, checked by interval arithmetic | Preprint, arXiv 2610.36158 |
| Nov 10, 2026 (v4 Dec 7) | **Dave Goel** claims the best constant **is exactly 4**: for each degree it stays below 4, but it creeps up to 4 as the degree grows. Main theorem verified in Lean | Preprint, arXiv 2611.17373 |

- **How the claims were made.** According to *MathWorld*, Jatar and Ng used AI for numerical experiments. Goel's Hexagon page says the work was "done overwhelmingly by AI models" (Claude, ChatGPT, Gemini) that he steered, and that some parts, but not all, have been checked and understood by a human.
- **Not peer reviewed.** *MathWorld* (updated Dec 13) describes the counterexamples as mostly unrefereed claims, while reporting Goel's sharp constant. A later Jatar-Ng preprint (arXiv 2608.27047, v2 Nov 30) already treats both as known.
- **The cheeky bit:** if Goel is right, Smale's quick 1981 bound was the true answer and his hopeful guess was not.

## Why it connects to calculus

It is the mean value theorem's question asked again for complex polynomials: compare an **average rate of change** with an **instantaneous** one. The answer turns on a fact about calculus in the complex plane: if all of a polynomial's critical points crowd near the edge of a suitably curved region, every chord from a chosen point to a flat spot can come out steeper than the tangent there (Adamczewski and Colbrook).

## Next stop

- [[Sendov Conjecture]]: the sibling question about roots and flat spots, proved with AI help in Aug 2026
- [[Jacobian Conjecture]]: another polynomial guess that fell to an AI-found counterexample
- [[AI as Research Collaborator]]: episode 4c, and the wider pattern
- [[Proof Assistants and Lean]]: what "Lean-checked" does and doesn't certify
- [[Open Problems]]

## Sources (checked 2026-12-14)

- [Mean value problem](https://en.wikipedia.org/wiki/Mean_value_problem), Wikipedia (statement, Smale 1981, Tischler, Crane, *z*ᵈ − *dz* example)
- [Smale's Mean Value Conjecture](https://mathworld.wolfram.com/SmalesMeanValueConjecture.html), Wolfram *MathWorld*, updated Dec 13, 2026 (timeline, AI disclosures, review status)
- [tadamcz/mean-value-problem](https://github.com/tadamcz/mean-value-problem), GitHub: the Lean 4 disproof of *K* = 1 and how it was found
- [Smale's mean value constant and admissible univalent Blaschke pairs](https://arxiv.org/abs/2610.21472), Jatar and Ng, arXiv, Oct 2026
- [From boundary geometry to counterexamples in Smale's mean value problem](https://arxiv.org/abs/2610.36158), Adamczewski and Colbrook, arXiv, Oct 2026
- [Smale's mean value constant (1981) equals 4](https://arxiv.org/abs/2611.17373), Goel, arXiv, Nov 2026 (v4 Dec 7); [Hexagon page](https://hexagonmath.org/2611.00282) with AI-use statement
- [Smale's Mean Value Conjecture and its Dual Conjecture for Complex Polynomials](https://arxiv.org/abs/2608.27047), Jatar and Ng, arXiv (v2 Nov 30, 2026)
