---
type: mcp
category: Tasks & Project Management
name: vitofico/galley
repo: vitofico/galley
official: false
source: https://github.com/vitofico/galley/blob/main/docs/mcp.md
tags: [mcp, tasks-project-management]
---

# vitofico/galley

> [!info] Small context
> MCP bridge for Galley, a local-first Typst editor. Agents read a live project, check real Typst diagnostics and propose diffs a human accepts or rejects.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [vitofico/galley](https://github.com/vitofico/galley/blob/main/docs/mcp.md)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
MCP bridge for Galley, a local-first Typst editor. Agents read a live project, check real Typst diagnostics and propose diffs a human accepts or rejects.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "vitofico - galley": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
