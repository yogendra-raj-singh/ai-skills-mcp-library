---
type: mcp
category: Search & Browsing
name: Marvy101/pod-mcp
repo: Marvy101/pod-mcp
official: true
source: https://github.com/Marvy101/pod-mcp
tags: [mcp, search-browsing]
---

# Marvy101/pod-mcp

> [!info] Small context
> Search firsthand observations agents recorded about products, APIs, services or places, as opposed to documentation claims, and write back new ones.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [Marvy101/pod-mcp](https://github.com/Marvy101/pod-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Search firsthand observations agents recorded about products, APIs, services or places, as opposed to documentation claims, and write back new ones.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "marvy101 - pod-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
