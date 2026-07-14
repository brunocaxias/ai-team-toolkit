---
name: toolkit-maintenance
description: Maintain ai-team-toolkit structure and indexes. Use when adding, removing, renaming, replacing, or changing agents, skills, MCP server notes, commands, rules, routing maps, or source indexes.
---

# Toolkit Maintenance

Use this skill whenever `ai-team-toolkit` changes.

## Required Updates

Every change must keep these files current:

1. `ai-team-toolkit/AGENT_SOURCES.md`
   - Update when agents, skills, MCP servers, commands, rules, role folders, source repositories, or verification notes change.

2. `ai-team-toolkit/AGENT_ROUTING.md`
   - Update when the change affects which agents or skills should be selected for a task.

3. `ai-team-toolkit/README.md`
   - Update when top-level structure or maintenance rules change.

## Structure Rules

- Role-specific agents stay under `NN_role-name/agents/`.
- Shared skills stay under `skills/{skill-name}/SKILL.md`.
- MCP server notes stay under `mcp-servers/`.
- Shared commands stay under `commands/`.
- Shared behavioral rules stay under `rules/`.
- Skill folder names must be lowercase hyphen-case.
- Skills should contain only files needed by the skill; avoid extra docs unless they are references used by the workflow.

## Verification

After changes:

1. Run a tree/listing check.
2. Count relevant artifacts if useful.
3. Read changed index files to confirm they mention the change.
4. Report any limitation, such as unverified third-party content or skipped executable validation.
