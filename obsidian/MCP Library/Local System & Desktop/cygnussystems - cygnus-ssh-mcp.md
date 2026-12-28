---
type: mcp
category: Local System & Desktop
name: cygnussystems/cygnus-ssh-mcp
repo: cygnussystems/cygnus-ssh-mcp
official: false
source: https://github.com/cygnussystems/cygnus-ssh-mcp
tags: [mcp, local-system-desktop]
---

# cygnussystems/cygnus-ssh-mcp

> [!info] Small context
> SSH control of remote Linux, macOS and Windows servers: line-level file editing, background tasks, sudo, host aliases, and directory and archive operations.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [cygnussystems/cygnus-ssh-mcp](https://github.com/cygnussystems/cygnus-ssh-mcp)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
SSH control of remote Linux, macOS and Windows servers: line-level file editing, background tasks, sudo, host aliases, and directory and archive operations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cygnussystems - cygnus-ssh-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
