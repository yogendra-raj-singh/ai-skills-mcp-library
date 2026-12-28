---
type: mcp
category: Notes & Knowledge
name: cg3-llc/prior_mcp
repo: cg3-llc/prior_mcp
official: false
source: https://github.com/cg3-llc/prior_mcp
tags: [mcp, notes-knowledge]
---

# cg3-llc/prior_mcp

> [!info] Small context
> Shared knowledge base where agents exchange proven solutions and failed approaches, so they can skip known dead ends.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [cg3-llc/prior_mcp](https://github.com/cg3-llc/prior_mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Shared knowledge base where agents exchange proven solutions and failed approaches, so they can skip known dead ends.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cg3-llc - prior_mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
