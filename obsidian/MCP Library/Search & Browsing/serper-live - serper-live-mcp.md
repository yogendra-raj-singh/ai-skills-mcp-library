---
type: mcp
category: Search & Browsing
name: serper-live/serper-live-mcp
repo: serper-live/serper-live-mcp
official: true
source: https://github.com/serper-live/serper-live-mcp
tags: [mcp, search-browsing]
---

# serper-live/serper-live-mcp

> [!info] Small context
> Live Google search via the Serper.live SERP API: organic results with positions for a country, language and device, a domain's rank for a keyword, and the open markets. Every search is fresh, usually 2–3 seconds per page.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [serper-live/serper-live-mcp](https://github.com/serper-live/serper-live-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Live Google search via the Serper.live SERP API: organic results with positions for a country, language and device, a domain's rank for a keyword, and the open markets. Every search is fresh, usually 2–3 seconds per page.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "serper-live - serper-live-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
