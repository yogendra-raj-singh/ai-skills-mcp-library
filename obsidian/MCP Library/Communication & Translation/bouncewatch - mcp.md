---
type: mcp
category: Communication & Translation
name: bouncewatch/mcp
repo: bouncewatch/mcp
official: true
source: https://github.com/bouncewatch/mcp
tags: [mcp, communication-translation]
---

# bouncewatch/mcp

> [!info] Small context
> Track company events such as funding, senior hires, partnerships and expansion, with dated, weighted signals, natural-language queries and watch alerts.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [bouncewatch/mcp](https://github.com/bouncewatch/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Customer Data Platforms

## What it does
Track company events such as funding, senior hires, partnerships and expansion, with dated, weighted signals, natural-language queries and watch alerts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bouncewatch - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
