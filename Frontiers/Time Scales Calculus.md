---
type: concept
status: draft
updated: 2026-12-23
last_checked: 2026-12-11
tags: [strange-calculi, time-scales, difference-equations, differential-equations]
sources: [ku.de (Hilger), web.mst.edu (Agarwal, Bohner, O'Regan, Peterson 2002 survey PDF), en.wikipedia.org, arXiv 2310.19984]
---

# Time Scales Calculus

**Hook:** Ordinary calculus lives on the whole number line. [[Discrete Calculus]] lives on the integers. In 1988 a German PhD student asked: why not do both at once, on *any* set of times you like, gaps and all?

## The idea

A **time scale** is any closed set of real numbers: the whole line, the integers, a set of separate intervals, even the Cantor set. Write it **𝕋**. At each point *t* there is a **next point** σ(*t*) (the "forward jump"), and the **graininess** μ(*t*) = σ(*t*) − *t* is the size of the gap.

The **delta derivative** works everywhere at once:

- Where there is **no gap** (μ = 0), it is the ordinary derivative.
- Where there **is a gap**, it is the slope of the jump: [*f*(σ(*t*)) − *f*(*t*)] / μ(*t*).

So on the real line it is *f*′, and on the integers it is the forward difference Δ*f*. One theory, both cases.

## Try it

Take *f*(*t*) = *t*². On any time scale, *f*^Δ(*t*) = *t* + σ(*t*). Now pick your world:

| Time scale | Next point σ(*t*) | Delta derivative of *t*² |
|---|---|---|
| The real line | *t* | 2*t* (the usual answer) |
| The integers | *t* + 1 | 2*t* + 1 (the discrete answer) |
| Powers of *q* | *qt* | (1 + *q*)*t* (the [[Quantum Calculus\|q-calculus]] answer) |

The rules shift slightly to cope with gaps. The product rule becomes (*fg*)^Δ = *f*^Δ *g* + *f*(σ(*t*)) *g*^Δ. And the function that is its own derivative depends on where you live: *eᵗ* on the real line, but **2ᵗ** on the integers (each step adds the current value, so it doubles).

## Who built it

- **Stefan Hilger** introduced the "calculus of measure chains" in his 1988 doctoral thesis, supervised by **Bernd Aulbach**. According to the 2002 survey, Aulbach summed up its purpose as **unification, extension, discretization**.
- Hilger's own page opens with an E. T. Bell line: a major task of mathematics is to "harmonize the continuous and the discrete." The page notes that interest took off from 1997, especially in the US, and that *New Scientist* ran a cover story on it in July 2003.
- **Martin Bohner** and **Allan Peterson**'s *Dynamic Equations on Time Scales* (Birkhäuser, 2001) is the standard textbook (commercial).

## Where it shows up

- **On-and-off processes.** The survey's example: insects that live and breed continuously in season, die off in winter, and hatch again in spring. The time scale is a row of intervals with gaps between them. Its other example is a circuit whose capacitor is discharged once per time unit.
- **Drug dosing.** A 2023 arXiv preprint by Santiago Torres Paz and José Ricardo Arteaga Bejarano uses time scales for multi-dose [[Pharmacokinetics]], where elimination runs continuously but doses arrive as jumps. It is a preprint, with no journal listed on its arXiv page as of this check.
- **Theory.** Exponentials, Laplace transforms, and calculus of variations have all been rebuilt on time scales, so one proof can cover the continuous and discrete cases together.

## Go deeper (checked 2026-12-11)

- [Calculus on Measure Chains](https://www.ku.de/fileadmin/150109/Hilger/TimeScale.pdf), Stefan Hilger (KU Eichstätt-Ingolstadt; free PDF). The founder's own short pitch, with a table of time scales and what each one gives you.
- [Dynamic equations on time scales: a survey](https://web.mst.edu/bohner/papers/deotsas.pdf), Agarwal, Bohner, O'Regan, and Peterson, *J. Comput. Appl. Math.* 141 (2002) (free PDF from Bohner's page). Section 2 sets up the delta derivative in two pages; the insect example is in Section 4.
- [Time-scale calculus](https://en.wikipedia.org/wiki/Time-scale_calculus), Wikipedia. Definitions and a reading list.
- ["Unified" calculus press release](https://sciencedaily.com/releases/2003/01/030129081451.htm), ScienceDaily (Jan 29, 2003), from the University of Missouri-Rolla. The early popular pitch: Bohner calls it part of "a fairly new and exciting effort to unify continuous and discrete calculus," with the insect example. A university press release, so it speaks for its authors. (checked 2026-12-12)

## Next stop

- [[Discrete Calculus]]: the integer case on its own
- [[Quantum Calculus]]: the *qt* case on its own
- [[Multiplicative Calculus]]: a different twist, where the derivative measures ratios
- [[Calculus on Fractals]]: when the set is a fractal in the plane
- [[Pharmacokinetics]]: the dosing problem in ordinary calculus
- [[Frontiers]]
