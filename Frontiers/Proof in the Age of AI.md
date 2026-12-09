---
type: topic
status: draft
updated: 2026-12-09
last_checked: 2026-12-09
tags: [ai, proof, lean, community, culture]
sources: [ahmath.org, theconversation.com, sciencenews.org, universiteitleiden.nl, quantamagazine.org, scientificamerican.com, terrytao.wordpress.com, arxiv.org]
---

# Proof in the Age of AI

**Hook:** In November 2026, mathematics got a proof of its most famous problem that a computer has checked and no human yet understands. The fights that followed are less about the zeta function than about what a proof is *for*.

## Why now

Within a few weeks, AI-assisted claims landed on four problems of analysis: the [[Riemann Hypothesis]] (Nov 20), unforced blow-up for the [[Navier-Stokes Smoothness Problem|Navier-Stokes]] and Euler equations (Nov 20), the [[Local Smoothing Conjecture]] for waves (Oct 26), and, earlier, forced Navier-Stokes (Sep). Each came with a machine-checked **[[Glossary#Formal proof|formal proof]]** in Lean. That left the community arguing about five questions.

## The five arguments

**1. Checked, or understood?**
Daniel Litt said the Riemann proof is "exceedingly likely to be correct," and also that "No human understands it yet" (per *The Conversation*). For many mathematicians, a proof's job is to explain *why*, not only to certify *that*. [[Terence Tao]] described the Navier-Stokes paper as "technically human-readable," with "more work" needed for "a proper, professionally written proof."

**2. Does a Lean check settle it?**
Lean confirms the statement that was formalized. People still have to confirm it is the statement they meant. A preprint argued that OpenAI's Navier-Stokes formalization did not match its written proof (see [[Navier-Stokes Smoothness Problem]]). Melissa Lee (Monash) writes that mathematicians generally agree a formalization alone is not enough. More in [[Proof Assistants and Lean]].

**3. Who does the checking?**
Lee reports frustration at AI companies releasing unvetted manuscripts, which hands the checking work to everyone else (see the Oct 2026 mass release in [[AI as Research Collaborator]]). She contrasts Alpöge's announcement, which described his process and credited other mathematicians, as a possible model. In an essay posted in Oct 2026, analyst **Sergiu Klainerman** argues that mathematics is more than proving theorems, and proposes an academic AI consortium with "enforceable guarantees safeguarding unpublished ideas."

**4. Who is responsible?**
The **Association for Human Mathematics** said no human can claim responsibility for the Riemann proof (per *Science News*). Founded in September 2026, it says it "protects mathematics as a human endeavor against the threat of artificial intelligence" and has over 1,200 members (its own count, checked Dec 9). Members pledge not to work with AI companies or publish AI-generated math; an optional caucus also forgoes AI in research entirely. Bryna Kra (Northwestern) took the opposite view of this case: it was not AI alone, since Alpöge, an experienced mathematician, worked back and forth with Claude.

**Who goes on the byline?** The **Leiden Declaration** (June 2026), written by 16 mathematicians and philosophers convened by Jim Portegies, treats AI as "a tool rather than an author": humans stay fully responsible and disclose which tools they used. The International Mathematical Union backs it. The AI labs split three ways, per *Quanta* (Nov 24): OpenAI's recent papers list "OpenAI" as author, Anthropic lists Claude, and Google DeepMind keeps human author lists. *Quanta* also reports that about half of new math papers now disclose AI use, which one researcher it quotes thinks is an undercount.

**5. Does "human-made" become a label?**
The same day, AMS president Ravi Vakil posted a 940-page manuscript by Alessandro Masullo, claiming the generalized Riemann hypothesis, as "all human, with no AI." It is under "major revision," per Brian Conrad (*Scientific American*). Meanwhile, the [[Putnam Competition]] split its exam into four sessions, which university pages relay as a response to AI's "challenges" to competition security.

## Where calculus comes in

Every flashpoint so far is a question in **analysis**, the rigorous side of calculus: where a complex function vanishes, whether a fluid's velocity can become infinite, how much a wave smooths out over time. The 19th-century push to define limits exactly ([[Cauchy and Bolzano]], [[Weierstrass Function]]) was also an argument about when a proof counts. This is the latest round.

## Go deeper

- ["'The sacred object in mathematics': the Riemann hypothesis, AI and a proof no human can read"](https://theconversation.com/the-sacred-object-in-mathematics-the-riemann-hypothesis-ai-and-a-proof-no-human-can-read-297276), Melissa Lee, *The Conversation*, Nov 22, 2026. Free.
- ["Math's holy grail, the Riemann hypothesis, appears solved with AI's help"](https://www.sciencenews.org/article/riemann-hypothesis-solved-math-ai), *Science News*, Nov 23, 2026. A range of reactions.
- [Leiden Declaration warns AI is challenging the core values of mathematics](https://www.universiteitleiden.nl/en/news/2026/06/leiden-declaration-warns-ai-is-challenging-the-core-values-of-mathematics), Leiden University, Jun 2, 2026: the five threats and the recommendations, in brief
- [Transformation](https://www.quantamagazine.org/updates/transformation/), *Quanta*'s weekly AI-and-math column (authorship item, Nov 24, 2026)
- ["Unnatural maths"](https://www.lrb.co.uk/blog/2026/december/unnatural-maths), Ben Green (Oxford), *London Review of Books* blog, Dec 1, 2026. Suspects the Riemann proof is an "unnatural" one people will struggle to motivate, and worries that machine proofs are piling up faster than humans can understand them
- [Association for Human Mathematics](https://ahmath.org/): the group's own statement of aims and commitments
- [Tao's Nov 20 post](https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/) on the unforced fluid claims and the generalized Riemann hypothesis
- ["Will AI kill us all---or just make mathematicians obsolete?"](https://arxiv.org/abs/2610.29713), Sergiu Klainerman, arXiv essay (math.HO), Oct 2026

## Next stop

- [[Riemann Hypothesis]]: the claim at the center of it
- [[Proof Assistants and Lean]]: what the checker actually checks
- [[Sendov Conjecture]]: a 2026 AI proof that a human digested in a week, for contrast
- [[Cauchy and Bolzano]]: the last time calculus argued about what counts as a proof
- [[Frontiers]]
