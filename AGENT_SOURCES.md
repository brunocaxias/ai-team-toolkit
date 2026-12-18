# Agent Source Index

Imported agent definitions are stored in each role's `agents/` folder under `ai-team-toolkit`.

This file must be kept updated whenever this toolkit changes. Update it in the same turn when any agent, skill, MCP server, command, rule file, role folder, source repository, or routing-relevant asset is added, removed, renamed, replaced, or materially changed.

Sources:
- `wshobson-*`: copied from `wshobson/agents` after cloning `https://github.com/wshobson/agents`.
- `ponytail-*`: copied from `DietrichGebert/ponytail` after cloning `https://github.com/DietrichGebert/ponytail`.
- `superpowers-*`: copied from `obra/superpowers` after cloning `https://github.com/obra/superpowers` at commit `f268f7c953744036f0fa7e9d4b73535c04e57cb8` (`v6.1.0`, observed 2026-06-30).
- Local skills were authored directly in this toolkit using `skill-creator` guidance.

Toolkit files:
- `README.md`: project scope, manual adoption, routing examples, host compatibility, provenance boundaries, and maintenance rules. Revised against the published asset inventory; no executable dispatcher is present.
- `skills/README.md`: placeholder and maintenance rule for shared skills.
- `skills/SUPERPOWERS_LICENSE`: MIT license notice for imported Superpowers source files.
- `skills/agent-routing/SKILL.md`: local skill for selecting the smallest useful agent team from `AGENT_ROUTING.md`.
- `skills/skill-vetting/SKILL.md`: local skill for evaluating third-party skills before import or enablement.
- `skills/toolkit-maintenance/SKILL.md`: local skill for maintaining toolkit structure and indexes.
- `skills/project-docs/SKILL.md`: local skill for generating pre-implementation documentation; invokes `choosing-tech-stack` before finalizing technical choices.
- `skills/choosing-tech-stack/SKILL.md`: local skill for comparing, recommending, confirming, and recording an application's technology stack.
- `skills/SUPERPOWERS_IMPORT.md`: provenance and vetting notes for the imported Superpowers skills.
- `skills/brainstorming/SKILL.md`: Superpowers skill for refining rough ideas into reviewed designs before implementation.
- `skills/dispatching-parallel-agents/SKILL.md`: Superpowers skill for splitting independent work across parallel agents.
- `skills/executing-plans/SKILL.md`: Superpowers skill for executing written plans with review checkpoints.
- `skills/finishing-a-development-branch/SKILL.md`: Superpowers skill for final verification and integration decisions.
- `skills/receiving-code-review/SKILL.md`: Superpowers skill for rigorously handling review feedback.
- `skills/requesting-code-review/SKILL.md`: Superpowers skill and reviewer prompt for requesting implementation review.
- `skills/subagent-driven-development/SKILL.md`: Superpowers skill and scripts for task-scoped implementation/review loops.
- `skills/systematic-debugging/SKILL.md`: Superpowers root-cause debugging workflow and supporting references.
- `skills/test-driven-development/SKILL.md`: Superpowers TDD workflow and testing anti-patterns reference.
- `skills/using-git-worktrees/SKILL.md`: Superpowers workflow for isolated feature workspaces.
- `skills/using-superpowers/SKILL.md`: Superpowers bootstrap skill for skill discovery and invocation discipline.
- `skills/verification-before-completion/SKILL.md`: Superpowers verification gate before claiming work is complete.
- `skills/writing-plans/SKILL.md`: Superpowers implementation planning workflow.
- `skills/writing-skills/SKILL.md`: Superpowers skill-authoring workflow and references.
- `mcp-servers/README.md`: placeholder and maintenance rule for MCP server notes/configs.
- `mcp-servers/context7.md`: candidate MCP server note for current library/framework documentation lookup.
- `mcp-servers/playwright.md`: candidate MCP server note for browser automation and frontend QA workflows.
- `mcp-servers/github.md`: candidate MCP server note for GitHub repository, PR, issue, Actions, release, and security workflows.
- `commands/README.md`: placeholder and maintenance rule for shared commands.
- `commands/vet-mcp.md`: reusable command note for evaluating MCP servers before installation.
- `commands/agent-team.md`: reusable command note for selecting a small task-specific agent team from `AGENT_ROUTING.md`.
- `commands/code-review.md`: reusable command note for severity-ordered code review output.
- `rules/README.md`: placeholder and maintenance rule for shared rules.
- `AGENT_ROUTING.md`: operational map for selecting agents when asked to spin up agents.
- `AGENT_SOURCES.md`: this source and maintenance index.
- `SKILL_CANDIDATES.md`: backlog of useful skills to vet, import, adapt, or reject.

