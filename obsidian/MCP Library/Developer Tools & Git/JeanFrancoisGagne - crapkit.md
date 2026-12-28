---
type: mcp
category: Developer Tools & Git
name: JeanFrancoisGagne/crapkit
repo: JeanFrancoisGagne/crapkit
official: true
source: https://github.com/JeanFrancoisGagne/crapkit
tags: [mcp, developer-tools-git]
---

# JeanFrancoisGagne/crapkit

> [!info] Small context
> Read-only per-function CRAP scores (complexity and coverage) that point to the worst function to fix next, with uncovered lines and near-duplicates.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [JeanFrancoisGagne/crapkit](https://github.com/JeanFrancoisGagne/crapkit)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Read-only per-function CRAP scores (complexity and coverage) that point to the worst function to fix next, with uncovered lines and near-duplicates.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jeanfrancoisgagne - crapkit": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
