---
type: person
status: draft
updated: 2026-12-03
last_checked: 2026-12-03
tags: [researcher, fluids, geophysics, machine-learning, pinn, blow-up]
sources: [profiles.stanford.edu, sustainability.stanford.edu, icyphysics.stanford.edu, eurekalert.org (Stanford release), science.org]
---

# Ching-Yao Lai

**Hook:** One research group, two very different targets: how Antarctic ice really flows, and whether the equations of fluids can break down. The common tool is a neural network that is graded on obeying a differential equation.

## Known for

- **Physics-informed neural networks, at full stretch.** Lai's group trains [[Physics-Informed Neural Networks]] that must fit the data *and* satisfy the governing [[Glossary#Partial differential equation (PDE)|PDEs]]. A 2024 *Journal of Computational Physics* paper with Yongji Wang on "multi-stage" training reports errors close to the limit of double-precision arithmetic, far below what PINNs usually reach.
- **Hunting blow-ups.** Since 2021, with [[Tristan Buckmaster]] and later [[Javier Gomez-Serrano|Javier Gómez-Serrano]], Lai has used these networks to search for **[[Glossary#Singularity|singularities]]** in fluid equations. A 2023 *Physical Review Letters* paper found a self-similar blow-up profile for the 3D axisymmetric Euler equations, and a Sep 2025 preprint with Google DeepMind reports new families of *unstable* singularities (preprint, not peer reviewed). These are numerical candidates, not proofs. See [[AI as Research Collaborator]].
- **Learning how ice flows.** In *Science* (Mar 2025), Wang, Lai, and colleagues fed satellite and airborne radar data from five Antarctic ice shelves (2007-2018) into a physics-informed network to infer the ice's "flow law." They report that in the stretched zone, about 95% of the area studied, ice behaves differently in different directions (it is *anisotropic*), unlike the standard modeling assumption. Lai, in Stanford's release: "We are trying to show that you can actually use AI to learn something new." What causes the anisotropy is not yet explained.
- **Also:** fluid-elastic interactions, such as meltwater cracking ice shelves (*Nature*, 2020).

## Career

B.S. in physics, National Taiwan University (2013); Ph.D. in mechanical and aerospace engineering, Princeton (2018); Lamont postdoctoral fellow at Columbia (2018-19). The group moved to Stanford in 2023, where Lai is an assistant professor of geophysics. Honors listed on the Stanford profile: a Google Research Scholar Award (2023), a Sloan Research Fellowship (2024), and an NSF CAREER award (2025-2030).

## Where to find their work

- [Stanford profile](https://profiles.stanford.edu/ching-yao-lai), with a publication list
- [Lab news](https://icyphysics.stanford.edu/news): papers and software, including DIFFICE-jax, an open-source ice-shelf solver
- [Stanford press release on the ice-flow paper](https://www.eurekalert.org/news-releases/1076438), Mar 13, 2025; paper: [doi:10.1126/science.adp3300](https://doi.org/10.1126/science.adp3300) (paywalled)

## Sources (checked 2026-12-03)

- Stanford profile and Doerr School page (education, appointments, honors)
- Lab news page (2023 move to Stanford, PRL paper, Sep 2025 preprint, *Science* paper)
- EurekAlert / Stanford release, Mar 2025 (ice-shelf findings and quotes)

## Next stop

- [[Physics-Informed Neural Networks]]: the method, and why it often fails
- [[Tristan Buckmaster]]: co-founder of the neural-network blow-up hunt
- [[Navier-Stokes Smoothness Problem]]: the prize problem behind the hunt
- [[People]]
