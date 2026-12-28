---
type: mcp
category: Health & Fitness
name: davidmosiah/whoop-mcp
repo: davidmosiah/whoop-mcp
official: false
source: https://github.com/davidmosiah/whoop-mcp
tags: [mcp, health-fitness]
---

# davidmosiah/whoop-mcp

> [!info] Small context
> Local-first access to WHOOP recovery, HRV, sleep, strain and performance data, with tokens stored locally.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [davidmosiah/whoop-mcp](https://github.com/davidmosiah/whoop-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Local-first access to WHOOP recovery, HRV, sleep, strain and performance data, with tokens stored locally.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "davidmosiah - whoop-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
