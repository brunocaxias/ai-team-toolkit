# Playwright MCP Server

Status: candidate
Source: https://github.com/microsoft/playwright-mcp
Primary fit: browser automation, UI inspection, frontend QA, accessibility-adjacent checks, and E2E debugging.

## Why It Is Useful

Playwright MCP lets an agent drive a browser and inspect pages through structured browser state. Use it for interactive UI verification, reproducing browser bugs, validating flows, and checking rendered frontend behavior.

## Install Notes

Candidate Codex-style install:

```bash
codex mcp add playwright -- npx -y @playwright/mcp@latest
```

Prefer a pinned package version once adopted for repeatable behavior.

## Trust And Risk

- Network access: browser can access whatever URLs the task opens.
- Credentials: browser sessions may expose authenticated app state if launched with a persistent profile.
- Filesystem mutation: browser downloads, traces, screenshots, or caches may be written depending on config.
- Main risk: browser automation can interact with real services; use test/staging environments by default.

## Toolkit Use

Best paired with:
- `04_frontend-engineering` for implementation verification.
- `06_qa-testing` for E2E and regression checks.
- `09_ux-design` for inspecting rendered states and interaction behavior.

