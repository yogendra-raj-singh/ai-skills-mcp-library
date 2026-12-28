---
type: mcp
category: Search & Browsing
name: pepabo/muumuu-domain-mcp
repo: pepabo/muumuu-domain-mcp
official: true
source: https://github.com/pepabo/muumuu-domain-mcp
tags: [mcp, search-browsing]
---

# pepabo/muumuu-domain-mcp

> [!info] Small context
> Search and register Muumuu Domain (GMO Pepabo) domains, manage owned domains and contracts, and configure DNS records.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [pepabo/muumuu-domain-mcp](https://github.com/pepabo/muumuu-domain-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Search and register Muumuu Domain (GMO Pepabo) domains, manage owned domains and contracts, and configure DNS records.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pepabo - muumuu-domain-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
