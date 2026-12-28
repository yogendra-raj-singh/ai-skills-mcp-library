---
type: mcp
category: Education & Reference
name: wedo911/citeguard
repo: wedo911/citeguard
official: false
source: https://github.com/wedo911/citeguard
tags: [mcp, education-reference]
---

# wedo911/citeguard

> [!info] Small context
> Check citations against Crossref for retractions, corrections or expressions of concern before they go into a paper, summary or review.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [wedo911/citeguard](https://github.com/wedo911/citeguard)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Check citations against Crossref for retractions, corrections or expressions of concern before they go into a paper, summary or review.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "wedo911 - citeguard": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
