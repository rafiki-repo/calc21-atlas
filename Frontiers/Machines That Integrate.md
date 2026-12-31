---
type: topic
status: draft
updated: 2026-12-31
last_checked: 2026-12-30
tags: [ai, history, symbolic-integration, computer-algebra, neural-networks]
sources: [st.llnl.gov, csail.mit.edu, arxiv.org, en.wikipedia.org]
---

# Machines That Integrate

**Hook:** AI's first calculus exam was in 1961. A program written by a blind graduate student at MIT was given 86 integrals, 54 of them from MIT freshman finals. It got 84.

## Three ways to teach a machine

Differentiation is a recipe. Integration is a hunt, which is why early AI researchers wanted it. Sixty years of attempts fall into three styles.

**1. Guess like a student: SAINT (1961)**
James Slagle's doctoral program, **SAINT** (Symbolic Automatic INTegrator), written under Marvin Minsky, looked at an integral, tried every trick that matched its pattern, and then tried again on whatever was left. The result was a branching tree of attempts, much like a page of scratch work. It is often called one of the first "expert systems."

**2. Know what you're doing: SIN (1967) and Risch**
Joel Moses, also Minsky's student, thought SAINT searched too much. His program worked in three stages: easy cases first (about 80% of what people meet in practice, he guessed), then methods picked by pattern, then heavier theory. He named it **SIN**, a pun on SAINT.
- Slagle wrote back with a dozen integrals he was sure SIN could not do. Moses was crushed for days, then ran them. SIN solved each in under a second, in its *first* stage. (That is Moses' telling, in his memoir.)
- Moses then programmed a large part of **Robert Risch's** new method (the cases without roots of polynomials), which can also prove that *no* formula exists (see [[Integrals With No Formula]]). This work went into **Macsyma**, an early computer algebra system. Its descendants' methods sit behind today's [[Graphing and Computer Algebra Tools|integrate buttons]].

**3. Read 80 million examples: neural networks (2019)**
Guillaume Lample and François Charton (Facebook AI Research) treated integration as *translation*, from "function" to "antiderivative," with no calculus rules built in. Making practice problems was easy: write down a random answer and differentiate it. On 500 test integrals their network solved up to **99.6%**; Mathematica, with a 30-second limit, solved 84%.

## The fine print on 99.6%

Ernest Davis (NYU) reviewed the paper the same month. He called it impressive and the claim to outperform Mathematica "very much overstated":

- Every test problem was built **backwards from an answer**, so an answer always existed. For most integrals you might write down, none does.
- The network **always replies**, even when there is nothing to find. Mathematica can give up.
- Trained on one style of problem and tested on another, its first-try score fell to **18.9%** or less.
- It leaned on ordinary algebra software to make its examples and check its answers.

His verdict: like the worst possible student, who has "looked at 80 million examples and gotten a feeling of what integrands and their integrals look like."

## Why it still matters

**Integrals are hard to find and easy to check.** Differentiate the answer and compare. That lopsidedness made integration a natural early target for AI, and it is the same reason AI does well at hunting for counterexamples today (see [[AI as Research Collaborator]]). Chatbots stumble in a familiar way, too: changing a problem's constants can still sink them (see [[Calculus and AI#Where chatbots stumble]]).

## Sources (checked 2026-12-30)

- [The birth of Artificial Intelligence (AI) research](https://st.llnl.gov/news/look-back/birth-artificial-intelligence-ai-research), Lawrence Livermore National Laboratory (Slagle and SAINT; he later led Livermore's AI group)
- [*My Life*](https://www.csail.mit.edu/sites/default/files/2022-10/moses_memoirs.pdf), Joel Moses, memoir, free PDF (SAINT, SIN, and Risch chapters read)
- [Symbolic Mathematical Computation 1965-1975: The emergence of a discipline](https://arxiv.org/abs/2501.16457), arXiv, 2025
- [Deep Learning for Symbolic Mathematics](https://arxiv.org/abs/1912.01412), Lample and Charton, arXiv, Dec 2019
- [The Use of Deep Learning for Symbolic Integration](https://arxiv.org/abs/1912.05752), Ernest Davis, arXiv, Dec 2019

## Next stop

- [[Integrals With No Formula]]: the ones no machine will ever do
- [[Integral Tables]]: the big books these programs replaced
- [[Calculus and AI]]: how the newest machines are doing
- [[MIT Integration Bee]]: the humans, still at it, live on stage
- [[Graphing and Computer Algebra Tools]]: the free versions in your browser
- [[Frontiers]]
