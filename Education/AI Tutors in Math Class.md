---
type: topic
status: draft
updated: 2026-12-30
last_checked: 2026-12-30
tags: [ai, tutoring, randomized-trial, education]
sources: [iza.org, pnas.org, knowledge.wharton.upenn.edu, pmc.ncbi.nlm.nih.gov, nber.org, the74million.org, arxiv.org]
---

# AI Tutors in Math Class

**Hook:** Give a student a chatbot and their homework scores go up. Take it away at exam time and, in one trial, they did *worse* than students who never had it. The randomized evidence on AI tutors is now arriving, and it is more mixed than the headlines.

## The short version

- **Practice scores and real learning are different things.** Several trials show big gains *while* the AI is available and little or none on a later test without it.
- **Design matters.** Tutors built to give hints instead of answers do better than an open chatbot.
- **Students often don't use them.** Access alone has produced small effects.
- **A large college trial came out negative.** At the University of Maryland, students in course sections with an AI tutor ended with *lower* final grades.
- **Almost none of it is about calculus yet.** Most trials are in middle or high school math, or in physics.

## Six studies worth knowing

| Study | Who | What happened |
|---|---|---|
| **Bastani et al., *PNAS* (Jun 2025)** | ~1,000 high school math students, Turkey, randomized | An open GPT-4 chat ("GPT Base") gave **48%** better practice scores, then **17% worse** exam scores without AI. A hint-giving version ("GPT Tutor") gave 127% better practice scores and about the same exam scores as the control group. The authors' reading: students used the open version as a crutch. |
| **Kestin et al., *Scientific Reports* (Jun 2025)** | 194 students in Harvard's intro physics for life sciences, randomized crossover | A GPT-4 tutor with expert-written, step-by-step prompts produced learning gains reported as **more than double** those of an in-class active-learning lesson, in less time (median 49 minutes). Authors list caveats: one course, pre-written answers, months of setup, and some authors also wrote the active-learning research it was compared with. |
| **Oreopoulos & Low, NBER (Aug 2026)** | 18 Tennessee middle schools, two-year cluster randomized trial of Khanmigo | About **0.06-0.08 standard deviations** per year, similar to Khan Academy *without* the AI. The median student messaged the tutor on only a third of practice days. The authors call engagement "the binding constraint." Working paper. |
| **Oreopoulos et al., NBER (Aug 2026)** | 6,000+ middle schoolers on the NUMI platform, randomized | AI help made students slower but more accurate after mistakes. The best delayed-test result (marginal) came from AI combined with mastery-based progression. Working paper. |
| **Liu et al., IZA discussion paper (Oct 2026)** | 2,379 undergraduates in 30 instructors' courses at the University of Maryland, fall 2025; instructors randomized within blocks of the same or similar courses | A GPT-4o study assistant built into the course site, drawing on instructor-chosen materials. Final grades came out **0.27-0.37 standard deviations lower** with access, clearest when comparing sections of the same course. Use of the regular course site fell sharply (participation in instructor-designed online activities down 0.90 SD), and estimated grade losses were larger for first-generation students. Courses included mathematics but are not reported by subject. Only 34 clusters, which the authors address with extra checks. Working paper, not peer reviewed. |
| **Google LearnLM team and Eedi (Oct 29, 2026)** | 1,179 students in 10 UK state secondary schools, 10 weeks, randomized, pre-registered | AI and human tutors both beat standard practice on in-platform measures and a mid-trial quiz (*The 74* reports 56-58% vs 43%), but on the external **Star Maths** test, AI-tutored students gained about the same as those on standard practice. Expert tutors checked every AI draft before it went out and approved **94.7%** unchanged; audits found math errors in fewer than 3 per 1,000 AI messages. The authors' tentative explanation: tutored students went deeper on fewer topics. Company report, not peer reviewed. |

## And calculus?

