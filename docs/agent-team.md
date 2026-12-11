# Agent team

The custom agent team will build Mona's Project Pulse dashboard. GitHub Copilot CLI in a Codespace will orchestrate the work.

| Agent | Assigned model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Coordinates the specialists, divides work into phases with explicit file scopes, manages dependencies and parallel work, integrates the result, and reports the outcome. | [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and relevant documentation, then creates an implementation plan with steps, file assignments, dependencies, edge cases, risks, and validation expectations. Does not write code. | [.github/agents/planner.agent.md](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements assigned application logic and support files, follows repository patterns, and validates changes. For Project Pulse, this can include a launch configuration for the app. | [.github/agents/coder.agent.md](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Shapes the dashboard's user experience and visual design, with attention to accessibility, information hierarchy, responsive behavior, and clear project status and priority cues. | [.github/agents/designer.agent.md](../.github/agents/designer.agent.md) |

## How the team will work together

The Orchestrator first asks the Planner to research the project and propose a plan. It then assigns implementation and design tasks to the Coder and Designer with explicit file ownership. Independent tasks may run in parallel when their file scopes do not overlap; dependent or overlapping work proceeds sequentially. The Orchestrator integrates and verifies the result before reporting back. The agents do not stage, commit, or push changes; those Git operations remain under the learner's control.
