---
type: mcp
category: Local System & Desktop
name: dockndevai/mcp-macos
repo: dockndevai/mcp-macos
official: false
source: https://github.com/dockndevai/mcp-macos
tags: [mcp, local-system-desktop]
---

# dockndevai/mcp-macos

> [!info] Small context
> Read-only-by-default Mac control: files, processes, screenshots and clipboard, with opt-in allowlisted shell commands, AppleScript and GUI input.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [dockndevai/mcp-macos](https://github.com/dockndevai/mcp-macos)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
Read-only-by-default Mac control: files, processes, screenshots and clipboard, with opt-in allowlisted shell commands, AppleScript and GUI input.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dockndevai - mcp-macos": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
