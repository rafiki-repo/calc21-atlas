---
type: topic
status: draft
updated: 2026-12-18
last_checked: 2026-12-18
tags: [community, ai, help-seeking, data]
sources: [api.stackexchange.com, en.wikipedia.org]
---

# Where Calculus Questions Went

**Hook:** In November 2014, people posted about 1,500 calculus questions a month on Mathematics Stack Exchange. In November 2026: **41**. Nobody stopped taking calculus. So where did the questions go?

## The numbers

New questions per November on [Mathematics Stack Exchange](https://math.stackexchange.com), the largest free Q&A site for math, counted through the site's public API on 2026-12-18:

| November of | All questions | Tagged *calculus* | Tagged *integration* |
|---|---|---|---|
| 2014 | 14,761 | 1,478 | 693 |
| 2018 | 13,869 | 1,062 | 591 |
| 2020 | 13,400 | 959 | 559 |
| 2021 | 9,495 | 655 | 389 |
| **2022** (ChatGPT launched Nov 30) | 7,624 | 652 | 314 |
| 2023 | 6,836 | 574 | 327 |
| 2024 | 4,036 | 260 | 175 |
| 2025 | 1,743 | 113 | 61 |
| **2026** | **473** | **41** | **39** |

For comparison: from March 2017 to November 2026, all of Math Stack Exchange fell from 15,852 questions to 473 (down 97%), while research-level **MathOverflow** fell from 1,019 to 229 (down about three-quarters).

## How to read it

- **The fall started before chatbots.** Questions were already dropping in 2021, a year before ChatGPT. The steepest part came after: from November 2022 to November 2026, questions fell about **94%**, overall and for calculus alike.
- **Correlation, not proof.** These counts don't say *why*. Wikipedia's Stack Exchange article reports that network-wide questions in March 2026 were down 96% from March 2017, with users blaming a shift to AI tools. That fits, but the site's own moderation, search engines, video, and homework apps all changed too.
- **A known undercount.** The API counts only questions that still exist. Stack Exchange deletes many low-effort homework posts, so the real totals were higher, especially in busy years. Deletions are unlikely to account for a fall this large, but the exact size is uncertain.
- **What's lost is debated, not measured.** Stack Exchange answers were public, searchable, and corrected by other users. A chatbot answer is private and unchecked. Whether that matters for learning calculus is an open question (see [[AI Tutors in Math Class]]).

## Next stop

- [[Calculus and AI]]: where chatbots still slip up on calculus
- [[AI Tutors in Math Class]]: randomized trials of what AI help does to learning
- [[Pauls Online Notes]]: a pre-chatbot destination for late-night calculus questions
- [[Education]]

## Sources (checked 2026-12-18)

- [Stack Exchange API, /questions with `filter=total`](https://api.stackexchange.com/docs/questions), queried for `site=math` and `site=mathoverflow` by month and tag. Counts exclude deleted questions and can shift slightly as posts are deleted or retagged.
- [Stack Exchange](https://en.wikipedia.org/wiki/Stack_Exchange), Wikipedia (network-wide decline figure and user explanations, checked 2026-12-13)
