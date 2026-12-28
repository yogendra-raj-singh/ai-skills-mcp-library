---
type: mcp
category: Local System & Desktop
name: LukeLamb/claude-terminal-mcp
repo: LukeLamb/claude-terminal-mcp
official: false
source: https://github.com/LukeLamb/claude-terminal-mcp
tags: [mcp, local-system-desktop]
---

# LukeLamb/claude-terminal-mcp

> [!info] Small context
> Terminal, filesystem and background-job tools for Linux and macOS.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [LukeLamb/claude-terminal-mcp](https://github.com/LukeLamb/claude-terminal-mcp)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Terminal, filesystem and background-job tools for Linux and macOS.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lukelamb - claude-terminal-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
