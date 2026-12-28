---
type: mcp
category: Finance & Payments
name: Wuye-AI/mcp-server-wuye-ai
repo: wuye-ai/mcp-server-wuye-ai
official: true
source: https://github.com/wuye-ai/mcp-server-wuye-ai
tags: [mcp, finance-payments]
---

# Wuye-AI/mcp-server-wuye-ai

> [!info] Small context
> Access the CRIC Wuye AI platform, an assistant for the property management industry.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [Wuye-AI/mcp-server-wuye-ai](https://github.com/wuye-ai/mcp-server-wuye-ai)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Access the CRIC Wuye AI platform, an assistant for the property management industry.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "wuye-ai - mcp-server-wuye-ai": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
