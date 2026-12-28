---
type: mcp
category: Education & Reference
name: yusong652/yade-mcp
repo: yusong652/yade-mcp
official: false
source: https://github.com/yusong652/yade-mcp
tags: [mcp, education-reference]
---

# yusong652/yade-mcp

> [!info] Small context
> YADE discrete element method (DEM) simulation: search API docs, run code via a REPL or background tasks, monitor progress and review task history.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [yusong652/yade-mcp](https://github.com/yusong652/yade-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
YADE discrete element method (DEM) simulation: search API docs, run code via a REPL or background tasks, monitor progress and review task history.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "yusong652 - yade-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
