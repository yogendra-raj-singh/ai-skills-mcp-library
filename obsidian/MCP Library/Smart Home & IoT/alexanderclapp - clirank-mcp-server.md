---
type: mcp
category: Smart Home & IoT
name: alexanderclapp/clirank-mcp-server
repo: alexanderclapp/clirank-mcp-server
official: false
source: https://github.com/alexanderclapp/clirank-mcp-server
tags: [mcp, smart-home-iot]
---

# alexanderclapp/clirank-mcp-server

> [!info] Small context
> CLIRank API intelligence for coding agents: discover, compare and get recommendations for APIs scored on agent-friendliness.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [alexanderclapp/clirank-mcp-server](https://github.com/alexanderclapp/clirank-mcp-server)
- **Official / reference server:** —
- **Listed under:** Aggregators

## What it does
CLIRank API intelligence for coding agents: discover, compare and get recommendations for APIs scored on agent-friendliness.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alexanderclapp - clirank-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
