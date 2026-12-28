---
type: mcp
category: Shopping & E-commerce
name: patchistry/patchistry-mcp-server
repo: patchistry/patchistry-mcp-server
official: false
source: https://github.com/patchistry/patchistry-mcp-server
tags: [mcp, shopping-e-commerce]
---

# patchistry/patchistry-mcp-server

> [!info] Small context
> Patchistry velcro-patch hat shop: browse hats and patches, get complete build recommendations and shipping info, and contact the brand.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [patchistry/patchistry-mcp-server](https://github.com/patchistry/patchistry-mcp-server)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Patchistry velcro-patch hat shop: browse hats and patches, get complete build recommendations and shipping info, and contact the brand.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "patchistry - patchistry-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
