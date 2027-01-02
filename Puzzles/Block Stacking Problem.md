---
type: puzzle
status: draft
updated: 2027-01-02
last_checked: 2026-12-09
tags: [series, harmonic-series, physics, recreational]
sources: [en.wikipedia.org, arxiv.org, microsoft.com]
---

# Block Stacking Problem

**Hook:** Stack identical books at the edge of a table. How far out can the top one reach? As far as you like, if you have enough books. And for generations, the textbook answer was exponentially far from the best one.

## The classic answer: one book per level

Slide each book as far as it will go without the stack above it toppling. The top book sticks out 1/2 a length past the one below, the next 1/4, then 1/6, 1/8, and so on. With *n* books, the overhang is

**½ (1 + ½ + ⅓ + ... + 1/*n*)**

which is half the *n*th partial sum of the [[Glossary#Harmonic series|harmonic series]]. That series diverges, so the overhang has **no limit**. It just grows very slowly, about like ½ ln *n*.

| Books | Overhang (book lengths) |
|---|---|
| 4 | 1.04, the top book is entirely past the edge |
| 31 | first past 2 |
| 227 | first past 3 |
| 1,674 | first past 4 |

(Counts per Wikipedia, citing OEIS A014537.) Wikipedia traces the puzzle to mechanics texts of the mid-1800s and to Paul Johnson's "Leaning Tower of Lire" (*American Journal of Physics*, 1955).

## The twist: allow more than one per level

Let several blocks share a level and act as counterweights, and the rules change.

- **2007:** Mike Paterson and Uri Zwick built stacks whose overhang grows like **the cube root of *n***, not the logarithm. Their abstract calls the classical solution "exponentially far from optimality" ("Overhang," *American Mathematical Monthly*, 2009).
- **Also 2007:** Paterson, Yuval Peres, Mikkel Thorup, Peter Winkler, and Zwick proved the cube root is the best possible, up to a constant factor ("Maximum overhang," *Monthly*, 2009). Microsoft Research says Zwick spotted a link to **random walks**, which is what brought Peres in.
- **Recognition:** the papers won the MAA's **2011 David P. Robbins Prize**. "Like most people," Peres told Microsoft Research, "I had thought it seemed sensible to stack just one block at each level."

(All of this is for idealized blocks: identical, rigid, and frictionless.)

## Try it

With **three** blocks, one per level, the best overhang is 1/2 + 1/4 + 1/6 = 11/12. Can three blocks reach a full length of 1 if two may share a level?

<details><summary>Answer</summary>

Yes. Put one block on the table, sticking out. Set two blocks side by side on top of it, one reaching outward and one pulled back as a counterweight. Wikipedia gives this arrangement an overhang of exactly 1.
</details>

## Go deeper

- [Wikipedia: Block-stacking problem](https://en.wikipedia.org/wiki/Block-stacking_problem): the harmonic stack, the numbers, and multi-wide stacks
- [Paterson & Zwick, "Overhang"](https://arxiv.org/abs/0710.2357) (arXiv, free): the surprise, with pictures of the stacks
- [Paterson, Peres, Thorup, Winkler & Zwick, "Maximum overhang"](https://arxiv.org/abs/0707.0093) (arXiv, free): why you cannot do better than a cube root
- ["Maximum Overhang, Optimum Reward"](https://www.microsoft.com/en-us/research/blog/maximum-overhang-optimum-reward/), Microsoft Research blog, Mar 2011: the story behind the prize

## Next stop

- [[Gabriels Horn|Gabriel's Horn]]: the harmonic series makes a horn's surface infinite
- [[Basel Problem]]: square the denominators and the sum settles down
- [[Ant on a Rubber Rope]]: the harmonic series again, this time racing a stretching rope
- [[Putnam Competition]]: more problems where a series hides inside a picture
- [[Wobbly Table]]: the other table problem, solved by turning
- [[Kempner Series]]: delete every 9 and the harmonic series converges
- [[Puzzles]]
