---
type: mcp
category: Web Scraping & Automation
name: mrslbt/rippr
repo: mrslbt/rippr
official: false
source: https://github.com/mrslbt/rippr
tags: [mcp, web-scraping-automation]
---

# mrslbt/rippr

> [!info] Small context
> Extract YouTube transcripts as clean text, with timestamps, or as structured JSON.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [mrslbt/rippr](https://github.com/mrslbt/rippr)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Extract YouTube transcripts as clean text, with timestamps, or as structured JSON.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mrslbt - rippr": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
