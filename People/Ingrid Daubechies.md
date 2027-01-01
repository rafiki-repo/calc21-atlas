---
type: person
status: draft
updated: 2027-01-01
last_checked: 2026-12-27
tags: [researcher, wavelets, harmonic-analysis, signal-processing, art-conservation]
sources: [mathshistory.st-andrews.ac.uk, simonsfoundation.org, math.duke.edu, news.cgtn.com, yicaiglobal.com, nsf.gov, en.wikipedia.org]
---

# Ingrid Daubechies

**Hook:** A sine wave goes on forever. A photograph has edges. Daubechies built little waves that start, wiggle, and stop, and they ended up compressing cinema films, storing FBI fingerprints, and helping to repair a 14th-century altarpiece.

## Known for

- **Wavelets with an off switch.** [[Glossary#Fourier analysis|Fourier analysis]] builds signals out of endless sines and cosines, which is clumsy at a sudden edge. A **[[Glossary#Wavelet|wavelet]]** is a short pulse, stretched and shifted to fit. The open question was whether wavelets could be continuous, exactly zero outside a short interval, *and* free of overlap in the information they carry ("orthogonal"). Daubechies constructed them during a visit to the Courant Institute in 1986-87 and published in 1988.
- **Why engineers cared.** Short wavelets mean short filters, so the work grows only in step with the length of the signal. In 1993 the FBI chose a wavelet method for its digitized fingerprints. **JPEG 2000** uses a later, symmetric family she developed with Albert Cohen and Jean-Christophe Feauveau.
- **The textbook.** *Ten Lectures on Wavelets* (SIAM, 1992) won the AMS Steele Prize for Exposition in 1994.
- **Teeth and altarpieces.** She helped devise a way to measure how different two teeth are, now used by biologists who study shape. With conservators she has worked on the Ghent Altarpiece and a 14th-century altarpiece at the North Carolina Museum of Art.

She declines the biggest version of the credit: "I do not claim to have caused the wavelet revolution at all" (Yicai interview, Sep 2026).

## Try it: the simplest wavelet

Take eight pixels in a row: **5 5 5 5 1 1 1 1**. Replace each pair by its average and half its difference, then repeat on the averages. How many nonzero numbers are left at the end?

<details><summary>Answer</summary>

**Two.** Pairs give averages 5, 5, 1, 1 and differences 0, 0, 0, 0. Again: averages 5, 1 and differences 0, 0. Once more: average **3**, difference **2**. So 3, 2, and six zeros rebuild all eight pixels. This is the **Haar wavelet**, the first and blockiest of the Daubechies family. The next one, D4, uses four numbers at a time and also gives zeros wherever the signal is a straight ramp.
</details>

## Career

Born in Houthalen, Belgium, in 1954. PhD in theoretical physics, Vrije Universiteit Brussel (1980); then Bell Labs, Rutgers, Princeton, and, since 2011, Duke. First woman to be president of the International Mathematical Union (2011-14). Honours include the Wolf Prize (2023) and the US National Medal of Science "for pioneering discoveries in the development of wavelets" (presented January 2025).

**In 2026:** the **World Laureates Foundation Prize** in computer science or mathematics (announced in Shanghai, Sep 10) and the **Erwin Schrödinger Institute Medal** (ceremony set for Vienna, Oct 30).

## Where to find the work (checked 2026-12-27)

- [Making Wavelets: A Profile of Ingrid Daubechies](https://simonsfoundation.org/2019/06/12/making-wavelets-a-profile-of-ingrid-daubechies), Simons Foundation (2019). The readable starting point.
- [Compressing the World with Wavelets](https://www.yicaiglobal.com/news/compressing-the-world-with-wavelets-from-a-ripple-to-an-image), Yicai Global interview, Sep 30, 2026. She explains the idea in her own words.
- [MacTutor biography](https://mathshistory.st-andrews.ac.uk/Biographies/Daubechies.html), University of St Andrews. (It dates the discovery to 1987; the Simons profile says 1986.)

**Also used:** [Duke on the ESI Medal](https://math.duke.edu/news/ingrid-daubechies-awarded-2026-medal-erwin-schrodinger-institute-mathematics-and-physics), Jun 17, 2026; [CGTN on the WLF Prize](https://news.cgtn.com/news/2026-09-12/China-unveils-winners-of-prize-for-global-scientists-1QnnvJQbSg0/p.html); [NSF citation](https://www.nsf.gov/honorary-awards/national-medal-science/recipients/ingrid-daubechies); Wikipedia on [Daubechies](https://en.wikipedia.org/wiki/Ingrid_Daubechies) and on [her wavelets](https://en.wikipedia.org/wiki/Daubechies_wavelet).

## Next stop

- [[Do Fourier Series Converge]]: how well the endless waves do on their own
- [[Martin Hairer]]: borrowed the wavelet idea to make sense of impossible equations
- [[CT Scans]]: another picture rebuilt from cleverly chosen integrals
- [[Weierstrass Function]]: what you get when the wiggles never stop, at any scale
- [[People]]
