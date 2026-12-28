---
type: mcp
category: Web Scraping & Automation
name: kehvinbehvin/json-mcp-filter
repo: kehvinbehvin/json-mcp-filter
official: false
source: https://github.com/kehvinbehvin/json-mcp-filter
tags: [mcp, web-scraping-automation]
---

# kehvinbehvin/json-mcp-filter

> [!info] Small context
> Query and extract only the needed parts of JSON files to keep LLM context small.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [kehvinbehvin/json-mcp-filter](https://github.com/kehvinbehvin/json-mcp-filter)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Query and extract only the needed parts of JSON files to keep LLM context small.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kehvinbehvin - json-mcp-filter": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
