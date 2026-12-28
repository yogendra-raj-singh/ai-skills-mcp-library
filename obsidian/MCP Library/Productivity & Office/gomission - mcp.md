---
type: mcp
category: Productivity & Office
name: gomission/mcp
repo: gomission/mcp
official: false
source: https://github.com/gomission/mcp
tags: [mcp, productivity-office]
---

# gomission/mcp

> [!info] Small context
> Mission's MCP proxy holds consequential tool calls before execution and records the exact action for review.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [gomission/mcp](https://github.com/gomission/mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Mission's MCP proxy holds consequential tool calls before execution and records the exact action for review.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gomission - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
