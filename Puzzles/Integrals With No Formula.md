---
type: puzzle
status: draft
updated: 2026-12-31
last_checked: 2026-12-30
tags: [integrals, antiderivatives, impossibility, liouville, risch]
sources: [virtualmath1.stanford.edu/~conrad, math.ucr.edu, arxiv.org, en.wikipedia.org]
---

# Integrals With No Formula

**Hook:** *x e*^(*x*²) is a one-line integral. Erase the *x* and nobody can do it: not you, not your professor, not any computer. That isn't a gap in our knowledge. It is a theorem from the 1830s.

## Try it first

Exactly **two** of these four have an antiderivative you can write with the functions from calculus class. Which two?

1. ∫ *e*^(*x*²) d*x*
2. ∫ 2*x*² *e*^(*x*²) d*x*
3. ∫ (1 + 2*x*²) *e*^(*x*²) d*x*
4. ∫ *x e*^(*x*²) d*x*

<details><summary>Answer</summary>

**3 and 4.** Number 4 is a substitution: ½*e*^(*x*²). Number 3 is the product rule in disguise: the derivative of *x e*^(*x*²) is (1 + 2*x*²)*e*^(*x*²).

The odd part: number 3 is number 1 *plus* number 2. Two impossible integrals add up to an easy one. (And if number 1 is impossible, number 2 has to be, or subtracting would give number 1 a formula.)
</details>

## What "impossible" means here

- **The rules.** An **[[Glossary#Elementary function|elementary function]]** is anything built from *x* and constants with arithmetic, roots, exponentials, logs, trig functions and their inverses, combined as often as you like.
- **The area still exists.** *e*^(*x*²) is continuous, so the [[Fundamental Theorem of Calculus]] promises it an antiderivative. That antiderivative just isn't on the list.
- **Derivatives are safe.** Differentiate an elementary function and you stay on the list. Integration can throw you off it.

## How do you prove a formula doesn't exist?

You can't check infinitely many formulas. **Joseph Liouville** found the way round in the 1830s: *if* an elementary answer exists, it has to have a very restricted shape. So only that shape needs ruling out.

For *f*(*x*)·*e*^(*g*(*x*)), with *f* and *g* ordinary fractions of polynomials (and *g* not constant), the answer could only be *R*(*x*)·*e*^(*g*(*x*)), where *R* is also a fraction of polynomials. Differentiate that, and *R* must satisfy

$$R' + g'R = f$$

<details><summary>Finish off e^(x²) yourself</summary>

Here *f* = 1 and *g* = *x*², so we need *R*′ + 2*xR* = 1.

- **If *R* is a polynomial** of degree *n*, then 2*xR* has degree *n* + 1 and nothing cancels its top term. The left side can't be the constant 1.
- **If *R* has a denominator**, *R* blows up somewhere (possibly at a complex number), and *R*′ blows up *faster* there. Nothing cancels that either.

No *R*, so no formula.
</details>

## The famous hopeless cases

| Integral | Where it turns up |
|---|---|
| ∫ *e*^(−*x*²) d*x* | The bell curve. Its *total* area is still exactly √π: see [[Gaussian Integral]] |
| ∫ d*x*/ln *x* | Counting primes: the "logarithmic integral" |
| ∫ d*x*/√(cubic or quartic with no repeated root) | Elliptic integrals, which arise from the arc length of an ellipse |

The usual fix is to give the answer a name. Ask a computer algebra system for the first two and it replies **erf** and **li**: not elementary, but well-tabulated functions (see [[Integral Tables]]).

## Can a machine decide?

In 1969-70 **Robert Risch** outlined a procedure that either finds an elementary antiderivative or proves there is none. Two catches:

- **It is enormous.** Per Wikipedia, no software had a complete implementation as of 2025.
- **It leans on a question that can be unanswerable:** is this expression equal to zero? Daniel Richardson showed in the late 1960s that once absolute value joins the usual functions, no algorithm can always tell.

The human story of the programs is in [[Machines That Integrate]].

**One digit matters.** Wikipedia's example: *x*/√(*x*⁴ + 10*x*² − 96*x* − 71) has an elementary antiderivative, a long logarithm (this Atlas checked it by differentiating numerically). Change 71 to 72 and, the article says, there is none.

## Go deeper

- [Impossibility theorems for elementary integration](https://virtualmath1.stanford.edu/~conrad/papers/elemint.pdf), Brian Conrad (Stanford), free PDF. Written for readers with calculus and some abstract algebra; the source of the proof above
- [Functions with nonelementary indefinite integrals](https://math.ucr.edu/~res/math9C/nonelementary_integrals.pdf), UC Riverside handout, free PDF: three gentle pages, no proof
- [Risch algorithm](https://en.wikipedia.org/wiki/Risch_algorithm), Wikipedia: the 71-versus-72 example and the state of the software
- [Symbolic Mathematical Computation 1965-1975](https://arxiv.org/abs/2501.16457), arXiv history (2025): Risch and Richardson in context

## Next stop

- [[Gaussian Integral]]: no formula, and an exact answer anyway
- [[Machines That Integrate]]: the students who taught computers to do your homework
- [[Sophomores Dream|Sophomore's Dream]]: another integral that has to be done sideways, as a series
- [[Is Pi Plus e a Fraction|Is π + e a Fraction?]]: a different "surely someone knows" question
- [[Puzzles]]
