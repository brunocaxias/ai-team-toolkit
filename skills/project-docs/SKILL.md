---
name: project-docs
description: Generate pre-implementation project documentation for new software projects, products, apps, tools, websites, games, or features. Use when the user asks to plan a new project before implementation; create a project brief, PRD, technical spec, implementation plan, and decision log, or a compact project-plan plus decision-log for small projects. Also use when the user explicitly invokes $project-docs or asks for starter docs, planning docs, kickoff docs, requirements docs, or AI-ready project docs. Invoke $choosing-tech-stack whenever the documentation includes or updates a technical specification or technical approach.
---

# Project Docs

## Overview

Create a consistent, AI-ready planning pack before implementation begins. Favor practical docs that later agents can use as source of truth, with explicit goals, non-goals, requirements, technical choices, tasks, and decision history.

## Workflow

1. Clarify only the minimum missing context needed to avoid fabricating core product intent. If the user gives enough project context, proceed without asking.
2. Choose the doc set:
   - Use the full set for serious, multi-feature, collaborative, client, production, or ambiguous projects.
   - Use the compact set for small experiments, prototypes, scripts, tiny apps, or when the user asks for lightweight planning.
3. Establish goals, requirements, constraints, and non-functional requirements before making technical choices.
4. Invoke `$choosing-tech-stack` before creating or updating the technical specification or technical approach:
   - Reuse and validate existing confirmed choices.
   - Reopen only choices affected by changed requirements.
   - Require user confirmation for every new or materially changed choice.
   - If confirmation is pending, keep the affected choices in `Open Questions` and do not present them as final.
5. Create or update files under `docs/` unless the user specifies a different location.
6. Keep requirements numbered and stable so the user can later ask to implement or verify a specific requirement.
7. Write the confirmed stack and rationale into the technical document, and record alternatives and consequences in the decision log.
8. Mark unknowns explicitly as assumptions or open questions instead of inventing certainty.
9. Do not start implementation unless the user explicitly asks for code after the docs.

## Full Doc Set

Create these files:

```text
docs/
  00-project-brief.md
  01-prd.md
  02-technical-spec.md
  03-implementation-plan.md
  04-decision-log.md
```

### 00-project-brief.md

Purpose: define the project in plain language.

Use this structure:

```md
# Project Brief

## Summary

## Problem

## Target Users

## Goals

## Non-Goals

## Constraints

## Success Criteria

## Assumptions

## Open Questions
```

### 01-prd.md

Purpose: define behavior from the user and product perspective.

Use this structure:

```md
# PRD

## Overview

## User Personas

## Core User Journeys

## Functional Requirements

## Non-Functional Requirements

## Edge Cases

## Acceptance Criteria

## Out of Scope
```

Write functional requirements as stable IDs:

```md
- FR-001: The user can ...
- FR-002: The system must ...
```

Write non-functional requirements as stable IDs:

```md
- NFR-001: The app should ...
```

### 02-technical-spec.md

Purpose: define the implementation approach before code starts.

Use this structure:

```md
# Technical Spec

## Architecture Overview

## Tech Stack

## Data Model

## API Design

## Key Components

## State Management

## Auth & Permissions

## Error Handling

## Testing Strategy

## Deployment / Operations

## Technical Risks
```

Populate `Tech Stack` from the confirmed decision contract produced by `$choosing-tech-stack`. Do not finalize this section while a material stack choice is awaiting confirmation.

If a section does not apply, write `Not applicable` with one short reason.

### 03-implementation-plan.md

Purpose: break the work into small, buildable steps.

Use this structure:

```md
# Implementation Plan

## Milestones

## Task Breakdown

## Dependencies

## Risks

## Validation Plan
```

Use task checkboxes:

```md
- [ ] Set up project structure
- [ ] Implement ...
```

### 04-decision-log.md

Purpose: preserve important choices and reasoning.

Start with this structure:

```md
# Decision Log

## YYYY-MM-DD - Initial Project Direction

### Decision

### Context

### Alternatives Considered

### Consequences
```

Continue appending future decisions in the same format. Do not rewrite history unless the user asks.

## Compact Doc Set

For small projects, create:

```text
docs/
  project-plan.md
  decision-log.md
```

`project-plan.md` should combine the useful parts of the project brief, PRD, technical spec, and implementation plan:

```md
# Project Plan

## Summary

## Problem

## Goals

## Non-Goals

## Users

## Requirements

## Technical Approach

## Task Breakdown

## Acceptance Criteria

## Assumptions

## Open Questions
```

Populate `Technical Approach` from the confirmed decision contract produced by `$choosing-tech-stack`. Keep unresolved stack choices under `Open Questions`.

`decision-log.md` should use the same decision entry format as the full set.

## Quality Bar

Make the docs useful for both humans and AI:

- Prefer concrete, testable statements over vague intent.
- Include non-goals so future implementation does not expand silently.
- Include acceptance criteria that can be checked manually or through tests.
- Keep implementation plans small enough that each task can become a focused coding request.
- Distinguish confirmed facts, assumptions, and open questions.
- Keep docs concise; do not add ceremony that does not help implementation.
