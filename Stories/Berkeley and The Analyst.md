---
type: story
status: draft
updated: 2026-12-13
last_checked: 2026-12-13
tags: [history, foundations, infinitesimals, 18th-century, disputes]
sources: [en.wikipedia.org (The Analyst), maths.tcd.ie (Wilkins edition), mathshistory.st-andrews.ac.uk (Bayes and Robins biographies)]
---

# Berkeley and The Analyst

**Hook:** In 1734 a bishop wrote a pamphlet saying calculus gets the right answers by making two mistakes that cancel out. He was right about the logic, and it took mathematicians about a century to fix it properly.

## The charge

**George Berkeley** (1685-1753), Irish philosopher and bishop, published *The Analyst: A Discourse Addressed to an Infidel Mathematician* in 1734. The "infidel" is usually taken to be **Edmond Halley** (Wikipedia notes that some have suggested Newton).

His target was the core move of the new calculus. To find the slope of *x*², take a small increment *o*:

- ((*x* + *o*)² − *x*²) / *o* = 2*x* + *o*. Dividing by *o* only makes sense if *o* is **not zero**.
- Then drop the leftover *o* to get 2*x*. That only makes sense if *o* **is zero**.

You cannot have it both ways, Berkeley said. Newton's fluxions, the speeds of these vanishing increments, were neither finite nor zero: "May we not call them the **ghosts of departed quantities**?"

He did not deny the results. He argued they came out right "by virtue of a twofold mistake," errors that cancel, so you arrive "though not at science, yet truth." His larger point was religious: mathematicians who mocked faith were resting on foundations no clearer than theology's.

## The replies

- **Thomas Bayes**, of the later Bayes' theorem, answered anonymously in 1736 with *An Introduction to the Doctrine of Fluxions, and a Defence of the Mathematicians Against the Objections of the Author of The Analyst*. MacTutor says he conceded the first principles needed "more full and distinct explanation and proof," but objected to turning the dispute into a religious one.
- **Benjamin Robins**, *A Discourse Concerning the Nature and Certainty of Sir Isaac Newton's Method of Fluxions and of Prime and Ultimate Ratios* (1735), defended Newton **without infinitesimals**: a limit is a value a quantity can approach "within any degree of nearness whatever" but never reach. **James Jurin**, writing as *Philalethes Cantabrigiensis*, said Robins had misread Newton. Their quarrel ran about two years and over 700 pages; Florian Cajori later called it the most thorough discussion of limits in 18th-century England (MacTutor).
- **Colin Maclaurin**'s *Treatise of Fluxions* (1742) began as a reply. It tried to put Newton's calculus on the footing of Greek geometry (Wikipedia).

## How it was settled

Twice, in fact:

1. **Limits (1820s onward).** Robins had the idea in words in 1735; the working definitions came later. [[Cauchy and Bolzano|Cauchy]], then Riemann and Weierstrass, rebuilt the derivative as a limit: the increment is never zero and never "infinitely small," you just ask what value the ratio approaches. This is the version most textbooks teach.
2. **Infinitesimals, rescued (1960s).** Abraham Robinson's [[Nonstandard Analysis]] made the founders' infinitely small numbers rigorous after all.

Historian **Judith Grabiner**, quoted on Wikipedia, called Berkeley's criticisms "witty, unkind, and … essentially correct."

## Go deeper (checked 2026-12-12)

- [The Analyst](https://www.maths.tcd.ie/pub/HistMath/People/Berkeley/Analyst/), full text edited by David R. Wilkins (Trinity College Dublin), from the 1734 first editions, with an archive of replies from the controversy. Free.
- [The Analyst](https://en.wikipedia.org/wiki/The_Analyst), Wikipedia. Overview, the replies, and later assessments. Free.
- [Thomas Bayes](https://mathshistory.st-andrews.ac.uk/Biographies/Bayes/), MacTutor biography, including his fluxions pamphlet. Free.
- [Benjamin Robins](https://mathshistory.st-andrews.ac.uk/Biographies/Robins/), MacTutor biography: his limit-based defence and the Jurin quarrel (checked 2026-12-13). Free.

## Next stop

- [[Nonstandard Analysis]]: the 1960s answer that let infinitesimals back in
- [[Cauchy and Bolzano]]: the 1810s-20s answer with limits
- [[Emilie du Chatelet]]: learning Newton's methods in the same years, and recasting them in Leibniz's calculus
- [[Proof in the Age of AI]]: 2026's version of "does this argument actually hold?"
- [[Stories]]