Role mapping:
- `00_project-lead`: context management and project artifact validation.
- `01_product-strategy`: business analysis and risk framing.
- `02_technical-architecture`: backend, cloud, architecture review, and Ponytail minimalism rules.
- `03_backend-engineering`: backend architecture, performance, and Ponytail minimalism rules.
- `04_frontend-engineering`: frontend implementation, accessibility, and Ponytail minimalism rules.
- `05_devops-platform`: deployment, observability, and cloud architecture.
- `06_qa-testing`: test automation, TDD orchestration, and debugging.
- `07_security`: security audit and threat modeling.
- `08_data-ai`: AI engineering, prompt engineering, data engineering, and MLOps.
- `09_ux-design`: UI design, design systems, and accessibility.
- `10_documentation`: technical docs and API documentation.
- `11_code-review`: comprehensive code review plus Ponytail review, audit, and debt skills.
- `12_release-management`: deployment, observability, and Ponytail release review.
- `13_research`: search and research specialist.

Rename history:
- Renamed from `agent-team-roles` to `ai-team-toolkit` because the folder is intended to hold agents, skills, MCP server notes, routing rules, and other reusable AI team resources.

Environment note:
- Historical RTK verification described the author's workstation, not a toolkit dependency or installation guarantee.
- The published toolkit has no model-aware CLI dispatcher; routing in `AGENT_ROUTING.md` is instruction-based.

## Brazilian Economics and Finance

The two agents in `14_economics-finance/agents/` are toolkit-authored adaptations. The review on 2026-12-18 covered public repository documentation and source coverage. No third-party code, dependencies, or hooks were imported. Live accuracy and agent output were not independently benchmarked.

| Local agent | Source and decision |
| --- | --- |
| `br-macroeconomist` | [mcp-brasil-macro](https://github.com/schavarski-thais/mcp-brasil-macro) informed the Brazilian source map, including BCB, IBGE and Tesouro. [AI Economist Skill](https://github.com/garroshub/ai-economist-skill) informed the historical availability check. Its documented FRED workflow was not adopted. |
| `br-financial-markets-analyst` | [Nexus Equity Graph](https://github.com/alexcamargos/nexus-equitygraph), MIT, informed the separation of fundamentals, market observations and risk. Its equity research workflow was adapted to business-rule analysis. [OpenFinData](https://github.com/robertoecf/OpenFinData) informed the source map for BCB, CVM, B3 and Tesouro. |

Primary references for current claims include [BCB Dados Abertos](https://dadosabertos.bcb.gov.br/), [IBGE SIDRA](https://sidra.ibge.gov.br/), [CVM Dados Abertos](https://dados.cvm.gov.br/), [B3](https://www.b3.com.br/) and [Tesouro Transparente](https://www.tesourotransparente.gov.br/). The MCP repositories are source-discovery references and are not required dependencies.

FinRobot was reviewed as an equity-research framework whose documented providers do not establish Brazilian coverage. Agent Portfolio Optimizer was excluded because the public repository could not be inspected. EAGLE's documented macroeconomic scope is UK/global.
