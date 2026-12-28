---
type: mcp
category: Health & Fitness
name: Milofax/xert-mcp
repo: Milofax/xert-mcp
official: false
source: https://github.com/Milofax/xert-mcp
tags: [mcp, health-fitness]
---

# Milofax/xert-mcp

> [!info] Small context
> XERT cycling analytics: fitness signature (FTP, HIE, PP), training status, workouts, activities with XSS metrics and MPA analysis.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [Milofax/xert-mcp](https://github.com/Milofax/xert-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
XERT cycling analytics: fitness signature (FTP, HIE, PP), training status, workouts, activities with XSS metrics and MPA analysis.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "milofax - xert-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
