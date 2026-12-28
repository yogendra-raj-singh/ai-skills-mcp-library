---
type: mcp
category: Cloud & DevOps
name: krovacloud/krova-node
repo: krovacloud/krova-node
official: true
source: https://github.com/krovacloud/krova-node
tags: [mcp, cloud-devops]
---

# krovacloud/krova-node

> [!info] Small context
> Provision and manage Krova Cloud Cubes (Firecracker microVMs with root access), plus custom domains, TCP port mappings and snapshots.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [krovacloud/krova-node](https://github.com/krovacloud/krova-node)
- **Official / reference server:** ✅ yes
- **Listed under:** Cloud Platforms

## What it does
Provision and manage Krova Cloud Cubes (Firecracker microVMs with root access), plus custom domains, TCP port mappings and snapshots.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "krovacloud - krova-node": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
