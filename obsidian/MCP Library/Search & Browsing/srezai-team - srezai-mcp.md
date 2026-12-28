---
type: mcp
category: Search & Browsing
name: srezai-team/srezai-mcp
repo: srezai-team/srezai-mcp
official: true
source: https://github.com/srezai-team/srezai-mcp
tags: [mcp, search-browsing]
---

# srezai-team/srezai-mcp

> [!info] Small context
> Web and image search, page reading as Markdown, browser-rendered screenshots, schema-based extraction and deep research, with strong Russian web coverage.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [srezai-team/srezai-mcp](https://github.com/srezai-team/srezai-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Web and image search, page reading as Markdown, browser-rendered screenshots, schema-based extraction and deep research, with strong Russian web coverage.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "srezai-team - srezai-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
