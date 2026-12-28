---
type: mcp
category: Smart Home & IoT
name: Extelligence-ai/bagel
repo: Extelligence-ai/bagel
official: false
source: https://github.com/Extelligence-ai/bagel
tags: [mcp, smart-home-iot]
---

# Extelligence-ai/bagel

> [!info] Small context
> Query robotics, drone and IoT data (ROS bags, MCAP, flight logs, CAN, MQTT) in plain English via DuckDB SQL, with Rerun, PlotJuggler and LeRobot exports.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [Extelligence-ai/bagel](https://github.com/Extelligence-ai/bagel)
- **Official / reference server:** —
- **Listed under:** Industrial & IoT

## What it does
Query robotics, drone and IoT data (ROS bags, MCAP, flight logs, CAN, MQTT) in plain English via DuckDB SQL, with Rerun, PlotJuggler and LeRobot exports.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "extelligence-ai - bagel": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
