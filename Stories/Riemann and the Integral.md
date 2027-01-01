---
type: story
status: draft
updated: 2027-01-01
last_checked: 2026-12-25
tags: [history, rigor, integral, fourier-series, 19th-century]
sources: ["arXiv 1710.03982 and 2611.37422 (Papadopoulos)", "zenodo.org (H. J. S. Smith 1875)", mathshistory.st-andrews.ac.uk (Riemann), en.wikipedia.org (Riemann integral)]
---

# Riemann and the Integral

**Hook:** The integral in today's calculus textbooks began as a side job. In 1854 Bernhard Riemann needed it to study waves, so he asked how badly a function can misbehave and still have an area. Very badly, it turns out.

## Before Riemann

- **Newton, Leibniz, Euler:** an integral was mostly a derivative run backwards.
- **Cauchy (1823):** defined it as a limit of sums over thin strips, but only for [[Glossary#Continuity|continuous]] functions. See [[Cauchy and Bolzano]].
- **Dirichlet**, Riemann's teacher, pushed on to functions with infinitely many jumps, provided the jumps were not packed in everywhere.

## What he changed

Riemann's topic was [[Glossary#Fourier series|trigonometric series]]: which functions can be built from sines and cosines? The formulas involve integrals, so he first had to say which functions *have* one. He turned the question round. Don't start with nice functions. Write down the sums, and call a function **integrable** whenever they settle on one number:

1. Cut the interval into strips.
2. In each strip, take the height at **any** point you like.
3. Add up height × width.
4. If every choice leads to the same limit as the widest strip shrinks to zero, that limit is the integral.

These are [[Glossary#Riemann sum|Riemann sums]]. Bourbaki, the French collective, thought "Archimedes sums" would be the better name.

**His test:** the function must be bounded, and the strips where it jumps about by more than any fixed amount must have total width shrinking to zero.

## The monster that passes

Let (*x*) be the distance from *x* to the nearest whole number, with a sign, and 0 when *x* is exactly halfway. Riemann's example is

$$f(x) = \frac{(x)}{1} + \frac{(2x)}{4} + \frac{(3x)}{9} + \cdots$$

It jumps at every fraction with an even denominator (in lowest terms). So **every interval, however tiny, contains infinitely many jumps**. You cannot draw it. Yet it has a perfectly good area.

**Why it passes:** at *m*/2*n* the drop is π²/(8*n*²). Between 0 and 1, only finitely many jumps are bigger than any size you name, so they fit inside strips of tiny total width. (That is the [[Basel Problem]]'s π² again: the drop comes from 1 + 1/9 + 1/25 + ... = π²/8.)

**One that fails:** let *g* = 1 at fractions and 0 elsewhere. Each strip contains both kinds of point, so the sum can be anything from 0 to the full width.

## Afterwards

- **In print late.** Riemann died in 1866, aged 39. The essay reached print a year or two later (sources give 1867 or 1868).
- **Misread early.** In 1875 Henry Smith wrote that the theorem "appears to have been misunderstood," and tidied a gap in the proof. The same year Gaston Darboux recast it with upper and lower sums, the version in many textbooks.
- **Outgrown.** Riemann's integral handles limits of functions awkwardly. Henri Lebesgue's 20th-century integral does better. It also gave the clean form of Riemann's test (1907, also by Giuseppe Vitali): a bounded function passes exactly when its bad points have total length zero.

September 17, 2026 was Riemann's 200th birthday. The same man's 1859 question about primes was that autumn's biggest mathematics story: see [[Riemann Hypothesis]].

## Go deeper (checked 2026-12-25)

- [Riemann integral](https://en.wikipedia.org/wiki/Riemann_integral), Wikipedia: definition, Darboux's version, and the Lebesgue-Vitali theorem. Free.
- ["On the Integration of Discontinuous Functions"](https://zenodo.org/records/1932560/files/article.pdf), Henry J. S. Smith (1875). An early reader explains Riemann's example in §8. Free PDF.
- ["Looking backward: From Euler to Riemann"](https://arxiv.org/abs/1710.03982), Athanase Papadopoulos (2017). Section 10 covers the 1854 essay. Free, long.
- ["Bernhard Riemann: Reflections on a Bicentennial"](https://arxiv.org/abs/2611.37422), Papadopoulos (preprint, Nov 2026). The life and the ideas, little technical detail. Free.
- [Riemann](https://mathshistory.st-andrews.ac.uk/Biographies/Riemann/), MacTutor biography. Free.

## Next stop

- [[Do Fourier Series Converge]]: the question behind his 1854 essay, finally answered in 1966
- [[Weierstrass Function]]: the next monster, with a slope nowhere
- [[Cauchy and Bolzano]]: the definition Riemann loosened
- [[Fundamental Theorem of Calculus]]: why areas and slopes are linked at all
- [[Tolstoy and the Calculus of History]]: a novelist adds up small pieces, in the 1860s
- [[Stories]]
