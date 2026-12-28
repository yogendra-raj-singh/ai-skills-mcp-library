---
type: mcp
category: Search & Browsing
name: us/crw
repo: us/crw
official: true
source: https://github.com/us/crw
tags: [mcp, search-browsing]
---

# us/crw

> [!info] Small context
> Self-hostable web crawler and search API (fastCRW): scraping, crawling, site mapping and SearXNG-backed search.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [us/crw](https://github.com/us/crw)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Self-hostable web crawler and search API (fastCRW): scraping, crawling, site mapping and SearXNG-backed search.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "us - crw": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
