---
type: mcp
category: Smart Home & IoT
name: fatenava/fatenava-mcp
repo: fatenava/fatenava-mcp
official: true
source: https://github.com/fatenava/fatenava-mcp
tags: [mcp, smart-home-iot]
---

# fatenava/fatenava-mcp

> [!info] Small context
> Destiny charting: BaZi, Zi Wei Dou Shu and Western astrology natal charts, with true solar time correction and Chinese, English, Japanese and Korean input.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [fatenava/fatenava-mcp](https://github.com/fatenava/fatenava-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Art & Culture

## What it does
Destiny charting: BaZi, Zi Wei Dou Shu and Western astrology natal charts, with true solar time correction and Chinese, English, Japanese and Korean input.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "fatenava - fatenava-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
