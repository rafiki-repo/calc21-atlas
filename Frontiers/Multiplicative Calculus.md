---
type: concept
status: draft
updated: 2026-12-21
last_checked: 2026-12-21
tags: [strange-calculi, multiplicative-calculus, non-newtonian-calculus, product-integral, exponential-growth]
sources: [en.wikipedia.org (Product integral, Multiplicative calculus), planetmath.org (Non-Newtonian calculus), arXiv 2107.14152]
---

# Multiplicative Calculus

**Hook:** The ordinary derivative asks "**by how much** is this changing?" Ask instead "**by what factor**?" and you get a calculus where exponentials are the straight lines, products replace sums, and the Fundamental Theorem gives a ratio.

## The idea

For a positive function *f*, compare *f*(*x* + *h*) to *f*(*x*) by **dividing** instead of subtracting, and scale to one unit of *x*:

> *f*\*(*x*) = lim (*f*(*x* + *h*) / *f*(*x*))^(1/*h*) as *h* → 0, which works out to ***e*^(*f*′(*x*)/*f*(*x*))**

It is the growth factor per unit step, read off at one instant. (Not to be confused with [[Quantum Calculus]], which multiplies the *input* step; here it is the *output* that gets compared by ratio.)

## Try it

- A **constant** has *f*\* = 1 (it grows by a factor of 1: not at all).
- **2ˣ** has *f*\* = 2, and ***e*^(*kx*)** has *f*\* = *eᵏ*. Exponentials have a **constant** derivative here, the job straight lines do in ordinary calculus.
- **Product rule:** (*fg*)\* = *f*\* · *g*\*. No cross terms.
- **Integral:** the **product integral** multiplies infinitely many factors close to 1, and works out to exp(∫ ln *f*(*x*) d*x*). A constant growth factor *c* over the interval from *a* to *b* gives *c*^(*b* − *a*), which is compound growth.
- **Fundamental Theorem:** the product integral of *f*\* from *a* to *b* is ***f*(*b*) / *f*(*a*)**, the ratio rather than the difference.

## The catch

Look at the formula again: *f*\* is just *e* raised to the **logarithmic derivative** (ln *f*)′. So every scalar result translates back into ordinary calculus with logarithms. Whether the new notation is worth it is a matter of taste; fans point to growth problems, where it fits naturally. The picture changes for **matrices**, where order of multiplication matters: Wikipedia's product integral page calls that case "far more complicated," and it is not just a log in disguise.

## Who built it

- **Vito Volterra** introduced the product integral in **1887** to solve systems of linear differential equations.
- **Michael Grossman** and **Robert Katz** (1922–2022) worked out a whole family of **non-Newtonian calculi** between 1967 and 1970, including the geometric calculus above and the **bigeometric** calculus, which compares ratios in both input and output (so it is unchanged by rescaling, and is tied to *elasticity* in economics). Their book *Non-Newtonian Calculus* followed in 1972.
- **Agamirza Bashirov, Emine Mısırlı Kurpınar, and Ali Özyapıcı** set out to make the geometric version better known to analysts, with applications, in "Multiplicative calculus and its applications" (*Journal of Mathematical Analysis and Applications*, 2008; paywalled). Bashirov and Mustafa Riza later extended it to complex numbers ([arXiv 1103.1462](https://arxiv.org/abs/1103.1462), 2011, preprint), and argue that Cauchy's integral formula does not carry over.
- Since then the idea keeps resurfacing in papers, for example a 2021 arXiv preprint building a multiplicative calculus of variations so that solutions stay positive.

## Where it shows up

According to Wikipedia's product integral page: the **Kaplan-Meier estimator** of survival curves in medicine (a product of "survived this step" factors), growth and decay models, and, in the matrix version, the **Dyson series** of quantum physics and the solution of linear control systems.

## Go deeper (checked 2026-12-11)

- [Product integral](https://en.wikipedia.org/wiki/Product_integral), Wikipedia. The three types of product integral, the multiplicative derivative, examples, and the uses above.
- [Non-Newtonian calculus](https://www.planetmath.org/nonnewtoniancalculus), PlanetMath. A long overview of the Grossman-Katz family, with history and a large bibliography; written from an advocate's point of view.
- [On a Non-Newtonian Calculus of Variations](https://arxiv.org/abs/2107.14152), arXiv preprint (2021). A research-level example of the idea in use.

## Next stop

- [[Pharmacokinetics]]: exponential decay, where "by what factor?" is the natural question
- [[Time Scales Calculus]]: another way to stretch the rules, gaps included
- [[Quantum Calculus]]: multiplying the input instead of comparing outputs
- [[Glossary#Product integral]]
- [[Frontiers]]
