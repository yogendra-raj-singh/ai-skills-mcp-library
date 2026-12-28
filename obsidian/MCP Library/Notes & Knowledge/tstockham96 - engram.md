---
type: mcp
category: Notes & Knowledge
name: tstockham96/engram
repo: tstockham96/engram
official: false
source: https://github.com/tstockham96/engram
tags: [mcp, notes-knowledge]
---

# tstockham96/engram

> [!info] Small context
> Agent memory with semantic recall, automatic consolidation, contradiction detection and a bi-temporal knowledge graph.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [tstockham96/engram](https://github.com/tstockham96/engram)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Agent memory with semantic recall, automatic consolidation, contradiction detection and a bi-temporal knowledge graph.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tstockham96 - engram": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
