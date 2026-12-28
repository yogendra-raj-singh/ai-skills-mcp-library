---
type: mcp
category: Smart Home & IoT
name: alexsu1212/freebazi-mcp
repo: alexsu1212/freebazi-mcp
official: false
source: https://github.com/alexsu1212/freebazi-mcp
tags: [mcp, smart-home-iot]
---

# alexsu1212/freebazi-mcp

> [!info] Small context
> Offline Bazi (Four Pillars) charts with True Solar Time: Day Master, Ten Gods, hidden stems, Na Yin, Shen Sha, branch relations and Da Yun luck pillars.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [alexsu1212/freebazi-mcp](https://github.com/alexsu1212/freebazi-mcp)
- **Official / reference server:** —
- **Listed under:** Spirituality & Esoterica

## What it does
Offline Bazi (Four Pillars) charts with True Solar Time: Day Master, Ten Gods, hidden stems, Na Yin, Shen Sha, branch relations and Da Yun luck pillars.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alexsu1212 - freebazi-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
