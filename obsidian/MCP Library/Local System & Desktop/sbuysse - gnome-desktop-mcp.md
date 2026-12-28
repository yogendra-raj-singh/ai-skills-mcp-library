---
type: mcp
category: Local System & Desktop
name: sbuysse/gnome-desktop-mcp
repo: sbuysse/gnome-desktop-mcp
official: false
source: https://github.com/sbuysse/gnome-desktop-mcp
tags: [mcp, local-system-desktop]
---

# sbuysse/gnome-desktop-mcp

> [!info] Small context
> GNOME desktop automation via D-Bus: screenshots, window management, mouse and keyboard input, clipboard, workspaces and notifications on GNOME 45 to 49.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [sbuysse/gnome-desktop-mcp](https://github.com/sbuysse/gnome-desktop-mcp)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
GNOME desktop automation via D-Bus: screenshots, window management, mouse and keyboard input, clipboard, workspaces and notifications on GNOME 45 to 49.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sbuysse - gnome-desktop-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
