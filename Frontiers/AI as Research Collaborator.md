---
type: topic
status: draft
updated: 2026-12-25
last_checked: 2026-12-20
tags: [ai, research, analysis, pde]
sources: [arxiv.org, deepmind.google, tech-insider.org, simons.berkeley.edu, 1stproof.org]
---

# AI as Research Collaborator

**Hook:** AI is no longer just doing calculus homework. It is turning up strange functions and blow-up solutions that professional analysts hadn't found, and the field is still arguing about what that's worth.

## Episodes to know

**1. AlphaEvolve and the inequality hunters (Nov 2025, preprint)**
Georgiev, [[Javier Gomez-Serrano|Gómez-Serrano]], [[Terence Tao]], and Wagner pointed Google DeepMind's **AlphaEvolve** at 67 problems in analysis, combinatorics, geometry, and number theory. The system writes code that searches for examples, tests them, and refines them. It reportedly matched the best known results in most cases and **improved several**, including bounds on autocorrelation inequalities, a classic type of analysis problem. Most of these are *constructions and bounds*, not new proofs.

**2. Blow-ups in fluid equations (Sep 2025, preprint)**
A DeepMind-led team, working with researchers at Brown, NYU, and Stanford (including [[Tristan Buckmaster]] and [[Javier Gomez-Serrano|Javier Gómez-Serrano]]), used neural networks with very high numerical precision to find new families of **unstable singularities** (solutions that blow up, but only if the starting conditions are exactly right). They found these in equations closely related to Navier-Stokes. They describe the precision as a step toward computer-assisted proofs, but such proofs are not complete. Quanta (Jan 2026) traces the project to 2021 and reports the approximations became about a billion times more accurate since the team's first attempts. This is **not** a resolution of the [[Navier-Stokes Smoothness Problem]].

**3. The mass release (Oct 2026)**
OpenAI published hundreds of manuscripts from an unreleased internal model, claiming full or partial solutions to open problems, including some in differential equations. According to secondary reporting, about **42%** of top-line results had Lean-checked proofs as of Oct 7, three manuscripts were withdrawn after a sign error, and the totals vary by outlet. Mathematicians quoted in coverage raised concerns about credit, overlap with unpublished human work, and how much the field can realistically review. **Status: claims under community review.**

**3b. Waves, and the whole tower (Oct 26, 2026)**
In a second release, OpenAI claimed its models proved Sogge's 1991 [[Local Smoothing Conjecture]] for the wave equation in every dimension, with a Lean check made the day after the proof was generated. If it holds, it settles the [[Kakeya Conjecture]] in every dimension as well. OpenAI calls the manuscripts "raw research data"; no outside review group is named for this result, and the Lean version proves a slightly weaker ("ε-loss") form. **Status: claimed, not peer reviewed.**

**4. A conjecture falls (Jul 2026)**
[[Levent Alpoge|Levent Alpöge]] announced a counterexample to the 87-year-old [[Jacobian Conjecture]] in three dimensions, found with an Anthropic Claude model. It is a short polynomial map that anyone can check, and several mathematicians and an Isabelle formal proof did. The two-dimensional case remains open.

