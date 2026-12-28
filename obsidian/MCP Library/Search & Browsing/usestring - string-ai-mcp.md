---
type: mcp
category: Search & Browsing
name: usestring/string-ai-mcp
repo: usestring/string-ai-mcp
official: true
source: https://github.com/usestring/string-ai-mcp
tags: [mcp, search-browsing]
---

# usestring/string-ai-mcp

> [!info] Small context
> Search the web, fetch URLs and map sites as clean Markdown, getting past anti-bot blocks.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [usestring/string-ai-mcp](https://github.com/usestring/string-ai-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Search the web, fetch URLs and map sites as clean Markdown, getting past anti-bot blocks.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "usestring - string-ai-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
