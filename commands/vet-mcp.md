# vet-mcp

Purpose: evaluate an MCP server before installing, enabling, or recommending it.

## Inputs

- MCP server name and source URL.
- Intended client or runtime, such as Codex, Claude, Cursor, or another MCP host.
- Intended permissions, credentials, filesystem roots, and network targets.

## Procedure

1. Record provenance: source repo, owner, package name, license, latest reviewed version or commit, and install command.
2. Identify capabilities: tools exposed, resources exposed, prompts exposed, and whether tools can mutate external state.
3. Review security posture: auth method, token scopes, filesystem access, network access, shell execution, browser control, package install path, telemetry, and persisted state.
4. Decide fit: install, adapt/document only, keep as candidate, or reject.
5. Record the decision in `mcp-servers/` and update `AGENT_SOURCES.md`.

## Output

Use this format:

```markdown
MCP: ...
Source: ...
Status: install | candidate | adapt | reject
Why useful: ...
Permissions needed: ...
Risks: ...
Install command: ...
Next action: ...
```

