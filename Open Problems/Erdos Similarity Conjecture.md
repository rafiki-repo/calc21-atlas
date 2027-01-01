---
type: open-problem
status: draft
updated: 2027-01-01
last_checked: 2027-01-01
tags: [measure-theory, sequences, patterns, erdos, ai]
sources: ["arXiv 2412.11062 (survey)", "arXiv 2611.02454", "arXiv 2610.11449", "arXiv 2611.14056", "arXiv 2612.43180"]
---

# Erdős Similarity Conjecture

**Hook:** Scatter dust on a ruler so that it covers a positive total length. Somewhere in the dust you can find a tiny scaled copy of *any* finite pattern of points. Can an **infinite** pattern be just as unavoidable? In 1974 Paul Erdős guessed never, adding: "I hope there are no such sets."

**Status (as of 2027-01-01): open in general.** The best-known test case, 1/2, 1/4, 1/8, ..., was claimed by OpenAI in October 2026, and two mathematicians have since written out the argument in detail. Not peer reviewed.

## The question

You have a pattern of points on the number line. You may **slide** it and **stretch or shrink** it, but the spacing has to keep its proportions.

- **Finite patterns always fit.** Zoom in far enough on a set of positive length and somewhere it fills, say, 99.9% of a small interval. Shrink a 10-point pattern until it barely moves. Each point rules out only a sliver of starting positions, and ten slivers can't rule out everything. (Hugo Steinhaus, 1920)
- **Infinite patterns break that argument.** Infinitely many slivers can add up to the whole interval.
- **The conjecture:** for every infinite pattern, someone can build a set of positive length that dodges every copy of it.

It is enough to settle patterns that are sequences shrinking to 0, which makes this a question about **how fast a sequence converges**.

## Slow is easy, fast is hard

| Pattern | Dodged? | Who |
|---|---|---|
| Slow sequences such as 1, 1/2, 1/3, 1/4, ... (ratio of neighbours tends to 1) | **Yes**, proved | Falconer (1984); Eigen (1985), independently |
| Every sum of three infinite sets | **Yes**, proved | Jean Bourgain (1987) |
| Geometric: 1/2, 1/4, 1/8, ... | **Yes**, claimed | OpenAI (Oct 6, 2026), explained by Iosevich and Yavicoli |
| Any positive sequence shrinking to 0 whose neighbour ratios stay above some fixed positive number | **Yes**, preprint | Jiang and Xi (Oct 8, 2026), adapting the same idea |
| Any nonempty closed set with no isolated points (Cantor sets included) | **Yes**, preprint | Alexia Yavicoli (Dec 27, 2026) |
| Every infinite pattern | **Open** | |

A fast example the ratio result doesn't reach: 1, 1/2, 1/6, 1/24, ... (one over the factorials), whose ratios sink to 0.

A 2024 survey called the powers of ½ the "major bottleneck." The fix is random: scatter tiny holes using a branching tree of coin flips, so each copy of the pattern gets many separate chances to fall into one, while the holes stay small in total.

## Two twists

- **Countable patterns can't be dodged by *nearly everything*.** If a set misses only a total length of zero, it contains a copy of every list-able pattern, infinite or not. Larger patterns behave differently. Yavicoli's December preprint claims that for each Cantor set there is a set missing **zero** length that still avoids every copy.
- **Go outward instead of inward.** What if the pattern runs off to infinity, like 1, 2, 4, 8, ...? Chi Hoi Yip (Nov 2026 preprint) claims the answer is the same: some set filling at least 99% of *every* unit interval still contains no copy.

**A caution:** a 2020 preprint announced a proof of the whole conjecture. The 2024 survey and the 2026 papers still describe it as open.

## Go deeper (checked 2027-01-01)

- [Fifty years of the Erdős similarity conjecture](https://arxiv.org/abs/2412.11062), Jung, Lai, and Mooroogen: the survey. The introduction is approachable. Free.
- [The geometric case: a human exposition of the OpenAI proof](https://arxiv.org/abs/2611.02454), Iosevich and Yavicoli, arXiv preprint, Nov 2026. Uses "only finite probability and basic measure theory." Free.
- [Null sequences with adjacent ratios bounded below](https://arxiv.org/abs/2610.11449), Jiang and Xi; [the problem in the large](https://arxiv.org/abs/2611.14056), Yip; [the perfect-set case](https://arxiv.org/abs/2612.43180), Yavicoli. arXiv preprints, introductions read.

## Next stop

- [[Do Fourier Series Converge]]: where "except on a set of length zero" became the right answer
- [[Inscribed Square Problem]]: another pattern hunt, on curves
- [[Kakeya Conjecture]]: how small can a set be and still hold a needle in every direction?
- [[AI as Research Collaborator]]: the October 2026 release this claim came from
- [[Open Problems]]
