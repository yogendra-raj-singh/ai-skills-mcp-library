---
type: mcp
category: Search & Browsing
name: devflowinc/trieve
repo: devflowinc/trieve
official: true
source: https://github.com/devflowinc/trieve/tree/main/clients/mcp-server
tags: [mcp, search-browsing]
---

# devflowinc/trieve

> [!info] Small context
> Crawl, embed, chunk, search and retrieve information from datasets through Trieve.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [devflowinc/trieve](https://github.com/devflowinc/trieve/tree/main/clients/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Crawl, embed, chunk, search and retrieve information from datasets through Trieve.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "devflowinc - trieve": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
