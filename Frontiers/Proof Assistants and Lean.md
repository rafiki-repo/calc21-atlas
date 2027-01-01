---
type: topic
status: draft
updated: 2027-01-01
last_checked: 2026-11-13
tags: [ai, lean, formalization, proof-assistants]
sources: [leanprover-community.github.io, teorth.github.io, math-inc.github.io, techcrunch.com]
---

# Proof Assistants and Lean

**Hook:** What if a computer refused to accept a proof until every single step, down to "why is this limit allowed?", had been justified?

## The idea

A **proof assistant** is software that checks a proof line by line against strict logical rules. If the check passes, the logic is valid. **Lean** is one of the most widely used, and it is where much of the current AI-and-math work happens. Its community library, **Mathlib**, collects formalized mathematics, including a large amount of real and complex analysis: limits, derivatives, integrals, and series.

**Formalizing** means translating ordinary math into this checkable form. **Autoformalization** means having AI do the translating.

## Why calculus people care

- Calculus is full of fine print (continuity, convergence, swapping limits and integrals). A proof assistant won't let you skip any of it.
- AI-generated proofs can be machine-checked, which is the main proposed answer to "how do we trust a chatbot's math?"

## Milestones worth knowing

- **Analysis I, in Lean (2025).** [[Terence Tao]] released a Lean companion to his undergraduate analysis textbook. It covers material from constructing the real numbers through derivatives, Riemann integration, and the [[Fundamental Theorem of Calculus]]. See [[Lean Companion to Analysis I]].
- **Carleson's theorem (2024-25).** Do Fourier series of continuous functions converge? Lennart Carleson proved in 1966 that they do at *almost every* point, with a famously hard proof. A collaborative project around Floris van Doorn (Bonn) formalized it from a blueprint written for the purpose, in about 13 months (June 2024 to July 2025) and 35,600 lines. A more general version (Carleson-Hunt) is stated but still has a gap. The full story: [[Do Fourier Series Converge]].
- **Strong Prime Number Theorem (2025).** Math Inc. reports that its agent, **Gauss**, completed a challenge set by Tao and Alex Kontorovich in about three weeks. The result is roughly **25,000 lines** of Lean, including the complex-analysis groundwork the proof needed. Humans supplied the plan (a "blueprint") and reviewed key lemmas. The speed claims are the company's own.
- **ζ(5) is irrational (Sep-Oct 2026).** Within weeks of Aabir Fauzan's preprint, Dan Romik directed a complete Lean 4 formalization (about 29,000 lines, written by Claude models). It assumes the prime number theorem, which Mathlib lacks, so Lean checks "prime number theorem implies ζ(5) is irrational." See [[Irrationality of Zeta Values]].
- **The Riemann hypothesis (Nov 2026).** [[Levent Alpoge|Levent Alpöge]] released a claimed proof as about **17 million lines** of Lean that depend only on Mathlib. On Nov 21 the Lean FRO and the Mathlib Initiative certified that the theorem is exactly Mathlib's statement of the hypothesis and that the proof passes several independent checkers. Humans have yet to explain the argument. See [[Riemann Hypothesis]].
- **The Stacks Project (Nov 2026).** The startup Axiom Math says its agents turned this roughly 7,600-page algebraic geometry reference into about 16 million lines of Lean (reported by *TechCrunch*). It is not calculus, but it shows how quickly the scale is growing. The claims are the company's own.

**Calculus homework, with a receipt.** A single-author preprint (Ramy Shahin, arXiv, Oct 2026) builds a Lean tool that differentiates a formula *and* hands back a machine-checked certificate that the derivative is right, plus the domain where it holds. It reuses Mathlib's own derivative rules; on 500 random functions it succeeded every time, with a median of 0.18 seconds each. Contrast a chatbot, which can give a fluent derivative with no proof attached.

**Want to try it?** Tao's **Lean Grimoire** (Nov 2026) is a browser logic game that can show the Lean proof behind each move. It covers logic, not calculus, but it's a gentle way in. [Play it](https://teorth.github.io/tao-web/apps/grimoire.html).

## The fine print

- Lean checks that a proof proves **the statement as written in Lean**. If that statement mistranslates the original theorem, the check is meaningless. Reviewing the statements is still human work. A live example: an Oct 2026 preprint argues that the Lean version of OpenAI's Navier-Stokes proof does not match the written one (see [[Navier-Stokes Smoothness Problem]]).
- Formal proof says nothing about originality or who deserves credit.
- A certified proof can still be one nobody understands. The Riemann hypothesis claim is the first famous case.

## Next stop

- [[Lean Companion to Analysis I]]: see a real calculus course, machine-checked
- [[AI as Research Collaborator]]: where AI produces new math, not just checks it
- [[Riemann Hypothesis]]: the biggest Lean check yet
- [[Proof in the Age of AI]]: the argument over proofs that are checked but not understood
- [[Calculus and AI]]: the overview
- [[Glossary#Proof assistant]]

## Sources (checked 2026-11-13)

- [Lean community and Mathlib](https://leanprover-community.github.io/)
- [Lean verification of the Riemann Hypothesis](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/), Lean FRO and Mathlib Initiative, Nov 21, 2026 (checked 2026-11-26)
- [Carleson formalization](https://github.com/fpvandoorn/carleson), GitHub repository (checked 2027-01-01); [project paper](https://arxiv.org/abs/2609.31334), arXiv preprint, Sep 2026; [blueprint](https://arxiv.org/abs/2405.06423), arXiv 2024
- [Automatic Certified Differentiation in Lean](https://arxiv.org/abs/2610.36396), Shahin, arXiv preprint, Oct 2026 (checked 2026-12-06)
- [Strong PNT project page](https://math-inc.github.io/strongpnt), Math Inc. (self-reported)
- [Axiom Math wants to keep AI slop out of mathematics](https://techcrunch.com/2026/11/05/axiom-math-wants-to-keep-ai-slop-out-of-mathematics/), *TechCrunch*, Nov 5, 2026
