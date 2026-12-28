---
type: mcp
category: Smart Home & IoT
name: ahmed-khalil-hafsi/P2Predict
repo: ahmed-khalil-hafsi/P2Predict
official: false
source: https://github.com/ahmed-khalil-hafsi/P2Predict
tags: [mcp, smart-home-iot]
---

# ahmed-khalil-hafsi/P2Predict

> [!info] Small context
> Local price benchmarking trained on your purchasing history: predict part costs, attribute them to spec and supplier drivers and get a likely price range.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [ahmed-khalil-hafsi/P2Predict](https://github.com/ahmed-khalil-hafsi/P2Predict)
- **Official / reference server:** —
- **Listed under:** Industrial & IoT

## What it does
Local price benchmarking trained on your purchasing history: predict part costs, attribute them to spec and supplier drivers and get a likely price range.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ahmed-khalil-hafsi - p2predict": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
