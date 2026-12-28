---
type: mcp
category: Food & Lifestyle
name: Trainzilla/tzilla-mcp
repo: Trainzilla/tzilla-mcp
official: false
source: https://github.com/Trainzilla/tzilla-mcp
tags: [mcp, food-lifestyle]
---

# Trainzilla/tzilla-mcp

> [!info] Small context
> Trainzilla for personal trainers: manage clients, workout and diet plans, check-ins, habits, sessions and billing (hosted OAuth endpoint or local).

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [Trainzilla/tzilla-mcp](https://github.com/Trainzilla/tzilla-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Trainzilla for personal trainers: manage clients, workout and diet plans, check-ins, habits, sessions and billing (hosted OAuth endpoint or local).

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "trainzilla - tzilla-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
