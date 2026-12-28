---
type: mcp
category: Local System & Desktop
name: laszlopere/mcp-tmux
repo: laszlopere/mcp-tmux
official: false
source: https://github.com/laszlopere/mcp-tmux
tags: [mcp, local-system-desktop]
---

# laszlopere/mcp-tmux

> [!info] Small context
> Drive tmux locally or over SSH: sessions, windows, panes, keystrokes, pane capture and raw commands, with shared sessions for pair programming.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [laszlopere/mcp-tmux](https://github.com/laszlopere/mcp-tmux)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Drive tmux locally or over SSH: sessions, windows, panes, keystrokes, pane capture and raw commands, with shared sessions for pair programming.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "laszlopere - mcp-tmux": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
