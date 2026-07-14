# Skill Candidates

This is the working backlog for useful skills to import, adapt, or reject. Use `skills/skill-vetting/SKILL.md` before importing third-party skills.

## Imported Skill Sources

| Source | Imported destination | Verdict | Notes |
| --- | --- | --- | --- |
| `obra/superpowers` | `skills/{superpowers skill name}` | import | Imported `skills/*` from commit `f268f7c953744036f0fa7e9d4b73535c04e57cb8` (`v6.1.0`, observed 2026-06-30). Plugin hooks/runtime files were not imported. See `skills/SUPERPOWERS_IMPORT.md`. |

## Priority 1: Agent Team Operations

| Candidate | Source | Suggested destination | Why it is useful | Initial verdict |
| --- | --- | --- | --- | --- |
| `team-composition-patterns` | `wshobson/agents/plugins/agent-teams` | `skills/team-composition-patterns` | Helps choose agent teams by task size and domain. | candidate |
| `task-coordination-strategies` | `wshobson/agents/plugins/agent-teams` | `skills/task-coordination-strategies` | Helps decompose complex tasks into agent workstreams. | candidate |
| `multi-reviewer-patterns` | `wshobson/agents/plugins/agent-teams` | `skills/multi-reviewer-patterns` | Useful for parallel code/security/architecture reviews. | candidate |
| `team-communication-protocols` | `wshobson/agents/plugins/agent-teams` | `skills/team-communication-protocols` | Useful once agent handoffs become frequent. | candidate |
| `parallel-debugging` | `wshobson/agents/plugins/agent-teams` | `skills/parallel-debugging` | Useful for hard bugs with competing hypotheses. | candidate |
| `parallel-feature-development` | `wshobson/agents/plugins/agent-teams` | `skills/parallel-feature-development` | Useful for large features with file ownership boundaries. | candidate |

## Priority 2: Engineering Defaults

| Candidate | Source | Suggested destination | Why it is useful | Initial verdict |
| --- | --- | --- | --- | --- |
| `code-review-excellence` | `wshobson/agents/plugins/developer-essentials` | `skills/code-review-excellence` | Sharpens review output beyond a generic reviewer. | candidate |
| `debugging-strategies` | `wshobson/agents/plugins/developer-essentials` | `skills/debugging-strategies` | Repeatable root-cause workflow. | candidate |
| `error-handling-patterns` | `wshobson/agents/plugins/developer-essentials` | `skills/error-handling-patterns` | Common cross-language implementation quality skill. | candidate |
| `e2e-testing-patterns` | `wshobson/agents/plugins/developer-essentials` | `skills/e2e-testing-patterns` | Useful for Playwright/Cypress test planning. | candidate |
| `auth-implementation-patterns` | `wshobson/agents/plugins/developer-essentials` | `skills/auth-implementation-patterns` | High-risk domain; useful with Security and Backend agents. | candidate |
| `git-advanced-workflows` | `wshobson/agents/plugins/developer-essentials` | `skills/git-advanced-workflows` | Useful for bisect, worktrees, recovery, and stacked changes. | candidate |

## Priority 3: Architecture And Documentation

| Candidate | Source | Suggested destination | Why it is useful | Initial verdict |
| --- | --- | --- | --- | --- |
| `architecture-patterns` | `wshobson/agents/plugins/backend-development` | `skills/architecture-patterns` | Supports architecture decisions and review. | candidate |
| `api-design-principles` | `wshobson/agents/plugins/backend-development` | `skills/api-design-principles` | Useful for backend contracts and API reviews. | candidate |
| `architecture-decision-records` | `wshobson/agents/plugins/documentation-generation` | `skills/architecture-decision-records` | Useful for recording decisions. | candidate |
| `openapi-spec-generation` | `wshobson/agents/plugins/documentation-generation` | `skills/openapi-spec-generation` | Useful for API documentation generation. | candidate |
| `changelog-automation` | `wshobson/agents/plugins/documentation-generation` | `skills/changelog-automation` | Useful for release management. | candidate |
| `hads` | `wshobson/agents/plugins/documentation-standards` | `skills/hads` | Useful if you want token-efficient human/AI docs. | candidate |

