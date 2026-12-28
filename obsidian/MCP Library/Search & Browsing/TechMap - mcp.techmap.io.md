---
type: mcp
category: Search & Browsing
name: TechMap/mcp.techmap.io
repo: TechMap/mcp.techmap.io
official: true
source: https://github.com/TechMap/mcp.techmap.io
tags: [mcp, search-browsing]
---

# TechMap/mcp.techmap.io

> [!info] Small context
> Search and count job postings from 185 sources in 250 countries (~8M new per month) via Techmap's Jobs API; filters for title, skills, company, city, remote/hybrid, salary and posting date.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [TechMap/mcp.techmap.io](https://github.com/TechMap/mcp.techmap.io)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Search and count job postings from 185 sources in 250 countries (~8M new per month) via Techmap's Jobs API; filters for title, skills, company, city, remote/hybrid, salary and posting date.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "techmap - mcp.techmap.io": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
