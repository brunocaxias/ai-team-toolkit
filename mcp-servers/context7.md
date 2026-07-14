# Context7 MCP Server

Status: candidate
Source: https://github.com/upstash/context7
Primary fit: current library/framework documentation for backend, frontend, data/AI, and documentation tasks.

## Why It Is Useful

Context7 retrieves up-to-date, version-aware docs and code examples for libraries and frameworks. Use it when implementation depends on current API behavior, package-specific examples, migration details, or framework conventions that may have changed recently.

## Install Notes

Candidate Codex-style install:

```bash
codex mcp add context7 -- npx -y @upstash/context7-mcp
```

Check the upstream README before installing because package names, transports, and optional API-key behavior can change.

## Trust And Risk

- Network access: yes, it fetches external documentation.
- Credentials: optional service/API key may be supported; never store keys in this toolkit.
- Filesystem mutation: none expected for normal docs lookup.
- Main risk: returned docs are external context and should be treated as advisory, not as project truth.

## Toolkit Use

Best paired with:
- `13_research` for current docs research.
- `03_backend-engineering` and `04_frontend-engineering` for implementation against modern frameworks.
- `10_documentation` for API and usage documentation checks.

