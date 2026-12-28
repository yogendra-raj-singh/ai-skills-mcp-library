---
type: mcp
category: Search & Browsing
name: ac3xx/mcp-servers-kagi
repo: ac3xx/mcp-servers-kagi
official: false
source: https://github.com/ac3xx/mcp-servers-kagi
tags: [mcp, search-browsing]
---

# ac3xx/mcp-servers-kagi

> [!info] Small context
> Kagi search API integration.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [ac3xx/mcp-servers-kagi](https://github.com/ac3xx/mcp-servers-kagi)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Kagi search API integration.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ac3xx - mcp-servers-kagi": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
