---
type: concept
status: draft
updated: 2026-12-25
last_checked: 2026-11-17
tags: [strange-calculi, infinitesimals, logic, history]
sources: [plato.stanford.edu, people.math.wisc.edu]
---

# Nonstandard Analysis

**Hook:** Newton and Leibniz calculated with infinitely small numbers. A bishop mocked these as "ghosts of departed quantities," and they were dropped for two centuries. In the 1960s a logician made them rigorous.

## The story in three steps

1. **The founders' shortcut.** Early calculus used **[[Glossary#Infinitesimal|infinitesimals]]**: quantities that are not zero but are smaller than any positive number. They worked, but nobody could say exactly what they were.
2. **The objection.** In *The Analyst* (1734; see [[Berkeley and The Analyst]]), George Berkeley pointed out the inconsistency. A tiny increment is treated as nonzero so you can divide by it, then set to zero so it disappears. He asked whether these were "the ghosts of departed quantities." The 19th century settled things with **limits**, which is how calculus is usually taught today.
3. **The comeback.** In the **1960s, Abraham Robinson** used mathematical logic to build an extended number system. It has genuine infinitesimals and infinitely large numbers, and the usual rules of arithmetic still hold. This is **nonstandard analysis**. It proves the same theorems as standard calculus, and it gives Leibniz's intuition a sound footing.

## What it looks like

The derivative of *x*² becomes nearly literal. Compute ((*x* + *dx*)² − *x*²)/*dx* = 2*x* + *dx* for an infinitesimal *dx*. Then take the **standard part**, the ordinary real number it is infinitely close to: 2*x*. There is no limit to evaluate.

## A cousin

**[[Smooth Infinitesimal Analysis]]** (from F. W. Lawvere's ideas in the 1970s) takes another route: infinitesimals whose *square* is zero, and a world where every function is smooth. The cost is a different logic.

## Go deeper

- [Elementary Calculus: An Infinitesimal Approach](https://people.math.wisc.edu/~hkeisler/calc.html), H. Jerome Keisler. A full first-year textbook built on Robinson's infinitesimals (1976; 3rd edition Dover 2012). The online edition is free under CC BY-NC-SA, and the page notes a June 2026 revision.
- *Calculus Set Free: Infinitesimals to the Rescue* (2021) and *Multivariable Calculus Set Free: Infinitesimals Ride Again* (2026), C. Bryan Dawson (Union University), Oxford University Press. Infinitesimal-first textbooks for Calculus 1-3, per a [Union University news item](https://www.uu.edu/?p=11158) (Sep 3, 2026), which reports the author's own view that students found it easier; no independent study cited. Commercial.
- [Continuity and Infinitesimals](https://plato.stanford.edu/entries/continuity/), *Stanford Encyclopedia of Philosophy* (revised 2022). The long history, from Zeno through Berkeley to Robinson and Lawvere. Free, and a long read.

- ["A philosophical history of infinitesimals"](https://arxiv.org/abs/2605.13102), Kanovei, Katz, Kudryk, and Kuhlemann, *Revista Latinoamericana de Filosofía* 52 (2026). Argues that Leibniz's infinitesimals can be made rigorous in more than one way, including without the axiom of choice (abstract read, 2026-12-25). Free arXiv copy; demanding.

## Next stop

- [[Newton vs Leibniz]]: the infinitesimal's original champions
- [[Cavalieri and Fermat]]: Fermat's "adequality," which some historians read infinitesimally
- [[Marx and the Derivative]]: Karl Marx on why d*x* is "a chimera" (1881)
- [[Cauchy and Bolzano]]: the limit-based answer to Berkeley, from the 1810s-20s
- [[Fundamental Theorem of Calculus]]: what both approaches end up proving
- [[Proof Assistants and Lean]]: another case of logicians shoring up calculus
- [[Frontiers]]
