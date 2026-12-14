---
type: open-problem
status: draft
updated: 2026-12-14
last_checked: 2026-12-02
tags: [polynomials, critical-points, complex-analysis, ai, lean]
sources: [terrytao.wordpress.com, arxiv.org, github.com/teorth/sendov, en.wikipedia.org]
---

# Sendov Conjecture

**Hook:** Where are the flat spots of a polynomial, compared with its roots? A 1959 guess said "never far away." It resisted proof for 67 years. In August 2026 an AI-assisted proof appeared, and within a week [[Terence Tao]] had shortened it and called it "remarkably elementary."

## The question

Take a polynomial whose roots (zeros) all lie in the disk of radius 1 around 0 in the complex plane. Its **critical points** are where the derivative is zero, the flat spots you hunt for in a first calculus course.

**Sendov's conjecture:** for every root, there is a critical point **within distance 1** of it.

- **Why it is believable:** the **Gauss-Lucas theorem** (1800s) already says the critical points sit inside the "rubber band" stretched around the roots. Sendov asks for something stronger: every single root has a critical point nearby.
- **Who posed it:** Blagovest Sendov, in 1959. Walter Hayman's 1967 problem book credited it to Ljubomir Iliev, so it is sometimes called **Ilieff's conjecture**.
- **Phelps-Rodriguez conjecture:** a sharper version asking for a critical point at distance *strictly* less than 1, except for one family of extreme examples.

## Status (checked 2026-12-02)

| When | What |
|---|---|
| 1969-1999 | Proved for degrees up to 8, one degree at a time (Brown and Xiang finished degree 8 in 1999) |
| 2020 | [[Terence Tao]] proved it for **all sufficiently large degrees**, but with no usable bound on "large" (*Acta Mathematica*, 2022) |
| Aug 5, 2026 | **Lech Mazur** posted a proof for **every degree**, made with an AI tool. Tao's post links Mazur's PDF and a Lean check on the ProofAtlas site |
| Aug 12, 2026 | Tao posted a "digestion": a shorter human-readable version, which also proves the Phelps-Rodriguez conjecture. His Lean formalization is about **15,000 lines**, against about 90,000 for the original |

- **Not yet peer reviewed.** Both the original and Tao's version are posts and preprints, but both are machine-checked in Lean, and Tao has studied the argument line by line.
- **Some computer help remains.** The middle range of degrees (roughly 5 to 200) is handled by a numerical check, which is also verified in Lean.
- **Follow-ups:** new preprints already study the method, for example [arXiv 2609.04246](https://arxiv.org/abs/2609.04246) (Aug 2026, revised Nov 30) on the optimization problem at the heart of the Mazur-Tao reduction.
- **Earlier claims:** several "proofs" posted before 2026 (2019-2022) were never confirmed. Treat new claims with the same caution.

## Why it connects to calculus

- The whole question is about **roots of f versus roots of f′**: the same comparison as Rolle's theorem (between two roots of a real function lies a flat spot), moved into the complex plane.
- Tao says the final proof uses only basic tools: the fundamental theorem of algebra, a few facts about simple transformations of the plane, and a classical inequality about averages (Maclaurin's). It writes the polynomial two ways, once from its roots and once from its critical points, and plays the two against each other.

## Why it matters beyond the problem

This is one of the clearest 2026 cases of an AI-made proof that **humans could read and shrink**, in contrast to the 17-million-line [[Riemann Hypothesis]] claim. See [[AI as Research Collaborator]] and [[Proof in the Age of AI]].

## Sources

- [A digestion of the proof of Sendov's conjecture](https://terrytao.wordpress.com/2026/08/12/a-digestion-of-the-proof-of-sendovs-conjecture/), Terence Tao, blog post, Aug 12, 2026 (statement, history of partial results, Mazur credit, the simplified proof)
- [teorth/sendov](https://github.com/teorth/sendov), Tao's Lean formalization; its "making of" page describes how it was built with AI coding agents
- [Sendov's conjecture for sufficiently high degree polynomials](https://arxiv.org/abs/2012.04125), T. Tao, arXiv 2020; *Acta Mathematica* 229 (2022)
- [Sendov's conjecture](https://en.wikipedia.org/wiki/Sendov%27s_conjecture), Wikipedia (naming history, Aug 5 date)

## Next stop

- [[Smale Mean Value Problem]]: its sibling about chords and flat spots, where an AI found a counterexample in 2026
- [[Jacobian Conjecture]]: another polynomial question that fell to AI-assisted work in 2026
- [[Proof Assistants and Lean]]: how the proof was checked
- [[AI as Research Collaborator]]: where this episode fits
- [[Open Problems]]
