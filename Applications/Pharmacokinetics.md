---
type: application
status: draft
updated: 2026-12-22
last_checked: 2026-12-11
tags: [biology, medicine, exponential-decay, differential-equations, series]
sources: [med.libretexts.org (Rosow, Standaert, Strichartz, Principles of Pharmacology, from MIT OCW HST.151)]
---

# Pharmacokinetics

**Hook:** Why "take one every 8 hours" works: each dose decays exponentially, the leftovers pile up as a geometric series, and the series has a finite sum. That sum is the steady state.

## The simplest model

Pharmacokinetics is the study of how drug levels in the body rise and fall. The simplest version, the **one-compartment model**, treats the body as one well-mixed tank and assumes the body removes a fixed *fraction* of the drug per hour (**first-order elimination**). That gives the classic exponential-decay [[Glossary#Differential equation|differential equation]]:

$$\frac{dC}{dt} = -k\,C \quad\Longrightarrow\quad C(t) = C_0\,e^{-kt}$$

Here *C* is the concentration in the blood and *k* is the elimination rate constant. Plot ln *C* against time and you get a straight line with slope −*k*, which is how *k* is read off real blood samples.

## What the calculus tells you

- **Half-life is a constant.** Solving *e*^(−*kt*) = 1/2 gives *t*½ = ln 2 / *k* ≈ 0.693/*k*. It does not depend on the dose: a big dose and a small dose both halve in the same time.
- **A slow approach to steady state.** For a constant IV drip, *C*(*t*) = *C*ss(1 − *e*^(−*kt*)). The level reaches half its final value after one half-life and, per the course notes, about 94% after four.
- **Repeated doses are a geometric series.** If a fraction *f* = *e*^(−*kτ*) of each dose is left when the next one (every *τ* hours) arrives, the peak after *n* doses is *C*₀(1 + *f* + *f*² + ... + *f*ⁿ⁻¹). Since *f* < 1, this levels off at **C₀ / (1 − f)**. Dose more often (larger *f*) and the plateau is higher.
- **Loading doses** skip the wait: start with one dose big enough to hit the plateau, then maintain it.

## The fine print

Real bodies are not one tank. Many drugs need two or more compartments (blood, then tissues), and some, at high doses, are cleared at a fixed *amount* per hour rather than a fixed fraction, so the exponential model fails. That happens when the body's clearing machinery is saturated: in the **Michaelis-Menten** model the removal rate is proportional to the level when it is low (first-order) but levels off at a ceiling when it is high (**zero-order**). Wikipedia lists blood-alcohol clearance among the model's uses. Dosing decisions involve far more than this sketch; it is here for the calculus, not for medical advice.

## Go deeper

- [Pharmacokinetics I](https://med.libretexts.org/Bookshelves/Pharmacology/Principles_of_Pharmacology_(Rosow_Standaert_and_Strichartz)/01%3A_Chapters/1.03%3A_Pharmacokinetics_I), Carl Rosow, David Standaert, and Gary Strichartz, *Principles of Pharmacology* (from MIT OpenCourseWare HST.151, 2005), on Medicine LibreTexts. Half-life, clearance, infusions, and multiple dosing, with the formulas. Free, CC BY-NC-SA.
- [Michaelis-Menten kinetics](https://en.wikipedia.org/wiki/Michaelis%E2%80%93Menten_kinetics), Wikipedia. The saturation curve behind zero-order elimination; lists blood-alcohol clearance among its uses.

## Next stop

- [[SIR Epidemic Model]]: another small system of rate equations from medicine
- [[CT Scans]]: exponential decay along an X-ray beam, turned into a picture
- [[Time Scales Calculus]]: one framework for continuous decay punctuated by doses
- [[Basel Problem]]: more infinite series that add up to something finite
- [[Glossary#Exponential decay]]
- [[Applications]]
