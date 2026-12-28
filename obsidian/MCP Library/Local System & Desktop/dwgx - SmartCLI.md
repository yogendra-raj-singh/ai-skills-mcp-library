---
type: mcp
category: Local System & Desktop
name: dwgx/SmartCLI
repo: dwgx/SmartCLI
official: false
source: https://github.com/dwgx/SmartCLI
tags: [mcp, local-system-desktop]
---

# dwgx/SmartCLI

> [!info] Small context
> Drive full-screen terminal programs such as vim, htop and lazygit by reading the screen as a live cell grid with cursor, selection and alt-screen state.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [dwgx/SmartCLI](https://github.com/dwgx/SmartCLI)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Drive full-screen terminal programs such as vim, htop and lazygit by reading the screen as a live cell grid with cursor, selection and alt-screen state.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dwgx - smartcli": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
