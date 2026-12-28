---
type: mcp
category: Health & Fitness
name: willvelida/mcp-afl-server
repo: willvelida/mcp-afl-server
official: false
source: https://github.com/willvelida/mcp-afl-server
tags: [mcp, health-fitness]
---

# willvelida/mcp-afl-server

> [!info] Small context
> Australian Football League teams, ladder standings, results, tips and power rankings via the Squiggle API.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [willvelida/mcp-afl-server](https://github.com/willvelida/mcp-afl-server)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Australian Football League teams, ladder standings, results, tips and power rankings via the Squiggle API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "willvelida - mcp-afl-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
