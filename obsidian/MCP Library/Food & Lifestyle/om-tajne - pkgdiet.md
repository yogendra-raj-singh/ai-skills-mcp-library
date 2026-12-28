---
type: mcp
category: Food & Lifestyle
name: om-tajne/pkgdiet
repo: om-tajne/pkgdiet
official: false
source: https://github.com/om-tajne/pkgdiet
tags: [mcp, food-lifestyle]
---

# om-tajne/pkgdiet

> [!info] Small context
> AST-based dependency analyzer: flags unused packages, calculates actual install sizes and detects unmaintained dependencies.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [om-tajne/pkgdiet](https://github.com/om-tajne/pkgdiet)
- **Official / reference server:** —
- **Listed under:** Developer Tools

## What it does
AST-based dependency analyzer: flags unused packages, calculates actual install sizes and detects unmaintained dependencies.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "om-tajne - pkgdiet": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
