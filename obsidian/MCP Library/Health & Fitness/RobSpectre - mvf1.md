---
type: mcp
category: Health & Fitness
name: RobSpectre/mvf1
repo: RobSpectre/mvf1
official: false
source: https://github.com/RobSpectre/mvf1
tags: [mcp, health-fitness]
---

# RobSpectre/mvf1

> [!info] Small context
> Control MultiViewer, an app for watching motorsports like Formula 1, World Endurance Championship and IndyCar.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [RobSpectre/mvf1](https://github.com/RobSpectre/mvf1)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Control MultiViewer, an app for watching motorsports like Formula 1, World Endurance Championship and IndyCar.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "robspectre - mvf1": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
