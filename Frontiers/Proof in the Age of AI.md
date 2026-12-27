---
type: topic
status: draft
updated: 2026-12-27
last_checked: 2026-12-27
tags: [ai, proof, lean, community, culture]
sources: [ahmath.org, agmai.org, numberphile.com, theconversation.com, sciencenews.org, universiteitleiden.nl, quantamagazine.org, scientificamerican.com, terrytao.wordpress.com, arxiv.org]
---

# Proof in the Age of AI

**Hook:** In November 2026, mathematics got a proof of its most famous problem that a computer has checked and no human yet understands. The fights that followed are less about the zeta function than about what a proof is *for*.

## Why now

Within a few weeks, AI-assisted claims landed on four problems of analysis: the [[Riemann Hypothesis]] (Nov 20), unforced blow-up for the [[Navier-Stokes Smoothness Problem|Navier-Stokes]] and Euler equations (Nov 20), the [[Local Smoothing Conjecture]] for waves (Oct 26), and, earlier, forced Navier-Stokes (Sep). Each came with a machine-checked **[[Glossary#Formal proof|formal proof]]** in Lean. That left the community arguing about five questions.

## The five arguments

**1. Checked, or understood?**
Daniel Litt said the Riemann proof is "exceedingly likely to be correct," and also that "No human understands it yet" (per *The Conversation*). For many mathematicians, a proof's job is to explain *why*, not only to certify *that*. [[Terence Tao]] described the Navier-Stokes paper as "technically human-readable," with "more work" needed for "a proper, professionally written proof." Philosophers Silvia De Toffoli and Eamon Duede go further: a proof has to be shareable and give insight, so the Riemann result is a "proof in name only" (*IAI News*, Dec 3).

**2. Does a Lean check settle it?**
Lean confirms the statement that was formalized. People still have to confirm it is the statement they meant. A preprint argued that OpenAI's Navier-Stokes formalization did not match its written proof (see [[Navier-Stokes Smoothness Problem]]). Melissa Lee (Monash) writes that mathematicians generally agree a formalization alone is not enough. More in [[Proof Assistants and Lean]].

**3. Who does the checking?**
Lee reports frustration at AI companies releasing unvetted manuscripts, which hands the checking work to everyone else (see the Oct 2026 mass release in [[AI as Research Collaborator]]). She contrasts Alpöge's announcement, which described his process and credited other mathematicians, as a possible model. In an essay posted in Oct 2026, analyst **Sergiu Klainerman** argues that mathematics is more than proving theorems, and proposes an academic AI consortium with "enforceable guarantees safeguarding unpublished ideas."

On Sep 11, two dozen Fields medalists, with more joining later, published *A Severe Misalignment of AI in Mathematics*. It calls the race to use open problems as a benchmark "detrimental to the science of mathematics."

**4. Who is responsible?**
The **Association for Human Mathematics** said no human can claim responsibility for the Riemann proof (per *Science News*). Founded in September 2026, it says it "protects mathematics as a human endeavor against the threat of artificial intelligence" and has over 1,200 members (its own count, checked Dec 9). Members pledge not to work with AI companies or publish AI-generated math; an optional caucus also forgoes AI in research entirely. Bryna Kra (Northwestern) took the opposite view of this case: it was not AI alone, since Alpöge, an experienced mathematician, worked back and forth with Claude.

**Who goes on the byline?** The **Leiden Declaration** (June 2026), written by 16 mathematicians and philosophers convened by Jim Portegies, treats AI as "a tool rather than an author": humans stay fully responsible and disclose which tools they used. The International Mathematical Union backs it. The AI labs split three ways, per *Quanta* (Nov 24): OpenAI's recent papers list "OpenAI" as author, Anthropic lists Claude, and Google DeepMind keeps human author lists. *Quanta* also reports that about half of new math papers now disclose AI use, which one researcher it quotes thinks is an undercount. [[Martin Hairer]]'s advice (Aug 2026): name the exact lemma or idea the AI supplied, because a blanket "AI was used" tells readers little.

**5. Does "human-made" become a label?**
On the day of the Riemann claim (Nov 20), AMS president Ravi Vakil posted a 940-page manuscript by Alessandro Masullo, claiming the generalized Riemann hypothesis, as "all human, with no AI." It is under "major revision," per Brian Conrad (*Scientific American*). Meanwhile, the [[Putnam Competition]] split its exam into four sessions, which university pages relay as a response to AI's "challenges" to competition security.

**December's flashpoint: code nobody could read.** [[Levent Alpoge|Levent Alpöge]] (Anthropic) announced 41 theorems on Dec 7, among them the abc conjecture, made with Claude and an unnamed colleague.
- **The release:** about 14.5 million lines of Lean reached Andrew Sutherland (MIT) on Dec 12, with names replaced by codes such as `w911996`. Sutherland found that all 41 statements check, and published versions with readable names.
- **The objections:** the Advisory Group on Mathematics and AI (AGMAI), nine mathematicians including Timothy Gowers, [[Martin Hairer]], and Edward Witten, said on Dec 15 that some of Anthropic's results were announced in ways that "do not meet the basic standards of scientific communication." It asked for the readable Lean source, plain-language proofs, and details of the models and resources used, and for any AI company to publish future results together with their proofs. On Dec 16 Álvaro Lozano-Robledo (Connecticut) posted an open letter calling the conduct "anti-scientific" and asking mathematicians to stop collaborating with Alpöge. It had 547 signatures by Dec 24 (per *The Decoder*). It says it is no defence of OpenAI either.
- **The reply:** Alpöge called the scrambled release "obviously a mistake" and wrote "I apologize massively." He said Claude's cryptography safeguards had made a clean version hard to produce, and stood by withholding one key idea over cryptography worries (per *Clash Report*, Dec 19). A colleague's shorter, readable rewrite followed on Dec 18. *Quanta* got no reply from Anthropic.
- **What isn't disputed:** none of this says a proof is wrong. The fight is over whether a proof no one can read counts as sharing it.

## Where calculus comes in

The autumn's flashpoints were questions in **analysis**, the rigorous side of calculus: where a complex function vanishes, whether a fluid's velocity can become infinite, how much a wave smooths out over time. December's spread into number theory. The 19th-century push to define limits exactly ([[Cauchy and Bolzano]], [[Weierstrass Function]]) was also an argument about when a proof counts. This is the latest round.

## Go deeper

- ["'The sacred object in mathematics': the Riemann hypothesis, AI and a proof no human can read"](https://theconversation.com/the-sacred-object-in-mathematics-the-riemann-hypothesis-ai-and-a-proof-no-human-can-read-297276), Melissa Lee, *The Conversation*, Nov 22, 2026. Free.
- ["Math's holy grail, the Riemann hypothesis, appears solved with AI's help"](https://www.sciencenews.org/article/riemann-hypothesis-solved-math-ai), *Science News*, Nov 23, 2026. A range of reactions.
- [Leiden Declaration warns AI is challenging the core values of mathematics](https://www.universiteitleiden.nl/en/news/2026/06/leiden-declaration-warns-ai-is-challenging-the-core-values-of-mathematics), Leiden University, Jun 2, 2026: the five threats and the recommendations, in brief
- [Transformation](https://www.quantamagazine.org/updates/transformation/), *Quanta*'s weekly AI-and-math column (authorship item, Nov 24, 2026)
- ["Unnatural maths"](https://www.lrb.co.uk/blog/2026/december/unnatural-maths), Ben Green (Oxford), *London Review of Books* blog, Dec 1, 2026. Suspects the Riemann proof is an "unnatural" one people will struggle to motivate, and worries that machine proofs are piling up faster than humans can understand them
- ["AI's Riemann 'proof' is a proof in name only"](https://iai.tv/articles/ais-riemann-proof-is-an-empty-triumph-auid-3749), Silvia De Toffoli (IUSS Pavia) and Eamon Duede (Purdue), *IAI News*, Dec 3, 2026
- [Writing mathematics in the age of AI](https://proofsandprompts.com/2026/08/07/writing-mathematics-in-the-age-of-ai/), Martin Hairer, Aug 7, 2026: practical advice on checking, crediting, and disclosing
- [Among a new set of huge AI-generated proofs, evidence of intentional obfuscation](https://www.quantamagazine.org/updates/transformation/among-a-new-set-of-huge-ai-generated-proofs-evidence-of-intentional-obfuscation/), *Quanta*, Dec 17, 2026
- [The open letter](https://mathandcobb.org/cosign/), Álvaro Lozano-Robledo, Dec 16, 2026; [*The Decoder*'s report](https://the-decoder.com/mathematicians-call-for-boycott-of-anthropic-researcher-over-millions-spent-on-supposedly-historic-proofs-they-dismiss-as-leanslop/), Dec 24; [Alpöge's reply](https://clashreport.com/world/articles/alpoge-apologizes-for-scrambled-ai-proofs-citing-claude-s-own-safeguards-lxlyx175ztc), *Clash Report*, Dec 19; [Sutherland's readable edition](https://github.com/AndrewVSutherland/alpoge-anon-claude)
- [AGMAI's statements](https://agmai.org/), including the Dec 15 one on transparency and its Sep 29 release guidelines (checked 2026-12-26)
- [What next for the Millennium Prizes?](https://www.numberphile.com/videos/what-next-for-the-millennium-prizes), *Numberphile*, Nov 30, 2026: a video interview with Martin Bridson, president of the Clay Mathematics Institute, which awards them. Free. (listing read; video not watched)
- [A Severe Misalignment of AI in Mathematics](https://actu.epfl.ch/news/a-severe-misalignment-of-ai-in-mathematics/), the Fields medalists' statement, via EPFL
- ["The Referee Was Right, and So Was Lean"](https://arxiv.org/abs/2611.38553), Hiroki Fukui, arXiv essay, Nov 2026 (not refereed; abstract read). Peer review from 1665 to Lean, by a forensic psychiatrist: once the formal statement is fixed, a checker can do the referee's job, and people are left with choosing the statement and understanding why it is true
- [Association for Human Mathematics](https://ahmath.org/): the group's own statement of aims and commitments
- [Tao's Nov 20 post](https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/) on the unforced fluid claims and the generalized Riemann hypothesis
- ["Will AI kill us all---or just make mathematicians obsolete?"](https://arxiv.org/abs/2610.29713), Sergiu Klainerman, arXiv essay (math.HO), Oct 2026

## Next stop

- [[Riemann Hypothesis]]: the claim at the center of it
- [[Proof Assistants and Lean]]: what the checker actually checks
- [[Sendov Conjecture]]: a 2026 AI proof that a human digested in a week, for contrast
- [[Is Pi Plus e a Fraction|Is π + e a Fraction?]]: the December claim closest to first-year calculus
- [[Cauchy and Bolzano]]: the last time calculus argued about what counts as a proof
- [[Frontiers]]
