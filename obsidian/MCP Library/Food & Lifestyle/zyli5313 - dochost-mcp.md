---
type: mcp
category: Food & Lifestyle
name: zyli5313/dochost-mcp
repo: zyli5313/dochost-mcp
official: false
source: https://github.com/zyli5313/dochost-mcp
tags: [mcp, food-lifestyle]
---

# zyli5313/dochost-mcp

> [!info] Small context
> Publish Markdown or HTML to a public shareable link, served script-free from a separate cookieless origin.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [zyli5313/dochost-mcp](https://github.com/zyli5313/dochost-mcp)
- **Official / reference server:** —
- **Listed under:** Cloud Platforms

## What it does
Publish Markdown or HTML to a public shareable link, served script-free from a separate cookieless origin.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "zyli5313 - dochost-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
