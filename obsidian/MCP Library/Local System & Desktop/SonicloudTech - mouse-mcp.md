---
type: mcp
category: Local System & Desktop
name: SonicloudTech/mouse-mcp
repo: SonicloudTech/mouse-mcp
official: false
source: https://github.com/SonicloudTech/mouse-mcp
tags: [mcp, local-system-desktop]
---

# SonicloudTech/mouse-mcp

> [!info] Small context
> Hardware USB HID mouse control and optional voice dictation for AI agents on Windows x64; requires compatible uMouse hardware/firmware and Node.js 22 x64.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [SonicloudTech/mouse-mcp](https://github.com/SonicloudTech/mouse-mcp)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
Hardware USB HID mouse control and optional voice dictation for AI agents on Windows x64; requires compatible uMouse hardware/firmware and Node.js 22 x64.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sonicloudtech - mouse-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
