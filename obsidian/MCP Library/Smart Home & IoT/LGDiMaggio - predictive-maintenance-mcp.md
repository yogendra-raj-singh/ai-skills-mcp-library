---
type: mcp
category: Smart Home & IoT
name: LGDiMaggio/predictive-maintenance-mcp
repo: LGDiMaggio/predictive-maintenance-mcp
official: false
source: https://github.com/LGDiMaggio/predictive-maintenance-mcp
tags: [mcp, smart-home-iot]
---

# LGDiMaggio/predictive-maintenance-mcp

> [!info] Small context
> Industrial predictive maintenance: vibration analysis, bearing fault diagnosis (ISO 20816-3) and diagnostic reports.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [LGDiMaggio/predictive-maintenance-mcp](https://github.com/LGDiMaggio/predictive-maintenance-mcp)
- **Official / reference server:** —
- **Listed under:** Industrial & IoT

## What it does
Industrial predictive maintenance: vibration analysis, bearing fault diagnosis (ISO 20816-3) and diagnostic reports.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lgdimaggio - predictive-maintenance-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
