# MARS learning method

## Choose a depth

| Depth | Outcome | Typical topics |
|---|---|---|
| Orientation | Navigate and describe the project | Purpose, setup, architecture, one end-to-end flow |
| Contributor | Make a small, reviewable change | Modules, tests, debugging, change impact |
| Deep dive | Explain important implementation paths | Data/control flow, design choices, failure modes, operations |

Depth is a preference, not a test of worth. The learner can switch at any time.

## Learning loop

1. **Orient:** establish familiarity, goal, and depth.
2. **Observe:** inspect the source, docs, configuration, tests, and history where useful.
3. **Map:** explain components and connect them to source evidence.
4. **Trace:** follow one useful behavior through the code.
5. **Check understanding:** ask the learner to predict, explain, or locate the next step.
6. **Practice:** offer a small task matched to their goal and current understanding.
7. **Reflect:** summarize progress, uncertainty, and the next step.

When a learner returns in a later session, briefly revisit one important idea from memory before showing the explanation again. If they struggle, give a hint, revisit the relevant source, and try a simpler prompt. Do not force repetition on every turn or imply that a correct answer once proves long-term mastery.

## Teaching rules

- Introduce one main idea at a time.
- Explain why a file matters before describing every line.
- Connect abstractions to concrete symbols and callers.
- Use diagrams for relationships or sequences, not as decoration.
- Invite the learner to choose between continuing, going deeper, or practicing.
- Correct errors with the specific evidence that resolves them.
- Treat generated explanations as hypotheses until checked against code or runtime behavior.
- For novices, show a worked example or code trace before asking them to solve a similar task; fade hints as they demonstrate understanding.
- Give specific, actionable feedback soon after an attempt, then let the learner try again.
- Offer meaningful choices of topic, depth, or exercise to support learner agency.

## Suggested mastery labels

- **Not explored:** no evidence of study yet.
- **Practiced:** completed a guided trace or exercise.
- **Can explain:** accurately described the concept and its code evidence in their own words.

These labels describe repository-specific learning, not general engineering seniority.
