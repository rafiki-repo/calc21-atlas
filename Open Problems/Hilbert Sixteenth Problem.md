---
type: open-problem
status: draft
updated: 2026-12-26
last_checked: 2026-12-26
aliases: ["Hilbert's sixteenth problem", "Limit cycles"]
tags: [differential-equations, limit-cycles, dynamics, ai, lean]
sources: [arxiv.org, en.wikipedia.org, emergentmind.com (index of OpenAI's papers)]
---

# Hilbert's Sixteenth Problem

**Hook:** Some equations settle into a rhythm. Nudge them and they return to the same loop. How many separate rhythms can one simple equation have? Hilbert asked in 1900, and even for the simplest interesting case, a formula with nothing worse than *x*², *xy*, and *y*², there is no accepted answer.

**Status (as of 2026-12-26):** OpenAI claims the number is always **finite** for each degree (Oct 2026; not peer reviewed). The actual numbers are **open**.

## The question

Take two rates of change, each a polynomial in *x* and *y*:

> d*x*/d*t* = *P*(*x*, *y*),  d*y*/d*t* = *Q*(*x*, *y*)

At every point of the plane, this pair is an arrow saying where to go next: a [[Glossary#Vector field|vector field]]. A **[[Glossary#Limit cycle|limit cycle]]** is a closed loop that nearby paths spiral into, or away from.

Let *H*(*n*) be the largest number of limit cycles possible when *P* and *Q* have degree at most *n*. **What is *H*(*n*)?** (That is the second half of Hilbert's problem. The first half is about the shapes of algebraic curves.)

**Try it:** suppose a path's distance *r* from the origin obeys d*r*/d*t* = *r*(1 − *r*²) while it turns at a steady rate. What happens to a path that starts near the centre? Far away?

> **Answer:** if *r* < 1, the derivative is positive and the path spirals out. If *r* > 1, it is negative and the path spirals in. Both close in on the circle *r* = 1. That circle is a limit cycle.

**In the wild:** Balthasar van der Pol, an engineer at Philips, met these self-sustaining rhythms in 1920s vacuum-tube circuits. A descendant of his equation models how nerve cells fire.

## What's known

| Degree | Limit cycles |
|---|---|
| 1 (straight-line formulas) | None |
| 2 | **At least 4** (Shi; Chen and Wang). Whether 5 is possible is open |
| 3 | **At least 25**, per a Dec 10, 2026 preprint by Hebai Chen, Hongjin He, and Man Jia. The previous record was 13, set in 2009 |

## A problem that eats proofs

- **1923:** Henri Dulac claims every such system has finitely many limit cycles. The proof stands until **1981**, when a gap is found.
- **1950s:** Petrovskii and Landis claim *H*(2) = 3. A gap turns up there too, and later examples with four cycles show the answer itself was wrong.
- **Around 1991:** Yulij Ilyashenko and Jean Écalle independently publish long proofs of Dulac's statement. Stephen Smale said they had "yet to be thoroughly digested," and the Dec 2026 preprint above cites a critic, Yeung, who says both contain flaws.

Even a sound proof of Dulac's statement leaves a loophole. Each system could have finitely many cycles while *some* system has a million, and another a billion. "Finite every time" is not "bounded." Hilbert wanted the bound.

## The 2026 claim

- **What:** a 160-page OpenAI manuscript (dated Sep 24, released Oct 6) says that for each degree there is one bound that works for all systems. It gives no way to compute the bound.
- **Not Lean-checked.** Only a companion result is: a special degree-5 family has at most two limit cycles.
- **Two early views from outside:** Chen, He, and Jia write that the proof "remains to be independently verified." Aleksandr Gulkanov (Rice) says he studied the manuscript and "considers it correct," and builds on it in a December preprint about more general families.

## Why it connects to calculus

This is [[Glossary#Differential equation|differential equations]] in the style Henri Poincaré started: when you can't solve the equation, ask what its solutions *look like*. A first course in the subject draws these pictures too.

## Go deeper (checked 2026-12-26)

- [Limit cycle](https://en.wikipedia.org/wiki/Limit_cycle), [Hilbert's sixteenth problem](https://en.wikipedia.org/wiki/Hilbert%27s_sixteenth_problem), and [Van der Pol oscillator](https://en.wikipedia.org/wiki/Van_der_Pol_oscillator), Wikipedia. Free.
- [Three configurations of twenty-five limit cycles in cubic systems](https://arxiv.org/abs/2612.15971), Chen, He, and Jia, arXiv preprint, Dec 10, 2026. The introduction is a compact history.
- [The Hilbert-Arnold problem](https://arxiv.org/abs/2612.11525), Gulkanov, arXiv preprint, Dec 2026
- [Summary of OpenAI's limit-cycle manuscripts](https://www.emergentmind.com/openai-math-explorer/results/143), Emergent Mind (AI-written summary, links to the originals)

## Next stop

- [[Hilbert Sixth Problem]]: another item on the same 1900 list
- [[PID Controller]]: where engineers fight unwanted oscillations
- [[SIR Epidemic Model]]: a two-rate system that rises and dies out instead of looping
- [[Proof in the Age of AI]]: who checks a 160-page proof no person wrote?
- [[Open Problems]]
