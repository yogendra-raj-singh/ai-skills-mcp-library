---
type: mcp
category: Notes & Knowledge
name: Destrayon/Connapse
repo: Destrayon/Connapse
official: false
source: https://github.com/Destrayon/Connapse
tags: [mcp, notes-knowledge]
---

# Destrayon/Connapse

> [!info] Small context
> Self-hosted knowledge backend for agents with hybrid vector and keyword search and container-isolated indexes.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [Destrayon/Connapse](https://github.com/Destrayon/Connapse)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Self-hosted knowledge backend for agents with hybrid vector and keyword search and container-isolated indexes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "destrayon - connapse": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
