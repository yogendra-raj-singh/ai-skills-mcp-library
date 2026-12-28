---
type: mcp
category: Local System & Desktop
name: Dominic-DK/askew-mcp
repo: Dominic-DK/askew-mcp
official: false
source: https://github.com/Dominic-DK/askew-mcp
tags: [mcp, local-system-desktop]
---

# Dominic-DK/askew-mcp

> [!info] Small context
> Run Apple Shortcuts on an iPhone, iPad or Mac (even locked), send lock-screen notifications and receive device events over an end-to-end encrypted relay.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [Dominic-DK/askew-mcp](https://github.com/Dominic-DK/askew-mcp)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
Run Apple Shortcuts on an iPhone, iPad or Mac (even locked), send lock-screen notifications and receive device events over an end-to-end encrypted relay.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dominic-dk - askew-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
