---
type: mcp
category: Local System & Desktop
name: zb-ss/servonaut
repo: zb-ss/servonaut
official: false
source: https://github.com/zb-ss/servonaut
tags: [mcp, local-system-desktop]
---

# zb-ss/servonaut

> [!info] Small context
> Manage AWS EC2, Hetzner, OVH and SSH servers: commands, logs, CloudWatch/CloudTrail queries, fleet health, IP banning and S3, with tiered safety guards.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [zb-ss/servonaut](https://github.com/zb-ss/servonaut)
- **Official / reference server:** —
- **Listed under:** Command Line

## What it does
Manage AWS EC2, Hetzner, OVH and SSH servers: commands, logs, CloudWatch/CloudTrail queries, fleet health, IP banning and S3, with tiered safety guards.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "zb-ss - servonaut": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
