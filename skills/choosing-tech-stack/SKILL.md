---
name: choosing-tech-stack
description: Compare, recommend, and confirm a practical technology stack for an application before implementation. Use when choosing or revisiting languages, frameworks, runtimes, databases, APIs, authentication, testing, hosting, deployment, observability, or integrations; when a user asks what stack to use; and whenever $project-docs needs to create or update a technical specification or technical approach.
---

# Choosing Tech Stack

## Overview

Turn product requirements and delivery constraints into a confirmed, documented application stack. Keep the process collaborative, compare coherent options, and prefer the simplest mature stack that satisfies the real requirements.

## Workflow

1. Inspect available project context before asking questions:
   - Read existing requirements, technical specs, decision logs, manifests, lockfiles, deployment configuration, and repository conventions.
   - Identify confirmed choices, constraints, team preferences, and technologies already in use.
   - Treat an existing confirmed stack as the baseline. Reopen only decisions affected by new or changed requirements.
2. Establish the decision drivers:
   - Product type and target platforms
   - Core capabilities and integrations
   - Expected scale, traffic shape, latency, availability, and offline needs
   - Data sensitivity, compliance, tenancy, and authentication needs
   - Team experience, delivery timeline, budget, hosting preferences, and operational capacity
   - Portability, vendor constraints, and expected project lifetime
3. Ask only about high-impact preferences that cannot be derived from the project. Group related questions and offer meaningful options with a recommended default when possible.
4. Mark each applicable decision area as `confirmed`, `proposed`, `existing`, or `not applicable`:
   - Client applications and UI framework
   - Language, runtime, and backend framework
   - Architecture shape and API style
   - Primary data store, cache, search, files, queues, and background jobs
   - Authentication and authorization
   - Testing, static analysis, package management, and developer tooling
   - Hosting, deployment, CI/CD, and infrastructure management
   - Logging, monitoring, tracing, and error reporting
   - External services and integrations
5. Form two or three coherent candidate stacks when a material choice remains. Do not create a combinatorial list of interchangeable tools. Include a compatibility-first option for an existing project unless replatforming is a stated goal.
6. Compare candidates against the decision drivers. Cover:
   - Requirement fit and important limitations
   - Delivery speed and team learning cost
   - Complexity, maintainability, ecosystem maturity, and support horizon
   - Hosting and operational burden
   - Security, privacy, portability, and likely cost
   - Migration or lock-in consequences
7. Verify current facts when versions, support status, pricing, licensing, platform limits, or a close comparison could change the recommendation. Prefer primary and official sources, link claims near the decision they support, and distinguish sourced facts from inference. Do not browse merely to restate stable fundamentals.
8. Recommend one stack and explain why it wins for this project. State confidence, assumptions, risks, and conditions that would change the recommendation.
9. Present the recommendation for user confirmation. Do not mark new or materially changed choices as confirmed, and do not finalize a dependent technical specification, until the user approves them. Preserve unresolved choices as open questions instead of silently selecting defaults.
10. Record the confirmed result using the output contract below. Include rejected alternatives and consequences so later agents do not reopen settled choices without new evidence.

## Decision Principles

- Prefer a modular monolith, managed services, and established libraries unless requirements justify additional distribution or infrastructure.
- Minimize the number of languages, runtimes, databases, vendors, and deployment targets.
- Favor compatibility with an existing codebase and team expertise over novelty.
- Match operational complexity to the team's ability to own it.
- Avoid choosing technology for hypothetical scale; document a measurable threshold that would trigger reconsideration.
- Separate requirements from preferences. Never present personal familiarity or popularity as a requirement.
- Use `Not applicable` with a short reason rather than forcing every project to have every stack layer.

## Recommendation Format

Use a compact comparison followed by a confirmation request:

```md
## Decision Drivers

- ...

## Candidate Stacks

| Area | Candidate A | Candidate B | Candidate C |
| --- | --- | --- | --- |
| Client | ... | ... | ... |
| Backend | ... | ... | ... |
| Data | ... | ... | ... |
| Operations | ... | ... | ... |
| Main tradeoff | ... | ... | ... |

## Recommendation

- Recommended stack: ...
- Why it fits: ...
- Risks and mitigations: ...
- Confidence: High / Medium / Low
- Reconsider if: ...

## Confirmation Needed

- Confirm or revise: ...
```

Omit Candidate C when two candidates cover the meaningful tradeoff. For a narrow decision, compare only the affected area instead of repeating the entire stack.

## Confirmed Decision Contract

After approval, provide a durable record:

```md
## Confirmed Tech Stack

| Area | Choice | Status | Rationale |
| --- | --- | --- | --- |
| Client | ... | Confirmed / Existing / Not applicable | ... |
| Backend | ... | Confirmed / Existing / Not applicable | ... |
| Data | ... | Confirmed / Existing / Not applicable | ... |
| Auth | ... | Confirmed / Existing / Not applicable | ... |
| Testing and tooling | ... | Confirmed / Existing / Not applicable | ... |
| Deployment | ... | Confirmed / Existing / Not applicable | ... |
| Observability | ... | Confirmed / Existing / Not applicable | ... |
| Integrations | ... | Confirmed / Existing / Not applicable | ... |

### Alternatives Considered

### Consequences

### Assumptions and Risks

### Sources
```

Include only applicable rows. Omit `Sources` when no external research informed the decision.

## Integration with Project Docs

When invoked by `$project-docs`:

1. Run after goals, requirements, constraints, and non-functional requirements are understood.
2. Reuse and validate confirmed stack decisions found in the existing technical spec or decision log.
3. Stop at the confirmation gate for any new or materially changed choice.
4. After confirmation, write the decision contract into:
   - `02-technical-spec.md` under `Tech Stack` for the full doc set.
   - `project-plan.md` under `Technical Approach` for the compact doc set.
5. Add the rationale, alternatives, and consequences to the applicable decision log.
6. Keep unconfirmed choices under `Open Questions`; do not disguise them as final technical decisions.
