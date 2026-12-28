---
type: mcp
category: Developer Tools & Git
name: allxsmith/bestax
repo: allxsmith/bestax
official: true
source: https://github.com/allxsmith/bestax/tree/main/bestax-mcp
tags: [mcp, developer-tools-git]
---

# allxsmith/bestax

> [!info] Small context
> Gives agents props, examples and CSS variables for the Bestax React component library (Bulma v1). Runs offline.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [allxsmith/bestax](https://github.com/allxsmith/bestax/tree/main/bestax-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Gives agents props, examples and CSS variables for the Bestax React component library (Bulma v1). Runs offline.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "allxsmith - bestax": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
