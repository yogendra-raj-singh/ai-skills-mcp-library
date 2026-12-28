---
type: mcp
category: Notes & Knowledge
name: vasylenko/claude-desktop-extension-bear-notes
repo: vasylenko/claude-desktop-extension-bear-notes
official: false
source: https://github.com/vasylenko/claude-desktop-extension-bear-notes
tags: [mcp, notes-knowledge]
---

# vasylenko/claude-desktop-extension-bear-notes

> [!info] Small context
> Search, read, create and update Bear notes locally.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [vasylenko/claude-desktop-extension-bear-notes](https://github.com/vasylenko/claude-desktop-extension-bear-notes)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Search, read, create and update Bear notes locally.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "vasylenko - claude-desktop-extension-bear-notes": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
