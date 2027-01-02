---
type: map
status: draft
updated: 2027-01-02
last_checked: 2027-01-01
tags: [research, prizes, analysis, pde]
sources: [github.com/anthropics/formal-math, chinadailyhk.com, euromathsoc.org, annals.math.princeton.edu, terrytao.wordpress.com, simonsfoundation.org, arxiv.org, plus.maths.org, scientificamerican.com, ias.edu, claymath.org, kingfaisalprize.org, quantamagazine.org, leanprover-community.github.io, breakthroughprize.org, math.princeton.edu, mathematics.stanford.edu]
---

# Research Watch

**Hook:** What research mathematicians in analysis, calculus' grown-up form, have been proving lately, and which prizes noticed. A running map, not a news feed.

Status labels: **published** (refereed journal), **preprint** (arXiv, not yet refereed), **claimed** (announced, still under scrutiny).

## Recent results

| Result | Who | Status | Atlas note |
|---|---|---|---|
| A short new proof of the key estimate behind Carleson's theorem (Fourier series converge almost everywhere) | Anastasios Fragkos, Ben Krause | Preprint (Dec 27, 2026); the authors credit ChatGPT with help on one step | [[Do Fourier Series Converge]] |
| Erdős similarity conjecture for Cantor sets and other perfect sets; geometric sequences such as 1/2, 1/4, 1/8, ... | Alexia Yavicoli (perfect sets); OpenAI (geometric), explained by Alex Iosevich and Yavicoli | Preprint (Dec 27, 2026); claimed (Oct 6, 2026). Neither is peer reviewed; the general conjecture is open | [[Erdos Similarity Conjecture\|Erdős Similarity Conjecture]] |
| Schanuel's conjecture (so π + *e* and π*e* are transcendental) | OpenAI | Claimed (Dec 12, 2026); Lean statements independently checked by Andrew Sutherland (MIT). Not peer reviewed | [[Is Pi Plus e a Fraction\|Is π + e a Fraction?]] |
| Planar systems with cubic formulas can have at least 25 limit cycles (record was 13) | Hebai Chen, Hongjin He, Man Jia | Preprint (Dec 10, 2026) | [[Hilbert Sixteenth Problem]] |
| Invariant subspace problem on Hilbert space: **no**, some operator on ℓ² leaves no closed subspace alone | Claude (Anthropic); explained by [[Terence Tao]] | Claimed (Dec 2, 2026) with a five-page paper and a Lean proof; Tao's 35-page explanation and three follow-up preprints by other mathematicians within two weeks. Not peer reviewed | [[Invariant Subspace Problem]] |
| Yang-Mills quantum field in 3D space plus time: the short-distance half of a construction (the Millennium Problem's mass gap untouched) | OpenAI (Oct 26); Ethan Sussman and [[Levent Alpoge\|Levent Alpöge]], with Claude (Nov 9) | Claimed, two independent Lean-checked constructions; *Quanta* (Dec 9) reports experts calling the short-distance step substantial and the long-distance step incomplete | (no note yet) |
| The Riemann hypothesis | [[Levent Alpoge\|Levent Alpöge]], with Claude | Claimed (Nov 20, 2026). A 17-million-line Lean proof, certified by the Lean FRO and Mathlib Initiative on Nov 21, since cut to about 300,000 lines by an Anthropic colleague; Clay (Dec 23) is waiting for "rigorous human understanding"; not yet understood or peer reviewed by humans | [[Riemann Hypothesis]] |
| Quasi-Riemann hypothesis (all zeta zeros have real part between 1/12 and 11/12) | OpenAI | Claimed (Oct 2026); experts quoted by *Quanta* largely think it is correct; the 1/12 version is not formally verified | [[Riemann Hypothesis]] |
| At least 67.2% of zeta zeros lie on the critical line (was 41.6%) | Anthropic Claude model | Company research post and Lean formalization (Aug 2026); not peer reviewed | [[Riemann Hypothesis]] |
| For each degree, one finite bound on limit cycles of planar polynomial systems (part of Hilbert's 16th problem) | OpenAI | Claimed (released Oct 6, 2026); the general theorem is not Lean-checked. One December preprint calls it unverified, another author says he checked it and relies on it. Not peer reviewed | [[Hilbert Sixteenth Problem]] |
| The irrationality measure of π is 2 (so the Flint Hills series converges) | OpenAI | Claimed (released Oct 6, 2026); the π statement is Lean-checked, the series is not. Not peer reviewed | [[Flint Hills Series]] |
| Local smoothing conjecture in every dimension (would imply Kakeya and restriction in every dimension) | OpenAI | Claimed (Oct 26, 2026), Lean-checked in an "ε-loss" form; no named outside review; not peer reviewed | [[Local Smoothing Conjecture]] |
| Forced 3D Navier-Stokes blow-up | OpenAI (AI agents), building on [[Cordoba and Martinez-Zoroa\|Córdoba and Martínez-Zoroa]] | Claimed (Sep 2026), Lean-checked, human review ongoing. An Oct 2026 preprint disputes that the Lean and written proofs match. Clay lists the problem as "active" | [[Navier-Stokes Smoothness Problem]] |
| Unforced 3D Navier-Stokes blow-up (and unforced Euler) | [[Levent Alpoge\|Levent Alpöge]] and [[Tristan Buckmaster]] (Euler also with Matei Coiculescu), with heavy AI use | Claimed (Nov 20, 2026): paper plus Lean files; Tao says a professionally written proof still needs work. Not peer reviewed | [[Navier-Stokes Smoothness Problem]] |
| Jacobian conjecture false in dimension 3 and up | [[Levent Alpoge\|Levent Alpöge]], with AI | Counterexample (Jul 2026), independently checked and formally verified. 2D still open | [[Jacobian Conjecture]] |
| Sendov's conjecture (and the sharper Phelps-Rodriguez conjecture), all degrees | Lech Mazur, with an AI tool; simplified by [[Terence Tao]] | Claimed (Aug 2026), Lean-checked; Tao's shorter version posted Aug 12. Not peer reviewed | [[Sendov Conjecture]] |
| Smale's mean value conjecture (*K* = 1) is false; the sharp constant is Smale's own 4 | GPT-6 Astra (OpenAI pre-release model, autonomous run in an Epoch AI test); Jatar and Ng; Adamczewski and Colbrook; Dave Goel, with AI models | Counterexample Lean-checked (Sep 2026); explicit degree-29,984 example and the "equals 4" claim are preprints (Oct-Dec 2026). Not peer reviewed | [[Smale Mean Value Problem]] |
| ζ(5) is irrational | Aabir Fauzan | Preprint on Zenodo (Sep 2026), formally verified in Lean (assuming the prime number theorem) and Isabelle; already used by follow-up preprints | [[Irrationality of Zeta Values]] |
| Gerver's sofa is optimal (moving sofa problem) | Jineon Baek | Preprint (Nov 2024), reported under review at *Annals of Mathematics* | [[Moving Sofa Problem]] |
| Every closed loop of finite length contains a rectangle of every shape, squares included | Tomohiro Asano, Yuichi Ike | Preprint (Dec 2024; error fixed in the Dec 10, 2026 version) | [[Inscribed Square Problem]] |
| Kakeya conjecture in 3D | Hong Wang, Joshua Zahl | Preprint (Feb 2025), named in a 2026 Fields Medal citation | [[Kakeya Conjecture]] |
| Fractal uncertainty principle in all dimensions (waves cannot be fractal in both position and frequency) | [[Alex Cohen]] | Published, *Annals of Mathematics* 202 (2025); posted 2023 as an MIT grad student. Extends Bourgain and Dyatlov's 1D result (2016); used in quantum chaos | [[Semyon Dyatlov]] |
| Schauder regularity for nonuniformly elliptic equations (smoothness of steady states in mixed materials) | [[Cristiana De Filippis]], Giuseppe Mingione | Main paper posted 2022 (arXiv 2201.07369); the sharp threshold published in *Duke Math. J.* 174 (2025). Settles a gap Mingione raised in 2000 | (no note yet) |
| Inside a spinning black hole, spacetime stays continuous up to the inner ("Cauchy") horizon, so the strongest form of Penrose's strong cosmic censorship fails | Mihalis Dafermos, Jonathan Luk | Published, *Annals of Mathematics* 202 (2025), about 320 pages; posted 2017 (arXiv 1710.01722). The full conclusion assumes the outside of the black hole is stable, as widely expected. A weaker form of the conjecture may survive. Cited for the 2026 Bôcher Prize | [[Strong Cosmic Censorship]] |
| Furstenberg set conjecture in the plane | Kevin Ren, Hong Wang | Preprint (Aug 2023, revised Jan 2025); part of a 2026 Clay Research Award | [[Kakeya Conjecture]] |
| Fluid equations derived from particles via Boltzmann | Yu Deng, Zaher Hani, Xiao Ma | Preprint (Mar 2025), claimed | [[Hilbert Sixth Problem]] |
| AI-found unstable blow-ups in related fluid equations | Google DeepMind-led team | Preprint (Sep 2025) | [[AI as Research Collaborator]] |

## Prizes to watch

- **Fields Medal** (every 4 years, at the ICM). **2026, Philadelphia:** [[Hong Wang]] (harmonic analysis) and [[Yu Deng]] (PDEs), plus John Pardon (symplectic geometry) and Jacob Tsimerman (number theory and algebraic geometry). The same ceremony gave the **Leelavati Prize** for outreach to Hannah Fry.
- **Breakthrough Prize in Mathematics** (announced Apr 18, 2026): [[Frank Merle]], "for breakthroughs in nonlinear evolution equations, with regards to their stability, singularity formation, or resolution into solitons." Among the **New Horizons** prizes for early-career mathematicians, [[Hong Wang]] was cited for harmonic analysis, including the local smoothing, Furstenberg, and Kakeya conjectures. A **Maryam Mirzakhani New Frontiers Prize** went to Anna Skorobogatova (a Clay Research Fellow) for geometric measure theory.
- **Bôcher Memorial Prize** (AMS, every 3 years, for analysis papers from the past six years). **2026:** Mihalis Dafermos (Princeton) and Jonathan Luk (Stanford), for the black-hole result above, and [[Semyon Dyatlov]] (MIT), for linking how geodesics (straightest paths) behave on a curved surface to how waves behave there. His cited papers include Dyatlov and Zahl's 2016 fractal uncertainty principle, which [[Alex Cohen]]'s result above extends. The 2023 round went to blow-up results, among them [[Frank Merle]]'s.
- **Clay Research Awards** (announced Apr 14, 2026): Tuomas Orponen, Pablo Shmerkin, [[Hong Wang]], and Joshua Zahl, for harmonic-analysis work that proved the Furstenberg set conjecture in the plane and the Kakeya conjecture in 3D; and [[Yu Deng]] and Zaher Hani, for deriving the Boltzmann equation from hard spheres. (A third award, in topology, went to Burklund, Hahn, Levy, and Schlank.)
- **Shaw Prize in Mathematical Sciences** (yearly; announced May 27, 2026): [[Camillo De Lellis]] (Institute for Advanced Study), for work on singularities in geometric measure theory and fluid dynamics, shared equally with Emmanuel Candès (Stanford), for information theory, signal processing, and statistics ([EMS news](https://euromathsoc.org/news/shaw-prize-in-mathematical-sciences-2026-awarded-to-emmanuel-candes-and-camillo-de-lellis-210)).
- **King Faisal Prize in Science, Mathematics** (Jan 2026): [[Carlos Kenig]], "for his contributions to the theory of nonlinear partial differential equations."
- **EMS Prizes** (every 4 years, at the European Congress of Mathematics, for young researchers): the 2024 round (Seville) included analysts [[Cristiana De Filippis]] (elliptic regularity), Maria Colombo (fluid dynamics, optimal transport, kinetic theory), and Jacek Jendrej (soliton resolution for wave maps).
- **Joseph L. Doob Prize** (AMS, for a single recent research book). **2026:** [[Semyon Dyatlov]] and Maciej Zworski, for *Mathematical Theory of Scattering Resonances* (AMS, 2019), [free as a PDF](https://math.mit.edu/~dyatlov/res/res_final.pdf) on Dyatlov's site.
- **Salem Prize** (yearly, IAS): for young researchers in analysis. The 2026 cycle took nominations until September 1, 2026; the IAS prize page, as quoted in web search results on 2026-12-22 and again on 2027-01-02, lists "No prize awarded" for 2026. (The page itself would not open for us, and we found no reason given.) The 2025 winners were Vesselin Dimitrov and [[Hong Wang]].
- **Pan Prize** (new in 2026, honoring the Chinese number theorist Pan Chengdong): first awarded to Peter Sarnak (Princeton), whose work on zeta functions and automorphic forms sits where analysis meets number theory, at a ceremony in Jinan on Nov 25, 2026 (Xinhua via *China Daily*).
- **World Laureates Foundation Prize** in computer science or mathematics. **2026:** [[Ingrid Daubechies]] (Duke), for applied harmonic analysis, wavelets, and image compression ([announced Sep 10](https://news.cgtn.com/news/2026-09-12/China-unveils-winners-of-prize-for-global-scientists-1QnnvJQbSg0/p.html)). She also received the 2026 Erwin Schrödinger Institute Medal.
- **Abel Prize** (yearly): 2026 went to Gerd Faltings for arithmetic geometry, outside calculus' orbit.

## Further reading

- [Graduate Student Proves a Quantum Uncertainty Principle for Fractals](https://www.quantamagazine.org/graduate-student-proves-the-fractal-uncertainty-principle-20260812/), *Quanta*, Aug 12, 2026 (Cohen); paper: [Annals of Mathematics](https://annals.math.princeton.edu/2025/202-1/p04), [arXiv 2305.05022](https://arxiv.org/abs/2305.05022)
- [Long-Sought Proof Tames Some of Math's Unruliest Equations](https://www.quantamagazine.org/long-sought-proof-tames-some-of-maths-unruliest-equations-20260206/), *Quanta*, Feb 6, 2026 (De Filippis and Mingione); papers: [arXiv 2201.07369](https://arxiv.org/abs/2201.07369), [arXiv 2401.07160](https://arxiv.org/abs/2401.07160)

- [Dafermos and Luk receive 2026 AMS Bôcher Memorial Prize](https://www.math.princeton.edu/news/dafermos-and-luk-receive-2026-ams-bocher-memorial-prize), Princeton Mathematics; paper: [arXiv 1710.01722](https://arxiv.org/abs/1710.01722); background: [Wikipedia: cosmic censorship hypothesis](https://en.wikipedia.org/wiki/Cosmic_censorship_hypothesis)
- [The AI Avalanche Continues to Sweep Over Math](https://www.quantamagazine.org/the-ai-avalanche-continues-to-sweep-over-math-20261211/), *Quanta*, Dec 11, 2026, and [AI Comes for Quantum Field Theory, Partially Solving Yang-Mills Millennium Problem](https://www.quantamagazine.org/ai-comes-for-quantum-field-theory-partially-solving-yang-mills-millennium-problem-20261209/), *Quanta*, Dec 9, 2026
- [Peter Sarnak receives inaugural Pan Prize](https://www.chinadailyhk.com/article/643270), *China Daily* (Xinhua), Nov 26, 2026
- [Breakthrough Prize announces 2026 laureates](https://breakthroughprize.org/News/98) (Apr 18, 2026)

## Where to watch

- [arXiv math.CA](https://arxiv.org/list/math.CA/recent) (classical analysis and ODEs) and [math.AP](https://arxiv.org/list/math.AP/recent) (analysis of PDEs): where new results appear first, unrefereed
- [*Plus* magazine](https://plus.maths.org/), for readable interviews around major prizes

## Next stop

- [[Open Problems]]: what is still unsolved
- [[Calculus and AI]]: the other big research story
- [[Riemann Hypothesis]]: 2026's biggest claim
- [[Invariant Subspace Problem]]: December's analysis headline
- [[Terence Tao]]
- [[Frank Merle]]: 2026 Breakthrough Prize, for blow-ups and solitons
- [[Frontiers]]
