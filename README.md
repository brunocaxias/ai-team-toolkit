# AI Team Toolkit

A curated engineering workflow toolkit: role-specific agent instructions, reusable
skills, routing guidance, review practices, and MCP adoption notes.

The problem is consistency: an agent needs the right task brief, repository context,
verification rules, and permissions for the work at hand. This toolkit organizes
those inputs by engineering responsibility and favors the smallest useful team.

## Scope and organization

| Location | Purpose |
| --- | --- |
| `00_project-lead`–`13_research` | Fourteen role groups with briefs and selected agent definitions |
| [`14_economics-finance`](14_economics-finance/README.md) | Brazilian economics and financial markets specialists for business rules |
| [AGENT_ROUTING.md](AGENT_ROUTING.md) | Task classification and role-selection rules |
| `skills/` | Planning, stack decisions, debugging, implementation, and review workflows |
| `commands/` | Command instructions for team selection, code review, and MCP vetting |
| `mcp-servers/` | Candidate-server notes and trust considerations |
| `rules/` | Shared behavioral guidance |
| [AGENT_SOURCES.md](AGENT_SOURCES.md) | Provenance, attribution, and asset index |

The published repository is primarily declarative. It does **not** provide an
executable model-tier dispatcher, scheduler, shared-state orchestrator, automatic
provider fallback, or budget enforcement. Some imported skills include helper
scripts; those do not turn the role catalog into a running orchestration service.

## Adoption

```bash
git clone https://github.com/brunocaxias/ai-team-toolkit.git
cd ai-team-toolkit
```

1. Read the routing map and the source index.
2. Select only the role brief and skills needed by the task.
3. Review imported instructions and scripts, permissions, and local paths.
4. Load or copy the selected files using your coding tool's supported instruction mechanism.
5. Supply repository-specific build/test commands and explicit completion criteria.

No package installation, global hook, MCP connection, or agent launch happens simply
by cloning. Treat command files as instructions unless your host explicitly supports
them. Do not copy all assets into a repository's default context.

## Routing examples

For a backend bug: choose backend engineering and a focused review role; add QA
when behavior needs regression coverage. Add security only when the affected surface
handles trust boundaries or sensitive data. The caller or host launches the selected
roles; this repository does not enforce the selection.

For an architecture proposal: use technical architecture, the relevant implementation
role, and code review. The local `choosing-tech-stack` skill requires confirmation
before proposed technology choices are finalized.

For an unfamiliar failure: use `skills/systematic-debugging` to collect evidence,
then `skills/verification-before-completion` to validate the outcome.

For a new project: use `skills/project-docs` and `skills/choosing-tech-stack` to
persist requirements, tradeoffs, unresolved choices, and implementation tasks.

## Tool compatibility

Markdown briefs can be read by coding assistants with file/context access. Native
skill discovery, command syntax, subagents, review helpers, browser helpers, and
worktree scripts depend on the host. Imported Superpowers guidance includes
host-specific references; this is not a tested universal compatibility matrix.
MCP notes describe candidates, not installed or authorized servers.

## Authorship and third-party components

The role organization, routing map, adoption notes, and local skills are maintained
here. The `wshobson-*` agent definitions originate in
[wshobson/agents](https://github.com/wshobson/agents); `ponytail-*` assets originate
in [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail).
Imported Superpowers skills come from [obra/superpowers](https://github.com/obra/superpowers)
at the revision recorded in [the import notes](skills/SUPERPOWERS_IMPORT.md).
Their [MIT notice](skills/SUPERPOWERS_LICENSE) is preserved.

These imported components are not presented as original implementations. The source
index records provenance but does not establish complete license clearance for all
imports. Audit upstream license notices and revisions before redistribution; no new
blanket license is added here.

## Maintenance and limitations

Use `skills/toolkit-maintenance/SKILL.md` when changing this toolkit. Update
`AGENT_SOURCES.md` in the same change; update `AGENT_ROUTING.md` when selection
behavior changes. Preserve source notices and distinguish local additions from imports.
Verify referenced files exist and review executable helpers before running them.
There is no repository-wide automated test or CI suite for workflow effectiveness.

Future evaluation should compare a single agent with a small, explicitly selected
team on identical tasks. Record model assignments, token/cost totals, elapsed time,
test outcomes, interventions, and rework. No performance advantage is claimed yet.
