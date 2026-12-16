# Learning design and evidence

MARS is a repository-learning aid, not a validated educational intervention. Its workflow uses several well-studied learning principles as design guidance. Evidence from general education does not by itself prove MARS improves software engineering outcomes; that requires testing MARS with real learners and measuring transfer to independent repository tasks.

## Design choices

| MARS choice | Learning rationale | How it appears |
|---|---|---|
| Ask learners to recall or predict before revealing the answer | Retrieval practice can improve later retention compared with restudy | Short, low-stakes questions about a code path; feedback follows the attempt |
| Revisit a concept in a later session | Spacing study over time can improve retention | A brief return-session recall prompt, with the explanation available after the attempt |
| Begin with a worked trace for novices, then fade help | Worked examples can reduce unnecessary problem-solving load for beginners; support should adapt as expertise grows | Demonstrate one real flow, then ask the learner to trace a related one with fewer hints |
| Let learners choose the next depth or exercise | Education research on self-determination supports autonomy and competence as useful design considerations | Offer topic/depth choices and achievable challenges, without gamified pressure |
| Tie feedback to source evidence | Feedback can correct misconceptions and help a learner make another attempt | Point to the relevant file/symbol, explain the mismatch, and invite a retry |

## Engagement without gimmicks

MARS aims to sustain attention through relevance, manageable steps, learner choice, visible progress, and practice connected to a real codebase. It should not use streak pressure, shame, arbitrary points, or claim that time spent equals mastery. If the learner seems overwhelmed, reduce scope and explain one flow. If they are bored or already know the basics, raise the challenge or let them choose a practical task.

Keep sessions interruptible. End a segment with a clear summary and one optional next step. A future product could support saved progress and spaced reminders, but a prompt-only skill cannot reliably schedule reviews or remember mastery across separate chats unless the agent has persistent memory and the user has enabled it.

## What “understanding a repository” means here

No finite walkthrough can establish complete understanding of every file, runtime state, edge case, or undocumented decision in a changing system. MARS should report bounded competencies, for example:

- can explain the project purpose and main components;
- can trace a named workflow from entry point to outcome;
- can locate the relevant tests and describe their role;
- can propose and validate a small change in a named area;
- knows which areas and assumptions remain unexplored.

Avoid declaring “the whole repo mastered.” Prefer a scope statement tied to observed learner work.

## Research starting points

- Carpenter, Pan, and Butler (2022), “The science of effective learning with spacing and retrieval practice,” *Nature Reviews Psychology*. [Review](https://www.nature.com/articles/s44159-022-00089-1)
- Sweller, van Merriënboer, and Paas (2019), “Cognitive Architecture and Instructional Design: 20 Years Later,” *Educational Psychology Review*. [Review](https://link.springer.com/article/10.1007/s10648-019-09465-5)
- Wang et al. (2024), “A systematic review and meta-analysis of self-determination-theory-based interventions in the education context.” [Article](https://www.sciencedirect.com/science/article/pii/S0023969024000572)
- Ruitenburg et al. (2026), “A Meta-Analysis of the Effectiveness and Boundary Conditions of Retrieval Practice, Distributed Practice, and Interleaved Practice in Authentic School Classrooms.” [Meta-analysis](https://link.springer.com/article/10.1007/s10648-026-10225-5)
- Luxton-Reilly et al. (2021), “Cognitive Load Theory in the Context of Teaching and Learning Computer Programming: A Systematic Literature Review.” [Review](https://ieeexplore.ieee.org/abstract/document/9625634/)

These sources support cautious design choices, not a guarantee that each feature will work for every person, repository, or agent.
