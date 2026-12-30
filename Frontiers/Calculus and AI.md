---
type: topic
status: draft
updated: 2026-12-30
last_checked: 2026-12-30
tags: [ai, proof-assistants, lean, education]
sources: [proceedings.mlr.press, theregister.com, arxiv.org, teorth.github.io, math-inc.github.io, deepmind.google, techcrunch.com]
---

# Calculus and AI

**Hook:** A chatbot can now help with research-level analysis and still slip up on the arithmetic in a word problem. Both are true at once, and this note maps out how.

## Three fronts

| Front | What is happening | Where to go |
|---|---|---|
| **AI as solver and tutor** | Chatbots answer homework, explain steps, and grade solutions. Their accuracy is uneven. | [[#Where chatbots stumble]] below |
| **AI plus proof checkers** | AI writes proofs in **Lean**, a language in which a computer checks every logical step. | [[Proof Assistants and Lean]] |
| **AI in research** | AI systems search for examples, bounds, and blow-up solutions that mathematicians then study. | [[AI as Research Collaborator]] |

## Where chatbots stumble

The evidence is still thin and mostly from preprints or vendors, but some consistent patterns show up:

- **Arithmetic is still the weak link.** In the second round of the **ORCA benchmark** (500 practical math questions, run by researchers linked to Omni Calculator, a company with a stake in calculators; reported by *The Register*, Feb 2026), the best model scored about 73%. **Calculation errors** were the most common type of mistake (about 40%).
- **Answers wobble.** The same benchmark found that models often gave a *different* answer when asked the same question again. This happened mostly when the answer was wrong.
- **Small slips are more common than misunderstandings.** A 2025 arXiv preprint by Zhang and Graf (arithmetic, algebra, and number theory; GPT-4o, o1, DeepSeek models) found **procedural slips** were the most common error. Conceptual errors were rarer. Pairing two AI agents to check each other helped substantially.
- **Research problems: increasingly.** In the refereed **First Proof** test, AI systems passed 7 of 10 unpublished research problems between them in June 2026; in October's third batch the best system got 9 of 10, though referees still marked down citations and exposition. Details in [[AI as Research Collaborator]].
- **Competitions are a different story.** On the 2025 [[Putnam Competition]], official graders scored the best AI entrant at 103/120, above the human Fellow cutoff (according to the evaluators, MathArena). Contest proofs and everyday word problems test different things.
- **Hard integrals are still hard.** **IntegralBench** (arXiv preprint, Jul 2025) set nine models 317 graduate-level definite integrals from a textbook and integral competitions. The best, Qwen3-235B, got about **50%** numerically right (56% in exact form), with three tries per problem. Models have moved on since, so this is a baseline, not a verdict.
- **Change the numbers, lose the answer.** **ASyMOB** (Shalyt, Elimelech, Kaminer, Technion; ICML 2026) takes about 100 seed problems in integration, limits, differential equations, and series and makes 35,368 variants by swapping in new constants and symbols that leave the math just as hard. Averaged over the models tested (2025 releases such as o4-mini and Gemini 2.5), success fell from **74.6%** on the originals to **46.8%** on the variants. Limits were easiest, integrals hardest. The authors read the drop as a sign of pattern memorization; the strongest models held up much better, and letting models run code helped the weaker ones. One integral was solved only when a model simplified it first and then handed it to a computer algebra system.
- **As a tutor, not a solver.** Randomized trials of AI tutors exist for school math and physics, but not yet for college calculus. Results are mixed: big practice gains, small or no test gains. See [[AI Tutors in Math Class]].
- **As a grader.** On handwritten calculus, AI scores usually land close to a human's, but not close enough for high-stakes exams without a person checking, one of three studies concludes. See [[AI Graders in Calculus]].

**A useful distinction:** a fluent explanation is not the same as a checked one. That gap is why proof assistants (next row) attract so much interest. A first small step for everyday calculus: an Oct 2026 preprint describes a Lean tool that returns a derivative together with a machine-checked proof that it is right (see [[Proof Assistants and Lean]]).

## Next stop

- [[Proof Assistants and Lean]]: how a computer can *check* a calculus proof
- [[AI as Research Collaborator]]: AlphaEvolve, a fallen conjecture, the contested Navier-Stokes claim, and the Riemann hypothesis claim
- [[Terence Tao]]: a central figure in both analysis and AI-assisted math
- [[AI Tutors in Math Class]]: what randomized trials say about chatbot tutors
- [[Machines That Integrate]]: AI's first calculus exam, in 1961
- [[Backpropagation and the Chain Rule]]: the calculus inside the machines
- [[Where Calculus Questions Went]]: calculus questions on Math Stack Exchange fell from about 1,500 a month to 41

## Sources (checked 2026-11-13)

- [ASyMOB: Algebraic Symbolic Mathematical Operations Benchmark](https://proceedings.mlr.press/v306/shalyt26a.html), Shalyt, Elimelech, Kaminer, *Proceedings of ICML 2026*, PMLR 306 (arXiv 2505.23851; code and data on [GitHub](https://github.com/RamanujanMachine/ASyMOB)) (checked 2026-12-18)
- [AI models suck slightly less at math than they did last year](https://www.theregister.com/2026/02/26/ai_models_get_better_at/), *The Register*, Feb 2026 (ORCA benchmark round 2; vendor-affiliated, pre-publication)
- [IntegralBench: Benchmarking LLMs with Definite Integral Problems](https://arxiv.org/abs/2507.21130), Tang et al., arXiv preprint, Jul 2025 (checked 2026-11-24)
- [Mathematical Computation and Reasoning Errors by Large Language Models](https://arxiv.org/abs/2508.09932), Zhang & Graf, arXiv preprint, Aug 2025
