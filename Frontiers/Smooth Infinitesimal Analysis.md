---
type: concept
status: draft
updated: 2026-12-24
last_checked: 2026-12-24
tags: [strange-calculi, infinitesimals, logic, foundations]
sources: ["publish.uwo.ca (Bell, Invitation to SIA)", plato.stanford.edu (Continuity and Infinitesimals), en.wikipedia.org (Smooth infinitesimal analysis; Dual number)]
---

# Smooth Infinitesimal Analysis

**Hook:** Imagine a step so small that its square is exactly zero, though you cannot prove the step itself is. Allow that, and the rules of calculus drop out in a line or two. The price is a law of logic.

## The one rule

Call *ε* **nilsquare** if *ε*² = 0. The theory assumes that on such tiny steps **every curve is perfectly straight**:

$$f(x + \varepsilon) = f(x) + \varepsilon\, f'(x)$$

This is an exact equation, not an approximation, and it *defines* the derivative. No limits, nothing "thrown away."

**The product rule, in one go.** Multiply (*f* + *εf* ′)(*g* + *εg* ′). You get *fg* + *ε*(*f* ′*g* + *fg* ′) + *ε*²*f* ′*g* ′. The last term is zero. Done.

**The [[Fundamental Theorem of Calculus]], nearly as fast.** Widen the area under a curve by *ε*. You add a rectangle, *εf*(*x*), plus a sliver of triangle whose area contains *ε*², so it is zero. The area's rate of change is *f*(*x*).

## Try it

Use the rule to differentiate *x*³.

<details><summary>Answer</summary>

(*x* + *ε*)³ = *x*³ + 3*x*²*ε* + 3*xε*² + *ε*³. Everything with *ε*² vanishes, leaving *x*³ + *ε*·**3*x*²**.
</details>

## The price

In ordinary logic, *ε* either is zero or isn't. If it isn't, its square isn't zero either. So *ε* must be 0, and the theory collapses. The way out is to give up the **law of excluded middle**, "either a statement holds or its opposite does." The logic that remains is **intuitionistic**: "not nonzero" does not imply "zero."

The world that results is strange but consistent:

- **Every function is smooth.** No jumps, no corners, no [[Weierstrass Function|Weierstrass monsters]]. A step function can't even be defined on the whole line.
- **The line can't be cut** into two separate pieces.

## Where it came from

- **1694-96:** the Dutch physician **Bernard Nieuwentijdt** proposes infinitesimals whose products vanish. Leibniz objects: how can a segment be something when its square is nothing?
- **1970s:** building on **F. W. Lawvere**'s ideas, the theory gets a rigorous footing in category theory. It is also called *synthetic differential geometry*.

**Not the same as [[Nonstandard Analysis]].** Robinson's infinitesimals are invertible (one over them is infinite) and keep ordinary logic; these have no reciprocals and don't.

**A practical cousin.** Drop the exotic logic, just declare a symbol *ε* ≠ 0 with *ε*² = 0, and you have the **dual numbers** (William Clifford, 1873). Feed *a* + *ε* into a polynomial and the derivative comes out attached to *ε*, a trick used in [[Glossary#Automatic differentiation|automatic differentiation]].

## Go deeper (checked 2026-12-24)

- [An Invitation to Smooth Infinitesimal Analysis](https://publish.uwo.ca/~jbell/invitation%20to%20SIA.pdf), John L. Bell (Western University). Ten pages, starting from Taylor's theorem. The friendliest way in we found. Free PDF.
- [Continuity and Infinitesimals](https://plato.stanford.edu/entries/continuity/), *Stanford Encyclopedia of Philosophy*. Nieuwentijdt, Leibniz, and the logic. Free, long.
- [Smooth infinitesimal analysis](https://en.wikipedia.org/wiki/Smooth_infinitesimal_analysis) and [Dual number](https://en.wikipedia.org/wiki/Dual_number), Wikipedia. Free.

## Next stop

- [[Nonstandard Analysis]]: the other comeback of the infinitely small
- [[Marx and the Derivative]]: an 1881 attempt to do without it
- [[Backpropagation and the Chain Rule]]: automatic differentiation at work
- [[Weierstrass Function]]: the monster this world has no room for
- [[Frontiers]]
