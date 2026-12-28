---
type: mcp
category: Productivity & Office
name: officialdropspot/dropspot-mcp
repo: officialdropspot/dropspot-mcp
official: true
source: https://github.com/officialdropspot/dropspot-mcp
tags: [mcp, productivity-office]
---

# officialdropspot/dropspot-mcp

> [!info] Small context
> Drop Spot](https://godropspot.com): passwordless client document intake, checklist tracking, automated follow-up reminders, client directory CSV import/export, and 1-click file reviews (`npx -y @dropspot/mcp`).

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [officialdropspot/dropspot-mcp](https://github.com/officialdropspot/dropspot-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
Drop Spot](https://godropspot.com): passwordless client document intake, checklist tracking, automated follow-up reminders, client directory CSV import/export, and 1-click file reviews (`npx -y @dropspot/mcp`).

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "officialdropspot - dropspot-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
