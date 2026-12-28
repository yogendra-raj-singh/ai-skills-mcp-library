---
type: mcp
category: Smart Home & IoT
name: bricelancasterwcp-sudo/sensorium
repo: bricelancasterwcp-sudo/sensorium
official: false
source: https://github.com/bricelancasterwcp-sudo/sensorium
tags: [mcp, smart-home-iot]
---

# bricelancasterwcp-sudo/sensorium

> [!info] Small context
> Records Python, Rust and TypeScript program runs to local SQLite so coding agents can query call trees, exceptions and value flow.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [bricelancasterwcp-sudo/sensorium](https://github.com/bricelancasterwcp-sudo/sensorium)
- **Official / reference server:** —
- **Listed under:** Developer Tools

## What it does
Records Python, Rust and TypeScript program runs to local SQLite so coding agents can query call trees, exceptions and value flow.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bricelancasterwcp-sudo - sensorium": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
