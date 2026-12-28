---
type: mcp
category: Weather & Environment
name: marin1321/mcp-devtools
repo: marin1321/mcp-devtools
official: false
source: https://github.com/marin1321/mcp-devtools
tags: [mcp, weather-environment]
---

# marin1321/mcp-devtools

> [!info] Small context
> Scoped access to local dev environments (filesystem, databases, processes, OpenAPI) with a command allowlist and read-only database mode.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [marin1321/mcp-devtools](https://github.com/marin1321/mcp-devtools)
- **Official / reference server:** —
- **Listed under:** Developer Tools

## What it does
Scoped access to local dev environments (filesystem, databases, processes, OpenAPI) with a command allowlist and read-only database mode.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "marin1321 - mcp-devtools": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
