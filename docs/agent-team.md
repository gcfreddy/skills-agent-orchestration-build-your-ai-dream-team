# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard team.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer; turns implementation plans into phases, delegates work with explicit file scopes, and verifies the integrated result.
- **Definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and dependencies, identifies edge cases and risks, and produces a phased implementation plan with file assignments and dependencies.
- **Definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Designs the dashboard experience, including accessibility, information hierarchy, responsive behavior, project cards, status badges, and visual clarity.
- **Definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements assigned code and application support files, follows repository patterns, and validates behavior and runnable setup.
- **Definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)
