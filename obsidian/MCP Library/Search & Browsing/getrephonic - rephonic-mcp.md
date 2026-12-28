---
type: mcp
category: Search & Browsing
name: getrephonic/rephonic-mcp
repo: getrephonic/rephonic-mcp
official: true
source: https://github.com/getrephonic/rephonic-mcp
tags: [mcp, search-browsing]
---

# getrephonic/rephonic-mcp

> [!info] Small context
> Search Rephonic podcast and episode data: listener estimates, demographics, contacts, transcripts, chart rankings, sponsors, reviews and audience overlap.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [getrephonic/rephonic-mcp](https://github.com/getrephonic/rephonic-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Search Rephonic podcast and episode data: listener estimates, demographics, contacts, transcripts, chart rankings, sponsors, reviews and audience overlap.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "getrephonic - rephonic-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
