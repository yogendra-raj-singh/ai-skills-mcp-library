---
type: mcp
category: Web Scraping & Automation
name: Dumpling-AI/mcp-server-dumplingai
repo: Dumpling-AI/mcp-server-dumplingai
official: true
source: https://github.com/Dumpling-AI/mcp-server-dumplingai
tags: [mcp, web-scraping-automation]
---

# Dumpling-AI/mcp-server-dumplingai

> [!info] Small context
> Access Dumpling AI's data, web scraping and document conversion APIs.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [Dumpling-AI/mcp-server-dumplingai](https://github.com/Dumpling-AI/mcp-server-dumplingai)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Access Dumpling AI's data, web scraping and document conversion APIs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dumpling-ai - mcp-server-dumplingai": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