The closest thing so far is a **case study, not a trial**: a 2026 arXiv preprint (Barghorn et al.) on a small language model that answered forum questions in a large university **Calculus I** course. It was trained on 2,588 past student-instructor exchanges. It got **75.3%** of a 150-question benchmark right and matched or beat the instructor's answer in 36% of cases. Students surveyed (105) liked the speed but still waited for the instructor to confirm.

**A calculus-track pilot, but no coin flip (Dec 2026).** The University of Texas at San Antonio reported a one-semester pilot of its own platform, ALICE, in four courses from algebra to Calculus II (15 sections, 648 students). It reviews homework in progress against the lesson's goals.
- **Whole sections** using it scored about **six points** higher on the final than the same instructors' other sections, roughly 0.2 standard deviations. How solid that is depends on whether you count sections or instructors.
- **The catch:** only 42% of those students used the AI. Users finished 8.6 points ahead of comparison students who had the same first-exam score, but they had *chosen* to use it, and also did more homework. Classmates who never used it scored like everyone else.
- **Also:** instructors picked their own sections, wrote and graded the exams, and are co-authors; the first author leads the platform's development. The preprint calls itself exploratory and says it does not test *why* scores differed.

**Open question:** whether any of these results carry over to limits, related rates, and integration. The Maryland trial included a math course but does not report it separately; no randomized trial of an AI tutor in a college *calculus* course turned up as of 2026-12-30.

Meanwhile, instructors build their own: [[Robert Ghrist]] has run a custom ChatGPT-based tutor for his Penn calculus course (MATH 1410), according to a 2025 student-magazine report.

## Next stop

- [[Calculus and AI]]: where chatbots get calculus wrong
- [[AI Graders in Calculus]]: the same technology, marking the exam
- [[Where Calculus Questions Went]]: what happened to the public Q&A sites
- [[Active Learning in Calculus]]: the human-only version of "stop lecturing," also tested in a randomized trial
- [[Widening Access to Calculus]]: AI tutors in free courseware
- [[Education]]

## Sources (checked 2026-11-24)

- [Student Performance Improvement in the Single-Variable Calculus Track with Course-Bound AI Agents](https://arxiv.org/abs/2612.41723), Gutiérrez et al. (UT San Antonio), arXiv preprint, Dec 2026 (checked 2026-12-30)
- [The Effects of Course-Integrated AI Tutoring on Student Performance and Engagement: A Randomized University Trial](https://docs.iza.org/dp18989.pdf), Liu, Clark, Sweet, et al., IZA Discussion Paper 18989, Oct 2026 (PDF, checked 2026-12-18)
- [Generative AI without guardrails can harm learning: evidence from high school mathematics](https://knowledge.wharton.upenn.edu/article/without-guardrails-generative-ai-can-harm-education), Wharton summary of Bastani et al., *PNAS* 122(26), 2025, doi 10.1073/pnas.2422633122
- [AI tutoring outperforms in-class active learning](https://pmc.ncbi.nlm.nih.gov/articles/PMC12179260/), Kestin et al., *Scientific Reports*, 2025 (open access)
- [One Click Away: AI Tutoring with Khanmigo in a Two-Year School Experiment](https://www.nber.org/papers/w35620), NBER working paper 35620, Aug 2026
- [Making AI Tutoring Productive](https://www.nber.org/papers/w35621), NBER working paper 35621, Aug 2026
- [Measuring the impact of AI tutoring, from near transfer to standardised tests](https://services.google.com/fh/files/misc/learnlm_oct26.pdf), LearnLM Team (Google) and Eedi, Oct 29, 2026 (PDF, checked 2026-12-05)
- [Five things you should know about new AI tutor study](https://www.the74million.org/article/five-things-you-should-know-about-new-ai-tutor-study/), *The 74*, Oct 29, 2026
- [AI Meets Mathematics Education: a case study](https://arxiv.org/abs/2603.26679), Barghorn et al., arXiv preprint, Mar 2026
