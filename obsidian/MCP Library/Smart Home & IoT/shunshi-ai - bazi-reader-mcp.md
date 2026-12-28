---
type: mcp
category: Smart Home & IoT
name: shunshi-ai/bazi-reader-mcp
repo: shunshi-ai/bazi-reader-mcp
official: false
source: https://github.com/shunshi-ai/bazi-reader-mcp
tags: [mcp, smart-home-iot]
---

# shunshi-ai/bazi-reader-mcp

> [!info] Small context
> Bazi (Four Pillars) charting with true solar time correction and output in Chinese, English, Japanese and Korean.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [shunshi-ai/bazi-reader-mcp](https://github.com/shunshi-ai/bazi-reader-mcp)
- **Official / reference server:** —
- **Listed under:** Art & Culture

## What it does
Bazi (Four Pillars) charting with true solar time correction and output in Chinese, English, Japanese and Korean.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "shunshi-ai - bazi-reader-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
