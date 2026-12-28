---
type: mcp
category: Food & Lifestyle
name: davidmosiah/google-health-mcp
repo: davidmosiah/google-health-mcp
official: false
source: https://github.com/davidmosiah/google-health-mcp
tags: [mcp, food-lifestyle]
---

# davidmosiah/google-health-mcp

> [!info] Small context
> Local-first access to the Google Health API for Fitbit and Pixel Watch activity, sleep, heart, nutrition and reconciled health data.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [davidmosiah/google-health-mcp](https://github.com/davidmosiah/google-health-mcp)
- **Official / reference server:** —
- **Listed under:** Biology, Medicine and Bioinformatics

## What it does
Local-first access to the Google Health API for Fitbit and Pixel Watch activity, sleep, heart, nutrition and reconciled health data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "davidmosiah - google-health-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
