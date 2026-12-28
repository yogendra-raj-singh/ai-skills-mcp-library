---
type: mcp
category: Tasks & Project Management
name: layergen/eodly-mcp
repo: layergen/eodly-mcp
official: false
source: https://github.com/layergen/eodly-mcp
tags: [mcp, tasks-project-management]
---

# layergen/eodly-mcp

> [!info] Small context
> Read your team's end-of-day reports in Eodly: who shipped with GitHub and Linear proof, who is silent, who is slipping, plus the team roster.

- **Category:** [[00 - Tasks & Project Management Index]]
- **Source:** [layergen/eodly-mcp](https://github.com/layergen/eodly-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Read your team's end-of-day reports in Eodly: who shipped with GitHub and Linear proof, who is silent, who is slipping, plus the team roster.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "layergen - eodly-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
