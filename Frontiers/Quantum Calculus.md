---
type: concept
status: draft
updated: 2026-12-11
last_checked: 2026-11-29
tags: [strange-calculi, q-calculus, q-series, derivatives, integrals]
sources: [arXiv math/9403216 (Koornwinder), mathshistory.st-andrews.ac.uk, en.wikipedia.org]
---

# Quantum Calculus

**Hook:** Instead of nudging *x* to *x* + *h*, *multiply* it: *x* to *qx*. You get a calculus with no limits, a power rule where 3 becomes 1 + *q* + *q*², and an integral that is a Riemann sum on a shrinking geometric grid. It was mostly built by a Navy chaplain.

## The idea

"Quantum" here has nothing to do with physics labs. It means **jumps instead of limits**, in two flavours:

- **h-calculus:** step from *x* to *x* + *h*. With *h* = 1 this is [[Discrete Calculus]].
- **q-calculus:** step from *x* to *qx*, for a fixed number *q* (say 0 < *q* < 1).

The **q-derivative** (or **Jackson derivative**) compares the two points:

> *D*_q *f*(*x*) = [*f*(*x*) − *f*(*qx*)] / [(1 − *q*)*x*]

Let *q* → 1 and it becomes the ordinary derivative.

## The q-power rule

Try *f*(*x*) = *x*ⁿ:

> *D*_q *x*ⁿ = [*n*]_q *x*ⁿ⁻¹, where **[*n*]_q = 1 + *q* + *q*² + ... + *q*ⁿ⁻¹**

The number *n* has been replaced by its **q-analog** [*n*]_q, which turns back into *n* when *q* = 1. Whole families follow: q-factorials, q-binomial coefficients, a q-exponential that is its own q-derivative.

## The Jackson integral

Undo the q-derivative and you get the **Jackson integral**:

> ∫₀ᵃ *f*(*x*) d_q*x* = *a*(1 − *q*) Σ *f*(*aq*ᵏ) *q*ᵏ (sum over *k* = 0, 1, 2, ...)

Koornwinder's tutorial calls it "an infinite Riemann sum" with uneven widths. The sample points *a*, *aq*, *aq*², ... crowd toward 0. **Try it:** for *f*(*x*) = *x* from 0 to 1 the sum gives 1/(1 + *q*) = 1/[2]_q, which becomes ½ as *q* → 1. That matches the q-power rule run backwards.

## Who built it

- **Before Jackson:** q-series go back to Euler and Jacobi.
- **F. H. Jackson** (1870–1960) graduated from Cambridge as the lowest-ranked Wrangler, which left him no way to carry on in mathematics there. He became a Royal Navy chaplain, then a parish priest in England. He spent his career on q-analogues anyway. His q-integral appears in a 1904 paper and his q-difference operator in a 1908 one. According to MacTutor, Bruce Berndt writes that Jackson's and L. J. Rogers' work on q-series was "not appreciated" in their time, though Jackson is now seen as one of the subject's founders.

## Where it shows up

- **q-series and partitions** in number theory and combinatorics, and q-analogs of classical special functions and orthogonal polynomials (Koornwinder's tutorial goes up to Askey-Wilson polynomials)
- **Quantum groups** in mathematical physics, where the name finally earns its "quantum"

## Go deeper (checked 2026-11-29)

- [q-Special functions, a tutorial](https://arxiv.org/abs/math/9403216), Tom Koornwinder (1994, revised 2013; free on arXiv). Section 1.2 sets up the q-derivative and Jackson integral in two pages. It gets advanced quickly after that.
- [Frank Hilton Jackson](https://mathshistory.st-andrews.ac.uk/Biographies/Jackson_Frank/), MacTutor History of Mathematics. Biography, including his naval service and a long-running feud with the London Mathematical Society.
- [Quantum calculus](https://en.wikipedia.org/wiki/Quantum_calculus), Wikipedia. Short overview of both the q- and h- versions.
- *Quantum Calculus*, Victor Kac and Pokman Cheung (Springer Universitext, 2002): an undergraduate textbook on both versions, based on Kac's lectures (commercial).

## Next stop

- [[Discrete Calculus]]: the h = 1 cousin, with falling powers in place of q-brackets
- [[Time Scales Calculus]]: where the *qx* grid is just one choice of time scale
- [[Fractional Calculus]]: another way to bend the derivative
- [[Glossary#q-analog|q-analog]]
- [[Frontiers]]
