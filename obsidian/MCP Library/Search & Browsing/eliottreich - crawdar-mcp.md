---
type: mcp
category: Search & Browsing
name: eliottreich/crawdar-mcp
repo: eliottreich/crawdar-mcp
official: true
source: https://github.com/eliottreich/crawdar-mcp
tags: [mcp, search-browsing]
---

# eliottreich/crawdar-mcp

> [!info] Small context
> Evidence-backed business discovery and lead-list research: search by brief or criteria, inspect qualification evidence and exclusions, and export results.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [eliottreich/crawdar-mcp](https://github.com/eliottreich/crawdar-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Evidence-backed business discovery and lead-list research: search by brief or criteria, inspect qualification evidence and exclusions, and export results.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "eliottreich - crawdar-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
