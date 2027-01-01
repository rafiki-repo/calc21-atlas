---
type: story
status: draft
updated: 2027-01-01
last_checked: 2027-01-01
tags: [history, fourier-series, convergence, harmonic-analysis, rigor]
sources: [mathshistory.st-andrews.ac.uk (Carleson), en.wikipedia.org (Carleson's theorem), plus.maths.org, "arXiv 2609.31334 (Becker et al.)", "arXiv 2612.43917 (Fragkos-Krause)"]
---

# Do Fourier Series Converge?

**Hook:** In 1807 Joseph Fourier proposed that heat and vibration could be built from sines and cosines. Add the waves back up and you should get your function again. Do you? It took until 1966 to answer, and the man who answered had spent about 15 years, on and off, trying to prove the opposite.

## The question

A **[[Glossary#Fourier series|Fourier series]]** breaks a repeating function into waves. Take a square wave, which is +1 for half its cycle and −1 for the other half:

$$\frac{4}{\pi}\left(\sin x + \frac{\sin 3x}{3} + \frac{\sin 5x}{5} + \cdots\right)$$

**Try it:** put *x* = π/2, where the square wave equals 1. What famous sum falls out?

> **Answer:** 1 − 1/3 + 1/5 − 1/7 + ... = π/4, the series found by the [[Kerala School]] and again by Leibniz.

At the jump itself (*x* = 0) every wave is zero, so the sum gives 0, halfway between −1 and +1. So "adds back up to the function" already needs fine print. The question is how much.

## The long argument

| When | Who | What |
|---|---|---|
| Early 19th century | Dirichlet | Yes at every point, if the function is smooth enough (a continuous derivative will do). He expected all continuous functions to follow |
| 1876 | Paul du Bois-Reymond | They don't. He built a **continuous** function whose series diverges at a point |
| 1913 | Nikolai Luzin | Perhaps the bad points never amount to much. He conjectured convergence **[[Glossary#Almost everywhere|almost everywhere]]** for every function whose square has a finite integral |
| 1923 | Andrey Kolmogorov | For a wider class of functions, the series can diverge almost everywhere. By 1926 he had one that diverges at *every* point. Luzin's guess started to look doomed |
| 1966 | **Lennart Carleson** | **Luzin was right** |
| 1968 | Richard Hunt | The same holds for a much larger family of functions (every *L*ᵖ with *p* > 1) |

Carleson's theorem is also as good as it gets. In 1966 Yitzhak Katznelson showed that for *any* set of total length zero, some continuous function has a Fourier series that diverges at every point of it.

## The change of mind

Antoni Zygmund, the great authority on the subject, was convinced there was a counterexample. Carleson set out to build one. By his own account he worked out how it should be done, and then saw "to my amazement" that it couldn't exist. The properties it needed contradicted one another. So he turned round and proved the theorem.

His moral: "The most important aspect in solving a mathematical problem is the conviction of what is the true result." He won the **Abel Prize** in 2006.

## Still being re-proved

The original proof is famously hard. Later ones are clearer but not short: Charles Fefferman (1973), then Michael Lacey and Christoph Thiele (2000).

- **Checked by computer (2025).** A public collaboration started turning a proof into Lean in June 2024 and finished in July 2025, with about 35,600 lines of code. Their paper (Sep 2026) has 14 authors, thanks 14 more contributors, and says AI was used only "in minor ways." What is checked is the theorem for continuous functions, plus a far more general version it follows from. Hunt's extension is stated in the code but not yet verified. See [[Proof Assistants and Lean]].
- **A much shorter route? (Dec 27, 2026)** A preprint by Anastasios Fragkos and Ben Krause claims a compact new proof of the key estimate, the one behind both Carleson's and Hunt's results. It largely avoids the machinery earlier proofs rely on. The authors credit ChatGPT with a role in developing one step. **Not peer reviewed.**

## Go deeper (checked 2027-01-01)

- [Carleson](https://mathshistory.st-andrews.ac.uk/Biographies/Carleson/), MacTutor biography, with his own account of the hunt. Free.
- [Carleson's theorem](https://en.wikipedia.org/wiki/Carleson%27s_theorem), Wikipedia: the history and the later extensions. Free.
- [The 2006 Abel Prize](https://plus.maths.org/abel-ipod), *Plus* magazine: a short, non-technical read. Free.
- [Formalizing Carleson's Theorem in Lean](https://arxiv.org/abs/2609.31334), Becker et al., arXiv preprint, Sep 2026. Section 1 is a readable history.
- [A real-variable proof of the weak-type Carleson theorem](https://arxiv.org/abs/2612.43917), Fragkos and Krause, arXiv preprint. For specialists.

## Next stop

- [[Riemann and the Integral]]: the integral was redefined in 1854 to study these same series
- [[Weierstrass Function]]: a sum of waves with a slope nowhere
- [[Ingrid Daubechies]]: what to use when endless waves are the wrong tool
- [[Erdos Similarity Conjecture|Erdős Similarity Conjecture]]: another question where "almost everywhere" does the heavy lifting
- [[Stories]]