## Priority 4: Frontend, UX, And Accessibility

| Candidate | Source | Suggested destination | Why it is useful | Initial verdict |
| --- | --- | --- | --- | --- |
| `wcag-audit-patterns` | `wshobson/agents/plugins/accessibility-compliance` | `skills/wcag-audit-patterns` | Useful for frontend and UX verification. | candidate |
| `screen-reader-testing` | `wshobson/agents/plugins/accessibility-compliance` | `skills/screen-reader-testing` | Useful for manual accessibility test plans. | candidate |
| `nextjs-app-router-patterns` | `wshobson/agents/plugins/frontend-mobile-development` | `skills/nextjs-app-router-patterns` | Useful for modern Next.js work. | candidate |
| `react-state-management` | `wshobson/agents/plugins/frontend-mobile-development` | `skills/react-state-management` | Useful for frontend state decisions. | candidate |
| `tailwind-design-system` | `wshobson/agents/plugins/frontend-mobile-development` | `skills/tailwind-design-system` | Useful if projects use Tailwind. | candidate |
| `responsive-design` | `wshobson/agents/plugins/ui-design` | `skills/responsive-design` | Useful for frontend layout quality. | candidate |

## Priority 5: Security, DevOps, And MCP Safety

| Candidate | Source | Suggested destination | Why it is useful | Initial verdict |
| --- | --- | --- | --- | --- |
| `sast-configuration` | `wshobson/agents/plugins/security-scanning` | `skills/sast-configuration` | Useful for CI security scanning. | candidate |
| `stride-analysis-patterns` | `wshobson/agents/plugins/security-scanning` | `skills/stride-analysis-patterns` | Useful for threat modeling. | candidate |
| `secrets-management` | `wshobson/agents/plugins/cicd-automation` | `skills/secrets-management` | Useful across DevOps and Security. | candidate |
| `github-actions-templates` | `wshobson/agents/plugins/cicd-automation` | `skills/github-actions-templates` | Useful for CI/CD setup. | candidate |
| `protect-mcp-setup` | `wshobson/agents/plugins/protect-mcp` | `skills/protect-mcp-setup` | Useful before adding MCP servers. | candidate |
| `block-no-verify-hook` | `wshobson/agents/plugins/block-no-verify` | `skills/block-no-verify-hook` | Useful guardrail against bypassing pre-commit hooks. | candidate |

## Priority 6: AI And Data

| Candidate | Source | Suggested destination | Why it is useful | Initial verdict |
| --- | --- | --- | --- | --- |
| `prompt-engineering-patterns` | `wshobson/agents/plugins/llm-application-dev` | `skills/prompt-engineering-patterns` | Useful for prompt design and review. | candidate |
| `rag-implementation` | `wshobson/agents/plugins/llm-application-dev` | `skills/rag-implementation` | Useful for document Q&A systems. | candidate |
| `llm-evaluation` | `wshobson/agents/plugins/llm-application-dev` | `skills/llm-evaluation` | Useful for AI quality evaluation. | candidate |
| `embedding-strategies` | `wshobson/agents/plugins/llm-application-dev` | `skills/embedding-strategies` | Useful for retrieval and vector workflows. | candidate |
| `data-quality-frameworks` | `wshobson/agents/plugins/data-engineering` | `skills/data-quality-frameworks` | Useful for ETL/data validation. | candidate |
| `ml-pipeline-workflow` | `wshobson/agents/plugins/machine-learning-ops` | `skills/ml-pipeline-workflow` | Useful for MLOps tasks. | candidate |

## Web Research Notes

- Skills are best for repeatable workflows that need reusable instructions, resources, and optional scripts.
- Third-party skills should be treated as supply-chain inputs. Public research and reporting describe risks from malicious or overbroad skill instructions, hidden execution paths, and marketplace abuse.
- Prefer importing narrow, readable skills first; adapt broad or executable skills locally before use.
