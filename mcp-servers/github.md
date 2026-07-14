# GitHub MCP Server

Status: candidate
Source: https://github.com/github/github-mcp-server
Primary fit: repository, issue, pull request, Actions, release, and security workflow automation.

## Why It Is Useful

GitHub MCP gives agents structured access to GitHub repository data and workflows. Use it for PR triage, issue investigation, Actions failure analysis, release preparation, repository search, and security finding review.

## Install Notes

Candidate install depends on the chosen transport and auth method. Check the upstream README before installing.

Recommended defaults for first adoption:
- Use the official GitHub MCP server source only.
- Prefer least-privilege token scopes.
- Start read-only where possible.
- Keep tokens in the user environment or secret manager, never in this toolkit.

## Trust And Risk

- Network access: yes, GitHub API.
- Credentials: yes, requires GitHub authentication for private or write-capable workflows.
- Filesystem mutation: none expected locally for normal API use.
- Main risk: broad GitHub tokens can read or mutate many repositories; scope by org/repo/task.

## Toolkit Use

Best paired with:
- `00_project-lead` for issue and project coordination.
- `11_code-review` for PR review context.
- `12_release-management` for release and Actions checks.
- `07_security` for security finding triage.

