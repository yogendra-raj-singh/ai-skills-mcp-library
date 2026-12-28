---
type: mcp
category: Communication & Translation
name: canvora/canvora-mcp
repo: canvora/canvora-mcp
official: true
source: https://github.com/canvora/canvora-mcp
tags: [mcp, communication-translation]
---

# canvora/canvora-mcp

> [!info] Small context
> Official Canvora server: turn any idea, URL, doc, or PDF into on-brand posts, carousels, decks, and ads in 100+ formats, native in 150+ languages. Brand kits, editing, localization, PDF/PPTX export. Remote (OAuth) or local stdio bridge with an API key; free tier.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [canvora/canvora-mcp](https://github.com/canvora/canvora-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Marketing

## What it does
Official Canvora server: turn any idea, URL, doc, or PDF into on-brand posts, carousels, decks, and ads in 100+ formats, native in 150+ languages. Brand kits, editing, localization, PDF/PPTX export. Remote (OAuth) or local stdio bridge with an API key; free tier.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "canvora - canvora-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
