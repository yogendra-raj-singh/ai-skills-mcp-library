---
type: mcp
category: Databases & Storage
name: InfluxData/influxdb3_mcp_server
repo: influxdata/influxdb3_mcp_server
official: true
source: https://github.com/influxdata/influxdb3_mcp_server
tags: [mcp, databases-storage]
---

# InfluxData/influxdb3_mcp_server

> [!info] Small context
> Interact with InfluxDB 3 Core, Enterprise and Cloud Dedicated.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [InfluxData/influxdb3_mcp_server](https://github.com/influxdata/influxdb3_mcp_server)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Interact with InfluxDB 3 Core, Enterprise and Cloud Dedicated.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "influxdata - influxdb3_mcp_server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
