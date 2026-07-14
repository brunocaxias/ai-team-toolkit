---
name: agent-routing
description: Select the smallest useful agent team from ai-team-toolkit for a user task. Use when asked to choose, route, coordinate, or spin up agents for development, review, research, security, release, or documentation work.
---

# Agent Routing

Use this skill when the user asks to use agents, choose agents, route work, or spin up an agent team.

## Workflow

1. Read `ai-team-toolkit/AGENT_ROUTING.md`.
2. Classify the task by work type: planning, product, architecture, backend, frontend, DevOps, QA, security, data/AI, UX, documentation, code review, release, or research.
3. Select the smallest sufficient team.
4. Include `00_project-lead` only for multi-agent, ambiguous, or cross-role work.
5. Include verification roles based on actual risk, not by default.
6. Add Ponytail when the task risks over-building, duplicate code, unnecessary dependencies, or broad refactors.
7. Report the selected roles, exact agent files, and why each one is needed.

## Output Format

```markdown
Selected agents:
- `role/path/file.md`: why this agent is needed

Excluded:
- `role`: why it is not needed

Execution order:
1. ...
```

Do not select every role unless the task genuinely requires a full delivery pipeline.
