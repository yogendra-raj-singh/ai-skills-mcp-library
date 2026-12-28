---
type: mcp
category: Tasks & Project Management
name: tengolabs/killbottleneck
repo: tengolabs/killbottleneck
official: false
source: https://github.com/tengolabs/killbottleneck
tags: [mcp, tasks-project-management]
---

# tengolabs/killbottleneck

> [!info] Small context
> Self-hosted killBottleneck goal and process maps: agents create and update nodes, manage tasks and automation rules and read the org structure.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [tengolabs/killbottleneck](https://github.com/tengolabs/killbottleneck)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Self-hosted killBottleneck goal and process maps: agents create and update nodes, manage tasks and automation rules and read the org structure.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tengolabs - killbottleneck": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
