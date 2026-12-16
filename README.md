# Master Any Repo System (MARS)

<p align="center">
  <img src="assets/mars-learning-loop.svg" alt="MARS guides you from an unfamiliar repository to understanding its architecture, tracing its code, practicing a change, and explaining what you learned." width="900" />
</p>

<p align="center"><strong>From “What is this repo?” to “I can explain and change it.”</strong></p>

**Master Any Repo System (MARS)** is a portable AI mentorship skill for learning unfamiliar codebases one layer at a time.

MARS is a portable set of instructions and practical templates for AI coding agents. It guides an agent to teach a repository from its purpose and architecture down to important code paths, while adapting to the learner's experience and goals.

It is designed for learners who can use AI to build software but want to understand the systems they are building. MARS helps you become productive in a specific repository; it does not promise instant seniority.

## Start here

1. Open the target repository in a coding agent that can read its files.
2. Add the MARS instructions using the guide for your agent in [`docs/INSTALL.md`](docs/INSTALL.md).
3. Ask: **“Use MARS to teach me this repository. I’m a beginner. Start with the product purpose and give me a guided path to making a safe change.”**
4. Choose a depth: **Orientation**, **Contributor**, or **Deep dive**.

MARS begins by inspecting the project, then presents a source-linked map and teaches one topic at a time. It asks questions, offers practical exercises, and checks changes against the repository’s own validation commands.

## What it does

- Explains the product, main workflows, architecture, and important files.
- Traces a feature through the actual code, with paths and line references.
- Separates confirmed facts from assumptions and unanswered questions.
- Adjusts explanations and exercises to the learner’s chosen level.
- Teaches safe navigation, debugging, testing, and contribution habits.
- Produces a compact learning plan and progress summary.

MARS is a teaching workflow. The model needs access to the target repository; a text-only chat may require you to upload files or connect a repository first. Agent capabilities and instruction-file support vary by product.

## Repository contents

- [`SKILL.md`](SKILL.md): the core MARS workflow, suitable for skill-based agents.
- [`AGENTS.md`](AGENTS.md), [`CLAUDE.md`](CLAUDE.md), [`GEMINI.md`](GEMINI.md): short entry points for coding agents.
- [`.github/copilot-instructions.md`](.github/copilot-instructions.md): GitHub Copilot entry point.
- [`docs/INSTALL.md`](docs/INSTALL.md): adapt MARS to the agent you use.
- [`docs/METHOD.md`](docs/METHOD.md): teaching stages and depth options.
- [`docs/SAFETY.md`](docs/SAFETY.md): safe repository exploration expectations.
- [`docs/LEARNING-DESIGN.md`](docs/LEARNING-DESIGN.md): learning-science rationale, design choices, and limitations.
- [`examples/DEMO.md`](examples/DEMO.md): sample interaction outline for a video.

## How MARS works

```mermaid
flowchart TD
    A[Choose experience and goal] --> B[Inspect repository evidence]
    B --> C[Build a source-linked map]
    C --> D[Teach one concept at a time]
    D --> E[Ask learner to explain or predict]
    E --> F[Give a small practical exercise]
    F --> G[Review evidence and update progress]
    G --> D
```

## Designed for learning that sticks

MARS uses short explanations followed by recall, useful feedback, learner choice, and practice that gradually removes scaffolding. These choices draw on research about retrieval practice, spacing, cognitive load, and learner autonomy. They make the learning process more deliberate; they do not guarantee engagement or complete understanding. See the evidence and limits in [`docs/LEARNING-DESIGN.md`](docs/LEARNING-DESIGN.md).

## Principles

1. **Evidence first.** Cite repository paths and relevant symbols. Mark inference and uncertainty clearly.
2. **Learner sets the pace.** Offer depth choices and checkpoints; do not dump the whole codebase at once.
3. **Teach, then do.** Ask the learner to trace, predict, debug, or implement—not only read summaries.
4. **Respect the repository.** Do not modify files during orientation. Explain proposed changes before making them.
5. **No false mastery claims.** Report what was explored and what remains unknown.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Contributions that improve clarity, source-grounding, accessibility, and examples are welcome. Please include the agent and repository context for reported behavior.

## License

MARS is released under the MIT License. See [`LICENSE`](LICENSE).
