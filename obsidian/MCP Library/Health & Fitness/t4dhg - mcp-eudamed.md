---
type: mcp
category: Health & Fitness
name: t4dhg/mcp-eudamed
repo: t4dhg/mcp-eudamed
official: false
source: https://github.com/t4dhg/mcp-eudamed
tags: [mcp, health-fitness]
---

# t4dhg/mcp-eudamed

> [!info] Small context
> Read-only search of EU medical device and economic operator records, with source links and an evidence checklist. No API key required.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [t4dhg/mcp-eudamed](https://github.com/t4dhg/mcp-eudamed)
- **Official / reference server:** —
- **Listed under:** Health & Wellness

## What it does
Read-only search of EU medical device and economic operator records, with source links and an evidence checklist. No API key required.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "t4dhg - mcp-eudamed": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
