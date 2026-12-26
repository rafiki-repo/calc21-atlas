---
type: open-problem
status: draft
updated: 2026-12-26
last_checked: 2026-12-25
tags: [e, pi, exponential, irrationality, transcendence, ai, lean]
sources: [quantamagazine.org (Dec 17 2026), scientificamerican.com (Dec 12 2026), math.mit.edu/~drew/schanuel, github.com/openai/math, uea.ac.uk, "en.wikipedia.org (Transcendental number, Schanuel's conjecture)"]
---

# Is π + e a Fraction?

**Hook:** The two most famous numbers in calculus are both irrational. Add them: 5.85987... Is *that* a fraction? Everyone was sure it isn't, and nobody could prove it. In December 2026 an AI company said it had.

**Status (as of 2026-12-25): claimed proof.** The Lean code has been checked by a mathematician outside the company. The written argument has not been peer reviewed.

## What was known

- ***e* is worse than irrational.** Charles Hermite proved in 1873 that it is **[[Glossary#Transcendental number|transcendental]]**: it solves no polynomial equation with whole-number coefficients. Ferdinand von Lindemann did the same for π in 1882.
- **Sums are another matter.** Two irrationals can cancel: √2 and 3 − √2 add up to 3. To rule that out for π and *e*, you need to know there is no hidden link between them.

**Try it:** show that π + *e* and π × *e* can't *both* be fractions. (Hint: multiply out (*x* − π)(*x* − *e*).)

> **Answer:** it equals *x*² − (π + *e*)*x* + π*e*. If both coefficients were fractions, π would solve a polynomial equation with whole-number coefficients (after clearing denominators), and Lindemann showed it doesn't. So at least one of the two is irrational. This argument can't say which.

## The big guess behind it

**Schanuel's conjecture** (Stephen Schanuel, 1960s) says, roughly, that the exponential function has no secret algebra. Jonathan Kirby (University of East Anglia), who works on it, puts it this way: the school rules for powers and logarithms "are the only rules you need" to prove that two such expressions are equal. So Euler's *e*^(iπ) + 1 = 0 would be essentially the only surprise relation between *e* and π, and **π + *e* and π × *e* would both be transcendental**.

## The December 2026 claim

- **Dec 12:** OpenAI posted 12 AI-generated manuscripts, one of them claiming Schanuel's conjecture, backed by about 1.4 million lines of Lean.
- **The check:** Andrew Sutherland (MIT) ran independent checks on nine of OpenAI's formal statements, finished Dec 19. All passed. One extra replay ran out of memory and gave no verdict; a different checker completed the same job. His page adds that whether the formal statements match the papers is "a separate question."
- **The reaction:** Hector Pasten (Pontifical Catholic University of Chile) told *Scientific American*, "We had no idea how to approach it; the proof by OpenAI is very short." Kirby said nobody in the area expected a proof "in our lifetimes," and added the condition "if the AI proof is correct."
- **The irony:** in January 2026 Igor Pak (UCLA) told *Quanta* he doubted AI could "make any dents there at all," naming problems like this one.

## Why it connects to calculus

*e* and π enter through calculus: *e*ˣ is the function that is its own derivative, and π turns up when you ask when *e*^(i*x*) comes back to 1.

## Go deeper (checked 2026-12-25)

- [*Quanta* on the December proofs](https://www.quantamagazine.org/updates/transformation/among-a-new-set-of-huge-ai-generated-proofs-evidence-of-intentional-obfuscation/), Dec 17, 2026. Free.
- [Sutherland's verification page](https://math.mit.edu/~drew/schanuel): what was run, and what it does not show. Technical.
- [AI maths breakthrough "most surprising yet"](https://www.uea.ac.uk/about/news/article/ai-maths-breakthrough-most-surprising-yet), UEA news: Kirby's plain-language account. Free.
- ["Math war erupts..."](https://www.scientificamerican.com/article/math-war-erupts-as-openai-undercuts-anthropic-proof-claims/), *Scientific American*, Dec 12, 2026.
- [OpenAI's release list](https://github.com/openai/math/blob/main/history.md) (company source).
- [Transcendental number](https://en.wikipedia.org/wiki/Transcendental_number) and [Schanuel's conjecture](https://en.wikipedia.org/wiki/Schanuel%27s_conjecture), Wikipedia. Free.

## Next stop

- [[Irrationality of Zeta Values]]: the same question for infinite sums, with one 2026 claim and one dispute
- [[Flint Hills Series]]: a sum that converges only if fractions can't imitate π too well
- [[Proof in the Age of AI]]: the argument these December releases set off
- [[Proof Assistants and Lean]]: what a Lean check does and doesn't tell you
- [[Open Problems]]
