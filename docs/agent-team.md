# Agent team

I will build Mona's Project Pulse dashboard with this custom agent team, orchestrated through GitHub Copilot CLI in a Codespace:

| Agent | Target model | Responsibility | Agent definition |
|---|---|---|---|
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer. It breaks the work into phases, delegates tasks with explicit file scopes, manages dependencies and parallel work, verifies the integrated result, and reports progress. It does not implement the dashboard itself. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies edge cases and dependencies, and produces an ordered implementation plan with file assignments and validation expectations. It does not write code. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| **Designer** | Gemini 3.7 Flash (copilot) | Leads UI/UX, accessibility, information hierarchy, responsive behavior, visual clarity, and interaction flow. For Project Pulse, it will create a polished dashboard with visible project cards, status badges, clear priority treatment, readable spacing, and deterministic CSS hooks. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
| **Coder** | GPT-5.5 (copilot) | Implements the dashboard code and supporting configuration within assigned file scopes. It follows repository patterns, writes clear and testable behavior, and validates runnable app changes. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
