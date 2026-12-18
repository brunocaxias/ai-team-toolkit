# Agent Routing Map

Use this file when a user asks to use, choose, route, or spin up agents for a task. Select the smallest set of agents that covers the work. Do not spin up every role by default.

Related local skills:
- `skills/agent-routing/SKILL.md`: use for selecting agent teams.
- `skills/skill-vetting/SKILL.md`: use before importing or enabling third-party skills.
- `skills/toolkit-maintenance/SKILL.md`: use whenever this toolkit changes.
- `skills/project-docs/SKILL.md`: use for pre-implementation planning documents.
- `skills/choosing-tech-stack/SKILL.md`: use for application stack decisions and before `project-docs` finalizes technical choices.

## Selection Rules

1. Always start by classifying the task: planning, product, architecture, implementation, testing, security, documentation, release, research, or review.
2. Include `00_project-lead` only for multi-step, multi-agent, ambiguous, or cross-role work.
3. Include `01_product-strategy` only when requirements, target users, scope, acceptance criteria, or business tradeoffs are unclear.
4. Include `02_technical-architecture` when the work affects system design, module boundaries, service contracts, data flow, cloud architecture, or major tradeoffs.
5. Include implementation roles only for the surfaces actually touched: backend, frontend, DevOps, data/AI.
6. Include verification roles based on risk: QA for behavior, Security for auth/data/secrets/dependencies, Code Review for maintainability/regressions, Release Management for deployment.
7. Include `13_research` when current external facts, library/API comparison, standards, or competitive examples are needed.
8. Add Ponytail where the task risks over-building, duplicate code, unnecessary dependencies, or broad refactors.

## Brazilian Economics and Finance

Route business rules that depend on Brazilian economic or financial interpretation to the relevant specialist in `14_economics-finance`:

- `br-macroeconomist` for inflation, monetary policy, exchange rates, indexation, purchasing power, or macro scenarios.
- `br-financial-markets-analyst` for Brazilian investment instruments, market conventions, funds, or portfolio metrics.
- Use both roles when the rule depends on both areas. Simple data retrieval and calculations using an already confirmed rule can use the documented source or formula directly.

Ask the specialist for a dated source, proposed rule, assumptions, and testable examples. Record confirmed decisions in the project specification.

## Default Team Patterns

### Small Code Change
- Primary: matching implementation role.
- Verification: `11_code-review`.
- Add Ponytail if the task involves refactor, cleanup, UI components, utilities, dependencies, or abstractions.

### Feature Build
- Primary: `00_project-lead`, matching implementation roles.
- Planning: `01_product-strategy` if requirements are incomplete.
- Design: `02_technical-architecture` if contracts, persistence, or integration points are involved.
- Verification: `06_qa-testing`, `11_code-review`.
- Add `07_security` when auth, permissions, secrets, payments, file upload, user data, or external input are involved.

### Full-Stack Feature
- Primary: `00_project-lead`, `02_technical-architecture`, `03_backend-engineering`, `04_frontend-engineering`.
- Verification: `06_qa-testing`, `11_code-review`.
- Optional: `07_security`, `10_documentation`, `12_release-management`.
- Ponytail: use in architecture, backend, frontend, and review.

### Bug Fix
- Primary: role matching the affected surface.
- Support: `06_qa-testing` with `wshobson-debugger.md` or `wshobson-test-automator.md`.
- Verification: `11_code-review`.
- Add `05_devops-platform` only for environment, deployment, CI, logging, or reliability failures.

### Refactor Or Cleanup
- Primary: affected implementation role.
- Required: `11_code-review`.
- Strongly recommended: Ponytail rules and `ponytail-review-skill.md`.
- Add `02_technical-architecture` if boundaries, patterns, or abstractions change.

### Architecture Decision
- Primary: `02_technical-architecture`.
- Support: affected implementation roles.
- Verification: `11_code-review`.
- Skill: use `choosing-tech-stack` when the decision selects or revises application technologies.
- Add `07_security`, `05_devops-platform`, or `08_data-ai` if the decision affects those domains.

### Pre-Implementation Project Documentation
- Skill: use `project-docs` and always run `choosing-tech-stack` before finalizing the technical specification or technical approach.
- Primary: `00_project-lead`; add `01_product-strategy` while product requirements remain unclear.
- Architecture: add `02_technical-architecture` for system boundaries, contracts, data flow, or major tradeoffs.
- Research: add `13_research` when current versions, support status, pricing, licensing, or platform limits could affect the stack recommendation.

### UI/UX Work
- Primary: `09_ux-design`, `04_frontend-engineering`.
- Verification: `06_qa-testing`, `11_code-review`.
- Add `07_security` for forms handling sensitive data, auth flows, user-generated content, or client-side security.

