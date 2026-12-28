---
type: mcp
category: Cloud & DevOps
name: openITCOCKPIT/openITCOCKPIT-MCP-Server
repo: openITCOCKPIT/openITCOCKPIT-MCP-Server
official: true
source: https://github.com/openITCOCKPIT/openITCOCKPIT-MCP-Server
tags: [mcp, cloud-devops]
---

# openITCOCKPIT/openITCOCKPIT-MCP-Server

> [!info] Small context
> Access openITCOCKPIT monitoring: host and service state, check history, logs, downtimes, acknowledgements, software inventory and pending security updates.

- **Category:** [[00 - Cloud & DevOps Index]]
- **Source:** [openITCOCKPIT/openITCOCKPIT-MCP-Server](https://github.com/openITCOCKPIT/openITCOCKPIT-MCP-Server)
- **Official / reference server:** ✅ yes
- **Listed under:** Monitoring

## What it does
Access openITCOCKPIT monitoring: host and service state, check history, logs, downtimes, acknowledgements, software inventory and pending security updates.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "openitcockpit - openitcockpit-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