**4b. A proof humans could shrink (Aug 2026)**
Lech Mazur used an AI tool to prove [[Sendov Conjecture|Sendov's conjecture]], a 1959 question about the roots of a polynomial and of its derivative, for every degree, with a Lean check. A week later [[Terence Tao]] posted a shorter, readable version that also settles a sharper variant, and called the argument "remarkably elementary." **Status: Lean-checked, not yet peer reviewed.**

**4c. Smale's guess, and Smale's bound (Sep-Dec 2026)**
In an Epoch AI test run, a pre-release OpenAI model found, with no human steering, a Lean-checked counterexample to the guess in Smale's 1981 [[Smale Mean Value Problem|mean value problem]]. Human-written preprints followed within weeks: an explanation, an explicit degree-29,984 example, and a claim (made with heavy AI help) that Smale's original constant 4 is exactly right. **Status: counterexample machine-checked; the rest are preprints, not peer reviewed.**

**5. The Navier-Stokes claim (Sep 2026)**
OpenAI claimed a Lean-checked proof that the forced 3D Navier-Stokes equations can blow up. The work built on a human strategy by [[Cordoba and Martinez-Zoroa|Córdoba and Martínez-Zoroa]] and arrived amid a credit dispute with [[Tristan Buckmaster|Buckmaster]] and Alpöge's forced-Euler result. **Status: claimed, under review.** See [[Navier-Stokes Smoothness Problem]].

**5b. The unforced claims (Nov 20, 2026)**
Alpöge and Buckmaster claimed AI-assisted, Lean-formalized blow-up for Navier-Stokes **with no outside force**, plus a companion Euler result with Matei Coiculescu. [[Terence Tao]] calls the strategy "broadly clear" but says a professionally written proof still needs work. **Status: claimed.** See [[Navier-Stokes Smoothness Problem]].

**6. The Riemann hypothesis claim (Nov 2026)**
[[Levent Alpoge|Alpöge]] posted a claimed proof of the [[Riemann Hypothesis]], made "working with Claude," as about 17 million lines of Lean. The Lean FRO and Mathlib Initiative certified the Lean proof a day later. It followed two AI-linked steps on the same problem: an Anthropic model's 67.2% bound for zeros on the critical line (Aug) and OpenAI's quasi-Riemann hypothesis (Oct). **Status: formally verified, not yet understood or peer reviewed by humans.**

**7. An operator question from the 1930s, in five pages (Dec 2026)**
Anthropic posted a counterexample to the [[Invariant Subspace Problem]] on Hilbert space, the last natural open case of a question analysts had chased since the 1930s, with a Lean proof. Its paper says an internal Claude model produced the proof on Nov 14, borrowing an idea from OpenAI's October release. [[Terence Tao]] called it "surprisingly elementary" and wrote a 35-page "motivated explanation"; follow-up preprints by other mathematicians appeared within a week. The same fortnight brought a flood of large Lean-backed claims outside analysis, several made with AI (abc conjecture, smooth 4D Poincaré, resolution of singularities) and an argument over Lean code released with deliberately scrambled names (*Quanta*, Dec 11 and 17; see [[Proof in the Age of AI]]). One of them would settle whether [[Is Pi Plus e a Fraction|π + e is a fraction]]. **Status: Lean-checked, not yet peer reviewed.**

## A controlled test: First Proof (Jun-Oct 2026)

Episodes are anecdotes. **First Proof** tries to measure. Mathematicians contributed ten problems from their own unpublished research, each with a human solution of eight pages or less. In late May the organizers ran four AI systems themselves, 24 hours each, no human input, and 30 expert referees graded the 39 solutions.

- **Results (second batch, released Jun 12):** 7 of 10 problems got at least one passing solution (flawless or minor revisions). By the report's tables, the best system, IMProofBench's *ProofCouncil* (built mainly on gpt-5.5-pro), passed 6 of the 9 it submitted; ChatGPT 5.5 Pro and UCLA's harness passed 5 each; Princeton's *Momus* passed 1.
- **The analysis problem:** a stochastic PDE question (Problem 5) was solved by one system with an approach that differed from the human one and "impressed the referees." Larry Guth's metric-geometry problem defeated everyone.
- **Referee themes:** meticulous on routine steps, thin on the hardest ones ("standard arguments"); citations to papers that don't contain the claim; and solutions to one problem that borrowed an earlier paper's wording, labels and all, without citing it.
- **Caveat from the organizers:** the test covers well-posed problems only, not choosing questions or building definitions.
- **Third batch (Oct 14):** ten new problems, five systems, new negative scoring for wrong answers. By the organizers' press release, ProofCouncil (now on GPT-6 Astra) got 9 of 10 right and GPT-6 Astra alone got 7, for $36 in total; every problem fell to at least one system. A system built on the open-weight Kimi K3 solved none. Citations and exposition stayed weak: about a third of ProofCouncil's answers scored below zero on average for exposition. A fourth batch is planned for the first half of January 2027.

## The pattern

AI is strongest at **search**: trying vast numbers of candidate functions, constants, or constructions. A counterexample, once found, is easy to check. A 166-page proof is not. By November 2026 a new pattern appeared: a proof that a computer has checked but that no human yet understands. People still decide which questions matter, check the results, and turn numerical evidence into proofs.

## Next stop

- [[Proof Assistants and Lean]]: how claimed proofs get machine-checked
- [[Navier-Stokes Smoothness Problem]]: the prize problem behind the fluid work
- [[Jacobian Conjecture]]: what's left after the counterexample
- [[Sendov Conjecture]]: episode 4b, an AI proof that people could read
- [[Smale Mean Value Problem]]: episode 4c in full
- [[Local Smoothing Conjecture]]: episode 3b in full
- [[Riemann Hypothesis]]: episode 6 in full
- [[Invariant Subspace Problem]]: episode 7 in full
- [[Proof in the Age of AI]]: the arguments these episodes set off
- [[Open Problems]]
- [[Calculus and AI]]: the overview
- [[Javier Gomez-Serrano]] and [[Tristan Buckmaster]]: the mathematicians in episodes 1-2

## Sources (checked 2026-11-13)

- [Mathematical exploration and discovery at scale](https://arxiv.org/abs/2511.02864), Georgiev, Gómez-Serrano, Tao, Wagner, arXiv preprint (v3 Dec 2025)
- [Discovering new solutions to century-old problems in fluid dynamics](https://deepmind.google/blog/discovering-new-solutions-to-century-old-problems-in-fluid-dynamics/), Google DeepMind blog, Sep 2025 (paper: arXiv 2509.14185)
- [OpenAI math repository formalizes about 42% in Lean](https://tech-insider.org/openai-math-papers-lean-verification-42-percent-2026/), tech-insider.org, Oct 2026 (secondary reporting; OpenAI's own page could not be fetched)
- [Using AI, Mathematicians Find Hidden Glitches in Fluid Equations](https://www.quantamagazine.org/using-ai-mathematicians-find-hidden-glitches-in-fluid-equations-20260109/), Quanta, Jan 9, 2026 (checked 2026-11-21)
- Episodes 4-5 (checked 2026-11-15): see the sources listed in [[Jacobian Conjecture]] and [[Navier-Stokes Smoothness Problem]]
- Episode 3b (checked 2026-12-06): see the sources listed in [[Local Smoothing Conjecture]]
- Episode 4b (checked 2026-12-02): see the sources listed in [[Sendov Conjecture]]
- Episode 4c (checked 2026-12-14): see the sources listed in [[Smale Mean Value Problem]]
- Episode 6 (checked 2026-11-26): see the sources listed in [[Riemann Hypothesis]]
- Episode 7 (checked 2026-12-20): see the sources listed in [[Invariant Subspace Problem]]; [Among a new set of huge AI-generated proofs, evidence of intentional obfuscation](https://www.quantamagazine.org/updates/transformation/among-a-new-set-of-huge-ai-generated-proofs-evidence-of-intentional-obfuscation/), *Quanta*, Dec 17, 2026
- [AI Systems Solve Many, But Not All, Research-Level Math Problems](https://simons.berkeley.edu/news/ai-systems-solve-many-not-all-research-level-math-problems-rigorous-new-benchmark), Simons Institute news, Jun 12, 2026; [Second Batch Benchmark Report](https://1stproof.org/second-batch.html), First Proof (checked 2026-12-19)
- [First Proof Batch 3 press release](https://1stproof.org/third-batch-press-release.html) and [Third Batch results](https://1stproof.org/third-batch.html), Oct 14, 2026 (checked 2026-12-20)
