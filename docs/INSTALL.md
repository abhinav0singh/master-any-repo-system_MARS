# Install MARS in your coding agent

MARS is plain Markdown. Use the entry point your agent reads, and keep `SKILL.md` plus the `docs/` folder alongside it so relative references resolve.

## Claude Code

Copy `CLAUDE.md`, `SKILL.md`, and `docs/` into the root of the repository you want to learn. Claude Code reads project `CLAUDE.md` instructions. Start a Claude Code session in that repository and ask it to use MARS.

## Gemini CLI

Copy `GEMINI.md`, `SKILL.md`, and `docs/` into the target repository root. Start Gemini CLI in that directory. Its project context file provides the MARS entry point.

## GitHub Copilot

Copy `.github/copilot-instructions.md`, `SKILL.md`, and `docs/` into the target repository. Ask Copilot Chat a repository-specific onboarding question in an environment with repository context enabled.

## Codex and skill-compatible agents

Install the folder containing `SKILL.md` using the agent's supported skill installation method. If the agent supports repository-level `AGENTS.md`, copy that file and the referenced MARS files to the repository root. Skill discovery and installation vary by client.

## Chat-only interfaces

Attach or connect the target repository if the product supports it. Otherwise, provide the MARS instructions and relevant repository files. A model cannot reliably explain files it cannot inspect.

## Check the setup

Ask the agent to name the MARS instructions it found, summarize the repository purpose with file evidence, and list uncertainties. If it cannot access the target repository or referenced docs, correct the setup before relying on its explanation.
