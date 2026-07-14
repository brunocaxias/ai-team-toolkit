# AI Team Toolkit

This folder is the reusable workspace for AI team assets: role briefs, pre-made agents, future skills, MCP server notes, and routing rules.

Current structure:
- `00_project-lead` through `13_research`: role folders with operating briefs and curated `agents/` files.
- `skills/`: shared skill packages or skill notes not tied to one role.
- `mcp-servers/`: MCP server notes, configs, installation instructions, and trust decisions.
- `commands/`: reusable command definitions or command notes.
- `rules/`: shared always-on rules and behavioral guidance.
- `AGENT_SOURCES.md`: source index for imported agents, skills, rules, and verification notes.
- `AGENT_ROUTING.md`: selection guide for choosing which agents to spin up for a task.

Recommended workflow:
1. Read `AGENT_ROUTING.md` when a request asks to use, select, or spin up agents.
2. Select only the roles and agent files that match the task scope.
3. Prefer a small team: lead/coordinator, required implementation specialists, and one or two verification roles.
4. Use Ponytail rules for implementation and review tasks where avoiding duplicate or unnecessary code matters.
5. Use `skills/project-docs` for pre-implementation documentation and `skills/choosing-tech-stack` before finalizing its technical choices.
6. Keep `AGENT_SOURCES.md` updated whenever agents, skills, MCP servers, commands, or rule files are added, removed, renamed, or replaced.

Maintenance rule:
- Any future change to this toolkit must update `AGENT_SOURCES.md` in the same turn.
- Any future change that affects agent selection must update `AGENT_ROUTING.md` in the same turn.
