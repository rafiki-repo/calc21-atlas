---
type: puzzle
status: draft
updated: 2027-01-02
last_checked: 2027-01-02
tags: [competition, proofs, ai]
sources: [kskedlaya.org, news.mit.edu, matharena.ai, math.gatech.edu, math.toronto.edu]
---

# Putnam Competition

**Hook:** Six hours, twelve problems, and every answer must be a proof. This is North America's best-known undergraduate math contest, and in 2025 AI took it too.

## What it is

The **William Lowell Putnam Mathematical Competition** is run by the Mathematical Association of America (MAA). It is held on the first Saturday of December for college students in the US and Canada. Through 2025 the exam had two 3-hour sessions (A and B) of six problems each. Each answer is graded as a **full proof**, out of 10 points. Calculus and real analysis are regular ingredients, alongside algebra, number theory, and combinatorics. Top individuals are named **Putnam Fellows**. More than 4,300 students took the 2025 exam, and the median score was 2 out of 120 (per Virginia Tech's math department).

## New in 2026: four short sessions

The **87th Putnam was held on Saturday, Dec 5, 2026**, in a new format: **four 90-minute sessions of three problems each**, labeled A to D, replacing the two 3-hour sessions. The posted problem set has exactly that shape. Georgia Tech reports that the MAA says the changes were made "in anticipation of challenges posed by AI to competition security." The MAA's own page could not be fetched (403), so that wording comes from university pages (Georgia Tech, Toronto).

**The problems are out.** Kiran Kedlaya's archive posted the 2026 problems and unofficial solutions (by Manjul Bhargava, Kedlaya, and Lenny Ng) within days. Winners and scores were not announced as of 2027-01-02. Calculus shows up in at least two, both below: **A3** bounds an integral, and **D1** hides a telescoping series in a picture.

## The 86th Putnam (Dec 6, 2025)

- **Top team:** MIT, for the sixth year in a row, followed by Chicago, Harvard, Stanford, and Caltech (per MAA and MIT News).
- **Putnam Fellows:** MIT News reports four of the five were from MIT: Cheng Jiang, Luke Robitaille, Chunji Wang, and Zixiang Zhou. MIT's **Jessica Wan** won the Elizabeth Lowell Putnam Prize, awarded to a top-scoring woman.

## The AI angle

**MathArena** (an AI evaluation group) submitted anonymized solutions from six AI systems, and the official Putnam graders scored them with the usual rubrics. According to MathArena, the best system, a DeepSeek-based agent, scored **103/120**. That would place it in the top 3 of 4,329 human participants and above the Fellow cutoff. The caveats, also from MathArena: graders found many AI solutions verbose, the evaluation was partly funded by a Google DeepMind grant, and graders knew which solutions came from AI. See [[Calculus and AI]].

## Try one: 2026, problem D1

> Squares *Q*₁, *Q*₂, *Q*₃, ... sit in a row along the *x*-axis, each touching the next. The first touches the *y*-axis, and each square's top right corner lies on the hyperbola *xy* = 1. With *sᵢ* the side of square *Qᵢ*, show that the series *s*₁*s*₂² + *s*₂*s*₃² + *s*₃*s*₄² + ... converges, and find its sum.

(Paraphrased; the official version has a picture. The sum is Σ *sᵢ sᵢ₊₁*².)

<details><summary>Answer</summary>

The sum is **1**. Let *tₙ* be the total width of the first *n* squares. The corner of square *n* is at (*tₙ*, *sₙ*), so *tₙ* = 1/*sₙ*. Each term then becomes 1/*tᵢ* − 1/*tᵢ₊₁*, the series telescopes to 1 − 1/*tₙ₊₁*, and *tₙ* grows without bound. Full solutions: [2026 solutions PDF](https://kskedlaya.org/putnam-archive/2026s.pdf) (unofficial).
</details>

## Try a harder one: 2026, problem A3

> A continuous function *f* takes no negative values, and *f*(*x*) + *f*(*y*) + *f*(*x* + *y*) ≤ 1 for all *x*, *y* ≥ 0. Prove that ∫₀^∞ *f*(*x*)*e*^(−*x*) d*x* ≤ 1/3.

(Lightly reworded. The constant function *f* = 1/3 hits the bound exactly.)

<details><summary>Sketch</summary>

Call the integral *A*. Multiply the inequality by *e*^(−*y*) and integrate over *y*: *f*(*x*) + *A* + *e*^*x* ∫ₓ^∞ *f*(*t*)*e*^(−*t*) d*t* ≤ 1. Now write *F*(*x*) = ∫₀^*x* *f*(*t*)*e*^(−*t*) d*t* and divide by *e*^(2*x*). The left side becomes *Ae*^(−2*x*) + *Ae*^(−*x*) + (*F*(*x*)*e*^(−*x*))′, and the right side is *e*^(−2*x*). Integrate once more from 0 to ∞: *A*/2 + *A* + 0 ≤ 1/2, so *A* ≤ 1/3. This is the first solution in the [2026 solutions PDF](https://kskedlaya.org/putnam-archive/2026s.pdf) (unofficial).
</details>

## Try another: 2025, problem A2

> Find the largest *a* and the smallest *b* such that *a*·*x*(π − *x*) ≤ sin *x* ≤ *b*·*x*(π − *x*) for every *x* between 0 and π.

In plain words: squeeze the sine arch between two upside-down parabolas. It is a first-semester calculus problem in disguise, since the solution in Kedlaya's archive studies the ratio sin *x* / (*x*(π − *x*)) and its derivative.

<details><summary>Answer</summary>

*a* = 1/π and *b* = 4/π². The ratio climbs from 1/π (its limit at *x* = 0) to 4/π² at the midpoint *x* = π/2. Full solutions: [2025 solutions PDF](https://kskedlaya.org/putnam-archive/2025s.pdf) (by Manjul Bhargava, Kiran Kedlaya, and Lenny Ng; unofficial).
</details>

## Play along

- [Kiran Kedlaya's Putnam archive](https://kskedlaya.org/putnam-archive/): problems from 1985 to 2026, with solutions for most years (unofficial, free)
- [2026 problems PDF](https://kskedlaya.org/putnam-archive/2026.pdf): all twelve, in the new four-session layout

## Next stop

- [[MIT Integration Bee]]: the faster, flashier cousin
- [[International Mathematics Competition]]: the international counterpart, held each summer
- [[Calculus and AI]]: what "AI aced an exam" does and doesn't mean
- [[Basel Problem]]: a 17th-century Putnam-style puzzle
- [[Block Stacking Problem]]: another series hiding in a picture
- [[Puzzles]]
