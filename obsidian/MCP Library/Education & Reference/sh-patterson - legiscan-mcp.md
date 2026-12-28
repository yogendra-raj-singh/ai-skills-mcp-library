---
type: mcp
category: Education & Reference
name: sh-patterson/legiscan-mcp
repo: sh-patterson/legiscan-mcp
official: false
source: https://github.com/sh-patterson/legiscan-mcp
tags: [mcp, education-reference]
---

# sh-patterson/legiscan-mcp

> [!info] Small context
> Legislative data from all 50 US states and Congress via the LegiScan API: search bills, get full text, track votes and look up legislators.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [sh-patterson/legiscan-mcp](https://github.com/sh-patterson/legiscan-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Legislative data from all 50 US states and Congress via the LegiScan API: search bills, get full text, track votes and look up legislators.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sh-patterson - legiscan-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
