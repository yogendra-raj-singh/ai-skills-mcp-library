---
type: mcp
category: Local System & Desktop
name: raychao-oao/pty-mcp
repo: raychao-oao/pty-mcp
official: false
source: https://github.com/raychao-oao/pty-mcp
tags: [mcp, local-system-desktop]
---

# raychao-oao/pty-mcp

> [!info] Small context
> Interactive PTY sessions for AI agents: local shells, persistent SSH sessions with attach/detach, and serial ports.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [raychao-oao/pty-mcp](https://github.com/raychao-oao/pty-mcp)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Interactive PTY sessions for AI agents: local shells, persistent SSH sessions with attach/detach, and serial ports.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "raychao-oao - pty-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