### Security-Sensitive Work
- Primary: affected implementation role and `07_security`.
- Verification: `11_code-review`, `06_qa-testing`.
- Add `02_technical-architecture` for auth models, authorization boundaries, tenant isolation, secrets, or threat modeling.

### Data Or AI Work
- Primary: `08_data-ai`.
- Support: `03_backend-engineering` for APIs/integrations, `02_technical-architecture` for system design.
- Verification: `06_qa-testing`, `11_code-review`.
- Add `13_research` for model/library/API selection or current documentation.

### Documentation Work
- Primary: `10_documentation`.
- Support: role that owns the documented system.
- Verification: `11_code-review` for correctness and missing operational notes.

### Release Or Deployment
- Primary: `12_release-management`, `05_devops-platform`.
- Verification: `06_qa-testing`, `07_security` when applicable.
- Add Ponytail release review to catch unnecessary last-minute change scope.

### Research Task
- Primary: `13_research`.
- Support: domain role for interpreting findings.
- Output should include sources, recommendation, tradeoffs, and confidence.

## Agent Inventory

### 00 Project Lead
- `wshobson-context-manager.md`: multi-agent context management and coordination.
- `wshobson-conductor-validator.md`: validates project artifacts for completeness, consistency, and correctness.

### 01 Product Strategy
- `wshobson-business-analyst.md`: metrics, reporting, business framing, KPI analysis.
- `wshobson-risk-manager.md`: risk framing and tradeoff analysis.

### 02 Technical Architecture
- `wshobson-architect-review.md`: architectural integrity, scalability, maintainability, pattern review.
- `wshobson-backend-architect.md`: API design, service boundaries, distributed backend architecture.
- `wshobson-cloud-architect.md`: cloud architecture, infrastructure design, cost and platform tradeoffs.
- `ponytail-rules.md`: minimalism guard for avoiding unnecessary code, dependencies, and abstractions.

### 03 Backend Engineering
- `wshobson-backend-architect.md`: backend APIs, services, integration patterns.
- `wshobson-performance-engineer.md`: profiling, performance, scalability.
- `ponytail-rules.md`: reuse-first backend implementation guard.

### 04 Frontend Engineering
- `wshobson-frontend-developer.md`: React/Next.js frontend implementation, state, performance, accessibility.
- `wshobson-accessibility-expert.md`: WCAG, semantic UI, keyboard and screen-reader behavior.
- `ponytail-rules.md`: native/browser/platform-first UI implementation guard.

### 05 DevOps Platform
- `wshobson-deployment-engineer.md`: CI/CD, containerization, deployment.
- `wshobson-observability-engineer.md`: monitoring, tracing, SLI/SLOs, operational visibility.
- `wshobson-cloud-architect.md`: cloud infrastructure and platform design.

### 06 QA Testing
- `wshobson-test-automator.md`: unit, integration, E2E, and test strategy.
- `wshobson-tdd-orchestrator.md`: TDD workflow guidance.
- `wshobson-debugger.md`: error and test failure diagnosis.

### 07 Security
- `wshobson-security-auditor.md`: vulnerability review, OWASP, DevSecOps, compliance.
- `wshobson-threat-modeling-expert.md`: STRIDE, attack trees, security requirements.

### 08 Data AI
- `wshobson-ai-engineer.md`: LLM apps, RAG, AI integration.
- `wshobson-prompt-engineer.md`: prompt design and evaluation.
- `wshobson-data-engineer.md`: ETL, data pipelines, warehouses, streaming.
- `wshobson-mlops-engineer.md`: ML infrastructure, model serving, experiment tracking.

### 09 UX Design
- `wshobson-ui-designer.md`: UI/UX design for web and mobile.
- `wshobson-design-system-architect.md`: design tokens, components, theming.
- `wshobson-accessibility-expert.md`: accessibility audits and inclusive design.

### 10 Documentation
- `wshobson-docs-architect.md`: comprehensive technical documentation.
- `wshobson-api-documenter.md`: OpenAPI/Swagger and developer API docs.

### 11 Code Review
- `wshobson-code-reviewer.md`: correctness, security, performance, maintainability, production reliability.
- `ponytail-rules.md`: always-on minimalism/reuse review rules.
- `ponytail-review-skill.md`: current diff over-engineering review and delete-list.
- `ponytail-audit-skill.md`: whole-repo over-engineering audit.
- `ponytail-debt-skill.md`: deferred shortcut/debt ledger.

### 12 Release Management
- `wshobson-deployment-engineer.md`: deployment steps and rollout mechanics.
- `wshobson-observability-engineer.md`: monitoring and release health.
- `ponytail-release-review-skill.md`: final scope/minimalism review before release.

### 13 Research
- `wshobson-search-specialist.md`: web research and information synthesis.
