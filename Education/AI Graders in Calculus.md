---
type: topic
status: draft
updated: 2026-12-30
last_checked: 2026-12-30
tags: [ai, grading, assessment, handwriting, education]
sources: [arxiv.org]
---

# AI Graders in Calculus

**Hook:** You wrote the right idea, dropped a minus sign, and ran out of room. How many points is that worth? Three recent studies gave that call to an AI. It mostly lands close to the human score, and the misses are the interesting part.

## Three studies, real handwriting

| Study | What was graded | How close to the humans |
|---|---|---|
| **UC Irvine** (Yu et al., ICML 2026) | 3,945 handwritten answers from calculus quizzes, spring 2025 | On each quiz, 68-86% of scores were within one point of the teaching assistant's. The AI averaged 0.4 points *harsher* |
| **ETH Zürich** (Kortemeyer, Caspar, Horica; preprint, Nov 2025) | 342 first-year calculus exams, by GPT-5 | "Moderate" agreement (R² about 0.85). Fine for practice feedback, the authors say, but not for high-stakes grades |
| **UCLouvain**, Belgium (Schaus and Ronval; preprint, Nov 2026) | 1,752 scripts from an engineering entrance exam; one of its four subjects was analysis | Average miss of 4.7-7.1% of the scale, depending on the subject. Regrading gave nearly the same score each time |

These numbers use different yardsticks, so they don't rank the systems. In the Irvine study the human score stayed the official one.

## Where it goes wrong

- **Reading.** At Irvine, reviewers rated about 12% of the handwriting transcriptions "problematic."
- **Too strict:** marking down a *correct* method because the rubric didn't list it.
- **Too kind:** giving credit to an answer that has the right shape and the wrong reasoning.
- **Feedback.** Independent reviewers called about 80% of Irvine's AI evaluations fully correct, 10% acceptable, and 11% incorrect.

## Let it grade only what it's sure of

The Zürich team tried a filter: the AI keeps the scores that fit the student's overall pattern and hands the rest to a person.

- **Loose filter:** the AI keeps 81% of items; agreement improves slightly (R² about 0.89).
- **Strict filter:** agreement rises to about 0.95, but humans must grade about **70%** of the items after all.

So the time saved depends on how much error a course will accept.

## What students said

In a voluntary Irvine survey (301 responses), about 60% found the feedback mostly or very accurate. Just over half still preferred a human grader, and about three-quarters were open to AI grading, at least with improvements.

## Read with care

- "Correct" here mostly means *agrees with a human*, and human graders disagree with each other too.
- Each team tested its own system. None of the three measured whether students *learned* more.

## Sources (checked 2026-12-30)

- [Evaluating AI Grading on Real-World Handwritten College Mathematics](https://arxiv.org/abs/2603.00895), Yu et al., arXiv, Mar 2026 (the version read); also in the [ICML 2026 proceedings](https://proceedings.mlr.press/v306/yu26ac.html)
- [Artificial-Intelligence Grading Assistance for Handwritten Components of a Calculus Exam](https://arxiv.org/abs/2510.05162), Kortemeyer, Caspar, and Horica, arXiv preprint, v2 Nov 2025
- [Automated Grading of Handwritten Assessments with Multimodal Large Language Models](https://arxiv.org/abs/2611.35608), Schaus and Ronval, arXiv preprint, Nov 2026

## Next stop

- [[AI Tutors in Math Class]]: the same technology on the other side of the desk
- [[Mastery Grading]]: a human answer to the partial-credit problem (abolish it)
- [[Calculus Misconceptions]]: the wrong reasoning a grader has to catch
- [[Calculus and AI]]: how well chatbots do the problems themselves
- [[Education]]
