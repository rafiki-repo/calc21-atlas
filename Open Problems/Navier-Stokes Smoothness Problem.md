---
type: open-problem
status: draft
updated: 2026-12-31
last_checked: 2026-12-28
tags: [pde, millennium-prize, ai]
sources: [claymath.org, quantamagazine.org, sciencenews.org, scientificamerican.com, arxiv.org, terrytao.wordpress.com, github.com]
---

# Navier-Stokes Smoothness Problem

**Hook:** The equations for how water and air flow are nearly two centuries old and used every day. In September 2026, an AI-driven team claimed to show that they can break down if something pushes on the fluid. In November came a claim that they break down even with no push at all. Neither claim is confirmed yet.

## The question

The Navier-Stokes equations model fluid motion. In three dimensions, can a smooth starting flow develop a **singularity** (a point where speed or another quantity becomes infinite) in finite time, or do solutions always stay smooth? Proving either answer is one of the Clay Mathematics Institute's seven **Millennium Prize Problems** ($1 million). The official problem allows a proof of breakdown in which a smooth **outside force** pushes on the fluid.

## Status: two claims, both under review

- **The claim (Sep 8, 2026):** OpenAI announced a proof of finite-time blow-up for the 3D equations **with a smooth outside force** (the "forced" version). It came with a 166-page paper and a **Lean** formalization. Quanta reports the work came from about 10,000 AI agents running an unreleased model for 88 hours.
- **Built on human work:** both Quanta and Science News report that the AI efforts leaned heavily on a strategy by **Diego Córdoba** and **Luis Martínez-Zoroa** (see [[Cordoba and Martinez-Zoroa]]). Charles Fefferman, who wrote the official problem statement, credited them as "the heroes".
- **A day earlier:** [[Tristan Buckmaster]] (NYU) and [[Levent Alpoge|Levent Alpöge]] (Anthropic) reported AI-assisted, Lean-checked blow-up for the related **forced Euler** equations (fluids without viscosity).
- **Checking:** a Lean check confirms only the statement that was formalized. People still have to confirm that it matches the intended theorem. A preprint by Bastounis, Circelli and Hansen ([arXiv 2610.08144](https://arxiv.org/abs/2610.08144), Oct 6, 2026; not peer reviewed) argues that OpenAI's Lean formalization **does not match** its written proof. It also argues, more generally, that Lean checking of AI translations gives little confidence in the original text. As of Science News's report, no one had finished a full human review.
- **Prize:** OpenAI says it will not claim the prize. On Sep 11, 2026, Clay [posted a short statement](https://www.claymath.org/news/navier-stokes-announcement/) about the announcement that the problem "has apparently been settled". It named no one and said its evaluation process "is deliberately unhurried". Clay requires peer-reviewed publication and still lists the problem as **"active"**, with no solver acknowledged as of last check.
- **Credit:** there is a public dispute over priority and over whether the work drew on other researchers' AI sessions. OpenAI denies that it did.
- **The unforced claim (Nov 20, 2026):** [[Levent Alpoge|Levent Alpöge]] and [[Tristan Buckmaster]] posted a claimed proof of finite-time blow-up for the 3D equations **with no outside force**: a 79-page paper plus a Lean formalization ([GitHub repository](https://github.com/tristanbuckmaster/navier-stokes), "version of 20 November 2026"). [[Terence Tao]] writes that it was produced with "heavy AI usage." He says the strategy is "broadly clear" (build an approximate self-similar blow-up numerically, then prove an exact one sits nearby), but that "more work needs to be done to create a proper, professionally written proof." The same post covers a companion claim of unforced blow-up for the **Euler** equations by Alpöge, Buckmaster, and Matei Coiculescu. *Quanta* noted that day that Anthropic had made no official announcement. *Scientific American* (Nov 20) adds that the authors had not yet released the "certificate" (the rigorous numerical check) the proof relies on, and that Buckmaster said the rushed write-up was because "after last time" they "couldn't risk waiting." No independent expert verdict turned up in this Atlas's Dec 14 check. **Status: claimed; not peer reviewed; no Clay ruling.**
- **Re-proving the forced case (Nov 30, 2026):** Zhen Lei and Xiao Ren posted a "self-contained, simplified proof" of OpenAI's forced blow-up: still 125 pages, starting from a fluid at rest with a smooth, localized force ([arXiv 2611.41379](https://arxiv.org/abs/2611.41379); preprint, not peer reviewed). Independent human rewrites like this are one way AI-made proofs get absorbed.
- **Can the force be tamed? (Sep-Dec 2026):** two preprints probe how special OpenAI's force has to be. Peter Constantin, Mihaela Ignatova, and Vlad Vicol show that in any blow-up with the same two key features (a perfectly round core and a certain speed limit), the force can neither switch off near the singular point nor be *analytic*, the smoothest class, where a function equals its own [[Glossary#Power series|power series]] ([arXiv 2609.20803](https://arxiv.org/abs/2609.20803)). Lei and Ren then report a blow-up with a force of *Gevrey* class, which sits between merely smooth and analytic, using 6 building pieces where OpenAI's profile had more than 20 ([arXiv 2612.23519](https://arxiv.org/abs/2612.23519), Dec 15). Neither is peer reviewed; abstracts read.
- **What would the fluid be doing? (Dec 2026):** Three fluid dynamicists, Paul Newton, John Gibbon, and Katepalli Sreenivasan, read OpenAI's construction as physics ([arXiv 2612.09131](https://arxiv.org/abs/2612.09131), revised Dec 22; preprint). Their picture: a shrinking, spinning core that speeds up without limit yet holds ever less energy, fed by ripples in a ring around it. The force is *engineered to fit* the flow, not a natural stirring. A real fluid would leave the equations' range first. The paper does not claim to verify either proof. As of that version, they write, OpenAI's had no independent human validation, and the unforced claim's certificate was still unreleased. They disclose using ChatGPT to help interpret the work.
- **Why "unforced" mattered:** before November, this was the version many analysts considered the heart of the matter. *Scientific American* (Sep 21, 2026) reports that the forced result, if it holds, fits Clay's 2000 wording, which allows an outside force. It also quotes Luis Silvestre (University of Chicago): "The most important problem is unsolved." The same article reports a separate proof, posted the week before, that OpenAI's method cannot be extended to the unforced case. Córdoba counters that "all fluids we know of are under some kind of external force."

**Earlier AI work (not a solution):** In Sep 2025, a Google DeepMind-led team including [[Tristan Buckmaster]] and [[Javier Gomez-Serrano|Javier Gómez-Serrano]] found *unstable* blow-up candidates in related fluid equations (arXiv 2509.14185). See [[AI as Research Collaborator]].

**A related crack (refereed):** Dallas Albritton, Elia Brué, and Maria Colombo showed that with a specially built outside force, two different Leray weak solutions can start from the same (zero) initial state, so that classical class of solutions is not always unique (arXiv 2112.03116; *Annals of Mathematics*, 2022). It says nothing about blow-up of smooth solutions, but it shows limits of the standard "weak" framework. Colombo is listed on the [[People]] hub.

**How bad could it be? (refereed, 1982):** [[Luis Caffarelli]], Robert Kohn, and Louis Nirenberg showed that for a well-behaved ("suitable") class of solutions, any singular points in space and time are too rare to form even a curve ([Abel Prize citation](https://abelprize.no/node/351)). It limits a breakdown; it doesn't rule one out.

**Related but different:** [[Hilbert Sixth Problem]] asks where these equations *come from* (colliding particles), not whether their solutions stay smooth.

## Why it connects to calculus

It is a question about **[[Glossary#Partial differential equation (PDE)|PDEs]]** and about what "[[Glossary#Smooth|smooth]]" really guarantees. Physically, little changes: real fluids are made of molecules, so the equations already stop applying at tiny scales.

## Sources (checked 2026-11-15; Clay and arXiv items 2026-11-17; Scientific American 2026-11-18; November items 2026-12-01; non-uniqueness items 2026-12-04; Newton-Gibbon-Sreenivasan 2026-12-28; Constantin-Ignatova-Vicol and Lei-Ren Gevrey 2026-12-30)

- [Unforced Euler singularity, unforced Navier-Stokes singularity, and the generalized Riemann hypothesis](https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/), Terence Tao's blog, Nov 20, 2026
- [Alpöge and Buckmaster's paper and Lean files](https://github.com/tristanbuckmaster/navier-stokes), GitHub, version of Nov 20, 2026
- [*Quanta*'s running coverage](https://www.quantamagazine.org/updates/transformation/), Nov 20, 2026 entry

- [Non-uniqueness of Leray solutions of the forced Navier-Stokes equations](https://arxiv.org/abs/2112.03116), Albritton, Brué, and Colombo, arXiv 2021 (*Annals of Mathematics* 196, 2022); [EPFL news on Colombo's EMS Prize](https://actu.epfl.ch/news/maria-colombo-awarded-ems-prize), Jul 2024
- [Clay Institute problem page](https://www.claymath.org/millennium/navier-stokes-equation/) (status "active") and [Clay's Sep 11, 2026 announcement](https://www.claymath.org/news/navier-stokes-announcement/)
- [Navier-Stokes lost in translation](https://arxiv.org/abs/2610.08144), Bastounis, Circelli, Hansen, arXiv preprint, Oct 6, 2026
- [AI Has Solved One of Math's $1 Million Millennium Prize Problems](https://www.quantamagazine.org/ai-has-solved-one-of-maths-1-million-millennium-prize-problems-20260908/), Quanta, Sep 8, 2026. The headline says "solved", but the article says the result still has to hold up to scrutiny.
- [AI just solved the 'real' Navier-Stokes problem](https://www.scientificamerican.com/article/ai-just-solved-the-real-navier-stokes-problem/), Peter Hall, Scientific American, Nov 20, 2026 (headline overstates; the article calls it a claim). Checked 2026-12-14
- [A Simplified Proof of Finite-time Blowup of Navier-Stokes with Smooth Forcing](https://arxiv.org/abs/2611.41379), Lei and Ren, arXiv preprint, Nov 30, 2026. Checked 2026-12-14
- [Did OpenAI solve the wrong Navier-Stokes problem?](https://scientificamerican.com/article/did-openai-solve-the-wrong-navier-stokes-problem), Joseph Howlett, Scientific American, Sep 21, 2026. The forced-vs-unforced question.
- [AI may have solved one of math's biggest puzzles, raising controversy](https://www.sciencenews.org/article/ai-math-puzzle-navier-stokes-openai), Science News, Sep 9, 2026

## Next stop

- [[Weather Forecasting]]: where cousins of these equations are solved numerically every day
- [[AI as Research Collaborator]]: how AI got here
- [[Proof Assistants and Lean]]: what a Lean check does and doesn't prove
- [[Proof in the Age of AI]]: the wider argument over checked-but-not-understood proofs
- [[Jacobian Conjecture]]: another 2026 AI-assisted shock, this one a counterexample
- [[Open Problems]]
