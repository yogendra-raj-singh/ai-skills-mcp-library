---
type: mcp
category: Local System & Desktop
name: PsYcGoD/sage
repo: PsYcGoD/sage
official: false
source: https://github.com/PsYcGoD/sage
tags: [mcp, local-system-desktop]
---

# PsYcGoD/sage

> [!info] Small context
> Local command wrapper for AI coding agents: runs shell commands, stores history locally and returns compressed terminal output to reduce context noise.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [PsYcGoD/sage](https://github.com/PsYcGoD/sage)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Local command wrapper for AI coding agents: runs shell commands, stores history locally and returns compressed terminal output to reduce context noise.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "psycgod - sage": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
