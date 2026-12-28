---
type: mcp
category: Education & Reference
name: thevibepreneur/gapbase-mcp
repo: thevibepreneur/gapbase-mcp
official: false
source: https://github.com/thevibepreneur/gapbase-mcp
tags: [mcp, education-reference]
---

# thevibepreneur/gapbase-mcp

> [!info] Small context
> Search a database of startup gaps by industry, role or keyword, each with the pain point, solution direction and a blueprint link. Works offline.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [thevibepreneur/gapbase-mcp](https://github.com/thevibepreneur/gapbase-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Search a database of startup gaps by industry, role or keyword, each with the pain point, solution direction and a blueprint link. Works offline.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "thevibepreneur - gapbase-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
