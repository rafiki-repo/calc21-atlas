---
type: open-problem
status: draft
updated: 2026-12-21
last_checked: 2026-12-21
tags: [functional-analysis, operators, hilbert-space, ai, lean]
sources: [github.com/anthropics/formal-math, quantamagazine.org, terrytao.wordpress.com, arxiv.org, en.wikipedia.org]
---

# Invariant Subspace Problem

**Hook:** Every square matrix has an eigenvector (once complex numbers are allowed): a direction it leaves pointing the same way. Does that survive in infinitely many dimensions? Analysts asked for decades. In December 2026 a five-page, AI-written paper said **no**, with a Lean proof attached, and Terence Tao wrote 35 pages explaining how anyone might have found it.

## The question

An **[[Glossary#Operator|operator]]** is a linear map, the infinite-dimensional cousin of a matrix. A subspace is **invariant** if the operator never pushes a vector out of it (see [[Glossary#Invariant subspace|invariant subspace]]).

- **Finite dimensions:** easy. Any complex matrix has an **[[Glossary#Eigenvalue|eigenvector]]**, and the line through it is invariant.
- **Infinite dimensions:** eigenvectors can vanish. The *shift*, which slides a sequence (*a*₁, *a*₂, ...) one step to the right, has none, though it still has plenty of invariant subspaces.
- **The problem:** does *every* bounded operator on a separable, infinite-dimensional complex **[[Glossary#Hilbert space|Hilbert space]]** (think: infinite sequences whose squares add up to something finite, the space ℓ²) have a closed invariant subspace other than {0} and the whole space?

## How it got here

| When | What |
|---|---|
| 1930s (unpublished) | John von Neumann: **yes** for compact operators, on Hilbert space |
| 1954 | Aronszajn and Smith publish the compact case, for Banach spaces too |
| 1966 | Bernstein and Robinson extend it using **[[Nonstandard Analysis]]**; Halmos reproves it without infinitesimals in the same journal issue |
| 1973 | Lomonosov: yes for any operator that commutes with a nonzero compact one |
| 1975-87 | Per Enflo: **no** on some Banach space (announced 1975, published in *Acta Mathematica* 1987) |
| 1984-85 | Charles Read: no, even on the familiar space ℓ¹ |
| 2011 | Argyros and Haydon: a Banach space where the answer is yes for every operator |
| 2023 | Preprints by Enflo and by Neville claim **yes** on Hilbert space (Wikipedia reports both later failed) |

So by 2026 the Banach-space version was settled both ways, and **Hilbert space**, the most natural setting, was the open case.

## Status (checked 2026-12-20)

**Claimed resolved, negatively; Lean-checked; not yet peer reviewed.**

- **Dec 2, 2026:** Anthropic posted *A counterexample to the invariant subspace problem on ℓ²*, credited to "Claude (Anthropic)." The operator is a limit of finite **nilpotent** blocks (matrices that become zero when raised to some power), copies of which are coupled by small nudges. Its AI-usage statement says an internal Claude model produced the proof on Nov 14, and Anthropic researchers read and confirmed it. It credits inspiration from a construction in OpenAI's October 2026 release.
- **The Lean check:** the repository proves the negation of the full Hilbert-space statement in Lean 4 with Mathlib, using only Lean's standard axioms; two outside kernel checkers also accepted it. The README warns that no tool checks that the Lean statement matches the paper, so the statement file is kept short for humans to compare.
- **Tao's verdict, so far:** *Quanta* quotes him calling it "surprisingly elementary." On his blog (Dec 15) he says the five pages are "very densely written without any motivation," took him close to an hour to follow, and that he had not yet checked a few small steps carefully. His arXiv paper (2612.21477) retells the proof as an exploration, wrong turns included.
- **Within a week, follow-ups:** preprints by other mathematicians extend it to all reflexive *L*ᵖ spaces (Mathur and Gupta, claiming a Lean check of the main theorem), to real Hilbert spaces (Badea, who also says such operators are "abundant"), and to invariant convex sets (Badea, Calderaro, Noor, Viana Reis). All are preprints.
- **A side road, settled the other way:** in the 1950s Errett Bishop proposed a family of operators on functions on [0, 1) (multiply by *x*, then shift by an irrational amount α, wrapping around) as likely counterexamples. A Nov 30, 2026 preprint by Eva Gallardo-Gutiérrez and Miguel Monsalve López claims every one of them *does* have an invariant subspace, using tools from operator algebras (arXiv 2612.00252; not yet peer reviewed).

## Why it connects to calculus

Calculus is full of operators: **differentiation** and **integration** are linear maps on spaces of functions. The integral *f* ↦ ∫₀ˣ *f* (the Volterra operator) is a classic example with no eigenvalues at all. Asking what every operator must leave alone is the infinite-dimensional version of the eigenvector story from linear algebra, and the setting of quantum mechanics.

## Next stop

- [[AI as Research Collaborator]]: episode 7, and the run of AI-found counterexamples
- [[Smale Mean Value Problem]]: another guess that fell to an AI counterexample in 2026
- [[Proof Assistants and Lean]]: what "Lean-checked" does and doesn't certify
- [[Terence Tao]]: who explained it
- [[Open Problems]]

## Sources (checked 2026-12-20)

- [anthropics/formal-math: isp-hilbert-spaces](https://github.com/anthropics/formal-math/tree/main/isp-hilbert-spaces), GitHub: README, Lean files, and the five-page paper (PDF)
- [The AI Avalanche Continues to Sweep Over Math](https://www.quantamagazine.org/the-ai-avalanche-continues-to-sweep-over-math-20261211/), *Quanta*, Dec 11, 2026
- [A motivated explanation of the negative solution to the invariant subspace problem](https://terrytao.wordpress.com/2026/12/15/a-motivated-explanation-of-the-negative-solution-to-the-invariant-subspace-problem/), Terence Tao's blog, Dec 15, 2026; paper: [arXiv 2612.21477](https://arxiv.org/abs/2612.21477)
- Follow-ups: [arXiv 2612.12033](https://arxiv.org/abs/2612.12033) (Mathur, Gupta), [arXiv 2612.11974](https://arxiv.org/abs/2612.11974) (Badea), [arXiv 2612.15738](https://arxiv.org/abs/2612.15738) (Badea et al.); Bishop operators: [arXiv 2612.00252](https://arxiv.org/abs/2612.00252) (Gallardo-Gutiérrez, Monsalve López)
- [Invariant subspace problem](https://en.wikipedia.org/wiki/Invariant_subspace_problem), Wikipedia (history; its 2026 section was internally inconsistent when checked)
