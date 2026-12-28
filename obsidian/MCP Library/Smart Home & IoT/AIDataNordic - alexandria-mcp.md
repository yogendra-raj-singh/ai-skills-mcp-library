---
type: mcp
category: Smart Home & IoT
name: AIDataNordic/alexandria-mcp
repo: AIDataNordic/alexandria-mcp
official: false
source: https://github.com/AIDataNordic/alexandria-mcp
tags: [mcp, smart-home-iot]
---

# AIDataNordic/alexandria-mcp

> [!info] Small context
> Semantic search over classical philosophy and humanities works.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [AIDataNordic/alexandria-mcp](https://github.com/AIDataNordic/alexandria-mcp)
- **Official / reference server:** —
- **Listed under:** Art & Culture

## What it does
Semantic search over classical philosophy and humanities works.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "aidatanordic - alexandria-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
