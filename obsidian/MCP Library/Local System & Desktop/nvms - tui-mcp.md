---
type: mcp
category: Local System & Desktop
name: nvms/tui-mcp
repo: nvms/tui-mcp
official: false
source: https://github.com/nvms/tui-mcp
tags: [mcp, local-system-desktop]
---

# nvms/tui-mcp

> [!info] Small context
> Launch, screenshot and interact with any TUI app.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [nvms/tui-mcp](https://github.com/nvms/tui-mcp)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Launch, screenshot and interact with any TUI app.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "nvms - tui-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
