---
type: mcp
category: Local System & Desktop
name: SunnyLich/OpenWand
repo: SunnyLich/OpenWand
official: false
source: https://github.com/SunnyLich/OpenWand
tags: [mcp, local-system-desktop]
---

# SunnyLich/OpenWand

> [!info] Small context
> Read-only desktop context through OpenWand: current selection, clipboard, active window, browser page and screen.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [SunnyLich/OpenWand](https://github.com/SunnyLich/OpenWand)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
Read-only desktop context through OpenWand: current selection, clipboard, active window, browser page and screen.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sunnylich - openwand": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
