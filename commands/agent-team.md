# agent-team

Purpose: select the smallest useful agent team for a task using `AGENT_ROUTING.md`.

## Inputs

- User task or project request.
- Relevant repository, subsystem, or artifact path if known.
- Any explicit constraints, such as speed, review depth, security sensitivity, or implementation-only scope.

## Procedure

1. Classify the task as planning, product, architecture, implementation, testing, security, documentation, release, research, or review.
2. Read `AGENT_ROUTING.md`.
3. Select only the roles needed for the task.
4. Add verification roles based on risk.
5. State why each selected role is included and which likely agents/files support that role.

## Output

Use this format:

```markdown
Recommended team:
- Role: reason

Optional additions:
- Role: when to add

Not included:
- Role: why it is unnecessary for this task
```

