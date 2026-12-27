---
type: puzzle
status: draft
updated: 2026-12-27
last_checked: 2026-12-27
tags: [competition, proofs, undergraduate, analysis]
sources: [imc-math.org.uk (2026 results and problems PDFs), en.wikipedia.org]
---

# International Mathematics Competition

**Hook:** The [[Putnam Competition]] is for North America. Each summer, undergraduates from roughly 50 countries meet (lately in Bulgaria) for two five-hour exams, with real analysis a regular ingredient. Two Fields medallists collected prizes here as students.

## What it is

The **International Mathematics Competition for University Students (IMC)** began in **1994 in Plovdiv, Bulgaria**, with 49 students from 6 countries (per Wikipedia). It is for undergraduates, normally aged 23 or under, and runs as a residential week: everyone stays in the organisers' hall of residence.

- **Format:** two days, one five-hour paper each, **five problems per paper**, 10 points per problem.
- **Topics:** algebra, real and complex analysis, geometry, and combinatorics. In 2026, at least four of the ten problems were calculus or analysis.
- **Prizes:** individual awards up to a "Grand First Prize," plus unofficial team rankings.
- **Notable alumni:** Wikipedia lists **Caucher Birkar** and **Maryna Viazovska**, both later Fields medallists, among past prize-winners.

## IMC 2026

The 33rd IMC ran **July 27 to August 3, 2026, in Blagoevgrad, Bulgaria**. The official results list ranks **448 students**.

- **Top score:** Ivan Chasovskikh (Moscow Institute of Physics and Technology), **92 of 100**, ahead of Pavel Prozorov (St Petersburg State University, 89) and Akram Zakine (Lycée Louis-le-Grand, Paris, 86).
- **Top team (unofficial):** MIPT's first team, whose four members scored 92, 80, 80, and 80.
- **Next:** the IMC site lists **August 2-9, 2027**.

## Try one: 2026, problem 1

> Show that cos(cos *x*) = sin(sin *x*) has no real solutions.

(Proposed by Alexander Slávik, Charles University, Prague.)

<details><summary>Answer</summary>

Write cos(cos *x*) as sin(π/2 − cos *x*). Two sines are equal only if their angles differ by a multiple of 2π or add to an odd multiple of π. The size limits on sin and cos rule out every case except two: sin *x* + cos *x* = π/2, or sin *x* − cos *x* = π/2. But sin *x* ± cos *x* never exceeds **√2 ≈ 1.414**, and π/2 ≈ 1.571. No solution. Official write-up: [Day 1 solutions](https://www.imc-math.org.uk/archive/problems/2026/IMC_2026_Day_1_Solutions.pdf).
</details>

## Try another: 2026, problem 6

> (a) Is there a differentiable function *f* with *f*′(*f*(*x*)) = *x* for every real *x*?
> (b) What about *f*′(*f*(*x*)) = |*x*|?

(Proposed by Nikolaos Kolliopoulos, University of Cyprus.)

<details><summary>Answer</summary>

**(a) No.** The equation forces *f* to be one-to-one, so (being continuous) it only goes up or only goes down, so *f*′ never changes sign. But *f*′ must take the value *x* for both positive and negative *x*.

**(b) Yes.** Try *f*(*x*) = *k*|*x*|^*a*. The exponents match when *a*² − *a* = 1, so *a* is the [[Glossary#Golden ratio|golden ratio]], (1 + √5)/2. Then pick *k* to fix the constant. Official write-up: [Day 2 solutions](https://www.imc-math.org.uk/archive/problems/2026/IMC_2026_Day_2_Solutions.pdf).
</details>

## The forgetful average: 2026, problem 4

> Start with any *x*₁ > 0. Each new term is the arctangent of the average of all the terms so far. Find the limit of *x*ₙ √(ln *n*).

(Proposed by Wanlong Han, Henan, China.)

<details><summary>Answer</summary>

**√(3/2) = √6/2 ≈ 1.225, wherever you start.** Arctan shrinks positive numbers a little, so the average *y* slides toward 0. For small *y*, arctan *y* ≈ *y* − *y*³/3, so each step lowers the average by about *y*³/(3*n*). Treat that as a differential equation, d*y*/d*n* = −*y*³/(3*n*), and it gives 1/*y*² ≈ (2/3) ln *n*. Convergence is painfully slow: starting from 0.5, our computer check had reached only 1.05 after five million terms.
</details>

## The smallest shadow: 2026, problem 7

> Join each point (*x*, 0), for *x* from 0 to 1, to a point (*f*(*x*), 1) by a straight segment, with *f* continuous. How small can the area covered by all the segments be?

(Proposed by David Preiss, University of Warwick.)

<details><summary>Answer</summary>

**√2 − 1 ≈ 0.414.** Aiming every segment at one point on the top line makes a triangle of area ½. Letting them cross earlier, at height 1/√2, makes a lopsided bow tie with less area: *f*(*x*) = (1 − √2)*x*. How little room a family of segments can cover is also the theme of the [[Kakeya Conjecture]].
</details>

## Play along (checked 2026-12-27)

- [IMC official site](https://www.imc-math.org.uk/): every year's problems, solutions, and results since 1994, free
- [IMC 2026 results (PDF)](https://www.imc-math.org.uk/archive/results/2026/IMC_2026_Results.pdf): every competitor's score, problem by problem
- [International Mathematics Competition for University Students](https://en.wikipedia.org/wiki/International_Mathematics_Competition_for_University_Students), Wikipedia: history and host cities

## Next stop

- [[Putnam Competition]]: the North American counterpart, with proofs graded the same way
- [[MIT Integration Bee]]: the same skills at sprint speed
- [[Snowplow Problem]]: the golden ratio, hiding in a word problem
- [[Kakeya Conjecture]]: segments packed into almost no space, at research level
- [[Puzzles]]
