---
type: story
status: draft
updated: 2026-12-24
last_checked: 2026-12-24
tags: [history, attribution, limits, derivatives, 17th-century, textbooks]
sources: ["Bradley, Petrilli, Sandifer 2015 (translators' preface, publisher preview)", "Truesdell 1958 (Isis excerpt, Harvard course page)", mathshistory.st-andrews.ac.uk (De L'Hôpital), en.wikipedia.org (L'Hôpital's rule)]
---

# L'Hôpital and Bernoulli

**Hook:** The most famous shortcut in first-year calculus is named after the man who paid for it. In 1694 a French marquis offered a young Swiss mathematician 300 pounds a year for his discoveries, on condition that he tell nobody else.

## The deal

- **1691-92:** **Johann Bernoulli**, 24 and without a job, teaches the new calculus to **Guillaume de l'Hôpital**, a marquis of about 30, in Paris and then at his country estate.
- **March 17, 1694:** l'Hôpital writes with an offer, apparently after Bernoulli had asked to be paid: a retainer of 300 pounds (French *livres*), a few hours of work now and then, and "your discoveries," with the request "not to disclose any of them to others." Bernoulli's reply is lost, but he clearly said yes.
- **July 22, 1694:** Bernoulli hands over the rule for 0/0. He had teased l'Hôpital with a test case since 1693, and had ignored three requests for the method. L'Hôpital's own attempt was wrong.
- **1696:** l'Hôpital publishes ***Analyse des infiniment petits***, the first textbook on differential calculus. The rule is in it. The preface thanks the Bernoullis and Leibniz in general terms; the text never says whose rule it is. The last payment comes that June. Total paid: 800 *livres*.

## The rule

If *f* and *g* both go to 0 (or *g* goes to infinity) and the slopes have a limiting ratio (and *g*′ is not zero nearby), then

$$\lim \frac{f(x)}{g(x)} = \lim \frac{f'(x)}{g'(x)}$$

**Why it's believable:** up close, each curve looks like its tangent line ([[Glossary#Local linearity|local linearity]]). Two lines leaving the same zero have heights in the same ratio as their slopes.

**Two classic traps:**

- **The slopes may have no limit when the original does.** As *x* → ∞, (*x* + sin *x*)/*x* → 1, but the rule offers 1 + cos *x*, which never settles.
- **sin *x*/*x* is circular.** The rule needs the derivative of sine, and finding that derivative needs the limit of sin *x*/*x*.

## Try it: Bernoulli's own test case

This is the 0/0 that stumped l'Hôpital. What is the value at *x* = *a*?

$$y = \frac{\sqrt{2a^3x - x^4} - a\sqrt[3]{a^2x}}{a - \sqrt[4]{ax^3}}$$

<details><summary>Answer</summary>

At *x* = *a*, the top's derivative is −*a* − *a*/3 = −4*a*/3. The bottom's is −3/4. The ratio is **16*a*/9**. L'Hôpital had guessed 2*a*.
</details>

## Who wrote the book?

- **Bernoulli's complaint came late.** He congratulated l'Hôpital in 1697: the book was "a thousand times better than I could have done." After l'Hôpital died in 1704 he claimed nearly all of it. Few in France believed him.
- **The proof turned up in 1921.** Paul Schafheitlin found a manuscript copy of Bernoulli's lessons in Basel's university library and published the differential calculus part in 1922. It matched. L'Hôpital's letters, printed in 1955, exposed the contract.
- **How harsh to be?** Clifford Truesdell (1958) reduced l'Hôpital's part to "the exposition, not the content." The book's 2015 translators are kinder. They agree Bernoulli was "shortchanged," but note that l'Hôpital added a great deal, including clear general statements and graded examples, and call it a collaboration "between a brilliant researcher and a talented expositor."

## Go deeper (checked 2026-12-24)

- [The agreement of Bernoulli with de l'Hôpital](https://people.math.harvard.edu/~knill/teaching/math1a_2011/exhibits/bernoulli/index.html), Harvard course page reproducing part of Truesdell's 1958 *Isis* review, with the famous letter. Free.
- [*L'Hôpital's Analyse des infiniments petits*](https://link.springer.com/book/10.1007/978-3-319-17115-9), Bradley, Petrilli, and Sandifer (Birkhäuser, 2015). The book, Bernoulli's lessons, and selected letters in English. Commercial; the translators' preface is in a [free preview PDF](https://content.e-bookshelf.de/media/reading/L-3936421-4808b3c1f8.pdf).
- [Guillaume de l'Hôpital](https://mathshistory.st-andrews.ac.uk/Biographies/De_LHopital/), MacTutor biography. Free.
- [L'Hôpital's rule](https://en.wikipedia.org/wiki/L%27H%C3%B4pital%27s_rule), Wikipedia. Exact conditions, and what breaks without each one. Free.

## Next stop

- [[Brachistochrone]]: the challenge Bernoulli described to l'Hôpital in the same letter that acknowledged the last payment
- [[Newton vs Leibniz]]: the bigger credit fight, already brewing in the 1690s
- [[Fractional Calculus]]: l'Hôpital's good question to Leibniz, 1695
- [[Maria Gaetana Agnesi]]: another textbook author, stuck with a curve that wasn't hers
- [[Stories]]
