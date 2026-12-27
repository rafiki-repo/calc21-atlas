---
type: application
status: draft
updated: 2026-12-27
last_checked: 2026-12-22
tags: [medicine, imaging, integrals, inverse-problems, fourier-analysis]
sources: [arXiv 2312.02393 (Beckmann lecture notes), whitman.edu (Bolles senior project), en.wikipedia.org (History of computed tomography, Radon transform, Allan MacLeod Cormack)]
---

# CT Scans

**Hook:** A CT scanner never photographs a slice of you. It measures thousands of **integrals**, one per X-ray beam, and calculus works backwards to the picture. The formula for doing that was published in 1917, more than half a century before the first patient was scanned.

## One beam, one integral

An X-ray fades as it passes through tissue. In a uniform material the fading is [[Glossary#Exponential decay|exponential decay]]. In a body the fade rate *f*(*x*, *y*) changes from point to point, so the rates add up along the beam:

$$I_{out} = I_{in}\,e^{-\int_{\text{beam}} f} \quad\Longrightarrow\quad \int_{\text{beam}} f = \ln\frac{I_{in}}{I_{out}}$$

Compare the X-ray going in with the X-ray coming out, take a logarithm, and you have the total of *f* along one line. Bone has a high *f*, soft tissue a lower one, air almost none.

## From integrals back to a picture

Collect those totals for every line, at every angle, and you have the **[[Glossary#Radon transform|Radon transform]]** of the slice. The question is whether you can undo it. Johann Radon proved in 1917 that you can, and gave a formula.

- **The obvious idea blurs.** Smear each measurement back along its own line and add up all the smears (*back projection*). You get a recognizable but foggy image.
- **The fix is a filter.** Sharpen each set of measurements first, by boosting its fine detail (its high frequencies), and then smear. This **filtered back projection** recovers the slice exactly, on paper.
- **The catch is noise.** Boosting fine detail boosts measurement error too. Small errors in the data can become large errors in the image, which mathematicians call an *ill-posed* problem. Real scanners use gentler filters or step-by-step (iterative) methods.

## Try it

A "body" is a 2 × 2 grid of numbers. The rows add to 5 and 5; the columns add to 4 and 6. What are the four numbers?

<details><summary>Answer</summary>

You can't tell: 3, 2 / 1, 4 works, and so does 2, 3 / 2, 3. Two viewing angles are not enough. Add one more beam, along the diagonal from top left to bottom right, reading 7, and only **3, 2 / 1, 4** survives. That is why the scanner goes round you.
</details>

## Who worked it out

- **1917:** Johann Radon, an Austrian mathematician, solves the problem with no practical use in mind.
- **1956-64:** Allan Cormack, a physicist, starts on the theory while working in Cape Town, and publishes it in two papers (1963 and 1964). They draw little interest.
- **1967-71:** Godfrey Hounsfield, an engineer at EMI in England, independently builds a working scanner. On **October 1, 1971**, a woman with a suspected brain tumour is scanned at Atkinson Morley Hospital in London.
- **1979:** Cormack and Hounsfield share the Nobel Prize in Physiology or Medicine.

## Go deeper (checked 2026-12-22)

- [Mathematics of Medical Imaging: Inverting the Radon Transform](https://www.whitman.edu/Documents/Academics/Mathematics/SeniorProject_KaileyBolles.pdf), Kailey Bolles (Whitman College senior project, PDF). The undergraduate-level route, with pictures of the blurry and sharp versions. Free.
- [Computer Tomography](https://arxiv.org/abs/2312.02393), Matthias Beckmann (lecture notes, arXiv, 2023). The full theory, including why noise is a problem. Advanced. Free.
- [History of computed tomography](https://en.wikipedia.org/wiki/History_of_computed_tomography) and [Radon transform](https://en.wikipedia.org/wiki/Radon_transform), Wikipedia.

## Next stop

- [[Planimeter]]: a hand tool that finds the inside by tracing the edge
- [[Archimedes Palimpsest]]: slices again, 2,200 years earlier, to find a volume
- [[Pharmacokinetics]]: the same exponential decay, in time instead of along a beam
- [[Glossary#Fourier analysis|Fourier analysis]]: the tool behind the filter
- [[Kakeya Conjecture]]: a pure-math question about lines pointing every way
- [[Ingrid Daubechies]]: wavelets, another way to store and rebuild a picture
- [[Applications]]
