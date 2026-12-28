---
type: mcp
category: Local System & Desktop
name: glasswarp/mcp-server
repo: glasswarp/mcp-server
official: false
source: https://github.com/glasswarp/mcp-server
tags: [mcp, local-system-desktop]
---

# glasswarp/mcp-server

> [!info] Small context
> See and control your own Windows PC locally or remotely: UIA and screenshot observation, clicking, typing, dragging, scrolling, launching apps and Live View.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [glasswarp/mcp-server](https://github.com/glasswarp/mcp-server)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
See and control your own Windows PC locally or remotely: UIA and screenshot observation, clicking, typing, dragging, scrolling, launching apps and Live View.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "glasswarp - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
