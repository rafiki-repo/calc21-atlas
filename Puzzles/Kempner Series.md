---
type: puzzle
status: draft
updated: 2027-01-02
last_checked: 2027-01-02
tags: [series, convergence, harmonic-series, recreational]
sources: [arxiv.org (0806.4410, 2402.08525), en.wikipedia.org]
---

# Kempner Series

**Hook:** 1 + 1/2 + 1/3 + 1/4 + ... grows forever. Now cross out every term with a **9** in its denominator: 1/9, 1/19, 1/90, and so on. It looks like a light trim. But the sum that's left never gets past **23**.

## The puzzle

The [[Glossary#Harmonic series|harmonic series]] diverges: add enough terms and you pass any number you name. In 1914 **A. J. Kempner** showed that the "no 9s" version converges, to something less than 90. He called his paper "A Curious Convergent Series."

Before reading on: only one term in the first ten goes. Why does it matter so much?

<details><summary>Answer: big numbers almost always contain a 9</summary>

Write down a random 100-digit number. The chance that it has no 9 anywhere is about **1 in 38,000**. Far enough out, nearly *every* term has been crossed out.

To prove it converges, group the survivors by number of digits:

- One digit: 8 terms (1 to 8), each at most 1. Total at most 8.
- Two digits: 8 × 9 = 72 terms, each at most 1/10. Total at most 7.2.
- Three digits: 8 × 9 × 9 terms, each at most 1/100. Total at most 6.48.

Each group's limit is 9/10 of the one before. That is a geometric series: 8 + 7.2 + 6.48 + ... = **80**. So the sum is finite.
</details>

## The actual total

**22.92067 66192...**, worked out to 20 decimals by Robert Baillie in 1979. Adding terms one by one is hopeless. Baillie notes that even after every allowed term below 10³⁰ (about 10²⁸ of them), the sum is still less than 22. He used a shortcut that gets each group's total from the one before.

## Any digit will do

Nothing is special about 9. Ban a different digit and the sum still converges:

| Banned digit | Sum |
|---|---|
| 0 | 23.10345 |
| 1 | 16.17697 |
| 5 | 21.83460 |
| 9 | 22.92068 |

*(We recomputed these with Baillie's method; the 9 matches his published value.)* Banning 1 costs the most, since it throws out the biggest term of all.

You can even ban a whole string. Thomas Schmelzer and Baillie (2008) found that dropping only the numbers containing **314** still leaves a finite sum, about **2,299.83**.

## The stranger cousin

Keep only the numbers with **exactly one 9**: 1/9 + 1/19 + 1/29 + ... Its terms start out much smaller, yet it adds up to **23.04**, slightly *more* than the no-9 series. Frank Irwin proved in 1916 that sums like this converge.

People are still at it. Jean-François Burnol published new, fast formulas for Kempner's sums in the *American Mathematical Monthly* in 2025.

## Go deeper (checked 2027-01-02)

- [Summing the curious series of Kempner and Irwin](https://arxiv.org/abs/0806.4410), Robert Baillie, arXiv (2008, revised 2024): a friendly introduction, then the algorithm. A preprint, free
- [Moments in the exact summation of the curious series of Kempner type](https://arxiv.org/abs/2402.08525), Jean-François Burnol (*Monthly* 132:10, 2025), free on arXiv: technical
- [Kempner series](https://en.wikipedia.org/wiki/Kempner_series), Wikipedia: the convergence proof and a table for every digit

Baillie also points to a Mathologer video, "700 years of secrets of the Sum of Sums," which covers the series in its sixth chapter. See [[Burkard Polster]].

## Next stop

- [[Ant on a Rubber Rope]]: the full harmonic series, winning a race very slowly
- [[Block Stacking Problem]]: the same series, built from books
- [[Basel Problem]]: keep only the squares, and π appears
- [[Flint Hills Series]]: a sum whose convergence is much harder to settle
- [[Puzzles]]
