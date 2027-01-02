---
type: puzzle
status: draft
updated: 2027-01-02
last_checked: 2026-12-21
tags: [differential-equations, word-problem, golden-ratio, recreational]
sources: [en.wikipedia.org (Ralph Palmer Agnew), personal.math.ubc.ca (Robert Israel), quantvault.org]
---

# Snowplow Problem

**Hook:** It starts snowing one morning, steadily. At noon a plow sets out. It clears 2 miles in the first hour and 1 mile in the second. **When did the snow start?** It sounds like there isn't enough information. There is, and the answer involves the golden ratio.

## The puzzle

The classic version is attributed to **Ralph Palmer Agnew** (1900-1986), a Cornell mathematician, and appears in his textbook *Differential Equations* (McGraw-Hill, 1942). Wikipedia calls it a well-known example of his.

The unspoken assumptions do the work:

- Snow falls at a **constant rate**, so its depth grows in step with the time since it began.
- The plow removes a **fixed amount of snow per hour**, so its speed is inversely proportional to the depth in front of it.

## Why it works

Say the snow began *T* hours before noon. At *t* hours after noon, the depth is proportional to *t* + *T*, so the plow's speed is *k*/(*t* + *T*) for some unknown constant *k*. Integrate, and the distance covered by time *t* is a **logarithm**: *k* ln((*t* + *T*)/*T*).

Two unknowns (*k* and *T*), two facts (2 miles, then 1 more). Divide one equation by the other and *k* disappears, which is why the answer is a definite time even though nobody told you how hard it snowed.

## Try it

Set up the two equations and solve for *T*.

<details><summary>Answer</summary>

The conditions become ((1 + *T*)/*T*) = ((2 + *T*)/(1 + *T*))². Clear denominators and the cubes cancel, leaving ***T*² + *T* − 1 = 0**. So *T* = (√5 − 1)/2 ≈ 0.618 hours, which is 1 divided by the [[Glossary#Golden ratio|golden ratio]]. That is about **37 minutes before noon: roughly 11:23 a.m.** (The worked solution on QuantVault reaches the same result.)
</details>

## A sequel with two plows

Robert Israel (UBC) posed a harder version for a differential equations class in 1998: a first plow leaves at noon, a second follows the same road at 1:00, clearing only the snow that fell since the first passed, and catches it at 2:00. Here the equation has no tidy solution; Newton's method gives a start time of about **11:12 a.m.** Israel notes a flaw in the model: it has the second plow moving at **infinite speed** when it catches the first, since the snow between them shrinks to nothing.

## Go deeper (checked 2026-12-21)

- [Ralph Palmer Agnew](https://en.wikipedia.org/wiki/Ralph_Palmer_Agnew), Wikipedia: his life, and the problem's statement and source
- [The Snowplow Problem](https://personal.math.ubc.ca/~israel/m215/plows/plows.html), Robert Israel, UBC: the two-plow version, fully worked
- [The Snowplow Problem: When Did It Start Snowing?](https://quantvault.org/problem-3636-the-snowplow-problem-when-did-it-start-snowing.html), QuantVault: the one-plow version, worked step by step (an interview-prep site)

## Next stop

- [[Ant on a Rubber Rope]]: another puzzle where a logarithm decides the ending
- [[Glossary#Differential equation|Differential equation]]: the tool that cracks it
- [[Pursuit Curves]]: mice, dogs, and a chase that a differential equation settles
- [[International Mathematics Competition]]: the golden ratio turns up in a 2026 contest problem too
- [[Napkin Ring Problem]]: another missing number that turns out not to matter
- [[Puzzles]]
