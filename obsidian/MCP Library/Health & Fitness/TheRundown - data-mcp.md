---
type: mcp
category: Health & Fitness
name: TheRundown/data-mcp
repo: TheRundown/data-mcp
official: true
source: https://github.com/TheRundown/data-mcp
tags: [mcp, health-fitness]
---

# TheRundown/data-mcp

> [!info] Small context
> Read-only TheRundown data for sports, markets, affiliates, events, futures and open main-line odds.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [TheRundown/data-mcp](https://github.com/TheRundown/data-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Sports

## What it does
Read-only TheRundown data for sports, markets, affiliates, events, futures and open main-line odds.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "therundown - data-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
