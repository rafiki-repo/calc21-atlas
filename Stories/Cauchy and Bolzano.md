---
type: story
status: draft
updated: 2026-12-31
last_checked: 2026-12-01
tags: [history, rigor, limits, continuity]
sources: [mathshistory.st-andrews.ac.uk (Bolzano, Cauchy), en.wikipedia.org (Cours d'Analyse, intermediate value theorem, epsilon-delta definition, uniform convergence, Philipp Ludwig von Seidel), scholarship.claremont.edu (Grabiner 1983)]
---

# Cauchy and Bolzano

**Hook:** A century after Newton, calculus still had no exact definition of a limit or of continuity. Two men supplied them within four years of each other: a Paris professor everyone read, and a Prague priest under house arrest whom almost no one did.

## The problem they inherited

Calculus worked, but its foundations were the "infinitely small" quantities that Berkeley had mocked in 1734 (see [[Nonstandard Analysis]]). Even "obvious" facts had no proof. If a continuous curve starts below the axis and ends above it, it must cross it: the **[[Glossary#Intermediate value theorem|intermediate value theorem]]**. Before 1817, authors either took this as intuitively obvious or made it part of what "continuous" meant.

## Bolzano, 1817

- **Bernard Bolzano** (1781-1848), a priest and professor of philosophy of religion in Prague, published a short paper proving that theorem from scratch. It is credited as the first proof.
- To do it, he defined [[Glossary#Continuity|continuity]] with inequalities, close to the modern definition, and introduced what we now call a **[[Glossary#Cauchy sequence|Cauchy sequence]]**, four years before Cauchy. MacTutor considers it unlikely that Cauchy had read him.
- **Almost no one noticed.** In 1819 the Austrian government had him suspended; he was put under house arrest and barred from publishing. Most of his work stayed in manuscript, much of it unpublished until 1862 or later. His continuous, nowhere-differentiable function (around 1831) was printed only in 1922. See [[Weierstrass Function]].

## Cauchy, 1821

- **Augustin-Louis Cauchy** (1789-1857) wrote *Cours d'analyse* for students at the École Polytechnique, aiming to develop calculus "as rigorously as possible" (MacTutor).
- He defined a **[[Glossary#Limit|limit]]** as a value that a variable's values "indefinitely approach," an **infinitesimal** as a variable whose limit is zero, and continuity as: "an infinitely small increment in the variable always produces an infinitely small increment in the function itself" (Bradley and Sandifer's translation).
- He was the first to study rigorously when an infinite [[Glossary#Series|series]] converges, and he gave a rigorous definition of the integral (MacTutor).
- **How modern was it?** Judith Grabiner's 1983 essay "Who Gave You the Epsilon?" argues that Cauchy already used ε-style inequalities inside his proofs. His *definition* of continuity, though, is stated with infinitesimals. The ε-δ definition in today's form is credited to **Weierstrass**, around 1861.

## The famous slip

In 1821 Cauchy also "proved" that a convergent sum of continuous functions is always continuous. In 1826 **Niels Abel** claimed counterexamples among Fourier series. The repair needed a stronger idea, **[[Glossary#Uniform convergence|uniform convergence]]**. Gudermann used the phrase in 1838 without defining it. In 1847 Philipp von Seidel, examining Cauchy's proof, and George Stokes in England independently found the missing condition (Lakatos credits Seidel). Weierstrass, Gudermann's student, made it standard. Rigor arrived in stages, not all at once.

## Who was first?

MacTutor notes a priority debate: Hans Freudenthal argued Cauchy formed his definition of continuity before Bolzano's. With Bolzano's paper so little read, the two are usually treated as independent.

## Go deeper

- [Bolzano](https://mathshistory.st-andrews.ac.uk/Biographies/Bolzano/) and [Cauchy](https://mathshistory.st-andrews.ac.uk/Biographies/Cauchy/), MacTutor biographies. Free.
- ["Who Gave You the Epsilon? Cauchy and the Origins of Rigorous Calculus"](https://scholarship.claremont.edu/pitzer_fac_pub/122), Judith V. Grabiner, *American Mathematical Monthly* (1983). Won the MAA's Lester R. Ford Award. Free PDF via the Claremont repository.

## Next stop

- [[Riemann and the Integral]]: Cauchy's integral, opened up to functions that jump
- [[Weierstrass Function]]: the next act, in which intuition about curves fails outright
- [[Cavalieri and Fermat]]: the loose "infinitely thin" methods this cleaned up
- [[Integral Tables]]: a slip of Cauchy's that was reprinted for well over a century
- [[Proof in the Age of AI]]: the 2026 argument over what counts as a proof
- [[Stories]]
