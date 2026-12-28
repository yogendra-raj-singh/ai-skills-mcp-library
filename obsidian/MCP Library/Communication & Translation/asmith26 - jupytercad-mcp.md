---
type: mcp
category: Communication & Translation
name: asmith26/jupytercad-mcp
repo: asmith26/jupytercad-mcp
official: false
source: https://github.com/asmith26/jupytercad-mcp
tags: [mcp, communication-translation]
---

# asmith26/jupytercad-mcp

> [!info] Small context
> Control JupyterCAD using natural language.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [asmith26/jupytercad-mcp](https://github.com/asmith26/jupytercad-mcp)
- **Official / reference server:** —
- **Listed under:** Art & Culture

## What it does
Control JupyterCAD using natural language.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "asmith26 - jupytercad-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
