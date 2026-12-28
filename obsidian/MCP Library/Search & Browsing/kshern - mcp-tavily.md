---
type: mcp
category: Search & Browsing
name: kshern/mcp-tavily
repo: kshern/mcp-tavily
official: false
source: https://github.com/kshern/mcp-tavily.git
tags: [mcp, search-browsing]
---

# kshern/mcp-tavily

> [!info] Small context
> Search via the Tavily AI search API.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [kshern/mcp-tavily](https://github.com/kshern/mcp-tavily.git)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Search via the Tavily AI search API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kshern - mcp-tavily": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
