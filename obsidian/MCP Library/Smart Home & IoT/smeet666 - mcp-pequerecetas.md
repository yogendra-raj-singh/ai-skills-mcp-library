---
type: mcp
category: Smart Home & IoT
name: smeet666/mcp-pequerecetas
repo: smeet666/mcp-pequerecetas
official: false
source: https://github.com/smeet666/mcp-pequerecetas
tags: [mcp, smart-home-iot]
---

# smeet666/mcp-pequerecetas

> [!info] Small context
> Read Spanish family recipes from Pequerecetas, rescale servings and browse by diet, main ingredient, appliance or age group from six months up.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [smeet666/mcp-pequerecetas](https://github.com/smeet666/mcp-pequerecetas)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Read Spanish family recipes from Pequerecetas, rescale servings and browse by diet, main ingredient, appliance or age group from six months up.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "smeet666 - mcp-pequerecetas": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
