---
type: concept
status: draft
updated: 2026-12-23
last_checked: 2026-12-23
tags: [strange-calculi, p-adic, number-theory, series, derivatives, integrals]
sources: [kconrad.math.uconn.edu (Infinite series in p-adic fields; Mahler expansions), arXiv 1701.06794 (Caruso), quantamagazine.org, en.wikipedia.org (p-adic number, Volkenborn integral), arXiv 2306.10393]
---

# p-adic Calculus

**Hook:** Change what "close to zero" means and calculus turns inside out. 1 + 2 + 4 + 8 + ... equals −1. Every series whose terms shrink converges. And a function can have derivative zero everywhere without being constant on any stretch at all.

## The one change

Pick a prime *p*, say 5. Call a number **small if it is divisible by a high power of 5**. So 5 is small, 25 is smaller, 5¹⁰⁰ is tiny, and 1/5 is large. Two numbers are close when their difference is small: 1 and 626 are neighbors, 1 and 2 are not.

Fill in the gaps, the way the real numbers fill in the fractions, and you get the **p-adic numbers**, one system for each prime. Kurt Hensel described them in 1897. Limits, derivatives, and power series are then defined exactly as in class. The sum, product, and chain rules all survive.

## What gets easier

- **The dream convergence test.** A series converges **if and only if its terms go to 0**. In ordinary calculus the [[Glossary#Harmonic series|harmonic series]] ruins that. Here it is a theorem.
- **Order never matters.** Rearranging a convergent series cannot change its sum.
- **1 + 2 + 4 + 8 + ... = −1** in the 2-adics. The partial sums are 2ⁿ − 1, and 2ⁿ is heading to zero.

## What breaks

- **Zero slope, not constant.** Write *x* in base *p* and spread its digits out, so digit *n* moves to place 2*n*. Two different inputs never give the same output, yet (output change) is the *square* of (input change) in size, so the derivative is **0 everywhere**. There is no [[Glossary#Mean value theorem|mean value theorem]] to forbid it.
- **There is no *e*.** The series for *eˣ* converges only for small *x*, and 1 is not small. Where it does converge, it preserves distances exactly: no explosive growth.
- **"Continuous derivative" is too weak.** Analysts use a stricter version of differentiability, where both points in the difference quotient are allowed to move.

## Integrals, sort of

One replacement for the integral is the **Volkenborn integral** (Arnt Volkenborn, 1971 dissertation): average a function over 0, 1, ..., *pⁿ* − 1, then let *n* grow. For *f*(*x*) = *x* the average is (*pⁿ* − 1)/2, and since *pⁿ* → 0, the integral is **−1/2**. For *x*² it is **1/6**. Those are Bernoulli numbers, the same ones in Euler's formulas for sums like the [[Basel Problem]].

## Try it

What is 1·1! + 2·2! + 3·3! + 4·4! + ... in the p-adic numbers? (The answer is the same for every prime.)

<details><summary>Answer</summary>

**−1.** Since *n*·*n*! = (*n* + 1)! − *n*!, the sum telescopes, and the partial sum up to *N* is (*N* + 1)! − 1. A big factorial is divisible by a huge power of any prime, so it goes to 0.
</details>

## What it's for

Mostly number theory. Whether an equation has fraction solutions is hard; whether it has p-adic ones is often easier, and the answers inform each other. Kurt Mahler showed in 1958 that every continuous p-adic function on the p-adic integers is an infinite sum of binomial coefficient polynomials, with coefficients found by repeated differences: [[Discrete Calculus]], put to work. And zeta values have p-adic twins: Li Lai and Johannes Sprang proved that many of the odd ones are irrational (arXiv 2023; listed as to appear in the *Michigan Mathematical Journal*).

## Go deeper (checked 2026-12-23)

- [An Infinite Universe of Number Systems](https://www.quantamagazine.org/how-the-towering-p-adic-numbers-work-20201019/), Kelsey Houston-Edwards, *Quanta* (Oct 19, 2020). What the numbers are, with pictures. Start here. Free.
- [Infinite Series in p-adic Fields](https://kconrad.math.uconn.edu/blurbs/gradnumthy/infseriespadic.pdf), Keith Conrad (UConn; free PDF). Series, the exponential, derivatives, and the zero-slope examples, side by side with ordinary calculus.
- [Mahler Expansions](https://kconrad.math.uconn.edu/blurbs/gradnumthy/mahlerexpansions.pdf), Keith Conrad (free PDF). Mahler's theorem with full proofs.
- [Computations with p-adic numbers](https://arxiv.org/abs/1701.06794), Xavier Caruso (lecture notes, arXiv 2017). How computers handle them; Section 3 has a short account of p-adic derivatives.
- [Volkenborn integral](https://en.wikipedia.org/wiki/Volkenborn_integral), Wikipedia. Definition, examples, and origin.

## Next stop

- [[Irrationality of Zeta Values]]: the ordinary-number version of the zeta question
- [[Discrete Calculus]]: the difference operator behind Mahler's theorem
- [[Calculus on Fractals]]: a different way to lose the derivative
- [[Glossary#p-adic numbers|p-adic numbers]]
- [[Frontiers]]
