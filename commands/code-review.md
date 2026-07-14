# code-review

Purpose: run a focused code review with findings first and minimal summary.

## Inputs

- Diff, branch, PR, commit range, or changed files.
- Stated requirements or implementation plan if available.
- Areas of concern, such as security, performance, tests, accessibility, or API compatibility.

## Procedure

1. Inspect the relevant diff and surrounding code.
2. Prioritize correctness, regressions, security, data loss, compatibility, and missing tests.
3. Report findings first, ordered by severity.
4. Ground every finding in file and line references where possible.
5. Include open questions and residual test gaps after findings.
6. Keep summaries short and secondary to findings.

## Output

Use this format:

```markdown
Findings:
- Severity: file:line - issue, impact, and concrete fix.

Open questions:
- ...

Test gaps:
- ...

Summary:
- ...
```

