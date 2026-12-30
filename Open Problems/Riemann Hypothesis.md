---
type: open-problem
status: draft
updated: 2026-12-30
last_checked: 2026-12-30
tags: [complex-analysis, number-theory, zeta-function, ai, lean, millennium-prize]
sources: [quantamagazine.org, scientificamerican.com, sciencenews.org, theconversation.com, leanprover-community.github.io, anthropic.com, math.uwaterloo.ca, claymath.org]
---

# Riemann Hypothesis

**Hook:** Since 1859, one question about where a single function equals zero has topped mathematics' wish list. In November 2026, a 17-million-line computer proof said "done." Humans are still reading it.

**Status (as of 2026-12-30): claimed proof.** The Lean code has been certified by the people who maintain Lean and its main library, Mathlib. The first human-written guides to the argument have appeared, but the field has not yet absorbed it, and there is no peer-reviewed paper.

## The question

- **Start with a sum you may know.** 1 + 1/2² + 1/3² + ... = π²/6 is the [[Basel Problem]]. Swap the 2 for any power *s* and you get the **zeta function**, ζ(*s*). See [[Glossary#Riemann zeta function]].
- **Riemann's move (1859):** he extended ζ to complex numbers *s*, where the sum alone no longer works, and tied its zeros to how the **prime numbers** are spread out.
- **The hypothesis:** apart from the "trivial" zeros at −2, −4, −6, ..., every zero of ζ has real part exactly **½**. That vertical line is the **critical line**. All of those zeros were already known to lie in the strip between real parts 0 and 1.
- **Why anyone cares:** the zeros control how far the actual count of primes strays from its predicted count. Many results in number theory are proved only on the assumption that it is true. It was on Hilbert's 1900 list (problem 8), and it is one of Clay's seven **$1 million Millennium Prize Problems**.

**Where calculus comes in:** the zeta function is an infinite [[Glossary#Series|series]], and the standard tools are complex analysis, which is calculus with complex numbers: contour integrals, analytic continuation, and careful bounds on sums.

## 2026: three steps in four months

| When | What was claimed | Who | Status |
|---|---|---|---|
| **Aug 10** | At least **67.2%** of the zeros lie on the critical line (up from 41.6%, per Anthropic) | An unreleased Anthropic Claude model; checked by Anthropic mathematicians [[Levent Alpoge\|Levent Alpöge]] and Ralph Furman | Paper and Lean formalization; Brian Conrey and Dan Goldston examined it on short notice. Not peer reviewed. Anthropic said it did not expect the method to lead to a full proof |
| **Oct 6** | The **quasi-Riemann hypothesis**: every zero has real part between 1/12 and 11/12 (a narrower strip than 0 to 1) | OpenAI, in its batch of AI-generated papers | The 49-page version is not formally verified; an earlier 199-page version, Lean-verified, gave 1/8 to 7/8. Experts quoted by *Quanta* largely think the result is correct; Peter Sarnak won't call it "a Theorem" until humans check every detail |
| **Nov 20** | **The full hypothesis**, and its generalization to Dirichlet L-functions | Levent Alpöge, "working with Claude": a four-page paper plus about 17 million lines of Lean | **Nov 21:** the Lean FRO and the Mathlib Initiative certified that "both the statement and the proof of the Riemann Hypothesis are correct." The certification covers the classical hypothesis. No peer review yet; no Clay ruling |

## What "certified" does and does not mean

- **Does:** the theorem in Alpöge's library is exactly Mathlib's standard statement of the hypothesis (checked by two comparison tools), dozens of people compiled it, and several independent proof checkers accepted it. Andrew Sutherland (MIT) ran the first independent compile on Nov 20. See [[Proof Assistants and Lean]].
- **Does not:** explain *why* it is true. Maksym Radziwiłł (NYU) told *Quanta* the write-up contains "nonsensical statements" and that the proof "doesn't answer" the "why?" question. Alpöge predicts the argument "will be massively simplified."
- **Work in progress:** a human-readable guide for the zeta case, prepared "at the behest of" Michael Rubinstein (Waterloo) with AI models (working draft, Nov 21), still takes its central inequality from the Lean code rather than proving it on paper.
- **The prize:** Clay's rules ask for publication in a qualifying outlet, **at least two years** of waiting, and "general acceptance" by mathematicians. So a decision cannot come soon.

## December update (checked 2026-12-30)

- **Clay speaks (Dec 23):** the Clay Mathematics Institute called the announcement "a moment of enormous historic significance." It added that the road to "the required state of rigorous human understanding will undoubtedly be arduous." No prize decision.
- **A shorter proof:** Luke Sernau (Anthropic) published a rewrite in late November: about 300,000 lines in a readable edition, 76,000 in a compact one, down from 17 million. Its own README says no mathematician has read it through and no paper goes with it.
- **People are reading it:** the *Riemann Proof Atlas*, a volunteer audit run by Ahmad Hassanat, splits the 300,000 lines into 803 pieces, each needing two approvals. By Dec 18, three were done, including the check that the formal statement says what it should.
- **A map for humans (Dec 5):** William Banks posted a 39-page account of how the argument is organized. In his telling it is a squeeze. Build a lattice (a grid of points) out of special functions, and bound its spacing from above and from below. The main terms cancel, and what is left limits how unevenly the primes can fall. He notes that Lean certifies the argument but "does not reveal the ideas," and that the complete written versions run to several hundred pages. Preprint; it explains the proof rather than re-proving it.
- **How new is it?** Leonidas Askianakis (Stanford) compared 58 selected steps with the older literature. All 58 used a technique already on record, and in 48 an earlier argument did the whole job. The novelty, on this reading, is in the assembly. Preprint; the 58 steps are a small, hand-picked sample.
- **A second route:** on Dec 12 OpenAI posted its own claimed, Lean-backed proof of a broader statement, the *extended* Riemann hypothesis. [[Levent Alpoge|Alpöge]] had announced the same extension on Dec 7. Neither is peer reviewed. The row over how his was released is in [[Proof in the Age of AI]].

## The first week's reactions

- **Praise:** Ken Ono called it "a mathematical landmark"; Bryna Kra (Northwestern) called it "an historic achievement" and stressed it was not AI alone, since Alpöge worked back and forth with Claude (both per *Science News*, Nov 23).
- **Caution:** Daniel Litt said the Lean proof is "exceedingly likely to be correct" but "No human understands it yet" (per *The Conversation*, Nov 22). The [[Proof in the Age of AI|Association for Human Mathematics]] said no mathematician can "confirm with full certainty" that it is correct (per *Science News*).
- **The 250,000 pages:** Alpöge had said his English write-ups ran past 250,000 pages, and some outlets repeated the figure. On Nov 24, *Quanta* reported he now calls that a joke.
- **The bigger argument** (what a proof is for, and who must check it) has its own note: [[Proof in the Age of AI]].

**A separate claim:** on the same day, Ravi Vakil, president of the AMS, posted a 940-page manuscript by Alessandro Masullo claiming the generalized hypothesis, "all human, with no AI." *The Conversation* reports potential problems were spotted within hours. Brian Conrad (Stanford), who has been advising Masullo, told *Scientific American* the paper is "undergoing major revision."

## Go deeper

- [*Quanta*'s running coverage](https://www.quantamagazine.org/updates/transformation/) of the November claim, with the timeline and expert reactions
- ["AI Proved the Quasi-Riemann Hypothesis. What Happens Now?"](https://www.quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019/), *Quanta*, Oct 19, 2026
- ["Math's holy grail, the Riemann hypothesis, appears solved with AI's help"](https://www.sciencenews.org/article/riemann-hypothesis-solved-math-ai), *Science News*, Nov 23, 2026
- ["Dueling claims of Riemann hypothesis proofs emerge"](https://www.scientificamerican.com/article/dueling-claims-of-riemann-hypothesis-proofs-emerge/), *Scientific American*, Nov 20, 2026 (the Masullo claim)
- [Lean verification of the Riemann Hypothesis](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/), the Lean FRO and Mathlib Initiative statement, Nov 21, 2026
- ["Anthropic mathematician claims to prove Riemann hypothesis"](https://www.scientificamerican.com/article/anthropic-mathematician-claims-to-prove-riemann-hypothesis-most-famous-problem-in-all-of-math/), *Scientific American*, Nov 20, 2026 (updated Nov 21)
- [Clay's Millennium Prize update](https://www.claymath.org/news/), Dec 23, 2026
- [Sernau's shorter Lean proof](https://github.com/lsernau/grh-lean) (company source) and the [Riemann Proof Atlas](https://arxiv.org/abs/2612.08225) audit (arXiv preprint, revised Dec 18, 2026)
- [The Alpöge-Claude proof of the Riemann hypothesis](https://arxiv.org/abs/2612.09198), William D. Banks, arXiv preprint, Dec 5, 2026 (introduction and outline read), and [Recombining earlier mathematics in an AI-assisted proof](https://arxiv.org/abs/2612.00887), Leonidas Askianakis, arXiv preprint, Dec 1, 2026 (opening sections read)
- [The 67.2% result](https://www.anthropic.com/research/riemann-zeta), Anthropic research post, Aug 10, 2026 (company source)
- [Rubinstein's working guide](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/zeta-paper.pdf) (PDF draft; heavy going)
- [Millennium Prize rules](https://www.claymath.org/millennium-problems/rules/), Clay Mathematics Institute

## Next stop

- [[Basel Problem]]: the friendly sum where ζ begins
- [[Irrationality of Zeta Values]]: a different question about the same function
- [[Levent Alpoge]]: the claimant, and his 2026 run
- [[AI as Research Collaborator]]: the year AI started claiming big theorems
- [[Proof in the Age of AI]]: what mathematicians are arguing about now
- [[Open Problems]]
